---
title: "chonk.cpp claims a 95B model runs on a 24GB 3090 — hold on, none of that 49.7 GiB fits in VRAM"
description: "Someone shipped chonk.cpp, headlining a single 24GB RTX 3090 running a 49.7 GiB, 95B MoE at 108 tok/s, billed as a drop-in upgrade to llama.cpp. I read the README, the benchmark tables, the SHA-256 receipts it links, and the patch stack, and checked the model's weight size on Hugging Face. The 49.7 GiB does not fit in 24GB of VRAM: it works through hot-expert caching plus host-RAM offload. And the headline speedup mostly belongs to a feature llama.cpp already merged upstream — the author's own table shows only 5.2% left against that."
author: "Admin"
pubDate: 2026-12-19
category: 架构剖析
tags: ["chonk-cpp", "llama-cpp", "moe", "offload", "rtx-3090"]
lang: en
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/chonk-cpp-single-gpu-95b-moe-expert-cache-offload-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


## Start with the math that does not add up

On December 18 someone shipped chonk.cpp, MIT licensed. The headline numbers are eye-catching. A single 24GB RTX 3090 running NemoChonk-Nano-95B-A7B — a 95B MoE with 49.7 GiB of weights — at 108.2 tok/s on diverse 4K prose. Billed as a drop-in upgrade to llama.cpp.

I am not taking that number yet. 49.7 GiB is more than double 24GB. The model does not even fit half in. So if "95B on 24GB" is true, it is not meant literally.

Where is the catch?

It is in the README's What Fits My GPU table. I read every row. From a 12GB 3060 up to a 48GB A6000, the mode column says the same thing — GPU hot cache plus Host RAM offload. Host RAM? 64GB and up. In plain terms: VRAM only holds the small handful of experts lit up this step, the rest of the weights sit in the memory sticks and get hauled in over PCIe a trip at a time. Only that 96GB PRO 6000 flips to 100% VRAM-resident, peak 55.4 GiB, because that card can actually hold it.

So 108.2 needs two things together: a 3090, and a machine stuffed with 64GB of RAM. The table says this; the title does not. That is worth pointing out. Sparse MoE running this way genuinely needs the memory traffic — I am not faulting that. What I fault is a title that never mentions it, so someone guesses 24GB alone is enough.

<img src="https://img.freeaidog.com/images/blog/chonk-cpp-single-gpu-95b-moe-expert-cache-offload-guide.webp" alt="hot experts in VRAM, spill to host RAM over PCIe" />

## It runs because only seven parameters fire per step

The next number is the real key. 95B total, but only 7B active.

NemoChonk is a Mixture-of-Experts. A token comes in, the router lights up only a small slice of the experts, the rest do not take part that round. What chonk does is keep the lit experts in VRAM and the unlit ones in RAM, then pair an mtp draft model for MTP-2 speculation — guess several tokens at once, then verify. The README calls this dynamic expert caching, overlapped PCIe prefetch, selective prefill streaming. It moves on these models because the activation ratio keeps the per-step load small.

Dense models? The author says it himself. A dense model activates 100% of weights every token, so expert caching cannot skip a single layer — back to stock llama.cpp. What chonk can offload is only sparse MoE.

How did 49.7 come about? I went to Hugging Face and checked the NemoChonk preview repo. Four safetensors shards, roughly 63.3 GB at BF16. The 49.7 GiB the README quotes is the Q8 main weights with an MXFP4 mixed-quant tier. The two numbers reconcile. First quantization takes it from 63 down to 49.7, then offload spreads that 49.7 across the VRAM and RAM layers. Quantization trims what you move; offload trims what sits in VRAM. Neither breaks physics.

## The most interesting part: the author pasted his own bad baseline too

Being fast alone proves nothing; you have to compare against stock. There is a Controlled Same-Host section, same machine, same weights, median of three runs. NemoChonk on the 3090: stock llama.cpp decodes at 37.2, chonk v1.1 at 91.3, 2.45×. Prefill jumps from 764 to 1532.

Those numbers look great. But right after, the author adds a baseline that hurts him. Upstream llama.cpp has already merged `--moe-cache-fit`. So he reran it with that feature on, stock as the baseline, and chonk's warm decode is only +5.2%, still holding 6/6 exact token parity.

Where did the 4.39× come from? Against the old stock without the new feature. Against the current version that already has that upstream win, the gain drops to single digits. An author willing to paste the unflattering version into the README is something I see rarely in repos like this.

One more thing I noticed. At the bottom the README has a separate External references block, listing independent numbers others got on different prompts and different machines, and states plainly those are not controlled head-to-head runs — do not compare them directly to mine. The Sniper section is careful too: ngram-mod reached a high 157.8 tok/s, but diverged from the main line at the 52nd output token, and the author's handling is — until it is fixed, that line stays out of the bit-exact claim list.

I cannot verify whether 5.2% is accurate, because I cannot run it. But every number is linked to a SHA-256 receipt file under docs/receipts, and I opened the 3090 one and its patch; both load. On verifiability, this is sturdier than the projects plastered with "N× faster."

## Three real gates before you install

The install really is one line. curl a pipe into install.sh, or PowerShell on Windows. Prebuilt binaries carry CUDA 12.8 and Vulkan, with a fail-closed SHA256SUMS and staged rollback. Once up, chonk_launch.py auto-detects the VRAM tier, memory headroom, CPU cores and GGUF architecture, then decides how to lay things out.

But can you actually run it? The gates come after.

Memory first. 64GB minimum. Without it, the 12GB tier measures only 18.3 tok/s — too slow to use.

Then the version. It is, at heart, a patch stack. Three patches applied in order, pinned to a llama.cpp commit, the author's lock is 80ca635e, with an upstream PR queue. Mainline moves, you re-patch. That is not the same as installing a standalone binary.

Then the weights. NemoChonk is a preview repo Mistral put up on December 16, license field is other, not a permissive Apache or MIT. Before commercial use, read that LICENSE yourself; the author cannot do it for you.

The repo has 137 stars, created December 18, and its open issues fit on one hand, mostly build scripts rather than challenges. Too new — the community has not stress-tested those numbers yet.

I have no 3090 and never downloaded that 49.7 GiB. Every number here is read out, none reproduced by me. Whether to move a sparse MoE onto a single card: check whether your machine has the RAM first, then talk about installing.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/chonk-cpp-single-gpu-95b-moe-expert-cache-offload-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

