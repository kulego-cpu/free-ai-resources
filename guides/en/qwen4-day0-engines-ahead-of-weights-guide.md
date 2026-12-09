---
title: 'Qwen4 Weights Landed Dec 7, But llama.cpp and Transformers Merged the Architecture on Dec 3'
description: 'Alibaba only released Qwen4-35B-A3B weights on Dec 7, yet llama.cpp and Transformers had merged its architecture into mainline by Dec 3, and Ollama pre-wired the reasoning levels. In the llama.cpp PR someone joked anything but the model. Once the model card dropped, the GDN, QSA and HyperConnection names in those kernels lined up with the official terms. I cannot run this 35B, so this is all reading PRs, the model card and the comment threads.'
pubDate: 2026-12-09
category: 'guide'
tags:
  - 'InferenceArch'
  - 'Qwen4'
  - 'OpenSourceEngines'
  - 'MoE'
  - 'Day0'
author: '小可'
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/qwen4-day0-engines-ahead-of-weights-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


Here is the odd fact. On Dec 3, llama.cpp, Transformers and Ollama merged Qwen4 support within days of each other. Alibaba only released the weights on Dec 7 or 8. The engines got there about a week before the model.

In llama.cpp PR #33626 a user named encryptedoreo left the honest line, anything but the model. Everything except the model itself. It got thirty-some laughs. Only after the model card landed did I get it, that joke logged the most telling moment in open source.

---

## 1. What each engine merged that week

llama.cpp #33626, merged by ngxson on Dec 3, titled model: qwen4, 40 reactions. Transformers #51678, merged by vasqu the same day, named plainly, Add Qwen4 dense and MoE model support. Ollama #20178 is the odd one. It merged nothing about loading the model, it touched the renderer's thinking levels, keeping only off, low, high and xhigh, dropping medium and max. So is that even model support?

Then the SGLang AMD branch. Four Day0 commits in a row, Day0-1 to Day0-4, authored under yichiche, HaiShaw, thomawan. Not even general support, but kernel tuning for cards like MI355X and gfx950. One does QSA Split-K sparse decode. One fuses the HyperConnection combine with the next norm. One ships the fused M-RoPE. One packs GDN's BF16 input projection.

The model was not out, yet engines had the architecture implemented and tuned. What does that say? These designs reached some core contributors before release. How, and how early, I cannot prove from the public record.

---

## 2. A week later the kernel code names matched the official terms

Once the card was out I matched each abbreviation from the PRs to the official term. How tight was it?

GDN is Gated DeltaNet, a linear attention. Official gives 32 V heads, 16 QK heads, head_dim 128. QSA is Qwen Sparse Attention, with an MQA indexer, 4 query heads over 1 shared key head, budget 512 blocks. No wonder SGLang Day0-1 was grinding on its sparse decode.

HyperConnection shows in the card as Gated Residual. 4 branches, low-rank bottleneck rank 256. That maps straight to the SGLang commit fusing combine with per-branch norm. mrope is a three-section M-RoPE, text degrading to equal rows. MTP is a single-layer multi-step token head. Transformers #51805 specifically fixed it wrongly carrying PLE.

The card is even more concrete, 35B total, 3B active, hidden 2048, 40 layers, a 256-expert MoE that walks 8 routed plus 1 shared, a PLE of 10 million n-grams at layer 2, native context 1,048,576. Reading those back against the PR comments, the direction all lines up. Why so tight? Likely some pre-release contact, but I have no evidence, so I only guess from the timeline.

---

## 3. Behind the jump the ball is half cadence, half mess

So the one-week lead is not luck, and I will not dress it as insider talk. What I can confirm is only this, that before the weights dropped, llama.cpp, Transformers and SGLang already carried Qwen4 architecture pieces, and the llama.cpp PR even lists a HF staffer as co-author. Whether this is Qwen's standing Day0 practice, how many days early last time, I did not pull the old PRs to build a timeline, so I will not claim it.

The early merge also stirred downstream mess. Days after weights dropped, Unsloth, OpenVino and a pile of community GGUF quants all popped up, absurdly fast. The plumbing lagged. Someone ran a rushed Qwen4 GGUF under docker and hit unknown pre-tokenizer type qwen4, because that runtime did not know the new tokenizer yet. Architecture support raced ahead, tooling ate the dust. Seen this scene before?

---

## 4. I have to own my limits

I read these engine PRs, the SGLang comments and the official card one by one, and every reference here you can open and check. But I cannot run Qwen4-35B-A3B itself. Even 35B of weights will not fit my M1 Air, let alone the VRAM to verify those MI355X microsecond numbers the kernel notes claim. Any GEMM figure down to tile shape, I carry as the engine's note, not my own proof.

One more gap. This kind of jump got 2 points and zero comments on its HN post, nobody bit. The real noise was in the GitHub PR threads. When does heat on low-level tooling ever reach an aggregator? Short term, I would not hold my breath.

---

## 5. So is this jump worth your attention

If you chase how a new architecture actually lands, this one-week gap is worth more than the model. A frontier design went from internal freeze to a kernel running it smoothly in days. So next time a new model drops, skip the launch post first. Pull the PR timeline, read the kernel notes, then wait for the GGUF and tokenizer to catch up. The order of those three tells you which engine was really ready better than any press release.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/qwen4-day0-engines-ahead-of-weights-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

