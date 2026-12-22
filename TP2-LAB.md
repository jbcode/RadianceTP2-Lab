# Radiance TP2 Lab (`jbcode/RadianceTP2-Lab`)

> **Unofficial personal lab fork** of [StillDeadcode/radiance](https://codeberg.org/StillDeadcode/radiance) targeting a **2x AMD Radeon AI PRO R9700 (64 GiB VRAM, `gfx1201`, RDNA4)** tensor-parallel (TP2) setup. This repository was adapted from the former `Pearcenator/RadianceTP4-Lab` 4x TP4 fork.
>
> This is **not** an official upstream Radiance repository. Everything here is developed with the intent to upstream proven fixes and optimizations back into main Radiance, and this branch is rebased onto each new upstream Radiance release (currently **v2.12.0**, commit `45bdf760`, **ABI 52**).

## Hardware Baseline

- **GPUs:** 2x AMD Radeon AI PRO R9700 32 GiB (`gfx1201`, RDNA4, 64 CUs each, **64 GiB total VRAM**) at `tp: 2`
- **Power / Clocks:** 210 W power cap per card, -70 mV undervolt, stock 1258/1259 MHz MCLK, PCIe Gen 4/5 x16
- **Host RAM:** 256 GiB baseline (DDR4-3200 ECC RDIMM) for `expert_tiered` pinned host pools and the large Engram n-gram page caches. Smaller hosts are supported where the table marks `128+ GiB`; DeepSeek ships 64, 96, 128, 192, and 256 GiB presets (the 128 GiB cell is the verified one; the others are derived), and the two largest tiered presets marked `256 GiB` (Hy4, 141 GiB, and Mistral Flash 422B, 176.27 GiB) need the full 256 GiB host for all weights in VRAM + pinned RAM.
- **Software:** ROCm 7.2 (`rf-build-env:7.2-openblas` for builds/tests, `rf-build-env:7.2-ffmpeg` for serving), BetterBench v26.12.2.2

## Active 2x R9700 Configs & Benchmark Status

The active presets under [`configs/tp2-*.yaml`](configs/) target `tp: 2`, `tp-wire: exact` on 2 x 32 GiB R9700. **No new 2x benchmarks were run for this conversion:** the only verified 2x-card results currently in the ledger are Hemmingway 1.5 (TP2 all_vram baseline, v2.11.0) and DeepSeek V4.1 Flash TP2 + 128 GiB host RAM. The other seven model presets and the four derived DeepSeek cells are sized from the TP4-verified geometry for 64 GiB VRAM and are marked **pending** until measured on a 2x R9700 rig. All active presets pass the offline YAML lint; native `radiance --check`/startup validation on 2x hardware has not been performed in this conversion environment.

| Model | Role / Quant | 2x Placement | Host RAM | Active 2x Config | Verified 2x TP2 Result | Legacy 4x Reference |
| --- | --- | --- | --- | --- | --- | --- |
| **Qwen 4 35B OpenCast** *(default live)* | 35B-A3B MoE (`IQ6R`, MTP-11, OpenCast v5.8b) | `all_vram`, PLE in RAM | 128+ GiB | [`configs/tp2-qwen4-35b-opencast.yaml`](configs/tp2-qwen4-35b-opencast.yaml) | Pending 2x re-benchmark | 438.4 tok/s decode, 10,466 tok/s 16K |
| **Mistral Nano 95B** | 95B-A7B latent MoE (`IQ8R`, MTP-4) | `expert_tiered`, 36 GiB pool | 128+ GiB | [`configs/tp2-nemochonk-nano.yaml`](configs/tp2-nemochonk-nano.yaml) | Pending 2x re-benchmark | 321.9 tok/s decode, 13,457 tok/s 16K |
| **Qwen 3.8 Flash Next** | MoE (`IQR-V4`, 114 GiB, i8 KV) | `expert_tiered`, 24 GiB pool | 128+ GiB | [`configs/tp2-qwen38-flash-next.yaml`](configs/tp2-qwen38-flash-next.yaml) | Pending 2x re-benchmark | 321.4 tok/s decode, 8,461 tok/s 16K |
| **Muse Glimmer 1.5 30B** | 30B multimodal (`IQ8R`, DFlash2-7, i8 KV) | `all_vram` | 128+ GiB | [`configs/tp2-muse-glimmer-1.5.yaml`](configs/tp2-muse-glimmer-1.5.yaml) | Pending 2x re-benchmark | 225.1 tok/s decode, 5,454 tok/s 16K |
| **Hy4 Flash Auto Router** | 220B MoE (`IQR-V4`, 141 GiB, CAST v3 `hy4:auto`) | `expert_tiered`, 88 GiB pool | 256 GiB | [`configs/tp2-hy4-flash-ar.yaml`](configs/tp2-hy4-flash-ar.yaml) | Pending 2x re-benchmark | 201.0 tok/s decode, 5,256 tok/s 16K |
| **ERNIE 5.5 Flash Preview** | MoE (`IQ8R` + `IQR-V4`, 121 GiB, DSpark-7) | `expert_tiered`, 80 GiB pool | 128+ GiB | [`configs/tp2-ernie55-flash.yaml`](configs/tp2-ernie55-flash.yaml) | Pending 2x re-benchmark | 144.3 tok/s decode, 2,213 tok/s 16K |
| **Mistral Flash 422B** | 422B-A24B latent MoE (`IQ3R`, 3.52 bpw, 176.27 GiB, MTP-3) | `expert_tiered`, 124 GiB pool | 256 GiB | [`configs/tp2-nemochonk-flash-256gib.yaml`](configs/tp2-nemochonk-flash-256gib.yaml) | Pending 2x re-benchmark | 134.0 tok/s decode, 2,929 tok/s 16K |
| **Hemmingway 1.5** *(v2.11.0)* | 27B fine-tune (`IQ4R-S`, 14 GiB, `all_vram`) | `all_vram` | 128+ GiB | [`configs/tp2-hemmingway-1.5.yaml`](configs/tp2-hemmingway-1.5.yaml) | **133.1 tok/s** decode, **3,870 tok/s** 16K (TP2) | TP2 baseline, carried (not 4x) |
| **DeepSeek V4.1 Flash 1214 V2** | MoE + MLA + RAM Engram + MXFP4 DSpark (`1.83 bpw` IQR-V4, 236.1 GiB) | `expert_tiered` | 128 GiB verified / 256 GiB full | [`configs/tp2-ds41-128gib.yaml`](configs/tp2-ds41-128gib.yaml) (verified) / [`configs/tp2-ds41-256gib.yaml`](configs/tp2-ds41-256gib.yaml) | **58.3 tok/s** decode, **3,040 tok/s** 16K, 64.6 tok/s @ c=2 (TP2 + 128 GiB; c=2 in summary notes) | 126.1 tok/s decode, 6,010 tok/s 16K |

### Benchmark Provenance

- [`docs/benchmarks/history.json`](docs/benchmarks/history.json) is now the **2x R9700 TP2 ledger** and contains only the two verified 2x-card entries above. The DeepSeek TP2 entry is an aggregate summary carried from the [DS41 V2 Wave 7C merge record](docs/merges/2026-12-21-ds41-v2-phase-b-wave7c.md) (`ROCR_VISIBLE_DEVICES=0,1`, `host-mib: 100352`; the shipped verified preset matches that pin budget). Its raw BetterBench JSON was not archived, so only the published fields are recorded; c=2 64.6 tok/s lives in the summary notes, not a structured field. The DeepSeek V2 Phase B container filename retains `tp4-phaseb` for history; it is the same container the verified TP2 + 128 GiB run used, and the TP2 presets keep that path.
- The archive under [`docs/benchmarks/legacy-tp4/`](docs/benchmarks/legacy-tp4/) holds all 636 historical runs (mostly 4x TP4; it includes the carried-forward TP2 Hemmingway baseline and one earlier TP2 archive-only entry, neither of which is a new 2x measurement) plus the legacy chart and archive notes. Entries measured on 4x are **not** 2x measurements and none may be relabelled as such. The old 4x interactive page remains at [pearcenator.github.io/RadianceTP4-Lab](https://pearcenator.github.io/RadianceTP4-Lab/).
- The old `configs/tp4-*`, `configs/tp1-ds41-*`, and `configs/tp3-ds41-*` presets are archived under [`configs/legacy/`](configs/legacy/) and are not part of the active 2x setup.

## v2.12.0 Rebase Issues & Fixes

1. **Upstream `--draft-vocab` coupled MTP regression (fixed in [PR #1596](https://codeberg.org/StillDeadcode/radiance/pulls/1596)):** `libgeneric/gen_rowtopk_bf16.hip` added the single-row `dsp8_s1`/`dsp8_s2` fast path without mapping `T_IDS`, emitting raw local column indices across TP ranks (~60% decode loss on Mistral Nano 95B and Flash 422B with `--draft-vocab` and `temp > 0`). Passing `IDS` into `dsp8_s2` restores coupled drafting while keeping the fast path active.
2. **PR `#1515` `router_fuse` conflict:** Upstream v2.12.0 cleared `c.router_fuse = 0` for all `router_score` in `arch/common/rad_block_moe_q.h:1028`, bypassing `#1515`'s fused `sigmoid_logit` path. Exempting `sigmoid_logit` with `c.n_group <= 1` restores it.
3. **Default `--draft-hybrid on` vs local `--draft-confidence`:** Upstream v2.12.0 set `Config::draft_hybrid = true` (`core/rad_core.h:1483`), which causes startup refusal on DeepSeek presets using local `--draft-confidence`. Fixed by adding `draft-hybrid: "off"` to the DS41 presets in the active TP2 matrix and the archived legacy matrix, plus `tools/ds41_presets.py`, and auto-disabling default `draft_hybrid` in `core/sched/scheduler.cpp`.
4. **Local `ar_mhc_pcn` `M=96` entry guard mismatch:** `libr4d/r4d_rows.cpp` and `r4d_ar_mhc_pcn.hip` already allow `M <= 96`, but `kernelcommon/rad_ar_entry.h` still capped `mhc_tail_nbt` and `rad_ar_mhc_pcn_post_collapse_rmsnorm` at `M=32`, aborting DS41 step 826 at `M=87`. Updated both guards to `96` (keeping `32` for `world == 6` and `wire == 6`).
5. **Glimmer 1.5 `dflash2` block depth:** v2.12.0 uncapped `dflash2` from depth 7 to 15 (and rejected non-power-of-two depth 11). The active 2x preset [`configs/tp2-muse-glimmer-1.5.yaml`](configs/tp2-muse-glimmer-1.5.yaml) sets `num-speculative-tokens: 7` to match the verified depth-7 setting.
6. **ERNIE 5.5 Flash chat template path:** Updated [`configs/tp2-ernie55-flash.yaml`](configs/tp2-ernie55-flash.yaml) to `/models/ernie55-u21/ernie55-chat-template.jinja`.
7. **Carried upstream PRs:** Tracked live in `docs/carried_prs.json` and auto-synced into `README.md` via `scripts/sync_upstream_prs.py` (daily `radiance-pr-checker.timer` at 7:00 a.m. CST on `aibuild`).
8. **Post-v2.12.0 host-test & regression fix pass (`146eb1fc`):** Fixed all 6 reproduced host unit failures (`abi_layout_test`, `plugin_test`, `format_test`, `relayout_iqr_test`, `arch_test`, `ref_test`) plus restored `draft_hybrid` default off, AQL peer-barrier gating, twoshot TP4 ring order, Glimmer `d15`, `i8a8` wide `KW=8` (`SINGLE=false`), and `ar_mhc_post_wide_launch` `M<=96` (`211/211` host `-L unit -LE gpu` passing, 2 skipped). The kernel-side four-rank ring-order fix is independent of the active 2x deployment; the 2x Glimmer preset deliberately uses depth 7.
9. **`reasoning_effort` server fix pass & `block-fp8` refusal (post-`146eb1fc`):** Fixed 7 `reasoning_effort` bugs across `oai.cpp`, `oai_responses.cpp`, `admin.cpp`, `server.cpp`, and `engine_diagnose.cpp` (integer `1..100` handling, `"xhigh" -> "100"` under `RADIANCE_DS41_EFFORT_TIERS=1`, probing `template_accepts_int_effort` so non-DeepSeek models stay untouched, mapping deployment defaults before `is_off_effort`, ignoring `null`/`""` kwargs, syncing `enable_thinking` in place, and `/tokenize` + `/v1/responses` + diagnose parity), and added a clear `"block fp8"` refusal for retired `fp8_e4m3*e8m0[32x32]` weights (`arch/common/rad_linear.h`).
10. **Playbook:** Working draft of the reusable end-to-end workflow lives at [`docs/PEARCE_MODEL_OPTIMIZATION_RUNBOOK.md`](docs/PEARCE_MODEL_OPTIMIZATION_RUNBOOK.md), updated for the 2x R9700 TP2 baseline.

## Standing Automatic Checklist (Every Rebase / Benchmark Run)

Whenever a rebase or benchmark pass lands in this repo, automatically run all of the following without waiting to be asked:
1. Ingest **verified 2x R9700** JSON runs via `scripts/record_benchmark.py` (`docs/benchmarks/history.json` + `docs/benchmarks/summary.svg`). Never relabel legacy 4x numbers as 2x results; keep 4x measurements in `docs/benchmarks/legacy-tp4/`.
2. Update the 2x production tables, benchmark status, versions, and notes in `README.md` and `TP2-LAB.md`; keep `configs/README.md` in sync with the active `tp2-*.yaml` presets.
3. Re-sync the live Codeberg PR table via `python3 scripts/sync_upstream_prs.py --write`.
4. Run all local gates (`check_radiance_yaml.py`, `test_check_radiance_*.py`, `test_sync_upstream_prs.py`, `radisa_pr_report_test.py`) and lint every active `configs/tp2-*.yaml` preset.
5. Commit on `main`, push `origin` (`github.com:jbcode/RadianceTP2-Lab.git`), and verify `HEAD == origin/main`.

## Building for 2x R9700 (`gfx1201`, ROCm 7.2)

```sh
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DRAD_WITH_FFMPEG=ON \
  -DRAD_GPU_TARGETS=gfx1201
cmake --build build -j
```

If serving Qwen 4 35B OpenCast, build the v2 `RadianceOpenCast` plugin in `Release` mode against this tree's `abi/` headers (for ABI 52) and copy `opencast.so` into `build/radiance_home/kernels/opencast.so`.

Before starting a preset, check it and edit its `model:` (and `draft-vocab:` / `control-vector-file:` / `override-chat-template:`) paths:

```sh
export RADIANCE_HOME=$PWD/build/radiance_home
build/bin/radiance --config configs/tp2-ds41-128gib.yaml --check
build/bin/radiance --config configs/tp2-ds41-128gib.yaml
```

For a 2x R9700 rig with only 128 GiB host RAM, use the `128+ GiB` presets and the verified `tp2-ds41-128gib.yaml`. Hy4 Flash and Mistral Flash 422B require the 256 GiB host baseline for the all-weights-in-VRAM+RAM geometry; if you have 128 GiB, lower their context/concurrency and/or enable `weights-disk-tier` after re-sizing the pool, and treat the result as unverified.
