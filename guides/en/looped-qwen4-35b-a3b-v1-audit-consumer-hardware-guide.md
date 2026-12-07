---
title: 'Looped-Qwen4-35B-A3B Reality Check: 22.8 MB Loop Adapter and Single-Seed Variance'
description: 'The Hugging Face card headlines +18.33 pp on LiveCodeBench v6, yet a 2026-12-06 multi-seed audit buried further down puts v1.0 within 0 to 2 pp of stock T=1. Checking sliderforthewin/Looped-Qwen4-35B-A3B and community tests across Mac MLX, CPU, and 16 GB GPUs shows the real speed cost of T=3.'
pubDate: 2026-12-07
category: 'guide'
tags:
  - 'Qwen4'
  - 'Looped Inference'
  - 'MLX'
  - 'Consumer Hardware'
  - 'Edge Deployment'
author: '小可'
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/looped-qwen4-35b-a3b-v1-audit-consumer-hardware-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


Open `sliderforthewin/Looped-Qwen4-35B-A3B`, and the top banner reads `+18.33 pp` on `LiveCodeBench v6`, zero LoRA weights, base weights untouched.

Scroll down over a hundred lines, and a bold 2026-12-06 audit notice sits right above the scorecard. Multi-seed and full-dataset runs place `v1.0` within 0 to 2 percentage points of stock `T=1`.

I do not have an 80 GB H100 on hand, nor did I re-run the full 35B benchmarks locally. Architecture fields, throughput figures, and audit scores below are verified against the repo `README.md`, Hugging Face discussions `#2`, `#6`, `#7`, `#8`, and `jasontitus/loopedqwen#7`.

---

## 1. What the 22.8 MB Loop Actually Changes

`Qwen/Qwen4-35B-A3B` has 40 layers built from 10 hybrid macro-blocks of `3 Gated DeltaNet + 1 Qwen Sparse Attention`, hidden size 2048, and a 4-lane HyperConnection residual highway.

`Looped-Qwen4` leaves the first 12 layers and last 12 layers untouched. `L0..11` and `L28..39` run once per token. Only the middle 16 layers `L12..27`—four macro-blocks—loop for `T=2` or `T=3` passes at inference time.

Oddly, it barely trains in-layer weights. `v1.0` uses `ckpt_best` stopped at Step 40 of Phase A. At that step, `lora_frozen` is `True`; every Core and Coda LoRA `B` matrix is zero. The `sushi/default_t3` sidecar is only 22.8 MB, holding four `HCWorkspaceEntry` modules and four QSA boundary `HCCrossPassMixers`.

That raises a fair question: with `gs` gate mean magnitude around 1.5% and peak at 3.55%, how could such a gentle nudge jump coding accuracy by 18 points? Once the full-dataset audits landed, it became clear that jump would not hold.

---

## 2. How `+18.33 pp` Turned into `p = 1.000`

The problem was the original table itself. 60 problems, single seed, one run.

Stock `T=1` scored 29/60, while looped `T=3` scored 40/60. Look at the non-looped `d=1` control on the exact same table—pure sampling variance swung it from 24/60 to 29/60. A five-problem swing is the noise floor of that slice. Much of that 40-vs-29 gap sits right inside that noise.

In early December, community members ran the full suites and popped the bubble:

- `@chenjiel` ran all 454 `LiveCodeBench` problems in `#8`. `Looped T=3` scored 71.67% against 70.87% for stock `T=1`, just `+0.80 pp`. On 64-sample `AIME 2025` across 1,920 samples, it was 93.23% vs 93.07%, a 0.16-point edge.
- `@LiRunGuo` ran a 1,066-problem paired audit in `jasontitus/loopedqwen#7` and found `p = 1.000`, no statistical significance.
- The author also ran a 5-seed, 220-run re-audit in `REVIEW_2026-12-05.md`: 62.73% vs 60.45%, with `+2.27 pp` inside a 95% CI of `[-3.18, +8.18]`. An interval crossing zero means non-significant.

Stopping early at Step 40 left `v1.0` without consistent multi-pass reasoning gains. The author even updated the card to recommend running stock `T=1` speed for daily coding and chat until `v2` finishes training.

---

## 3. Speed Cost of `T=3` on Consumer Hardware

Accuracy barely budged, so how much speed does forcing `T=3` cost on consumer hardware? Comparing numbers from `README.md` and community threads tells the story.

On the 4-bit Mac MLX build `netprojects/Looped-Qwen4`, `T=1` hits 90 tok/s. Turning on `T=2` drops it to 68 tok/s; `T=3` cuts it down to 54 tok/s. That is a 40% throughput hit. Can you live with that slowdown? It depends on your workload.

Pure CPU runs hurt more. `llama-modchip v3.4.0` running `default_t3` at 32k context takes 11.7 GiB of RAM and stalls at 15.3 tok/s.

Look at 16 GB GPUs and unified memory boxes tested by `@aiordanescu` on `Talus` and `Strata`:

- AMD Strix Halo 128 GB on `Talus` `UD-IQ4_XS`: code drops from 97 tok/s to ~55 tok/s; prose drops from 73 to 43 tok/s.
- AMD RX 6900 XT 16 GB on `Strata` Balanced pack: stock 44 code / 54 prose drops to 34 / 30 tok/s at `T=3`.
- Windows RTX 5080 16 GB with CUDA 13.4: `cobra91` gets 84 to 95 tok/s on Compact pack with the MTP drafter, or 51 tok/s without MTP.
- Dual RTX 3080: `@BernardCribbins` in `#7` hits 83% MTP acceptance on `Strata` GGUF and holds 106 tok/s at `T=3`.

Running the middle 16 layers three times forces KV and residuals through extra passes. Time cannot vanish out of thin air, and waiting 40% longer on `v1.0` mostly buys sampling noise.

---

## 4. Testing It Locally Anyway

Even though `v1.0` does not belong in daily workflows yet, do you still want to compare `T=1` and `T=3` on Apple Silicon? Grab only the 22.8 MB `sushi/default_t3` folder without re-downloading the 35B base model:

```bash
# Download the 22.8 MB sushi T=3 sidecar
hf download sliderforthewin/Looped-Qwen4-35B-A3B --include "sushi/default_t3/*" --local-dir ./qwen4-35b-loop

# Attach to an existing Qwen4-35B-A3B Cooler pack with loop depth 3
sushi serve --model <path-to-Qwen4-35B-A3B-STQ-or-BF16-pack> \
  --loop ./qwen4-35b-loop/sushi/default_t3 --loop-depth 3
```

Before loading `mlx/default_t3`, check the engine caveat in `README.md`. `sushi` commit `35dc854` only aligns `s_hat` bit-exact. The `delta_rms_match: true` rule for low-rank `gm` and `gamma` terms is not merged upstream yet, leaving roughly a 20x per-stream RMS ratio gap. Can you use it directly as-is? No. The 25-line patch spec lives in `docs/SUSHI_QWEN4_35B.md`—only worth touching if you compile `qwen4_loop.zig` yourself.

---

## 5. Verdict: Keep `T=3` Off for Now

`v1.0` did not deliver those 18.33 points. What it did prove is a clean engineering path.

Slip a 22.8 MB routing patch beside the model and base weights stay byte-untouched. MLX runs it. `llama.cpp` runs it. `Strata` ports run it too. What about `vLLM`? I have no Hopper box to test it on, so I will not vouch for it. MTP speculative decoding does stack on top, though that 83% acceptance rate came from a dual-3080 rig.

Short takeaway: leave `T=3` off until `v2` ships.

Run `T=1` for daily work and spend the saved 40% time on tests. As for whether looping pays off later? Wait for the full-gate `v2` release and check paired runs on all 454 problems. Right now on `v1.0`, three passes versus one still sits inside the noise.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/looped-qwen4-35b-a3b-v1-audit-consumer-hardware-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

