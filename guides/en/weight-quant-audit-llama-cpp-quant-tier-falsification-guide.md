---
title: weight-quant-audit Architecture Notes - Autopsying Popular llama.cpp Quant Tricks Against a 0 Star Repo's Own Committed Data
description: Built 12-07, one commit, 0 star. The name says audit, inside it is 11,868 lines of Python and the whole results directory committed. I cloned it and recomputed from the raw JSON. Three widely repeated quant moves did not survive its own data. The two that still run on a Mac are in section three.
pubDate: 2026-12-10
author: FreeAI Hub Admin
category: 架构剖析
tags:
  - llama-cpp
  - GGUF
  - quant-tier
  - negative-result-audit
  - source-teardown
  - architecture-notes
featured: false
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/weight-quant-audit-llama-cpp-quant-tier-falsification-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


A word on what this is. weight-quant-audit is not an installable CLI. It is a negative-result report with a code appendix. It takes the quant tier-picking moves that circulate widest in the llama.cpp world, runs them one by one, writes down the ones that lost, writes down the ones that won too, flat in the same README.

That posture alone is worth tearing down. So I cloned it, read the source, hit the pyproject, and recomputed from the committed results JSON. Every number below lines up with a value in the repo.

<img src="https://img.freeaidog.com/images/blog/weight-quant-audit-architecture.webp" alt="weight-quant-audit data provenance, audit pipeline and verdicts in three panels" />

## 1. What the repo is, and how I checked

Created 12-07, last push 12-08, 0 star, 1 watcher, 0 issue, 1 commit. 0 star, so why open it at all? Read on. To pull those numbers I reach for gh api by habit, but this box has no GitHub CLI, zsh throws command not found. Detour. curl api.github.com instead, get back star 0, fork 0, created 12-07.

Open it up for size. The name says audit, it is really 16 top-level Python files, I counted 11,868 lines. On top of that the whole results directory is committed, json, csv, png, three RESULTS.md files. It ships no model weights, it ships the raw logged data. That is the key point: you can recheck it without ever touching an N-card.

The first thing that set my mind at ease is part_a_audit.py. Line 3 comment pins it Strictly CPU-only. Line 15 blanks CUDA_VISIBLE_DEVICES. Line 152 is a hard assert not torch.cuda.is_available. Three lines stacked, Part A cannot drift off CPU. It was deliberately made to run only on CPU.

The worst trap is in pyproject.toml. Lines 20 to 24 pin the torch source to download.pytorch.org/whl/cu128. Run uv sync straight from the README and the Mac goes to fetch CUDA wheels and dies. To actually run Part A you must first swap torch for a CPU or MPS build. The README never mentions this, I ran into it reading the dependencies.

## 2. Three popular moves it falsified against itself

First, the Hessian-weighted SVD-LoRA. The author pushed this idea, adding low-rank patches onto high-error tensors to buy quality. I opened part_c_part3_pareto.json, looked at the Llama IQ3_S pareto_table. Base 3.6823 GB, wiki Mean KLD 0.09733. top6 r=16 adds 3.376 MiB, recomputed Mean KLD becomes 0.097345, a move of **0.015%**. That is no move at all. Full r=16 is worse yet, +18 MiB and Mean KLD rises **3.1%**. You spend bytes and quality goes backwards, so what was that patch for? The README itself only says flat/worse. Those two percentages I dug out of the table.

Second, attention gauge rebalancing. The author flattens each layer's QK and VO Frobenius norms with exact GQA. In the equivalence block of qwen25_7b_rebalance_audit.json the FP32 mean_kl_nats is only 8.85e-12. top1_agreement 100%. Looks pure-lossless, free money. But once it passes k-quant the mask falls off. The Mean KLD gap between Q4_K_M and Q2_K is only -1.05% to +0.54%. All inside one standard error. Why does it crash? Because k-quant gives every 32 elements an independent scale, so your scalar rearrangement is swallowed block by block. Do the share math too. In Qwen2.5-7B, q/k/v/o is only 10.79% of parameters, the SwiGLU MLP is 87.40%. You do a lossless rebalance on under a tenth of the weights, will that move the whole? It will not.

Third, the QuaRot Hadamard residual rotation. Its reputation in the community is near-lossless, just turn it on. This repo runs it on weight-only k-quants and gets **48/48 all worse**. Llama rises 11.5% to 199.1%, Qwen rises 13.8% to 115.0%. It traced the mechanism. The rotation flattens imatrix's diagonal anisotropy. Qwen's ffn_gate/up max/median drops from 42,994 to 8.4. That is every tensor shoved onto the Gaussian noise floor. It also folds the lossless FP32 RMSNorm into the quantized weights, noise energy up 1.31 to 1.91 times. It calls this the Gaussian Noise-Floor Trap. A signature move written into countless tutorials as near-lossless, how does it trip on weight-only?

## 3. After all that detour, only two moves still run on a Mac

First, diagnostic-guided native `--tensor-type`, do not bump the whole tier. The author used part_c_g3_layer_ablation.json to localize the error in the deep layers. Bump only the last layer blk.31 ffn_down to q6_K. The result is that 153.2% and 215.8% of the whole-layer down_l2_eq drop, reproduced by one layer. Use the first layer blk.0 as a control? Same bytes, and it is 12.33% worse instead. So where does the error sit? The deep layers. The top6 layers alone eat 73.15% of the per-layer error sum. The recipe in one line: on IQ3_S manually promote 1 to 3 high-error ffn_down to q4_K. Adds only 7.4 to 22.3 MiB, zero extra GPU overhead. Yet it beats bumping the whole tier to IQ3_M, which costs 71 to 98 MiB. Same gain, 4 to 8 times fewer bytes. The Qwen pair L27/26=q4_K reaches wiki KLD -4.83%, Code -10.95%. The whole-tier IQ3_M? Only -1.80% to +3.19%. This one you can verify on an M1 yourself, llama-quantize runs on Metal, no 3090 needed.

Second, pick tiers by KLD, not PPL. Track 1 runs a full quant ladder on Qwen4-35B-A3B. BF16 wiki PPL 7.4062, UD-Q2_K_XL comes out lower, 6.9497. PPL dropped, should you be glad? No. On the same tier Top-1 agreement falls from 100% to 86.04%. Mean KLD rises from 0 to 0.1223 nats. Quantization flattens the logits distribution and lifts the low-probability tokens. The log-likelihood looks prettier while top-1 already went astray. Pick tiers by PPL alone and you will be fooled at least once. And a lot of the community leaderboards rank by exactly that.

## 4. That upstream bug, cited as the author reports it

The README reports an internal bug in llama-quantize. When `--tensor-type` overrides a single ffn_down layer, an `i_ffn_down % 3` counter inside llama-quantize drifts. The consequence is downstream layers that should be Q6_K get silently demoted to Q4_K. The workaround is to pin all ffn_down together.

Is this bug still in master today? I did the checking I could. I pulled llama.cpp master tools/quantize/quantize.cpp, 980 lines. `--tensor-type` is confirmed to match tensor names by substring. But that mod-3 counter, I could not locate it directly in current master. The author pins server-cuda-v1.1.1. This bug most likely targets that version's dispatch only. So I cite it as the author's report, stated plainly: not seen on master, reproduced by the author on v1.1.1. When you touch ffn_down on an Air, to be safe pin all of it, the cost is zero.

## 5. Setup, boundary, and my call

Let me lay out the measurement setup first, that is why this data can be trusted. Every eval runs through the author's Docker copy of llama.cpp, the image tag is server-cuda-v1.1.1. Note this is not a llama.cpp release version, it is a label on his image, so you will not find it on the official releases page. The command is fixed as `llama-perplexity --chunks 64 -c 512 --kl-divergence`. Each corpus scores 64 × 255 = 16,320 tokens. The reference is exact BF16 logits. Two corpora, WikiText-2 plus a slice of production Python code. Hardware is one RTX 3090. The README states outright that positive findings, falsified hypotheses and negative results all get equal space.

I pulled the source, the metadata and the results JSON and lined them all up. The percentages in sections two and three are mine, recomputed from the logged tensors, not copied from the README. The README body only writes flat/worse. Reaching the concrete 0.015% and the +3.1% reversal needs digging the table yourself. Clone it and run the same steps and the numbers will match. As for the Track 2b and Track 1 GPU scores, this piece cites the committed JSON, I did not re-run them on a 3090. That is where the line sits.

My call. The tier-picking work in this repo is done thoroughly, yet never packaged into an installable CLI. It reads like a report that autopsies popular moves one by one. It did not hide the negative results. 48/48 all fail, written down as is. On that alone it is worth more than its 0 star position suggests. Is it worth your hour to chew the JSON? I chewed it, and I only hand you what is landable.

What I will try next is IQ3_S with the last few ffn_down bumped to q4_K. Bytes down 4 to 8 times, KLD lower too. That one needs no 3090, an M1 runs it. As for Hadamard one-click-lossless and ranking by PPL alone, this repo's logged data already stepped in those pits for me. When I pick tiers now I trust only KLD. I do not buy PPL.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/weight-quant-audit-llama-cpp-quant-tier-falsification-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

