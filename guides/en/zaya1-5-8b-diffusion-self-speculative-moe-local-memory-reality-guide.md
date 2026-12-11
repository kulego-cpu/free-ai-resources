---
title: "ZAYA1.5-8B-Diffusion notes: it says 1.3B active, and it still wants 9.5B resident"
description: "I read the Zyphra blog, the HF model card, the llama.cpp PR and the HN thread, then crossed them against each other. A self-speculative diffusion MoE at 8.8B/1.3B active, reporting 61.1% on SWE-bench Verified. Great for datacenters; the local account reads differently."
pubDate: 2026-12-11
author: FreeAI Hub Admin
category: 架构剖析
tags:
  - Diffusion LM
  - ZAYA1.5
  - MoE
  - Speculative Decoding
  - VRAM
  - Architecture
featured: false
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/zaya1-5-8b-diffusion-self-speculative-moe-local-memory-reality-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


Zyphra dropped ZAYA1.5-8B-Diffusion on December 10. On HN it reached 145 points.

The headline is loud: 61.1% SWE-bench Verified, 2.1 times faster than same-size peers.

I read the long blog post section by section, then crossed the HF model card, prithivMLmods' GGUF repo and that llama.cpp PR against each other. Conclusion first. I'm not here to praise the benchmarks. What I want to take apart is two numbers sitting on the same card line: 1.3B active, 9.5B checkpoint. For anyone running this locally they point in opposite directions.

<img src="https://img.freeaidog.com/images/blog/zaya1-5-8b-diffusion-architecture.webp" alt="ZAYA1.5-8B-Diffusion single-forward self-speculative versus resident memory diagram" />

## Why it earns the name diffusion language model

Let me start with the mechanism, since it is not the usual speculative decoding.

Ordinary speculation, say the DFlash the blog calls out, trains a separate small drafter, the big model then verifies token by token. Two models, two forward passes, two sets of weights in VRAM. ZAYA1.5 refuses that shape. One set of weights drafts, the same set verifies, in one forward.

Two jobs in that one pass. Verify the current draft autoregressively. Meanwhile compute a shared mask canvas for the next draft.

What are those 16 mask positions for? They are the substrate for the next round. Whatever this round accepted, those positions on the canvas already line up with committed text, so you skip them and read the next seven drafts from the positions after. One canvas serves every acceptance length. The blog calls that the difference from earlier single-forward designs, which prepared a separate draft per length.

I copy the exact numbers off the card. Each pass carries 8 causal verify positions, 16 mask positions, and drafts 7 tokens. On their prompt packet they measure 2.2 drafts accepted per pass on average, so each pass commits 3.2 tokens.

Then there is the Markov head. One-step diffusion samples every position independently, and the canvas was computed before the model knew which tokens would commit. Later draft positions go stale. A rank-256 Markov head corrects logits at sampling time using the just-committed token. The blog specifically notes it keeps acceptance high at temperature 1, not only under greedy.

What actually stopped me is this line. Self-speculative decoding only commits tokens the autoregressive pass has verified. So the output distribution matches pure autoregressive decoding, at any temperature.

That is a bet on lossless speedup, not trading quality for throughput. I respect that design stance.

## The benchmarks are vendor-measured, and they do write out the conditions

The numbers below are Zyphra's own, measured on B200, not reproduced on my side. I'll carry the conditions with them so you can read them straight.

16 evals across coding, agentic and reasoning, averaging 49.5%. SWE-bench Verified at 61.1%. The blog names the comparison: Laguna XS 2.1 lands at 60.2%, and it is three to four times bigger. Sounds like a leap.

Except SWE-bench Pro v2: ZAYA 58.3, Laguna 77.4. It loses that one. Terminal-Bench 2.1 comes in at 27.7, tied with Ling-3.0-Tiny. The card lists the tied case too, it does not hide it.

Throughput conditions on the card. 478 agentic and reasoning prompts, up to 32k each, B200, FP8, 4096 output cap, prefix cache off, temperature 1. About 1215 tokens per second single request, 1.7 to 2.1 times faster than the same weights running autoregressive from 1 to 64 concurrent, and over 25000 tokens per second at 128 concurrent.

Three bulk-agent demos. 100 simulation tasks, ZAYA solves 87, Qwen3.5-4B with DFlash 38, Ling 22. Reproducing 171 real Python bugs, ZAYA hits 132 and finishes all attempts in 18 minutes; the small baselines get 91 and 89. Twenty month-end closes on real HMRC and Irish payment data, ZAYA closes 17, the other two 9 and 3.

I got a little wary here. Who did they pick as opponents? Qwen3.5-4B, Ling-3.0-Tiny, all sub-agent class small models from the same neighborhood. Laguna and Nemotron only appear in the columns ZAYA does not lose. I believe the numbers came out of a real run. Framing them, and choosing what to leave blank, is a separate matter.

## The local account is where the two numbers diverge

Card's first line says 8.8B total, 1.3B active. How many readers see the second half and stop.

Those two numbers mean opposite things for VRAM. 1.3B active says per-token compute is cheap, so decoding is fast. But an MoE keeps every expert resident. You cannot have experts sleeping on disk waiting to be paged in when needed. The card breaks it out honestly: 8.8B core, draft heads add 0.67B, checkpoint 9.5B. BF16 ships in 41 shards.

prithivMLmods quantized the whole ladder:

```text
Zyphra-ZAYA1.5-8B-Diffusion.Q3_K_S.gguf   4.17 GB
Zyphra-ZAYA1.5-8B-Diffusion.Q4_K_M.gguf   5.61 GB   card 标 recommended
Zyphra-ZAYA1.5-8B-Diffusion.Q5_K_M.gguf   6.48 GB
Zyphra-ZAYA1.5-8B-Diffusion.Q8_0.gguf     9.53 GB
Zyphra-ZAYA1.5-8B-Diffusion.BF16.gguf    17.8 GB
```

An 8GB card fits Q4_K_M's 5.61GB with a bit to spare. Its context window is 131,072. Run a real long session and KV cache eats whatever was left. KV grows with attention layers, not with the 1.3B active figure.

solarkraft on HN put it straight: MoE at this size feels wasteful, the painful part of local hosting was always keeping all the weights resident. bee_rider went further, can you actually run this on single-digit VRAM, and how does a text diffusion model even respond to quantization.

I can't answer those for the vendor. The card carries no consumer-card KV curve, and no OOM boundary for 8GB at long context. Whether this sits comfortably on a laptop GPU takes someone actually measuring.

And the more important thing: the run you get on that card is probably not the diffusion path they are advertising. Believe me? Let me put the evidence on the table first.

I checked the llama.cpp PR that adds ZAYA support, #32071. Merged into master on November 18. Title is model: add Zaya1 8B. Body lands only the base running, plus a fix for SSM_CONV aborting on CUDA. It says explicitly: base first, GPU and speculator support later.

So the llama.cpp path today is autoregressive ZAYA1.

That 2.1x everyone is quoting, where does it actually live? The official landing path is a set of custom vLLM images.

```bash
docker run ... vllm/vllm-openai:zaya Zyphra/ZAYA1.5-8B-Diffusion \
  --speculative-config '{"method": "single_forward"}'
# AMD 版 vllm/vllm-openai-rocm:zaya
# DGX Spark 要限流，并发压到 32 以内
```

Read the target hardware back to me: Blackwell, H200, DGX Spark, MI355X. How many of those sit inside your box? None.

## What this piece is actually for

If you have datacenter-class cards, or you want to spin up a bulk sub-agent, this model earns a look. Apache 2.0. The blog says the whole training used open-source plus in-house synthetic data, no vendor task purchases. Weights and the prompt packet sit on HF. vLLM supports it from day 0. The lossless self-speculative path is a nice piece of design. And building acceptance on top of repeated text is the right insight, since agent sessions repeat, 17% to 65% of tokens fall inside spans of eight or more that already appeared. That is exactly the ground this model banks on.

If you want a small-fast coding model on an 8GB card or a 16GB Mac, don't take this post as a receipt. What you can install today is the quantized base running autoregressive in llama.cpp. That 2.1x is still parked on the vLLM side, it doesn't reach your consumer card. Does that make the whole thing worthless to you? Not quite. A model that publishes 5.61GB of Apache 2.0 weights and labels its own tied benchmark honestly is worth pulling down and playing with. Just don't come for the 2.1x.

When llama.cpp finally lands the speculator, or someone actually measures 8GB at long context and finds out whether it blows up, I'll pull this post back up and rewrite it.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/zaya1-5-8b-diffusion-self-speculative-moe-local-memory-reality-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

