---
title: "Running Unmodified 748B DeepSeek-V4.1-Flash on One RTX 4090: The 468GiB RAM Bill Behind 24GB VRAM"
description: "One 24GB RTX 4090 ran unmodified 748B DeepSeek-V4.1-Flash-1017. 78.76 tok/s decode is the pretty half of the story; 196.90s TTFT on 128K is the other half. Alongside that single card sits an EPYC 9534 and 468.1 GiB of DDR5."
pubDate: 2026-12-04
author: "Xiaoke · FreeAI Dog Core Team"
category: "Hardware Benchmarks"
tags: ["DeepSeek", "RTX4090", "MoEOffload", "VRAMOptimization", "EPYC", "Benchmarks"]
featured: true
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/deepseek-v4-1-flash-748b-single-rtx-4090-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


# Running Unmodified 748B DeepSeek-V4.1-Flash on One RTX 4090: The 468GiB RAM Bill Behind 24GB VRAM

Spotted a headline on Hacker News this morning: `Unmodified 748B DeepSeek-V4.1-Flash on one RTX 4090`.

My first reaction was clickbait. The official `deepseek-ai/DeepSeek-V4.1-Flash-1017` checkpoint weighs `510.3 GB` across 52 shards in mixed FP8 and MXFP4 precision. How could a 24GB RTX 4090 hold that? Another 1-bit lobotomy?

Clicking into Axel Labs' post, they genuinely did not touch the weights. All 52 files passed SHA-256 verification with zero re-quantization. Scroll down two lines to the hardware list, though, and the catch appears. Next to that `24.0 GiB` RTX 4090 sits an AMD EPYC 9534 server processor and `468.1 GiB` of resident host memory.

Commenter `bz_bz_bz` on HN nailed it in one line: on one RTX 4090 and ~$20k worth of DDR5 server RAM.

---

## 1. How 24GB VRAM and 468.1 GiB RAM Split the Load

Do the physical math before getting carried away by "single 4090".

The official release is `510.3 GB`. In Axel Engine's telemetry, the single active RTX 4090 held `22.7 GiB` of VRAM. The other three GPUs in the box sat at `1 MiB` each with zero utilization. Host RAM absorbed `468.1 GiB`, with `0 B` of swap.

No magic. That `22.7 GiB` of VRAM holds hot weights and the KV cache, while over four hundred gigabytes of expert weights sit across multi-channel DDR5, streamed on demand by the CPU. What is the shipping fee for that? A 196-second time to first token.

Interestingly, another HN user `PcChip` shared their own rig: a 32-core EPYC with 512GB DDR4, two 3090s, and two 4090s running quantized DeepSeek 4.1 Flash, getting around `40 tok/s` decode. So what did Axel Engine actually hit on one 4090?

---

## 2. Three Workloads: Fast SVG, Slower Short Prompts, Brutal 128K Prefill

To Axel Labs' credit, they did not cherry-pick one pretty clip and hide the rest. They published numbers across three distinct workloads:

- **Long-output animated SVG**: generating a pelican riding a bicycle with an RTX 4090 strapped to its back, thinking off. Total `6,862` tokens in `91.61` seconds. TTFT was `4.50` seconds, decode hit `78.76 tok/s`, and end-to-end averaged `74.91 tok/s`.
- **18 short prose and coding prompts**: capped at 256 output tokens each, closer to everyday chat. Average decode dropped to `42.81 tok/s`.
- **128K-token log retrieval**: feeding `127,993` input tokens with thinking on to extract three exact JSON values. All three matched across `183` output tokens at `59.69 tok/s` decode. Yet TTFT stretched to `196.90` seconds—over three minutes staring at a frozen screen.

Why is SVG fast while short prompts drag? My guess is prefill. Across 18 separate short chats, each prompt has to be fed through the 4090 from scratch with no cross-conversation KV cache reuse. Compute burns on prefill, leaving `42.81 tok/s` for decode. The `128K` run makes it even clearer: `196.90` seconds of TTFT is the raw price of pushing 128,000 tokens through one 4090.

---

## 3. Is the Engine Open Source? Hold Off on `git clone`

Here is the cold shower for anyone hoping to reproduce this tonight: Axel Engine is not open source.

At the bottom of the page sits only a 5 KB proof packet ZIP containing `prompt.txt`, `pelican.svg`, `receipt.json`, and `SHA256SUMS.txt`. You can open the pelican SVG in a browser or verify their throughput division in `receipt.json`, but `git clone` will get you zero engine source code.

In the HN thread, `proxysna` and `127` voiced the same frustration. Bruting offloading with `500GB` of server RAM is out of reach for home rigs. What actually helps regular builders is the `128GB` RAM plus NVMe SSD path—or waiting for Axel Labs' next test on cheaper DDR4 hardware.

---

## 4. A Realistic Line for Consumer Hardware

Running unmodified 748B on one RTX 4090 proves single-GPU VRAM is no longer the hard gate—provided you backfill the missing `468 GiB` with server memory.

Sitting on a 64GB or 128GB desktop? Chasing "unmodified 748B" makes no sense. Wait for low-bit quantization tuned for `128GB` RAM or run smaller MoE checkpoints instead. Even the authors have not posted a DDR4 run yet, so why rush?

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/deepseek-v4-1-flash-748b-single-rtx-4090-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

