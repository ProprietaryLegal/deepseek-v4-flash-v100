# Patches for DeepSeek-V4.1-Flash-1017 on the 1Cat-vLLM SM70 engine

These diffs apply to [philbert440/deepseek-v4.1-v100](https://github.com/philbert440/deepseek-v4.1-v100) at tag
`ds41-vision-20261025b` (commit `23cec6a9`). Results and conditions:
[docs/v4.1-flash-1cat-vllm-2026-11-01.md](../../docs/v4.1-flash-1cat-vllm-2026-11-01.md).

| file | what it changes | status |
|---|---|---|
| [`0001-numa-single-node.patch`](0001-numa-single-node.patch) | `v100/serve_ds41.sh`: `--numa-bind-nodes 0 0 0 0 1 1 1 1` becomes `0 0 0 0 0 0 0 0`, for a host with one NUMA node | used in the November 1 runs |
| [`0003-mp1-exl3-tiled-smem-staging.patch`](0003-mp1-exl3-tiled-smem-staging.patch) | `csrc/sm70_turbomind/ops/exl3_moe_sm70.cu`: shared-memory-staged k-tile loads for the 16- and 32-row tiles (layout 1, mul1) of the EXL3 tiled MoE prefill kernel, behind `VLLM_DS41_MOE_EXL3_PREFILL_SMEM=1` (default off) | **kernel-level only**: bit-identical outputs and per-pass timings on one GPU; no end-to-end server measurement in this report |
| [`mp1-harness/`](mp1-harness/) | the single-GPU harness that produced the 0003 numbers | measurement tool |

The numbering follows our internal patch series; 0002 (a launcher change for the KV-pool experiment) is not published
because its measurement was unfinished when this report was written.

## 0001: single NUMA node

The upstream launcher binds the eight ranks to NUMA nodes 0 and 1 (one node per NVLink quad). Our host has a single
NUMA node (one 12-core Threadripper PRO 3945WX), so the patch binds all eight ranks to node 0.

```bash
cd deepseek-v4.1-v100 && git checkout ds41-vision-20261025b
git apply --check /path/to/0001-numa-single-node.patch && git apply /path/to/0001-numa-single-node.patch
```

## 0003: shared-memory-staged EXL3 tiled MoE prefill (kernel-level)

This is the first step of the design in the engine's `docs/moe_prefill_persistent.md`. Each warp walks the same k range
of its 32-column strip as `exl3_tiled_kwarp_kernel`, but loads CH k-tiles of trellis words at a time with coalesced
128-bit `__ldg` into registers, one chunk ahead, stores them to a per-warp shared-memory ring, and each lane then gathers
the words `LaneWords::load` would have read from global memory. Decode, MMA order, k summation order and the cross-warp
reduction are unchanged, so outputs are bit-identical to the upstream kernel. The 64-row tile stays on the upstream
register path (staging was slower there at every chunk size we tried). Launch also requires the trellis base (and the
fused second trellis) to be 16-byte aligned; otherwise it falls back to the upstream kernel.

Applying it changes compiled source (`csrc/`), so the wheel's `vllm/_C.abi3.so` must be rebuilt; applying the diff
without rebuilding leaves the source and the binary disagreeing.

What was checked (2026-10-31, one V100-SXM2-32GB, graphics clock capped at 1425 MHz, 180 W power limit, no server, no
checkpoint; T = 1,016 tokens, TP rank 0, random trellis words and activations, routing drawn from the engine's
`v100/balance/v1-ab24` histograms):

- `git apply --check` passes at the pinned tag; the patched file compiles with the engine's include set (nvcc 12.8,
  sm_70), no spills.
- Dispatch check (`mp1-harness/mp1_dispatch.py`, knob off vs on in two processes, layers 5 and 12, two repetitions
  each): every run bit-identical (`torch.equal`). Tiled-pass totals (16 + 32 + 64-row tiers), knob off → on:

| layer, rep | gate | down |
|---|---|---|
| 5, r1 | 2.255 → 2.021 ms (−10.4 %) | 2.240 → 1.943 ms (−13.2 %) |
| 5, r2 | 2.273 → 1.994 ms (−12.3 %) | 2.217 → 2.009 ms (−9.4 %) |
| 12, r1 | 2.563 → 2.320 ms (−9.5 %) | 2.498 → 2.248 ms (−10.0 %) |
| 12, r2 | 2.577 → 2.343 ms (−9.1 %) | 2.502 → 2.314 ms (−7.5 %) |

The 64-row tier runs the same kernel in both processes; its spread (±3 %) is this harness's run-to-run noise. These are
kernel timings only. The October test did not measure server prefill time.

## mp1-harness

- `mp1_bench.py` builds `mp1_ext.cu`, which includes the upstream tiled kernel (extracted unmodified from the pinned
  `exl3_moe_sm70.cu` at build time) and the staged kernel (`mp1_smem.cuh`), feeds both the same inputs, compares outputs
  bit for bit and times each tier with CUDA events.
- `mp1_dispatch.py` builds `mp1_dispatch_ext.cu` from the **patched** `exl3_moe_sm70.cu` (first `#include` through
  the end of `launch_tiled`, unmodified) and calls `launch_tiled` the way `exl3_moe_tiled` does. The knob is read once
  per process, so run it twice: knob off with `--save`, knob on with `--compare`.
- `--plan` expects `{"layers": {"<layer>": [[expert_id, K], ...]}}`. The pack's `exl3_moe_plan.json` stores K as a
  384-digit string per layer, so convert it first (same K values).

```bash
cd mp1-harness
# Set ENGINE to the checkout and PATCHED_FILE to the patched exl3_moe_sm70.cu.
export TORCH_CUDA_ARCH_LIST=7.0 CUDA_VISIBLE_DEVICES="${GPU_UUID:?set one V100 UUID}"
python mp1_bench.py --upstream "$ENGINE" --plan plan-list.json --build build --layer 5 --ch 4 8 16 --iters 50
VLLM_DS41_MOE_EXL3_PREFILL_SMEM=0 python mp1_dispatch.py --patched "$PATCHED_FILE" \
  --upstream "$ENGINE" --plan plan-list.json --build build-d --layer 5 --save ref.pt
VLLM_DS41_MOE_EXL3_PREFILL_SMEM=1 python mp1_dispatch.py --patched "$PATCHED_FILE" \
  --upstream "$ENGINE" --plan plan-list.json --build build-d --layer 5 --compare ref.pt
```

The harness needs the engine's Python package installed (it imports `vllm.models.deepseek_v41`). Apache-2.0, as the
engine.
