# NemoChonk on Radiance: 2x RDNA4 TP2 (`gfx1201`)

This branch adds [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) and NemoChonk-Flash-422B-A24B-Preview (architecture `mistrallarge5`) to Radiance. The converted Nano container and the draft files are at [gostar77/NemoChonk-Nano-95B-A7B-Preview-radiance](https://huggingface.co/gostar77/NemoChonk-Nano-95B-A7B-Preview-radiance).

**Deployment target: two RDNA4 GPUs (2x Radeon AI PRO R9700, 32 GiB each, 64 GiB total VRAM, `gfx1201`) at TP2 with `tp-wire: exact`.** The active YAML presets under `configs/tp2-*.yaml` target TP2 on 2x R9700. The former 4x R9700 TP4 presets are archived unchanged under `configs/legacy/tp4-nemochonk-*.yaml` and are not part of the active 2x setup. The two-rank paths in `arch/mistrallarge5` and `libr4d` are retained, and both the Nano IQ8R-head container and the Flash IQ3R-S container are TP1/TP2/TP4-safe by their recipes' group-divisibility design.

What the branch adds, in `arch/mistrallarge5` and the kernel libraries:
- **The model:** GDP linear attention, sparse MQA with the lightning indexer, the latent MoE (MXFP4 routed experts, BF16 everything else, nothing re-quantised), the wide residual, the Pixtral vision tower, tool calls, and Mistral-native conversion (`rad-convert`).
- **TP2/TP4 tensor parallelism:** width-split routed experts across ranks, sharded dense FFN, shared expert, `ffn_latent_out` and MTP `eh_proj`, and fused wide-residual junctions using `ar_wres_write_read_rmsnorm`, `ar_wres_write_read_rmsnorm_had_quant_i8g` and `relu2_clamped_had_quant_i8g`. At world 2 the plugin selects its two-rank wide-residual/SDSA paths (`ar_wres_write`, `ar_gather_rmsnorm_had_quant_i8g` where declared); the four-rank fused kernels remain in the tree for TP4.
- **MTP speculative decoding:** coupled drafting with adaptive depth (`--draft-coupling on --draft-depth adaptive`), a frequency-ranked draft vocabulary (plugin option `draft-vocab`), and an int8 draft head from a weight sidecar (`--weight-sidecar`). Verification always uses the trunk's BF16 head, so output is unchanged. The TP2 presets use `num-speculative-tokens: 2`, the depth measured fastest for mixed traffic on 2x R9700.
- **Decode launches:** chained, with fused wide-residual junctions and single-queue `gfx1201` defaults (`shortcut-overlap: off`, `weight-prefetch: off` in the TP2 presets).

## Serving

Ready-to-run YAML server presets for 2x R9700 are included under `configs/`:

- [`configs/tp2-nemochonk-nano.yaml`](../configs/tp2-nemochonk-nano.yaml) (2x 32 GiB VRAM + 128+ GiB RAM; `expert_tiered`, 36 GiB host pool, Pixtral in RAM, `131K` ctx, `8` seqs, `spec=2`)
- [`configs/tp2-nemochonk-flash-256gib.yaml`](../configs/tp2-nemochonk-flash-256gib.yaml) (2x 32 GiB VRAM + 256 GiB RAM; `expert_tiered`, 124 GiB host pool, `131K` ctx, `8` seqs, `spec=2`)

For reference, the legacy 4x TP4 presets remain at [`configs/legacy/tp4-nemochonk-nano-allvram.yaml`](../configs/legacy/tp4-nemochonk-nano-allvram.yaml), [`configs/legacy/tp4-nemochonk-flash-256gib.yaml`](../configs/legacy/tp4-nemochonk-flash-256gib.yaml), [`configs/legacy/tp4-nemochonk-flash-128gib.yaml`](../configs/legacy/tp4-nemochonk-flash-128gib.yaml), and [`configs/legacy/tp4-nemochonk-flash-1m-8lane-256gib.yaml`](../configs/legacy/tp4-nemochonk-flash-1m-8lane-256gib.yaml).

Edit the `model:` and `draft-vocab:` paths in the preset before starting, then check and serve:

```sh
export RADIANCE_HOME=$PWD/build/radiance_home
build/bin/radiance --config configs/tp2-nemochonk-nano.yaml --check
build/bin/radiance --config configs/tp2-nemochonk-nano.yaml
```

### TP2 Placement Notes

The upstream [`docs/ARCHITECTURES.md`](ARCHITECTURES.md) TP2 guidance for `mistrallarge5` applies here: on 2x R9700 set `placement: expert_tiered` and an explicit `host-pool-mib` (32–40 GiB for Nano), move the Pixtral tower to RAM with `vision-tower-placement: ram`, use MTP depth 2 for mixed traffic, and allow eight sequences rather than queueing behind four. The active presets encode those settings, with a 131K/8-sequence geometry sized for 64 GiB VRAM. They carry `kv-cache-dtype: fp8` from the TP4-verified presets; the earlier upstream TP2 probe reported `fp8` refused on the sparse-MQA cache, so if your container refuses `fp8` at TP2, remove `kv-cache-dtype` (the cache then stays BF16) and re-check. For Flash 422B the 176.27 GiB container needs the full 256 GiB host RAM and a larger 124 GiB expert pool at TP2; the 128 GiB host TP4 preset is retained only as a legacy 4x reference.

## TP2 IQ8R-Head Container, Width-Split MoE & Flash 422B

`data/recipes/nemochonk-nano-iq8r-head-tp4.recipe` is explicitly **TP1/TP2/TP4-safe** (its header documents why): `gdp_out.weight` has K = 1536, so at TP2 K/2 = 768 is divisible by 256; at TP4 K/4 = 384 is not, so the recipe uses rotated `group=128` (`768 % 128 == 0`) to keep `gdp_out` at full rotated int8 (`i8a8h`) WMMA speed at TP1, TP2, and TP4. The recipe quantises the trunk and MTP block linears to rotated `IQ8R` (`w8a8` `fwht128`), uses rotated `group=128` on `*blk.*.gdp_out.weight`, and quantises `output.weight` to `int8` (`group=128`), keeping the 512 native MXFP4 routed experts and Pixtral tower untouched. The published container is `54.93 GiB` with `nemochonk-draft-vocab.txt` at [Pearcenator/NemoChonk-Nano-95B-IQ8R-Head-TP4-RAD](https://huggingface.co/Pearcenator/NemoChonk-Nano-95B-IQ8R-Head-TP4-RAD); the filename retains `tp4` for history, but the container is valid at TP2. `0.004457` nats median KLD, `94.25%` top-1 agreement vs the BF16-trunk container over 539 held-out positions (measured in the 4x TP4 release).

`data/recipes/nemochonk-flash-iq3r-s.recipe` is also TP1/TP2/TP4-safe: `gdp_out` K = 2560 gives TP2 K/2 = 1280 (group 128 divides), `ffn_latent_out` K = 1536 gives TP2 768 (group 128 divides), and all other trunk projections divide 256 cleanly at TP2.

Additional options retained for 2x R9700:
- **Width-split routed experts (`expert-split=width|auto|ep`, default `auto` on quantised trunks):** slices all 512 experts across ranks along `expert_ff` — for Nano at TP2 that is 1,024 / 2 = 512 columns per rank, and for Flash `IQ3R-S` it is an even 7,168 / 2 = 3,584 columns per rank (the four-rank parity split was `2,048 / 1,536` at TP4) — removing single-token rank skew.
- **Fused `IQ8R` junctions & sharded `fc2` / `eh_proj`:** the two-rank exact wide-residual junctions (`ar_wres_write`, `ar_gather_rmsnorm_had_quant_i8g`) and column-sharded `ffn_latent_out` / row-sharded MTP `eh_proj` paths are kept for TP2; the four-rank fused `ar_wres_write_read_rmsnorm[_had_quant_i8g]` variants remain available for TP4.
- **Single-queue default on multi-rank `gfx1201` (`shortcut-overlap=auto|on|off`, `weight-prefetch=auto|on|off`, both default off under `auto`):** opening a second hardware AQL queue (`lane1`) on multi-rank `gfx1201` triggers RDNA4 MES multi-queue scheduling stalls; the TP2 presets keep both off. Both options remain available for explicit opt-in testing.
- **NemoChonk-Flash-422B-A24B-Preview:** `gdp.decay.lower_bound` (`-20.0`), `moe.router_bias_space = "logit"` (`sigmoid_logit`), runtime `5632 / 32 / 8` SDSA geometry, sequential Flash MTP (`mtp.shortcut_moe = false`), `RADIANCE_CALIB_ROWS_EXPERT` MXFP4 Hessian capture, and `IQ3R-S` trellis experts (`data/recipes/nemochonk-flash-iq3r-s.recipe`, published at [Pearcenator/NemoChonk-Flash-422B-IQ3R-S-RAD](https://huggingface.co/Pearcenator/NemoChonk-Flash-422B-IQ3R-S-RAD): `176.27 GiB`, `0.009472` nats median KLD vs the native MXFP4 Tier-0 oracle, `300 / 300` bit-identical TP4 greedy determinism — a legacy 4x result).

For a direct command line (equivalent to the active TP2 Nano preset):

```sh
export RADIANCE_HOME=$PWD/build/radiance_home
export RADIANCE_PLUGIN_OPTIONS="{ mistrallarge5: { draft-vocab: /path/to/nemochonk-draft-vocab.txt, expert-split: width, shortcut-overlap: off, weight-prefetch: off } }"
build/bin/radiance --model /models/nemochonk-nano-iq8r-head-tp4.rad \
  --tp 2 --tp-wire exact --kv-cache-dtype fp8 \
  --placement expert_tiered --host-pool-mib 36864 --host-mib 98304 \
  --vision-tower-placement ram --embedding-placement vram \
  --max-num-seqs 8 --max-model-len 131072 --max-num-batched-tokens 8192 \
  --prefill-span 4 --prefill-span-first on --prefill-span-min 0 \
  --num-speculative-tokens 2 --draft-coupling on --draft-verify traversal \
  --draft-depth adaptive --draft-depth-load on --draft-depth-load-from 2 \
  --weight-prefetch off --reasoning-effort high --reasoning-effort-map medium=high,auto=high,xhigh=max
```

### Earlier Short 2x TP2 Probe (not a verified preset benchmark; not in the ledger)

[`docs/ARCHITECTURES.md`](ARCHITECTURES.md) records a short 2x R9700 TP2 probe (210 W, MTP 2, eight sequences, T0.7, prefill at 2K tokens) on earlier Nano containers — not the current IQ8R-head / IQ3R-S production presets and not a 5-pass BetterBench release run:

| Container | Single stream / 4 streams / 8 streams (tok/s) | 2K prefill (tok/s) |
|---|---:|---:|
| Native BF16, before chaining | 105 / 272 / 415 | 4.9K |
| IQ8R trunk, before chaining | 122 / 312 / 456 | 5.6K |
| IQ8R trunk + int8 head, chained | 141 / 325 / 543 | 5.6K |

The active TP2 NemoChonk presets are marked **pending 2x re-benchmark** in [`docs/benchmarks/history.json`](../docs/benchmarks/history.json); the 2x ledger currently contains only Hemmingway 1.5 and the DeepSeek TP2 + 128 GiB summary.

### Legacy 4x R9700 TP4 Reference Measurements

The former 4x TP4 release measured the Nano IQ8R-Head and Flash IQ3R-S containers on 2026-12-18/19 on 4x AMD Radeon AI PRO R9700 (32 GiB, `gfx1201`, 210 W cap / `-70 mV`, BetterBench 0.6.1 corpus v1.0, 5 passes/category, temperature 1.0, cold prefix cache; Nano `spec=4`, Flash `spec=3`). These are **legacy 4x references, not 2x TP2 results**:

| Metric (4x R9700 TP4 @ 210 W, `tp-wire: exact`) | Nano 95B `IQ8R-Head` (`54.93 GiB`, `all_vram`) | Flash 422B `IQ3R-S` (`176.27 GiB`, `expert_tiered`) |
|---|---:|---:|
| Combined decode, single stream (tok/s, weighted median) | **319.2** | **138.4** |
| Category medians: `math` / `json` / `file edit` / `summarization` | **352.8** / **359.0** / **353.5** / **362.2** | **163.6** / **154.1** / **153.4** / **149.1** |
| Category medians: `code` / `reasoning` / `chat` / `prose` | **325.1** / **293.8** / **291.6** / **249.7** | **139.3** / **127.3** / **123.2** / **118.8** |
| Total throughput at `c1` / `c4` / `c8` / `c16` (32/32 OK each) | **294.9** / **694.8** / **861.8** / **998.7** (`938.5` / `1,059.8` @ `spec=3`) | **118.0** / **193.2** / **221.8** / **218.7** |
| Cold prefill at `8K` / `16K` / `32K` / `64K` (tok/s, median) | **9,924** / **10,011** / **9,848** / **9,279** | **3,112** / **3,097** / **3,174** / **3,405** |
| Time to first token, p50 / gap between stream updates, p99 | **41 ms** / **9.1 ms** | **127 ms** / **22.1 ms** |

Speculative decoding is lossless: the trunk verifies every drafted token with its own BF16 head, so greedy output is token-identical to `--num-speculative-tokens 0`.
