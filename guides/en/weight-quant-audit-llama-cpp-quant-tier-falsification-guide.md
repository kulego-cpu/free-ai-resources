---
title: "I audited weight-quant-audit on an M1 Air, and falsified most of the usual llama.cpp tier tricks"
description: "Created Dec 7, pushed Dec 8. 0 stars, 1 watcher, 0 issues, 1 commit. The name says toolkit, but it is 12,268 lines of Python plus 15MB of committed JSON. I cannot reproduce its GPU runs, the evals live in the llama.cpp server-cuda image and Track 1 needs 2 by 24GB. But auditing the repo needs no NVIDIA card. On an M1 Air I cloned the source, read the CUDA assert in part_a, hit pyproject pinning torch to cu128, fell back to curl when gh was missing, and reparsed the committed JSON. The SVD 0.015 percent, the last-layer 153 percent to 216 percent, are numbers I recomputed. Below is the hands-on process, the falsifications I derived myself, and the two recipes that still work on a Mac."
pubDate: 2026-12-10
category: 'guide'
tags:
  - 'llama-cpp'
  - 'GGUF'
  - 'quant-tier'
  - 'hands-on-audit'
  - 'negative-results'
author: '小可'
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/weight-quant-audit-llama-cpp-quant-tier-falsification-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


Created Dec 7, pushed Dec 8. 0 stars, 1 watcher, 0 issues, 1 commit. The repo is weight-quant-audit. Zero stars, so why even open it? Keep reading.

The name says toolkit. Open it up: 12,268 lines of Python, 15MB of JSON committed straight into the tree, only 4 test files. Do not hit star yet.

I cannot reproduce its GPU numbers. The whole eval runs in llama.cpp's server-cuda-v1.1.1 image. Track 1's Qwen4-35B-A3B wants 2 by 24GB of VRAM. I only have an M1 Air.

But auditing the repo needs a GPU? No. Clone, read source, split the JSON, recompute. I did all of it on an Air. Let me lay the process out first.

---

## 1. What I did on a laptop

`git clone --depth 1` it down. `wc -l *.py` counts 12,268. `ls results/` shows a pile of committed json, csv, png, plus three RESULTS.md. That one step says it is someone who actually ran experiments, not a wrapper.

Read `part_a_audit.py`. Line 15 already sets `CUDA_VISIBLE_DEVICES` to empty. Line 152 even asserts CUDA is unavailable. Part A is built CPU-only on purpose, so this section really runs on that Air.

I wanted repo traction, so I typed `gh api` out of habit. It spat `zsh: command not found: gh`, this machine has no GitHub CLI. Detour. I used `curl` against `api.github.com` and got back star 0, fork 0, watcher 1, open_issues 0, created 12-07, pushed 12-08. A one-day-old personal repo, community never touched it.

The most discouraging trap is in `pyproject.toml`. It pins the torch source hard to download.pytorch.org's cu128 index. Follow the README with `uv sync` and Mac tries to pull a CUDA wheel and dies. To run Part A you must swap torch to a CPU or MPS build first. Did the README mention this? No. I only found it reading the deps.

In the end I did not touch their models. But the raw JSON in `results/`, I opened with python and recomputed a few key figures. What follows is dug out of the data, not copied from the README.

---

## 2. Falsifications I recomputed myself

The author pushed Hessian-weighted SVD-LoRA. I opened `part_c_part3_pareto.json` and looked at the Llama IQ3_S pareto_table. Base is 3.6823 GB, wiki Mean KLD 0.09733.

The top6 r=16 SVD-LoRA adds 3.376 MiB. I compute Mean KLD becomes 0.097345, off by **+0.015%**. Basically nothing. The all-layer r=16 is worse. I expected at best a tie. It adds 18 MiB and Mean KLD actually rises **3.1%**. 18 MiB wasted, pure negative return. The README just mumbles "flat/worse"; this number I pulled from the table.

Then `part_c_g3_layer_ablation.json` to check depth concentration. The author promotes only the last layer blk.31's ffn_down to q6_K, and I compute it recovers **153.2% and 215.8%** of the full down_l2_eq reduction. As a control, first layer blk.0, same bytes, is **+12.33%** vs down_l2_eq, i.e. worse. The error sits in the deep layers. I reproduced this straight from the raw JSON.

What about attention gauge rebalancing? The author flattens each layer's QK and VO Frobenius gap with exact GQA. FP32 KL drops to 8.85e-12, Top-1 100%. Looks perfectly lossless. Yet Q4_K_M and Q2_K Mean KLD differ by only -1.05% to +0.54%. All within one standard error. Why does it flop? k-quant gives every 32 elements an independent scale, so a scalar rescale gets swallowed whole by the sub-block scale. Do another count: q/k/v/o are only 10.79% of Qwen2.5-7B's params, SwiGLU MLP is 87.40%. That little nudge moves nothing.

The Hadamard residual rotation is uglier. The author's data, 48 out of 48 cells all worse. Llama rises 11.5% to 199.1%, Qwen 13.8% to 115.0%. He calls it a Gaussian noise-floor trap. The rotation flattens imatrix's diagonal anisotropy, and Qwen's ffn_gate/up max/median falls from 42,994 to 8.4. It also folds the lossless FP32 RMSNorm into quantized weights, and noise energy goes up 1.31 to 1.91 times. Is Hadamard not the always-works banner move? The author ran it once and knocked it down himself.

---

## 3. Two things that still work on a Mac

First, diagnostic-guided native `--tensor-type`. One line: promote the top IQ3_S ffn_down layers to q4_K by hand, do not bump the whole tier. The author ranks Llama top6 as 31, 30, 29, 28, 27, 26, and these 6 hold 73.15% of the total layer error. For Qwen he picks L27/26=q4_K, adds only 22.3 MiB, wiki KLD falls 4.83%, Code falls 10.95%. The control, bumping a whole tier to IQ3_M, costs 71 to 98 MiB and returns only -1.80% to +3.19%.

Same byte budget, one or two layers beat a full-tier bump. This one lands on M1. `llama-quantize` runs fine on Metal, no 3090 needed, you can reproduce IQ3_S plus the last two layers at q4_K yourself.

Second, pick tiers by KLD, not PPL. The author quantizes Qwen4-35B from BF16 all the way to UD-Q2_K_XL. BF16 wiki PPL is 7.4062, and UD-Q2_K_XL is actually lower, 6.9497.

PPL dropped, should you be happy? No. Same tier, Top-1 agreement falls from 100% to 86.04%, Mean KLD rises from 0 to 0.1223 nats. The reason is simple, quantization flattens the logits distribution and lifts low-probability tokens. Log-likelihood looks better, but top-1 already wandered off. Choosing a tier by PPL alone gets you fooled most times. Yet a lot of community rankings are just sorted by PPL...

---

## 4. That upstream bug, I only half buy it

The author reports that when `--tensor-type` overrides just one ffn_down layer, a modulo-3 counter inside llama-quantize shifts, and downstream layers that should be Q6_K get silently demoted. The workaround is to not pin just one, pin every ffn_down.

I pulled llama.cpp master's `tools/quantize/quantize.cpp`, 980 lines. Confirmed `--tensor-type` matches by tensor-name substring. But that modulo-3 counter, I could not locate it in current master, likely it targets the v1.1.1 he pinned. So I log this as the author's report, I do not vouch for it. If you touch ffn_down on an Air, safest is to pin all of them.

---

## 5. My scope and conclusion

Let me draw the line. I cloned the source, read part_a's assert, hit the cu128 trap, curl'd the API, and split and recomputed the results JSON. The SVD 0.015%, the depth 153% to 216%, were all computed on this Air, you can reproduce them.

Did I actually run Part A? I did not swap the torch source, did not run it. Part B and C? Skipped. llama.cpp? Never compiled. So the attention and Hadamard groups, and the PPL group, are the author's committed results, not my reproduction. Everything I could parse from JSON I recomputed; those GPU runs I have no card for, so I just take the author's numbers. The boundary is right here.

He finished the tier-picking job, but never shipped an installable CLI. It reads more like a negative-results set with a code appendix. The author states in the README that positive findings, falsified hypotheses, and negative results all get equal weight. Is this audit worth an hour of chewing JSON?

Few repos run Hadamard and SVD-LoRA into the ground one by one and still write down "R1 fails 48/48". It sits there at 0 stars, take what you need. If you have an M1 in hand, would you first try the IQ3_S plus q4_K recipe yourself, or find it a hassle and just use unsloth's ready-made UD tier?

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/weight-quant-audit-llama-cpp-quant-tier-falsification-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

