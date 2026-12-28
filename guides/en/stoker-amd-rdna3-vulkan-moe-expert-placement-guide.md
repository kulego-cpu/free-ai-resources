---
title: "A hand-written Vulkan engine for AMD RDNA3: where Stoker's 2.5x actually comes from, checked against its own bandwidth ceiling"
description: "Stoker's README claims 144 t/s for Qwen4 35B-A3B on one RX 7800 XT, three times llama.cpp. I spread out the measured bandwidth in ARCHITECTURE and the tables in RESULTS line by line: dense single-user decode caps at 1.46x, so the real gain sits in expert placement and speculation."
pubDate: 2026-12-28
author: "Admin"
category: "架构剖析"
lang: en
tags: ["Stoker", "Vulkan", "AMD RDNA3", "MoE", "llama.cpp", "Local-LLM"]
featured: true
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/stoker-amd-rdna3-vulkan-moe-expert-placement-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


<img src="https://img.freeaidog.com/images/blog/stoker-vulkan-amd-rdna3-architecture.webp" alt="Stoker architecture: dense bandwidth ceiling, MoE expert placement and speculation, three ledgers" />

At first read I took it the wrong way.

The hardest line in the README: 35B-A3B at IQ3 quant runs 144.3 tok/s. llama.cpp beside it only 48.7. Scroll down and the 9B row is bolder still, 211.4 against 129.7. How does a single 16GB RX 7800 XT pin llama.cpp to the floor?

I went to `docs/RESULTS.md` carrying that question. Switch to the best-to-best column and 211.4 stops being 2.5x. It is a `MTP 5` speculative-decoding result, flagged as an earlier build.

What about the row with speculation off? Stoker on 9B lands at 87.1. llama.cpp edges it at 87.3.

Dense models, no speculation, and it is actually a hair behind. Tied, maybe a loss. So where do the 144 and the 105 and their triple come from? The bottleneck sits outside the kernels. Swap every llama.cpp kernel for hand-written Vulkan and you land in the same place — the real wall is how the memory budget is kept. That is worth a page of its own.

## The ceiling the author admits first

`ARCHITECTURE.md` opens without hype. It puts a physical ceiling table up front, built on two numbers the author measured: 607 GB/s VRAM read, 71 TFLOP/s in f16 matrix.

```text
Dense Qwen3.8-9B, Q4_K_M, reads 5.07 GB of weights per token
Plain-decode ceiling = 607 / 5.07 ≈ 120 t/s
Best native value here = 82 t/s, Vulkan backend
Conclusion: plain decode gains at most 1.46x; more needs several tokens per pass
```

607 divided by 5.07 is 119.7. Against 82, that is 1.46x. The author wrote this number into the document; I only checked the arithmetic.

The table says what many would rather not admit. On a 7800 XT, single-user dense decode is a slave to memory bandwidth. Write your kernels however you like, you still cannot clear the 1.46 hill.

So how is the 9B's 1.63x squeezed out? Right along that line. That 1.63 leans on `MTP` verifying several tokens per pass, spreading the fixed cost of one read over weights. Turn speculation off and it snaps back to 87, level with llama.cpp.

So when someone waves the 211 to claim AMD gets three for free, do you not ask first: speculation on or off, and which build?

## The triple — which ledger pays for it

The gain hides in the two Qwen4 35B-A3B rows. 105.6 against 42.1 is 2.5x. 144.3 against 48.7 is 3.0x.

This is MoE. That `A3B` in the name means about 3B parameters active per token. But the 256 experts together weigh far more than 16GB.

llama.cpp's usual move is to dump cold experts into memory and drag them back on demand. One round trip, and it slows.

Stoker changes the frame. It assigns every expert a home, either VRAM or pinned system RAM. A table of 64-bit GPU addresses tells each kernel exactly where that expert lives. A cold expert is pulled straight over PCIe at 28.6 GB/s — not computed on the CPU, and no per-layer trip back to the host.

Does streaming dense weights over PCIe work? The author rules it dead. That path gives only 5.8 t/s. For large models, MoE placement is the only road that holds.

So who decides which experts stay in VRAM? A use-count decay policy, half-life around 140 tokens. A newly hot expert gets duplicated into scratch first; only the ones that keep getting hit swap seats with a cold one. Every copy rides a copy queue, running beside the model.

The policy was not picked by gut. The author recorded a real trace, threw it into `sim_policy.py` for simulation, and the 140 half-life was pulled out of there.

Is there an equal in llama.cpp for this whole online-scheduling trick? Go through the decision table and the author's answer is no. That is how 2.5 to 3.0x is earned. The bottleneck is not the kernels, nor the bandwidth gap of swapping ROCm for Vulkan — deciding which of 256 experts deserve VRAM and which get pinned to RAM, the author treats that as a job tuned while running.

## A few decisions worth copying

The decision table in `ARCHITECTURE.md` is the part I keep going back to. Every entry states why the other option was rejected.

On the base, the author did not patch llama.cpp — a separate engine was built from zero. The reason is blunt: the patch route was tried before and only reached about +16% over stock speculation, while these gains come from a different weight layout and fused stages that simply do not fit ggml's tensor format.

On weight layout, it uses two home-made tiles, `K4T64` and `K6T64`. At load, GGUF weights are repacked losslessly, and a test checks bit equality. 64 rows are interleaved so one 64-wide subgroup grabs a contiguous 1 KiB per read and each lane owns a row. This is aimed at memory-access granularity, not at saving space.

On activations, not int8. It switches to 16-bit block fixed point, two 4×8 dot products to stand in for one, error down from int8's 1e-2 to 4e-5, and it is nearly free. The limit is memory, not compute.

On long context, the author cut three places. The 4-bit KV cache runs a Hadamard rotation. One head's 256 values split into 16 levels, one scale per 64 values, from 512 bytes down to 136. That cut is deep.

Sparse attention looks at at most 512 blocks of 4 tokens. Block scores are computed on the matrix cores, exact top-512 by a histogram over the score bits. How are ties handled? Always to the lowest block — just so every run reproduces.

Then the rotation angle: an integer product against a frequency computed in double precision. The author notes explicitly that a 32-bit float drifts up to 0.1 radian at one million positions. That last one wins me over. Long-context failures usually come from exactly this kind of tiny error growing with position. Stoker writes the cause and the magnitude straight into the doc.

## Before you try it

This repo was created two days ago. The `releases` page is empty, no prebuilt binary. On Windows you install the Vulkan SDK, VS Build Tools with the C++ toolchain, and Python 3.11+, confirm the SDK set `VULKAN_SDK`, then compile yourself.

```powershell
python build.py
python tests/test_models.py
.\stoker.cmd add ".\models\Qwen3.5-4B-Q4_K_M.gguf" --name qwen
.\stoker.cmd serve qwen
```

The command is `stoker.cmd`, not `stoker`. The whole task table is written for PowerShell. The server listens on `http://127.0.0.1:8080` by default. To run a large MoE with cold experts pinned to RAM, the 32GB minimum system memory is the one configuration the author has verified.

Take the warning at the top of the README seriously. Alpha. Tested only on one RX 7800 XT with 16GB VRAM and 32GB RAM under Windows. Every other setup is untouched.

## So should you run it

If you hold an RDNA3 AMD card and want to run an over-VRAM MoE on Windows, Stoker is worth a try. It is one of the few implementations that treats MoE as an online-scheduling problem in earnest and lays out both the physical ceiling and the losses. It is a different road from patching RDNA3 assembly into llama.cpp, or pairing an RX 9070 XT with Strata: those change an existing engine, this starts a new one.

But read the boundaries clearly. It does not beat llama.cpp on dense — 9B with speculation off is 87.1 against 87.3, and Inkling 2 Mini is only 0.97x. The numbers span several builds and the greedy set was not rerun on the current one. Multi-user runs, 9B resume-state files, other model families — the author writes plainly that they are not done. The benchmark scripts also lean on a private job coordinator, so a normal reader without that environment cannot one-shot reproduce the table.

One question I could not answer from the repo: the residency policy with a 140-token half-life, picked by simulating one trace — swap it onto a card with different VRAM, or a model with a totally different expert-hit distribution, and does it fall apart on the spot? The author shows results from one 7800 XT, and the README line "other configurations unverified" is still up on the page. When a second AMD card posts real numbers, I would wait for that more than for the 144 in the README.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/stoker-amd-rdna3-vulkan-moe-expert-placement-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

