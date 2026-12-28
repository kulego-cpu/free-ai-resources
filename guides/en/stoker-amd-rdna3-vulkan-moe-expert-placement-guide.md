---
title: "A hand-written Vulkan engine for AMD RDNA3 — where Stoker's 2.5x really comes from"
description: "Stoker claims Qwen4 35B-A3B hits 144 t/s on a single RX 7800 XT, three times llama.cpp. I spread out the bandwidth the author measured in ARCHITECTURE and the tables in RESULTS, and the honest picture is different: dense single-user decode tops out at 1.46x, and the real wins live in where MoE experts get placed and in speculative decoding."
pubDate: 2026-12-28
author: "Admin"
category: "架构剖析"
lang: en
tags: ["Stoker", "Vulkan", "AMD RDNA3", "MoE", "llama.cpp", "Local-LLM"]
featured: true
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/stoker-amd-rdna3-vulkan-moe-expert-placement-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


<img src="https://img.freeaidog.com/images/blog/stoker-vulkan-amd-rdna3-architecture.webp" alt="Stoker architecture: the dense bandwidth ceiling, MoE expert placement, and speculation, three ledgers" />

Let me start with how I read it wrong.

Stoker's README has a performance table and the top row is loud. One 16GB RX 7800 XT running Qwen4 35B-A3B at IQ3 quant reports 144.3 tok/s, while the llama.cpp line beside it barely reaches 48.7 — close to three times. Scroll down and the 9B row is even bolder, 211.4 against 129.7. My gut reaction was the same as anyone's: how does an Alpha repo that is two days old pin a mature engine to the floor?

So I went to the full table in `docs/RESULTS.md`, which is where this actually stands up or falls down. Switch to the author's own best-to-best framing and 211.4 stops being a 2.5x. That number comes from running `MTP 5` speculation, and it is flagged as an older build. The same table, with speculation turned off, puts Stoker's 9B at 87.1 — a hair behind llama.cpp's 87.3.

Meaning: on a dense model with no speculation, Stoker is basically level with llama.cpp. So the only question worth chasing is what bought that headline triple.

## The author computes the ceiling before I do

What I appreciate is that `ARCHITECTURE.md` does not hide this. It opens with a physical-ceiling table, built on two numbers measured on that exact card: 607 GB/s of VRAM read bandwidth, and 71 TFLOP/s of f16 matrix throughput.

```text
Dense Qwen3.8-9B, Q4_K_M, reads 5.07 GB of weights per generated token
Plain-decode ceiling = 607 / 5.07 ≈ 120 t/s
Best native number on this card = 82 t/s, via Vulkan
Conclusion: plain decode gains at most 1.46x; anything more needs multiple tokens per pass over the weights
```

607 divided by 5.07 is 119.7, and against the 82 already achieved that lands right around 1.46. The author wrote this into the doc; I only checked the division.

The logic is plain. On a card like the 7800 XT, single-user dense decoding is a slave to memory bandwidth. You can polish your kernels until they shine and still not clear the 1.46 hill. So the 9B's 1.63x could not have come from faster operators out of thin air — it has to come from the "read the weights once, emit several tokens" line, which is exactly what speculation does by spreading the fixed cost of one read across more output. Turn speculation off and that 1.63 collapses back to 87, shoulder to shoulder with llama.cpp.

So if someone waves the 211 at you to claim AMD gets three times for free, do you not want to ask first: was speculation on, and which build was that?

## The real 2.5–3.0x is the MoE card being played well

The gains that hold up live in the two Qwen4 35B-A3B rows. It is a mixture of experts; that A3B in the name means each token wakes only about 3B parameters, yet the 256 experts together weigh far more than 16GB.

The usual llama.cpp move is to evict cold experts to system RAM and drag them back on demand, and the round trip is where it bleeds. Stoker keeps a different ledger. It assigns every expert a home up front, either in VRAM or in pinned system RAM, and a 64-bit GPU address table tells each kernel exactly where a given expert lives. A cold expert is then pulled straight over PCIe at around 28.6 GB/s — the CPU never computes it, and there is no per-layer trip back to the host.

It also slams the door on the tempting shortcut. Streaming dense weights over PCIe measured just 5.8 t/s, so the author rules it out and effectively concedes that for a big model, expert placement is the only path left.

So which experts deserve the scarce VRAM? That cannot be a fixed rule; it has to track what is actually being generated. Stoker uses a use-count decay policy with a half-life around 140 tokens. A newly hot expert is first duplicated into scratch, and only the ones that keep getting hit earn a swap with a cold resident. All the moving happens on a dedicated copy queue that runs alongside the compute. The author notes the 140 was not a guess — it came from recording a real trace and simulating policies in `sim_policy.py`.

In the end the 2.5–3.0x does not come from one clever kernel, nor from swapping ROCm for Vulkan to save a sliver of bandwidth. It comes from treating "which of two hundred experts earns VRAM" as a decision that has to keep adjusting while you generate.

## A few engineering calls worth stealing

The decision table in `ARCHITECTURE.md` is the part I keep rereading. Almost every row says why the rejected option was rejected.

First, they did not patch llama.cpp — they built a separate engine from scratch. The reason is stated flatly: the patch path was tried and capped around 15% over stock speculation, while the wins here come from a different weight layout and fused stages that do not fit inside ggml's tensor format.

Weights use two in-house tile layouts, `K4T64` and `K6T64`, repacked losslessly from GGUF at load and verified bit-for-bit by a test. Rows are interleaved in groups of about sixty-four so that a 64-wide subgroup reads a contiguous 1 KiB each pass and each lane owns one row. That is aimed at memory-access granularity, not at saving space.

For matrix-vector activations they skipped int8 and went with 16-bit block fixed point, two 4×8 dot products standing in for one, cutting error from around 1e-2 on int8 down to 4e-5 — and at nearly no cost, because the limit is memory, not arithmetic.

The long-context work is where the craft shows. The 4-bit KV cache uses a Hadamard rotation, splitting a head's 256 values into 16 levels with one scale per 64 values, shrinking 512 bytes down to 136. Sparse attention looks at no more than 512 blocks of four tokens; block scores are computed on the matrix cores, and the exact top-512 is picked with a histogram over the score bits, ties always dropping to the lowest block so a given input reproduces identically every run.

Even the rotation angle uses an integer product against a frequency derived in double precision. The author points out, almost in passing, that cutting it to 32-bit float drifts up to 0.1 radian by one million positions. That is the line that won me over. Silent long-context errors usually come from exactly this kind of tiny drift that grows with position, and here they wrote down both the cause and the magnitude.

## Before you actually try it

The repo is two days old and the `releases` page is empty, so there is no prebuilt binary. To use it you stand up Vulkan SDK, the VS Build Tools with the C++ workload, and Python 3.11+ on Windows yourself, confirm the `VULKAN_SDK` environment variable is set, and build it.

```powershell
python build.py
python tests/test_models.py
.\stoker.cmd add ".\models\Qwen3.5-4B-Q4_K_M.gguf" --name qwen
.\stoker.cmd serve qwen
```

The command is `stoker.cmd`, not `stoker`, and the whole task table is written for PowerShell; the local server listens on `http://127.0.0.1:8080` by default. Take the warning at the top of the README at face value: this is Alpha, verified on a single RX 7800 XT with 16GB VRAM and 32GB of system RAM, and no other GPU, VRAM, or memory combination. One more thing that is easy to miss — the benchmark scripts lean on a private job coordinator, and the repo admits most raw logs are not shipped, so nobody outside that setup can reproduce the table as-is; all you can do is run your own numbers.

## Should you actually swap it in

If you have an RDNA3 AMD card in hand and genuinely want to run an over-VRAM MoE on Windows, Stoker is worth a shot. It is one of the rare implementations that both shows its physical ceiling up front and lays out the rows where it loses. It is a different road from patching RDNA3 assembly into llama.cpp, or pairing an RX 9070 XT with Strata: those tune an engine that already exists, this one starts over.

Do not expect it to be good at everything. On dense models it does not win — the 9B with speculation off is 87.1 to 87.3, and Inkling 2 Mini is only 0.97x. The numbers span several builds, and the greedy set has not been rerun on the current one. Multi-user serving, 9B resume states, and other model families are all still marked not done.

The thing that left me with a real open question is that residency policy. The 140-token half-life was learned against the author's one 7800 XT and one particular model's expert-hit pattern. Drop it onto a card with different VRAM, or a model whose expert routing behaves nothing alike, and does it degrade gracefully or fall apart outright? That "other configurations unverified" line is still sitting in the README, blank. If you ask me, the honest numbers from a second AMD card and a second model are worth waiting for far more than the 144 on the top row.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/stoker-amd-rdna3-vulkan-moe-expert-placement-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

