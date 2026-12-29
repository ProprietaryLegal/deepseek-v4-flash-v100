# DeepSeek-V4-Flash on V100 (Volta / sm_70)

> **Superseded.** This recipe of July 2026, with additions of October and November, is kept as a record. llama.cpp has its own fix for the garbled output since 2026-07-07 ([#25202](https://github.com/ggml-org/llama.cpp/pull/25202)). For DeepSeek-V4.1-Flash-1214 on eight V100 cards use [V100 Megaspeed Honeypot V-8](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-8-DeepSeek-V4.1-Flash-1214-EXL3-8x32GB-PP2xTP4), on twelve [V100 Megaspeed Honeypot V-12](https://github.com/ProprietaryLegal/V100-MegaSpeed-Honeypot-V-12-DeepSeek-V4.1-Flash-1214-NVFP4-12x32GB-PP3xTP4).

**Hugging Face:** [Card and files](https://huggingface.co/ProprietaryLegal/DeepSeek-V4-Flash-V100)

<!-- pli:blurb:start -->

> Published by [PLI Labs](https://proprietarylegal.ai/labs.html), the open research arm of [Proprietary Legal Intelligence](https://proprietarylegal.ai). PLI builds AI systems around a legal organization's own work product, combining retrieval, staged workflows, validation, and attorney review. Visit [proprietarylegal.ai](https://proprietarylegal.ai) to explore our work and discuss what your organization needs.

<!-- pli:blurb:end -->

<!-- pli:update:2026-11-01:start -->

## DeepSeek-V4.1-Flash-1017 on 8× V100 with 1Cat-vLLM: results so far, 2026-11-01

On November 1 we served **DeepSeek-V4.1-Flash-1017** on eight V100-SXM2-32GB cards with Phil Tompkins' (`philbert440`)
[deepseek-v4.1-v100](https://github.com/philbert440/deepseek-v4.1-v100) engine (1CatAI's
[1Cat-vLLM](https://github.com/1CatAI/1Cat-vLLM) SM70 fork; tag `ds41-vision-20261025b`) and his EXL3 franken-v100
pack: PP2 × TP4 with one pipeline stage per NVLink quad, the DSpark drafter, and DeepSeek's Engram tables. Our host had
a 12-core Threadripper PRO, one NUMA node and ~251 GiB DDR4 at DDR4-2666, with
cards held at 180 W and a 1425 MHz clock cap. **Interim:** these are the finished measurements from that day.

| 2026-11-01, ~75K-token prompt, 2,048-token output, 327,680 × 3 config | Engram from NVMe (baseline) | Engram resident in RAM |
|---|---:|---:|
| cold first token (page cache dropped), mean of 6 | 46.00 s | **26.94 s** (−41.4 %) |
| warm first token, mean of 6 | 27.02 s | 27.10 s (+0.3 %, noise) |
| decode, thinking off (cold cells) | 42.15 tok/s | 46.41 tok/s (CI spans 0) |
| decode beside a cold 75K prefill | 18.2 tok/s | 29.5 tok/s |
| 3 concurrent ~300K-token prompts, wall | 476 s | 368 s |
| greedy outputs vs baseline | — | 16 / 16 byte-identical |

Resident Engram holds about 208 GiB of host RAM on this machine. Also published: a single-NUMA-node launcher patch and
a bit-identical shared-memory-staged EXL3 MoE prefill kernel (−7.5 % to −13.2 % per tiled pass on one V100,
kernel-level only, no server measurement yet), plus hardware notes (PCIe completion-timeout resets; DDR4 ECC errors
that stopped at DDR4-2666). Full tables, protocol and conditions:
[`docs/v4.1-flash-1cat-vllm-2026-11-01.md`](docs/v4.1-flash-1cat-vllm-2026-11-01.md) · patches:
[`patches/v4.1-flash-1cat-vllm/`](patches/v4.1-flash-1cat-vllm/) · numbers as JSON:
[`evidence/v4.1-flash-2026-11-01/results.json`](evidence/v4.1-flash-2026-11-01/results.json).

<!-- pli:update:2026-11-01:end -->

<!-- pli:update:2026-10-27:start -->

**PLI Labs update 2026-10-27:** our DeepSeek-V4.1-Flash on 2× DGX Spark work is now fully public — [dsv41-offload](https://github.com/ProprietaryLegal/dsv41-offload) (every component; `production`, `main` and per-experiment `lane/*` branches), with focused repos for the [measurement harness](https://github.com/ProprietaryLegal/dsv41-window-harness) and [sampled drafting](https://github.com/ProprietaryLegal/dsv41-sampled-drafting). Status and lessons: [2026-10-27 post](https://github.com/ProprietaryLegal/pli-labs/blob/main/research/dgx-spark-offload/2026-10-27-status-and-code.md).

<!-- pli:update:2026-10-27:end -->



**PLI Labs research release.** DeepSeek-V4-Flash (284B / ~13B-active MoE, MLA
attention) serving correctly on eight 2017-era NVIDIA V100-SXM2-32GB GPUs —
to our knowledge the first published Volta datapoint for this model — plus the
root-cause analysis of a silent-output-corruption bug that anyone running
DeepSeek-family MLA models on quantized K-caches under CC 7.0 should read.

## Headline numbers

8× V100-SXM2-32GB (one node, two NVLink quad boards, power-capped 245 W/GPU),
llama.cpp layer split, FlashAttention on, f16 KV-cache, `llama-bench -r 3`:

| model | pp512 t/s | pp8192 t/s | tg t/s |
|---|---:|---:|---:|
| **DeepSeek-V4-Flash UD-Q4_K_XL** | **228.3 ± 0.3** | **209.2 ± 1.1** | **12.2 ± 0.1** |
| **DeepSeek-V4-Flash, tuned batching** (`-b 2048 -ub 1024`) | — | 205.4 ± 2.1 | **12.9 ± 0.1** |
| MiniMax-M3 UD-Q2_K_XL (same rig, comparison) | 280.1 ± 10.8 | 269.7 ± 7.5 | 31.2 ± 0.4 |
| MiniMax-M3, tuned batching | — | ~299 | ~33.6 |

The 12.2 figure is for 128 generated tokens. The tuned 12.9 figure is for 64.

Batch-size sweep verdict: `-b 2048 -ub 1024` is the best serving config for
both models (+5–6% generation over the initial `-b 1024 -ub 512`).

Output verified coherent at temperature 0, through a legal-drafting quality
screen and verbatim needle retrieval from multi-thousand-token prompts
(transcripts in [`evidence/quality-screens/`](evidence/quality-screens/)).

## The July bug affected both CPU and CUDA

In the affected builds, with a **quantized K-cache** (`--cache-type-k q8_0`), DeepSeek-V4-Flash loads
cleanly, serves a green `/health`, and emits **confident gibberish** — no
error, nothing in the logs. Our first root cause blamed a Volta (sm_70)
kernel; continued investigation **disproved that**: the identical garbage
reproduces on **CPU-only** inference, and the suspect GPU kernels all pass
isolated numeric tests. Upstream issue:
[ggml-org/llama.cpp#25382](https://github.com/ggml-org/llama.cpp/issues/25382).

The real mechanism is graph-level: a quantized K-cache enables llama.cpp's
Hadamard "incoherence rotation," and the mere presence of that rotation
**diverts DeepSeek-V4 off its designed sparse attention paths** into a
fallback that applies the rotation with the wrong matmul primitive and never
un-rotates the MLA V-view output. Full trail, including our own wrong first
attribution kept for the record: [`docs/research-notes.md`](docs/research-notes.md)
and [`evidence/`](evidence/).

**For the July build:** run `--cache-type-k f16` — negligible cost,
MLA's cache is tiny by design. **Code fix (verified):** the
[`ds4-volta-fix`](https://github.com/Mermiges/llama.cpp/tree/ds4-volta-fix)
branch (patches in [`patches/`](patches/)) disables the rotation for this
architecture; the full 4-cell K/V matrix is coherent after it — quantized-K
becomes usable again ([`evidence/ds4fix-live-matrix-20260707.md`](evidence/ds4fix-live-matrix-20260707.md)).
The [rotation-aware branch](https://github.com/Mermiges/llama.cpp/tree/ds4-rotation-aware) later kept rotation on. The first patch refused quantized K on Volta. Patch 0004 replaced that refusal with a log message. A user reported three coherent runs with the upstream fix on a clean August build ([#26423](https://github.com/ggml-org/llama.cpp/issues/26423)).

## Quickstart

Use Linux with CUDA 12.6, GCC 13.3, CMake, Git and the Hugging Face CLI. The July recipe uses the five UD-Q4_K_XL files.

```sh
hf download unsloth/DeepSeek-V4-Flash-GGUF --include "UD-Q4_K_XL/*.gguf" --local-dir .
git clone -b ds4-volta-fix https://github.com/Mermiges/llama.cpp
cmake -S llama.cpp -B build -DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=70 -DCMAKE_BUILD_TYPE=Release
cmake --build build --target llama-server llama-bench -j

build/bin/llama-server \
  -m UD-Q4_K_XL/DeepSeek-V4-Flash-UD-Q4_K_XL-00001-of-00005.gguf \
  -ngl 999 -sm layer -fa 1 -b 2048 -ub 1024 -c 8192 \
  --cache-type-k f16 --cache-type-v f16
```

Model: [unsloth/DeepSeek-V4-Flash-GGUF](https://huggingface.co/unsloth/DeepSeek-V4-Flash-GGUF)
`UD-Q4_K_XL` (144 GiB, 5 shards) — verify shard sha256s against the HF LFS
manifest before serving; both failure investigations here started by ruling
the weights out that way.

Hard rules on this hardware: **layer split only** (`-sm layer`), **f16
K-cache** (correctness), fp16 compute (no bf16/FP8 on Volta), and **8 GPUs is
the sweet spot**. CUDA's peer-mapping limit aborts >8 GPUs on the default
build (`peer mapping resources exhausted`); a `GGML_CUDA_NO_VMM=ON` build
crosses the limit, but the measured scaling ladder says don't bother for
these models: 10 GPUs ≈ par with 8 (DS4 tg 11.5 vs 12.2), and 14 GPUs
**halves** throughput (DS4 113 pp8K / 7.8 tg) once the split spans four
PCIe-hopped NVLink islands. More cards buy KV headroom for very long
contexts, not speed.

The first two rules are for the July builds. llama.cpp's own fix for a quantized K-cache is in since July 7, 2026 ([#25202](https://github.com/ggml-org/llama.cpp/pull/25202)), and `-sm tensor` takes this model since August 24, 2026 ([#26490](https://github.com/ggml-org/llama.cpp/pull/26490)). We have not run either on V100 cards.

[Issue #1](https://github.com/ProprietaryLegal/deepseek-v4-flash-v100/issues/1), by Aion-Builders, reports a newer run on eight V100-SXM2-32GB cards at 250 W: 24.2 tok/s for one request and up to 441 tok/s for reading, with the 0731 UD-Q8_K_XL model and llama.cpp build 10216 of July 31. That is about twice our generation speed. We have not repeated it; the figures above are from our July UD-Q4_K_XL runs.

## Repo map

| path | contents |
|---|---|
| [`docs/research-notes.md`](docs/research-notes.md) | Full research record: provenance, isolation matrices, guard design, negative results, throughput, reproduction |
| [`evidence/isolation-exec-log.md`](evidence/isolation-exec-log.md) | Raw execution log of the root-cause lane (every probe, honest first-hypothesis failure included) |
| [`evidence/bench/`](evidence/bench/) | Raw `llama-bench` outputs with build SHAs |
| [`evidence/quality-screens/`](evidence/quality-screens/) | Quality-screen transcripts (legal-drafting probes + needle retrieval) |
| [`patches/`](patches/) | `git am`-able patch sets: the rotation fix and log message (root), the **rotation-aware fix** ([`patches/rotation-aware/`](patches/rotation-aware/), branch [`ds4-rotation-aware`](https://github.com/Mermiges/llama.cpp/tree/ds4-rotation-aware)), and the **tensor-parallel de-blacklist experiments** ([`patches/tensor-parallel/`](patches/tensor-parallel/), branch [`ds4-tensor-parallel`](https://github.com/Mermiges/llama.cpp/tree/ds4-tensor-parallel)) |
| [`docs/v4.1-flash-1cat-vllm-2026-11-01.md`](docs/v4.1-flash-1cat-vllm-2026-11-01.md) | DeepSeek-V4.1-Flash-1017 on 8× V100 with 1Cat-vLLM (2026-11-01, interim): setup, protocol, measured tables, hardware notes |
| [`patches/v4.1-flash-1cat-vllm/`](patches/v4.1-flash-1cat-vllm/) | Patches for [philbert440/deepseek-v4.1-v100](https://github.com/philbert440/deepseek-v4.1-v100): single-NUMA-node launcher, shared-memory-staged EXL3 MoE prefill kernel (kernel-level), and its harness |
| [`evidence/v4.1-flash-2026-11-01/`](evidence/v4.1-flash-2026-11-01/) | The V4.1-Flash numbers with dates and conditions, as JSON |
| [`tools/quality_screen.py`](tools/quality_screen.py) | Stdlib-only quality screen used for the PASS/FAIL gates (empty completions fail loudly) |

## Why PLI Labs does this

Proprietary Legal Intelligence builds legal AI that a law practice can run
entirely on-premises. Eight used V100s provide 256 GB of pooled VRAM for less
than a year of per-seat SaaS; if current frontier-class open MoE models run
*correctly* there, private legal AI becomes accessible to small firms with
strict confidentiality requirements. Correctness is the operative word — this
release exists because the scariest failure we found was a model that looked
healthy while being wrong.

Nothing in this repository is legal advice. Questions and replication reports
are welcome via issues.

*PLI Labs — Proprietary Legal Intelligence, LLC. Apache-2.0 licensed.*

<!-- pli:footer:start -->

---

## About PLI Labs

“Your proprietary work product is your proprietary intelligence.” PLI Labs is the open research arm of Proprietary Legal Intelligence. We publish legal model prunes, serving recipes for owned hardware, and open-source tools so readers can inspect our methods and test our claims before hiring us.

Founded by a practicing trial lawyer, PLI builds AI systems around a legal organization's own work product: retrieval, staged workflows, validation, and attorney review. The approach grew from systems running on live matters in a litigation practice. Our consulting work supports deployment through approved frontier APIs, private cloud, or open-weight models on hardware you own. Explore the research or contact us about your organization's work.

[Website](https://proprietarylegal.ai) · [PLI Labs](https://proprietarylegal.ai/labs.html) · [Research](https://proprietarylegal.ai/research/index.html) · [GitHub](https://github.com/ProprietaryLegal) · [Hugging Face](https://huggingface.co/ProprietaryLegal) · [Contact](https://proprietarylegal.ai/contact.html)

Proprietary Legal Intelligence LLC is a technology consultancy, not a law firm, and does not provide legal services or legal advice.

<!-- pli:footer:end -->
