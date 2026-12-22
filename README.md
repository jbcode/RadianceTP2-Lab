# RadianceTP2-Lab (Unofficial 2x R9700 TP2 Lab)

> **Personal lab fork** of [StillDeadcode/radiance](https://codeberg.org/StillDeadcode/radiance) — **not** an official Radiance repository. Adapted from the former `Pearcenator/RadianceTP4-Lab` 4x TP4 fork for a **2x AMD Radeon AI PRO R9700 (64 GiB VRAM, `gfx1201`, RDNA4, ROCm 7.2, 210 W / -70 mV, 256 GiB host RAM baseline)** setup.
>
> Everything here targets **2 x 32 GiB R9700 = 64 GiB total VRAM at TP2** (with a 256 GiB host for the largest tiered models; 128 GiB presets are marked where they fit). Verified status is marked per preset below: only two presets have verified 2x-card measurements so far. The goal of this repo is to test TP2 optimizations, publish reproducible configs for anyone running a similar 2x R9700 box, rebase onto each new upstream Radiance release, and upstream clean fixes back into main Radiance. Currently based on **Radiance v2.12.0** (`45bdf760`, **ABI 52**).

## Active 2x R9700 Configs & Benchmark Status

[![RadianceTP2-Lab Verified 2x TP2 Benchmarks](docs/benchmarks/summary.svg)](docs/index.html)

**[Open the 2x Benchmark Dashboard source (`docs/index.html`)](docs/index.html)** — serve locally with `python3 -m http.server -d docs`, or publish via GitHub Pages; it reads the 2x ledger [`docs/benchmarks/history.json`](docs/benchmarks/history.json). The archive under [`docs/benchmarks/legacy-tp4/`](docs/benchmarks/legacy-tp4/) holds the former 4x TP4 ledger, chart, and notes for all 636 historical runs (mostly 4x TP4, including the carried-forward TP2 Hemmingway baseline and one earlier TP2 archive-only entry), and the old 4x page remains viewable at [pearcenator.github.io/RadianceTP4-Lab](https://pearcenator.github.io/RadianceTP4-Lab/).

**2x benchmark provenance:** no new 2x benchmarks were run for this conversion. The 2x ledger holds only genuinely verified 2x-card runs: Hemmingway 1.5 (TP2 all_vram, v2.11.0) and DeepSeek V4.1 Flash TP2 + 128 GiB host RAM. The other seven model presets and the four derived DeepSeek cells are sized from the TP4-verified geometry for 64 GiB VRAM and are marked **pending** until measured on a 2x R9700 rig. Legacy 4x numbers are shown separately and are **not** 2x measurements.

| Model | Role / Quant · 2x placement | Active 2x Config | Verified 2x TP2 Result | Legacy 4x Reference | Notes / Required Env |
| --- | --- | --- | --- | --- | --- |
| **Qwen 4 35B OpenCast** *(default live)* | 35B-A3B MoE (`IQ6R` + MTP-11 + OpenCast v5.8b) · `all_vram`, PLE in RAM, 128+ GiB host | [`configs/tp2-qwen4-35b-opencast.yaml`](configs/tp2-qwen4-35b-opencast.yaml) | Pending 2x re-benchmark | 438.4 tok/s · 10,466 tok/s 16K | `OPENCAST_BUNDLE=...` + `RADIANCE_HC_QUANT_E4M3=1`, ABI 52 Release `opencast.so` |
| **Mistral Nano 95B** | 95B-A7B latent MoE (`IQ8R`, MTP-4) · `expert_tiered`, 36 GiB pool, 128+ GiB host | [`configs/tp2-nemochonk-nano.yaml`](configs/tp2-nemochonk-nano.yaml) | Pending 2x re-benchmark | 321.9 tok/s · 13,457 tok/s 16K | Requires [PR #1596](https://codeberg.org/StillDeadcode/radiance/pulls/1596) (`dsp8_s2` `--draft-vocab` fix); 8.8 ms p99 was 4x; TP1/TP2/TP4-safe IQ8R-head container; MTP depth 2 at TP2 |
| **Qwen 3.8 Flash Next** | MoE (`IQR-V4`, 114 GiB, i8 KV) · `expert_tiered`, 24 GiB pool, 128+ GiB host | [`configs/tp2-qwen38-flash-next.yaml`](configs/tp2-qwen38-flash-next.yaml) | Pending 2x re-benchmark | 321.4 tok/s · 8,461 tok/s 16K | `RADIANCE_HC_QUANT_E4M3=1`; 47.7 GiB n-gram table stays on the container/disk tier at TP2; 131K/8 seqs |
| **Muse Glimmer 1.5 30B** | 30B multimodal (`IQ8R`, DFlash2-7, i8 KV) · `all_vram`, 128+ GiB host | [`configs/tp2-muse-glimmer-1.5.yaml`](configs/tp2-muse-glimmer-1.5.yaml) | Pending 2x re-benchmark | 225.1 tok/s · 5,454 tok/s 16K | DFlash2 depth 7; 34.04 GiB fits 2x 32 GiB; 131K/8 seqs TP2 geometry |
| **Hy4 Flash Auto Router** | 220B MoE (`IQR-V4`, 141 GiB, CAST v3 `hy4:auto`) · `expert_tiered`, 88 GiB pool, 256 GiB host | [`configs/tp2-hy4-flash-ar.yaml`](configs/tp2-hy4-flash-ar.yaml) | Pending 2x re-benchmark | 201.0 tok/s · 5,256 tok/s 16K | Requires `glm` kernel plugin in `server.kernels`; Engram table read from container (`disk`) at TP2; 131K/8 seqs |
| **ERNIE 5.5 Flash Preview** | MoE (`IQ8R` + `IQR-V4`, 121 GiB, DSpark-7) · `expert_tiered`, 80 GiB pool, 128+ GiB host | [`configs/tp2-ernie55-flash.yaml`](configs/tp2-ernie55-flash.yaml) | Pending 2x re-benchmark | 144.3 tok/s · 2,213 tok/s 16K | Stock v2.12.0 DSpark + template path fix; 131K/8 seqs |
| **Mistral Flash 422B** | 422B-A24B latent MoE (`IQ3R`, 3.52 bpw, 176.27 GiB, MTP-3) · `expert_tiered`, 124 GiB pool, 256 GiB host | [`configs/tp2-nemochonk-flash-256gib.yaml`](configs/tp2-nemochonk-flash-256gib.yaml) | Pending 2x re-benchmark | 134.0 tok/s · 2,929 tok/s 16K | `WRN_FUSE=1` beat `#1592` by +10.1% in the 4x A/B; TP2 uses MTP depth 2 and 131K/8 seqs; 256 GiB host required |
| **Hemmingway 1.5** *(v2.11.0)* | 27B fine-tune (`IQ4R-S`, 14 GiB) · `all_vram`, 128+ GiB host | [`configs/tp2-hemmingway-1.5.yaml`](configs/tp2-hemmingway-1.5.yaml) | **133.1 tok/s** · **3,870 tok/s** 16K (TP2, v2.11.0 + Wave 1) | TP2 baseline, carried (not a 4x measurement) | Adaptive MTP-5; 262K/8 seqs; verified 2x-card run |
| **DeepSeek V4.1 Flash 1214 V2** | MoE + MLA + RAM Engram + MXFP4 DSpark (`1.83 bpw` IQR-V4, 236.1 GiB) · `expert_tiered`, 128/256 GiB host | [`configs/tp2-ds41-128gib.yaml`](configs/tp2-ds41-128gib.yaml) (verified) / [`configs/tp2-ds41-256gib.yaml`](configs/tp2-ds41-256gib.yaml) | **58.3 tok/s** · **3,040 tok/s** 16K · 64.6 tok/s @ c=2 (TP2 + 128 GiB, `host-mib: 100352`) | 126.1 tok/s · 6,010 tok/s 16K (4x TP4, 256 GiB) | 128 GiB verified, 256 GiB derived; `draft-hybrid: "off"` + `ar_mhc_pcn` `M<=96` fix; pull latest `main` for `reasoning_effort` (`max`/`xhigh`/int `1..100`) fixes; 5-cell TP2 matrix under `configs/tp2-ds41-*.yaml`; model path retains `tp4-phaseb` container name |

The 2x DeepSeek TP2 entry is an aggregate summary from the [DS41 V2 Wave 7C merge record](docs/merges/2026-12-21-ds41-v2-phase-b-wave7c.md); its raw BetterBench JSON was not archived, so only the published fields are in the ledger, and c=2 64.6 tok/s is recorded in the summary notes rather than as a structured field. The DeepSeek V2 Phase B container filename retains `tp4-phaseb` for history; that same container is the one used by the verified TP2 + 128 GiB run, and the TP2 presets keep the path. Full 2x config inventory, placement arithmetic, and provenance notes are in [`TP2-LAB.md`](TP2-LAB.md), [`configs/README.md`](configs/README.md), and [`docs/NEMOCHONK.md`](docs/NEMOCHONK.md). Legacy 4x presets are archived under [`configs/legacy/`](configs/legacy/) and are not part of the active 2x setup.

<!-- UPSTREAM-PRS:START -->
## Upstream PRs Carried Here (Not Yet in Base Radiance)

Base upstream release: **[Radiance `v2.12.0`](https://codeberg.org/StillDeadcode/radiance/src/tag/v2.12.0)** (`45bdf760`, ABI `52`). Carrying **20** upstream PRs (20 open).

> **New upstream Radiance tag detected:** [`v2.12.1`](https://codeberg.org/StillDeadcode/radiance/src/tag/v2.12.1) (this branch is currently based on `v2.12.0`).

| Upstream PR | Author | Area | What It Adds | Live Upstream Status |
| --- | --- | --- | --- | --- |
| [#1596](https://codeberg.org/StillDeadcode/radiance/pulls/1596) | Pearcenator (vick2djax) | libgeneric / Coupled MTP | Honor shortlist ids in row_topk f32 dsp8_s2 fast path | Open upstream |
| [#1589](https://codeberg.org/StillDeadcode/radiance/pulls/1589) | Pearcenator (vick2djax) | NemoChonk / MoE MTP | Pass unscoped glm_router stem in MoeQ to prevent doubled mtp.mtp. router prefix on v2.11+ containers | Open upstream |
| [#1581](https://codeberg.org/StillDeadcode/radiance/pulls/1581) | Pearcenator (vick2djax) | DSpark / DeepSeek | Truncate DSpark post-backbone head, top-k, and walk to draft-depth-max | Open upstream |
| [#1582](https://codeberg.org/StillDeadcode/radiance/pulls/1582) | Pearcenator (vick2djax) | DeepSeek V4.1 ViT | Fuse ViT residual add, SiLU act_mul, and merger GELU (-65 launches/image) | Open upstream |
| [#1430](https://codeberg.org/StillDeadcode/radiance/pulls/1430) | Pearcenator (vick2djax) | DeepSeek V4.1 / Scheduler | History-end chat snapshots, helper-thread Engram gather-ahead, and checkpoint-guarded CED prefill skip | Open upstream |
| [#1537](https://codeberg.org/StillDeadcode/radiance/pulls/1537) | gostar | TP4 Collectives | all_reduce2: pack two messages through one exact TP4 collective | Open upstream |
| [#1564](https://codeberg.org/StillDeadcode/radiance/pulls/1564) | gostar | NemoChonk / rad-convert | Support per-layer pruned expert widths and --reuse missing shards | Open upstream |
| [#1575](https://codeberg.org/StillDeadcode/radiance/pulls/1575) | gostar | NemoChonk / TP4 AR | Enable bounded AR slots and raise TP4 P2P window cap to 16 MiB | Open upstream |
| [#1576](https://codeberg.org/StillDeadcode/radiance/pulls/1576) | gostar | Placement / Vision | Share one pinned host copy of replicated encoder towers across TP ranks | Open upstream |
| [#1591](https://codeberg.org/StillDeadcode/radiance/pulls/1591) | gostar | TP4 Collectives / libr4d | Window ar_gather_4rank over bounded AR slots | Open upstream |
| [#1595](https://codeberg.org/StillDeadcode/radiance/pulls/1595) | gostar | NemoChonk / libr4d | Support group=256 (IQ8R) in wres_read_had_quant_i8g{,_dual} | Open upstream |
| [#1592](https://codeberg.org/StillDeadcode/radiance/pulls/1592) | gostar | NemoChonk / libr4d | Fuse 4-rank exact coded two-shot all_reduce with wres_write (+ 4 TP4 lab correctness fixes) | Open upstream |
| [#1515](https://codeberg.org/StillDeadcode/radiance/pulls/1515) | Nunze | NemoChonk / libr4d | Fused logit-bias sigmoid router and wres_read REG_CACHE for n <= 6144 (Mistral Flash 422B) | Open upstream |
| [#1561](https://codeberg.org/StillDeadcode/radiance/pulls/1561) | ErikBAndersen | Engine / Offloaded Prefill | Choose prefill chunk size from host-tiered expert traffic with mid-chunk resume checkpoints | Open upstream |
| [#1493](https://codeberg.org/StillDeadcode/radiance/pulls/1493) | ErikBAndersen | Engram / Host Pinning | Pin the n-gram table's host copy alongside its disk read | Open upstream |
| [#1495](https://codeberg.org/StillDeadcode/radiance/pulls/1495) | meeow | Muse Glimmer / libr4d | Extend gemm_i8a8_multi_m16 to group=256 (IQ8R) and fuse Q+gate+K+V | Open upstream |
| [#1590](https://codeberg.org/StillDeadcode/radiance/pulls/1590) | demilenos | Prefix Cache | Prefer keeping checkpoints needed by queued text requests | Open upstream |
| [#1587](https://codeberg.org/StillDeadcode/radiance/pulls/1587) | demilenos | Scheduler | Discard stale waiting queue indices before overdue preemption checks | Open upstream |
| [#1588](https://codeberg.org/StillDeadcode/radiance/pulls/1588) | eniga | Chat / Tool Calling | Honour tool_choice and parallel_tool_calls on Muse Glimmer and forced calls generally | Open upstream |
| [#1577](https://codeberg.org/StillDeadcode/radiance/pulls/1577) | mabe9000 | HIP / Kernel Safety | Make HIP kernel argument struct padding explicit | Open upstream |

**Lab-only stacks not yet PR'd upstream:**
- **DeepSeek V4.1 V2 Stack (Waves 4-7C, 4x-tuned kernels retained):** u1_pack10, fused ar_mhc_pcn_hq_tail, swiglu_clamped_had_quant_i8g, pitched-Y gemm_i8a8, 16 MiB weight prefetch, CHAIN_MAX_ROWS=64, lock-free EMA depth cut, 3+ width 0-spill pinning, RADIANCE_ENGRAM_ODIRECT=1, and opt-in RADIANCE_DS41_EFFORT_TIERS=1; 2x TP2 presets derived in tools/ds41_presets.py
- **NemoChonk Super-Optimizations (4-rank kernels retained; 2-rank kernels kept):** Fused wres_write_read_rmsnorm_had_quant_i8g (toggleable via RADIANCE_ML5_WRN_FUSE=0|1) and Wave 1C group=128 ar_rmsnorm_had_quant_i8g_4rank
- **Lab Plugins, Configs & Benchmark Dashboard:** 8 active non-DeepSeek 2x R9700 TP2 presets plus a 5-cell DeepSeek matrix (13 active tp2-*.yaml files total), TP2-only tools/ds41_presets.py, archived legacy 4x configs/ledger, plugin/glm (Hy4), out-of-tree OpenCast v2 ABI 52 build support, YAML/radisa CI checks, live Codeberg PR tracker, and a 2x BetterBench ledger/dashboard

_Auto-checked against Codeberg on Dec 22, 2026 at 1:31 PM CST via [`scripts/sync_upstream_prs.py`](scripts/sync_upstream_prs.py) (manifest: [`docs/carried_prs.json`](docs/carried_prs.json))._
<!-- UPSTREAM-PRS:END -->

## Recent Fix Release (`reasoning_effort` & `block-fp8` Refusal)

Pull the latest `main` commit if you run DeepSeek V4.1 Flash (or any multi-model server using `RADIANCE_DS41_EFFORT_TIERS=1`):
- Fixed 7 `reasoning_effort` server bugs where `max`, `xhigh`, YAML defaults, or `/v1/responses` and `/tokenize` requests could silently drop to `high` (`75`), mishandle integer `1..100` efforts, let `null`/`""` kwargs mask defaults, or apply DeepSeek numeric tiers to non-DeepSeek models.
- Added a clean `"block fp8"` startup refusal for retired `fp8_e4m3*e8m0[32x32]` containers instead of falling through to a confusing BF16 widening error.

## Quick Build & Serve (2x R9700, `gfx1201`)

```sh
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DRAD_WITH_FFMPEG=ON \
  -DRAD_GPU_TARGETS=gfx1201
cmake --build build -j

# Example: serve Qwen 4 35B OpenCast (edit model/vector paths in configs/tp2-qwen4-35b-opencast.yaml)
RADIANCE_HOME=$PWD/build/radiance_home \
OPENCAST_BUNDLE=/path/to/control-vector.ocast \
RADIANCE_HC_QUANT_E4M3=1 \
  ./build/bin/radiance --config configs/tp2-qwen4-35b-opencast.yaml
```

For the verified 2x baseline:

```sh
export RADIANCE_HOME=$PWD/build/radiance_home
./build/bin/radiance --config configs/tp2-ds41-128gib.yaml --check
./build/bin/radiance --config configs/tp2-ds41-128gib.yaml
```

> **ABI note:** `RAD_ABI_VERSION` is `52`. Build `radiance`, in-tree plugins (`build/radiance_home/kernels/*.so`), and any out-of-tree plugin (such as v2 `opencast.so`) against the same checkout.

## Consolidated Single-Model Repos

Earlier single-model experiment repos are archived and redirect here:
- `Pearcenator/RadianceDeepSeek41` -> [`configs/tp2-ds41-128gib.yaml`](configs/tp2-ds41-128gib.yaml) / [`configs/tp2-ds41-256gib.yaml`](configs/tp2-ds41-256gib.yaml) (legacy 4x: [`configs/legacy/tp4-ds41-256gib.yaml`](configs/legacy/tp4-ds41-256gib.yaml))
- `Pearcenator/RadianceNemoChonk` -> [`configs/tp2-nemochonk-flash-256gib.yaml`](configs/tp2-nemochonk-flash-256gib.yaml) / [`configs/tp2-nemochonk-nano.yaml`](configs/tp2-nemochonk-nano.yaml) (legacy 4x: [`configs/legacy/tp4-nemochonk-flash-256gib.yaml`](configs/legacy/tp4-nemochonk-flash-256gib.yaml) / [`configs/legacy/tp4-nemochonk-nano-allvram.yaml`](configs/legacy/tp4-nemochonk-nano-allvram.yaml))
- `Pearcenator/RadianceErnie55` -> [`configs/tp2-ernie55-flash.yaml`](configs/tp2-ernie55-flash.yaml) (legacy 4x: [`configs/legacy/tp4-ernie55-flash.yaml`](configs/legacy/tp4-ernie55-flash.yaml))
- `Pearcenator/RadianceQwen4` -> [`configs/tp2-qwen4-35b-opencast.yaml`](configs/tp2-qwen4-35b-opencast.yaml) (legacy 4x: [`configs/legacy/tp4-qwen4-35b-opencast.yaml`](configs/legacy/tp4-qwen4-35b-opencast.yaml))
- `Pearcenator/RadianceHy4Flash` -> [`configs/tp2-hy4-flash-ar.yaml`](configs/tp2-hy4-flash-ar.yaml) (legacy 4x: [`configs/legacy/tp4-hy4-flash-ar.yaml`](configs/legacy/tp4-hy4-flash-ar.yaml))

Full hardware notes, the v2.12.0 rebase issue report, OpenCast v2 plugin build steps, automatic release/README sync policy, 2x placement notes, and legacy provenance live in **[`TP2-LAB.md`](TP2-LAB.md)**, **[`configs/README.md`](configs/README.md)**, and **[`docs/NEMOCHONK.md`](docs/NEMOCHONK.md)**. Upstream Radiance documentation follows below.

---

# radiance

An inference server for AMD GPUs written in C++20 and HIP. It serves language and vision-language models, embeddings, rerankers, speech recognition, text-to-speech, music, image, video and 3D generation behind one process and one port.

Its HTTP and WebSocket API speaks OpenAI (`/v1/chat/completions`, `/v1/completions`, `/v1/responses`, `/v1/embeddings`, `/v1/images/*`, `/v1/audio/*`, `/v1/videos`, `/v1/realtime`), Anthropic (`/v1/messages`), vLLM (`/v1/rerank`, `/v1/classify`, `/metrics`, `/tokenize`) and llama-server (`/completion`, `/infill`, `/props`). Architectures, kernel libraries and quantisers are `.so` plugins using a stable C ABI ([`docs/PLUGIN.md`](docs/PLUGIN.md)).

**Hardware support:**
- **AMD RDNA4** (`gfx1200`, `gfx1201`, `gfx12-generic`): `libr4d` and `plugin/glm` (EXL3-V3 plugins are maintained out of tree).
- **AMD RDNA3** (`gfx110x`, `gfx11-generic`): `libr3d`.
- **AMD RDNA2** (`gfx1030`..`gfx1036`, `gfx10-3-generic`): `libr2d` (wave32 VALU; the family has no matrix cores).
- **AMD RDNA3.5** (Strix Point `gfx1150`, Strix Halo `gfx1151`, `gfx1152`): `libhalo` (WMMA), with `libr3d` behind it.
- **AMD Vega 20** (`gfx906`, Instinct MI50/MI60, Radeon VII): `libv20`, built with `-DRAD_GPU_TARGETS=gfx906`.
- **AMD CDNA1** (`gfx908`, Instinct MI100): `libcdna`, built with `-DRAD_GPU_TARGETS=gfx908`.
- **Shared GPU fallback**: `libgeneric` supplies hardware-neutral HIP kernels behind every GPU kernel library.
- **CPU (x86-64)**: `libavx` (AVX-512 / AVX2+FMA / AVX / scalar) serves every model without a GPU.

Support development on [Patreon](https://patreon.com/StillDeadCode). Release notes and changelogs are published at [radiance.stilldeadco.de/changelog](https://radiance.stilldeadco.de/changelog/).

---

## Quick Start (Docker)

The host needs Docker and an `amdgpu` kernel driver supporting ROCm 10.1 (no host ROCm install required). Enable **Above 4G Decoding** and **Resizable BAR** in firmware for full performance.

The [`stilldeadcode/radiance`](https://hub.docker.com/r/stilldeadcode/radiance) image bundles kernels for `gfx1201`, `gfx12-generic`, `gfx11-generic`, `gfx1150` and `gfx1151`:

```sh
docker pull stilldeadcode/radiance
git clone https://codeberg.org/StillDeadcode/radiance.git
cp -r radiance/deploy/compose ~/radiance-compose && cd ~/radiance-compose
cp .env.example .env                 # set RADIANCE_MODELS, RADIANCE_API_KEY, device GIDs
docker compose -f tp2.yaml up -d     # tp1.yaml for 1 card, tp2.yaml for 2, tp4.yaml for 4
```

Each compose file serves multiple models behind one port, loading and swapping them on demand ([`docs/MULTIMODEL.md`](docs/MULTIMODEL.md)). Edit the matching `tp*.radiance.yaml` to keep only the models you have. See [`docs/DOCKER.md`](docs/DOCKER.md) for standalone `docker run` and custom `docker/build.sh` targets.

Send a request or open the web dashboard at `http://localhost:8000/`:

```sh
curl -s localhost:8000/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"model":"minicpm5-2b-iq8r","messages":[{"role":"user","content":"hi"}],"max_tokens":50}'
```

---

## Build from Source

Requires Linux, git, CMake 3.21+, Ninja, and C++20 (tested with the `clang` shipped in ROCm 10.1; ROCm 7.2 is also supported; set `ROCM_PATH` if not `/opt/rocm`).

```sh
git clone https://codeberg.org/StillDeadcode/radiance.git && cd radiance
./build.sh                                                 # build for attached GPUs + fast tests
./build.sh --no-hip                                        # host CPU backend only
cmake -S . -B build -G Ninja -DRAD_GPU_TARGETS='gfx1201'   # cross-compile for specific targets
```

To install, set `-DCMAKE_INSTALL_PREFIX=/opt/radiance` at initial configure time and run `cmake --install build`. (The compiled-in plugin search path comes from that prefix; from a build tree, set `RADIANCE_HOME=$PWD/build/radiance_home`.)

Create a `radiance.yaml` (see [`docs/GUIDE.md`](docs/GUIDE.md) and [`docs/MULTIMODEL.md`](docs/MULTIMODEL.md) for all keys):

```yaml
server:
  port: 8000
models:
  minicpm5-2b-iq8r:
    model: StillDeadcode/minicpm5-2b-iq8r   # local .rad, HF checkpoint dir, or HF repo id
```

```sh
export RADIANCE_HOME=$PWD/build/radiance_home
build/bin/radiance --config radiance.yaml --check
build/bin/radiance --config radiance.yaml
```

> Migrating from pre-2.0 CLI flags? Run `rad-yaml --model x.rad --tp 2 > radiance.yaml` to convert them.

---

## Supported Models

Radiance serves self-contained `.rad` containers (weights, tokenizer, chat template, and optional drafter/vision tower) as well as unquantised Hugging Face checkpoints directly. Ready-to-run containers and recipes are listed below; full architecture details live in [`docs/ARCHITECTURES.md`](docs/ARCHITECTURES.md).

### Text & Multimodal LLMs

| Family | Notable Models & Modalities | Pre-built Containers / Conversion |
|---|---|---|
| **Qwen3.5 / 3.6 / 3.8 / 4** | Qwen4-35B-A3B MoE (vision, DFlash2/MTP), Qwen3.8-27B (vision, DFlash2), Maincode Matilda Quokka 1 40B, Qwen3.6-35B-A3B MoE (MTP), Qwen3.8-Flash-Next MoE (vision, MTP), Qwen3-VL 32B | [Qwen4-35B-A3B IQ8R-RTN](https://huggingface.co/StillDeadcode/qwen4-35b-a3b-iq8r-rtn) · [Qwen4-35B-A3B IQ6R + DFlash2](https://huggingface.co/gostar77/qwen4-35b-a3b-iq6r-df2) · [Qwen4-35B-A3B IQ5R + DFlash2](https://huggingface.co/gostar77/qwen4-35b-a3b-iq5r-df2) · [Flash-Next IQR-V4](https://huggingface.co/StillDeadcode/qwen3.8-next-flash-iqr-v4) · [Flash-Next IQ5R BF16-PLE](https://huggingface.co/gostar77/qwen3.8-flash-next-iq5r-v4-u5-w5-bf16ple) · [Flash-Next U4/W6NL BF16-PLE](https://huggingface.co/gostar77/qwen3.8-flash-next-u4-w6-bf16ple) · [Flash-Next Q5 W5DN64 BF16-PLE](https://huggingface.co/gostar77/qwen3.8-flash-next-radiance-q5-w5dn64-bf16ple) · [27B IQ8R](https://huggingface.co/StillDeadcode/qwen3.8-27b-iq8r-dflash) · [27B IQR-V4](https://huggingface.co/StillDeadcode/qwen3.8-27b-iqr-v4) · [Hemmingway-1.5 (27B fine-tune) IQ4R-S + MTP](https://huggingface.co/gostar77/hemmingway-1.5-iq4r-s-tool-tail-mtp-gptq) · [35B-A3B IQ8R](https://huggingface.co/StillDeadcode/qwen3.6-35b-a3b-iq8r) |
| **Gemma 3 & 4** | Gemma 4 12B / 26B-A4B MoE / 31B (vision, audio on E2B/E4B, DFlash2/MTP), TranslateGemma 27B | [31B EXL3-V3](https://huggingface.co/keptn/gemma4-31b-exl3) · [12B EXL3-V3](https://huggingface.co/keptn/gemma4-12b-exl3) · [TranslateGemma 27B](https://huggingface.co/StillDeadcode/translategemma-27b-i8) · [MedGemma 2 26B-A4B i8 TP2](https://huggingface.co/FrancyPantz/medgemma-2-26b-a4b-it-radiance-i8) |
| **GLM-5.3 / DeepSeek-V4.1 / ERNIE-5.5** | GLM-5.3-Flash (vision, MTP), DeepSeek-V4.1-Flash (vision, DSpark), ERNIE-5.5-Flash-Preview (DSpark) | [GLM-5.3 IQR-V4](https://huggingface.co/animusnull/glm-5.3-flash-iqr-v4) · [GLM-5.3 IQR-V4 + MTP](https://huggingface.co/AustinM731/glm-5.3-flash-iqr-v4-mtp) · [DeepSeek-V4.1-1017](https://huggingface.co/bakon3/DeepSeek-V4.1-Flash-1017-uncensored-rad) · [DeepSeek-V4.1-1214 IQ2_XXS + Vision + DSpark](https://huggingface.co/AustinM731/deepseek-v4.1-flash-1214-iq2xxs-vision-dspark) · [DeepSeek-V4.1-1214 uncensored (IQ2_XXS/IQ3_XXS + Vision + DSpark)](https://huggingface.co/bakon3/DeepSeek-V4.1-Flash-1214-Uncensored-Radiance) · [ERNIE-5.5 native + DSpark](https://huggingface.co/gostar77/ERNIE-5.5-Flash-Preview-radiance) · [ERNIE-5.5 IQ8R + DSpark](https://huggingface.co/gostar77/ernie-5.5-flash-iq8r-dspark-radiance) · `rad-convert` |
| **OpenAI GPT-OSS** | GPT-OSS 120B MoE (128E top-4), GPT-OSS 20B MoE (32E top-4), Harmony reasoning & tool calls | [120B IQ4R-V4](https://huggingface.co/AustinM731/gpt-oss-120b-iq4r-v4) · [20B IQ4R-V4](https://huggingface.co/AustinM731/gpt-oss-20b-iq4r-v4) · `tools/gptoss_prep.py` + `rad-convert` |
| **Nemotron / Ling / Inkling / Flint** | Nemotron-3.5-Bolt 74B-A9B & E4B, Ling-3.0-tiny, Inkling 2 Mini (vision, DFlash2), Recursive Flint (DFlash2) | [Inkling 2 Mini IQR-V4](https://huggingface.co/StillDeadcode/inkling-2-mini-iq4r-v4) · [Bolt-E4B EXL3](https://huggingface.co/keptn/nemotron-3.5-bolt-e4b-exl3) · [Flint IQ8R](https://huggingface.co/StillDeadcode/flint-iq8r) · [Ling-3.0-tiny](https://huggingface.co/StillDeadcode/ling-3.0-tiny-iq8r) |
| **MiniCPM / Spark / Muse / LFM / Hy / Raon** | MiniCPM5-2B (DSpark), Spark X2.6 4B (DSpark), Meta Muse Glimmer 30B (vision/video, DFlash2), LFM2/LFM3, Hy-Memory-30B-A3B, Hy4-Flash (vision, DFlash2/MTP), KRAFTON Raon-1 mini 30B-A4B (DFlash2) | [MiniCPM5-2B IQ8R](https://huggingface.co/StillDeadcode/minicpm5-2b-iq8r) · [Muse Glimmer IQ8R](https://huggingface.co/StillDeadcode/muse-glimmer-30b-iq8r-dflash) · [Muse Glimmer IQ4R-V4](https://huggingface.co/gostar77/muse-glimmer-30b-iq4r-v4-radiance) · [Muse Glimmer IQ4R-S-V4](https://huggingface.co/gostar77/muse-glimmer-30b-iq4r-s-v4-radiance) · [Spark X2.6](https://huggingface.co/gostar77/spark-x2.6-4b-radiance) · [Hy-Memory](https://huggingface.co/gostar77/hy-memory-30b-a3b-radiance) · `rad-convert` |
| **OCR & Decision** | Unlimited-OCR, Cloudflare Clef (27B / Flash), Convai Laya, akivet Mica, Liquid AI D1, Qwen3.5 readout models (GLiDE, Meteor, Adjudex, pplx-decider), hindsight-ai hs-decide-1-flash | [Unlimited-OCR](https://huggingface.co/Aijuus/unlimited-ocr-bf16) · Clef (w8a8) · Laya (bf16) · Mica (w8a8) · D1 (w8a8) · hs-decide-1-flash (bf16, `--set decision.type=hsdecide`) · `rad-convert` |

### Image, Video, Audio & 3D Generation

| Modality | Models | Pre-built Containers / Conversion |
|---|---|---|
| **Image** (`/v1/images/*`) | Qwen-Image 2.1 / Turbo, Qwen-Image-Edit-2511, MOSS-Image, Krea 2 Raw / Turbo, FLUX.3 [klein], FLUX.2 [klein], MiniMax-H3-Image, SDXL & finetunes, Anima, Z-Image / Turbo | [Qwen-Image 2.1](https://huggingface.co/StillDeadcode/radiance-qwen-image-2.1-iq8r) · [Turbo](https://huggingface.co/StillDeadcode/radiance-qwen-image-2.1-turbo-iq8r) · [Krea 2 Turbo](https://huggingface.co/StillDeadcode/krea-2-turbo-radiance-iq8r) · [FLUX.3](https://huggingface.co/StillDeadcode/radiance-flux-3-klein-iq8r) · `data/recipes/minimax-h3-image-i8.recipe` |
| **Image Upscalers** (`/v1/images/edits`) | ESRGAN, RealPLKSR, DAT, Kandinsky ImageSR 2.0 & Flash, SeedVR2 3B (clips too, through `/v1/videos`) | `rad-convert` (`data/recipes/*{esrgan,realplksr,dat,kandinsky-imagesr,seedvr2}*.recipe`) |
| **Subject Masks** (`/v1/images/mask`) | U^2-Net (u2netp, u2net), IS-Net | `rad-convert` (`data/recipes/u2net-bf16.recipe`) |
| **Video** (`/v1/videos`) | MiniMax-H3 / FastH3 (stereo audio), LTX-2.5 (stereo audio), Wan 2.2 TI2V-5B, FlashVSR+ (upscaling) | [MiniMax-H3](https://huggingface.co/StillDeadcode/minimax-h3-i8) · [FastH3](https://huggingface.co/StillDeadcode/fasth3-8-step-v2-i8) · [LTX-2.5 Distilled](https://huggingface.co/StillDeadcode/radiance-ltx-2.5-distilled-iq8r) |
| **Speech & Music** (`/v1/audio/speech`) | Breeze-TTS-2 (streaming + WS), Fish Audio drama-3, Ming-3.0-TTS 0.5B (streaming, voice design, zero-shot cloning), MiniMax-Music3 (44.1 kHz stereo) | [Breeze-TTS-2](https://huggingface.co/StillDeadcode/radiance-breeze-tts2-bf16) · [Music3](https://huggingface.co/StillDeadcode/minimax-music3-bf16) · [Ming-3.0-TTS 0.5B](https://huggingface.co/gostar77/ming-3.0-tts-0.5b-bf16-radiance) · `data/recipes/drama3-i8.recipe` · `data/recipes/ming3-tts-bf16.recipe` |
| **3D Shape** (`/generate`) | Hunyuan3D-2 | `rad-convert` |

### Embeddings, Rerankers & Speech Recognition

| Task | Models | Source |
|---|---|---|
| **Embeddings** (`/v1/embeddings`) | EmbeddingGemma 2 (text/image/video/audio), Qwen3-Embedding (0.6B/4B/8B), Nemotron-3.5-Embed (1B/8B), nomic-embed-text-v2-moe, ModernBERT | Serve HF checkpoints directly or `rad-convert` |
| **Rerankers** (`/v1/rerank`) | Qwen3-Reranker (0.6B/4B/8B), Nemotron-3.5-Rerank 8B, ModernBERT cross-encoders | Serve HF checkpoints directly; a ModernBERT classifier is declared one with `rad-convert --set retrieval.type=rerank` |
| **ASR** (`/v1/audio/transcriptions`, `/v1/realtime`) | Qwen3-ASR 1.7B (30 languages, live WebSocket), Cohere Transcribe 2 (14 languages, word timestamps)| [Qwen/Qwen3-ASR-1.7B-hf](https://huggingface.co/Qwen/Qwen3-ASR-1.7B-hf) · [Cohere Transcribe 2 BF16](https://huggingface.co/KharanHF/cohere-transcribe-2.0-radiance) |
| **Forced alignment** (`/v1/audio/align`, `timestamp_granularities` on speech) | Qwen3-ForcedAligner 0.6B (word times, 11 languages) | [Qwen/Qwen3-ForcedAligner-0.6B-hf](https://huggingface.co/Qwen/Qwen3-ForcedAligner-0.6B-hf) |

> **Format note:** Legacy block-FP8, MXFP4 trunk, M2XFP4 and ParoQuant containers from 1.x are refused at startup; use BF16, IQ8R, IQR-V4, EXL3-V3 or GGUF containers instead.

---

## Convert a Checkpoint

`rad-convert` packs a Hugging Face or GGUF checkpoint into a `.rad` container using recipes from `data/recipes/` (use `scripts/hfget.sh <org/repo> <dir>` to download):

```sh
# Pack as-is (BF16)
build/bin/rad-convert /srv/models/hf/XHToken-Spark-X2.6-4B -o spark-x2.6-4b-bf16.rad --max-ctx 4096

# Quantise with a recipe and bundle a drafter
build/bin/rad-convert /srv/models/hf/google/gemma-4-31B-it -o gemma4-31b-q8-df.rad \
  --recipe data/recipes/gemma4-31b-dense-bf16-q8-df.recipe \
  --set quantization_config.quant_method=compressed-tensors \
  --draft-model /srv/models/hf/z-lab/gemma-4-31B-it-DFlash

# Inside Docker (recipes live in /opt/radiance/share/radiance/recipes/)
docker run --rm -v /srv/models:/models --entrypoint rad-convert stilldeadcode/radiance ...
```

See [`docs/TOOLS.md`](docs/TOOLS.md) for all `rad-convert`, `rad-sidecar`, `rad-info`, `rad-kbench` and `rad-tune` options.

---

## Test

```sh
ctest --preset fast   # inner loop (<15 s); build.sh runs this
ctest --preset host   # all CPU/host tests (~5 min)
ctest --preset gpu    # GPU tests (require exclusive access to cards)
ctest --preset full   # host + gpu + out-of-tree plugin rebuild (oot)
```

---

## Documentation

| Document | Contents |
|---|---|
| [`docs/GUIDE.md`](docs/GUIDE.md) | Configuration keys, memory/TP/context/speculation tuning, HTTP & WS API reference, operations |
| [`docs/MULTIMODEL.md`](docs/MULTIMODEL.md) | Multi-model fleet serving, parking/eviction, pools, hot reload |
| [`docs/DOCKER.md`](docs/DOCKER.md) | Docker image, compose files, `docker run` flags, custom builds |
| [`docs/PREPARING_YOUR_RIG.md`](docs/PREPARING_YOUR_RIG.md) | Bare-metal setup guide for a multi-GPU AMD Linux host |
| [`docs/TOOLS.md`](docs/TOOLS.md) | CLI tools (`rad-convert`, `rad-info`, `rad-kbench`, `rad-tune`, `rad-sidecar`, `rad-yaml`, etc.) and recipe syntax |
| [`docs/ARCHITECTURES.md`](docs/ARCHITECTURES.md) | Supported model plugins, geometry and per-family notes |
| [`docs/PLUGIN.md`](docs/PLUGIN.md) | Writing kernel, architecture and quantiser `.so` plugins (ABI 51) |
| [`docs/IMPLEMENTATION.md`](docs/IMPLEMENTATION.md) | Contributor guide, layout and build conventions |
| [`docs/OPS.md`](docs/OPS.md) | Machine-checked op schema contract between arch plugins and kernel libraries |
| [`docs/KERNELS.md`](docs/KERNELS.md) | Kernel libraries and running `rad-kbench` verification/benchmarks |
| [`docs/DIAGNOSE.md`](docs/DIAGNOSE.md) | Built-in `diagnose` self-measurement and `--autodiagnose` verification modes |
| [`docs/DISAGG.md`](docs/DISAGG.md), [`docs/CPU-TAIL.md`](docs/CPU-TAIL.md) | Disaggregated prefill/decode pools and CPU-tail expert execution |
| [`docs/QWEN4-35B.md`](docs/QWEN4-35B.md) | Qwen4-35B-A3B conversion, calibration, DFlash2 and serving guide |
| [`docs/IQR.md`](docs/IQR.md), [`docs/MOE-W4.md`](docs/MOE-W4.md) | Low-bit quantisation formats (IQR-V1..V4, W4/W5/W6 MoE experts) |
| [`docs/KV-STREAMING.md`](docs/KV-STREAMING.md), [`docs/QSA.md`](docs/QSA.md), [`docs/YARN.md`](docs/YARN.md) | Long-context subsystems (host-streamed KV, QSA, YaRN) |
| [`docs/TP3.md`](docs/TP3.md), [`docs/LORA-ROTATED.md`](docs/LORA-ROTATED.md) | Arbitrary-world-size tensor parallelism (TP3/TP4) and rotated-trunk LoRA |
| [`spec.md`](spec.md) | Engine architecture specification |

---

## License

[Apache-2.0](LICENSE), copyright Deadcode and the radiance contributors. Keep [`NOTICE`](NOTICE) with any copy or derivative. Model weights retain their respective upstream licenses. The Docker image includes third-party libraries under their own licenses (listed in `/usr/share/doc/THIRD-PARTY` inside the image).
