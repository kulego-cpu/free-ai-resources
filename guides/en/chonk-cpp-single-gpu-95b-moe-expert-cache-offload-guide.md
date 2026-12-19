---
title: "chonk.cpp says a 95B runs on a 24GB 3090, so I took the math apart: not one byte of that 49.7 GiB sits in VRAM"
description: "On December 18 someone shipped chonk.cpp, MIT, headlining a single 24GB RTX 3090 running a 49.7 GiB, 95B MoE at 108 tok/s, billed as a drop-in upgrade to llama.cpp. I dug through its README, the benchmark table, the SHA-256 receipts it ships, and the patch stack, then checked NemoChonk's weight size myself. The math is clear: 49.7 GiB cannot physically fit in 24GB of VRAM, it runs on hot-expert caching plus host-RAM offload; and the marquee speedup mostly belongs to a piece llama.cpp already merged upstream — the author's own controlled table concedes only 5.2% against that."
author: "Admin"
pubDate: 2026-12-19
category: 架构剖析
tags: ["chonk-cpp", "llama-cpp", "moe", "offload", "rtx-3090"]
lang: en
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/chonk-cpp-single-gpu-95b-moe-expert-cache-offload-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


## Start with the math that does not add up

On December 18 someone shipped chonk.cpp, MIT. The headline is loud. A single 24GB RTX 3090 running NemoChonk-Nano-95B-A7B — a 95B MoE with 49.7 GiB of weights — at 108.2 tok/s on diverse 4K prose. Billed as a drop-in upgrade to llama.cpp.

I did not take that number at face value. 49.7 GiB is more than double 24GB. The model cannot even fill half that VRAM. So if "95B on 24GB" is true, it is not the literal meaning. Where is the catch?

In the README's What Fits My GPU table. I went row by row. From a 12GB 3060 to a 48GB A6000, the mode column is one phrase: GPU hot cache plus Host RAM offload. Host RAM? 64GB and up. So VRAM only holds the small slice of experts lit up this round, the rest of the weights lie in the memory sticks and get hauled in over PCIe a trip at a time. Only that 96GB PRO 6000 flips to 100% VRAM-resident, peak 55.4 GiB — because only that card really holds the whole thing.

So for 108.2 to stand, two things must line up: a 3090, plus a machine stuffed with 64GB of RAM. The table says it; the title does not. Sparse MoE run this way genuinely moves memory, and I do not blame that. What I do call out is a title that stays silent on it, leaving anyone who reads only that line to think a single 24GB card is enough. Misleading? I think so.

<img src="https://img.freeaidog.com/images/blog/chonk-cpp-single-gpu-95b-moe-expert-cache-offload-guide.webp" alt="hot experts in VRAM, spill to host RAM over PCIe" />

## It runs because only seven parameters fire per step

The next number is the real key. 95B total, only 7B active.

NemoChonk is a Mixture-of-Experts. A token comes in, the router lights up only a small slice of all experts, and the rest do not take part this round. That is the whole root of why it moves.

What chonk does is keep the lit experts in VRAM as long as it can and park the unlit ones in memory, then pair an mtp draft model for MTP-2 speculation — guess several tokens, then verify. The README calls it dynamic expert caching, overlapped PCIe prefetch, selective prefill streaming. Per-step traffic and compute stay small because the activation ratio holds them down, so it runs.

What about dense models? The author answers in the README. A dense model activates all weights every token, so expert caching cannot skip a single layer — it falls back to stock llama.cpp. What chonk can offload is only sparse MoE.

And where did 49.7 come from? I went to Hugging Face and dug through the NemoChonk preview repo. Four safetensors shards, about 63.3 GB together at BF16. The 49.7 GiB the README quotes is the Q8 main weights with an MXFP4 mixed-quant tier. The two figures line up. First quantization takes the model from 63 down to 49.7, then offload spreads that 49.7 across the VRAM and RAM layers. Quantization trims what you move; offload trims what sits in VRAM. Neither breaks physics.

## The most interesting part: he pasted his own unflattering baseline too

Being fast alone proves nothing; you compare against stock. I pulled out the README's Controlled Same-Host section — same machine, same weights, median of three runs. NemoChonk on the 3090: stock llama.cpp decodes at 37.2, chonk v1.1 at 91.3, 2.45×; prefill jumps from 764 to 1532. Nice numbers.

But right after, the author adds a baseline that hurts him. Why would he? Because upstream llama.cpp has already merged `--moe-cache-fit`. He reran it with stock and that feature on as the baseline, and chonk's warm decode is left at only +5.2%, still holding 6/6 exact token parity.

Where did that scary 4.39× come from? Against the old stock that never had the feature. Against the current version that already ate that upstream win, the gain drops to single digits. An author who pastes the version that makes him look worse straight into the README — among repos like this I have read, that is rare.

One more thing I caught. At the bottom the README keeps a separate External references block: it lists independent numbers others got on different prompts and different machines, and states plainly those are not controlled head-to-head — do not line them up against his own. The Sniper section goes further: ngram-mod reached 157.8 tok/s, high, but diverged from the main line at the 52nd output token. How did he handle it? Until fixed, that line stays off the bit-exact claim list.

Every number hangs on a SHA-256 receipt file under docs/receipts. I opened the 3090 receipt and the patch and checked both; they load and match. The sheer willingness to keep an unfavorable baseline and non-comparable external numbers separated — on that alone his credibility beats the projects plastered with "N× faster."

## Three real gates before you install

The install is one line. curl a pipe into install.sh, or PowerShell on Windows. The prebuilt binaries carry CUDA 12.8 and Vulkan, with a fail-closed SHA256SUMS and staged rollback. Once up, chonk_launch.py reads your VRAM tier, memory headroom, CPU cores and GGUF architecture, then decides how to lay things out.

But can you actually run it? The gates come after. I rank them by how much they bite.

Memory is the hard one. 64GB minimum. Without it, the 12GB 3060 tier in that table runs at 18.3 tok/s, too slow to use. This bites harder than any patch.

Then the version. This is a patch stack, not a standalone binary. Three patches applied in order, pinned to a llama.cpp commit — the author's lock is 80ca635e — with an upstream PR queue behind it. When mainline moves, you re-patch. That is not the same as dropping in a binary.

Then the weights. NemoChonk is a preview repo Mistral put up on December 16, license field other, not a permissive Apache or MIT. Read that LICENSE yourself before commercial use; nobody can do that for you.

The repo has 137 stars, created December 18, and its open issues fit on one hand, mostly build scripts rather than challenges. Too new — the community has not stress-tested those numbers yet.

So here is how I place it in one line. A memory-scheduling patch built for sparse MoE. It turns "one consumer card chewing a big MoE" from bragging into engineering with receipts you can check, as long as you have the RAM and do not mind the patch being tied to your llama.cpp version. Whether to run it: weigh how much memory your box has first. That is the first gate, and it matters more than the 3090 itself.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/chonk-cpp-single-gpu-95b-moe-expert-cache-offload-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

