---
title: "Someone wrote a Rust + CUDA engine to beat vLLM on DeepSeek Flash, then published a doc telling you when not to use it"
description: "White Whale is a ground-up Rust and CUDA inference engine for DeepSeek-V4.1 Flash on two RTX PRO 6000 GPUs. Its README carries a full decode table split by concurrency and context length, mostly 30 to 100 percent ahead of the author's own tuned vLLM. What stopped me was not the table but a separate HYPERFLARE.md where he walks through, row by row, where NVIDIA's engine is faster and you should pick the other one. This piece checks his public numbers and disclaimers line by line and lays out where it wins, how steep the bar is, and whether you should watch it."
author: "FreeAI Hub 站长"
pubDate: 2026-12-22
category: 架构剖析
tags: ["white-whale", "deepseek-v4.1-flash", "rust", "cuda", "vllm", "inference-engine", "kv-offload"]
lang: en
featured: true
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/white-whale-rust-cuda-inference-engine-vs-vllm-deepseek-flash-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


# Someone wrote a Rust + CUDA engine to beat vLLM on DeepSeek Flash, then published a doc telling you when not to use it

Straight talk first: I cannot run this box.

It needs two RTX PRO 6000 Blackwell, 96 GB each, and it hard-checks `sm_120` at startup. Older cards simply will not boot. So do not expect terminal screenshots from me, I have none.

The one thing I can do is go through what the author theogravity published, number by number. That decode table, the TTFT medians, the GSM8K scores, and the three disclaimers he wrote into the README: I left none out.

Every figure here is his raw evidence, every judgment is mine, and I mark the conditions so you can go back to source and check. Is that not enough honesty?

A hobbyist writing an engine from scratch to go up against the ground vLLM and SGLang hold is not news. Does it count as news? No. What made me write this is something else. Right after he shows he is faster than vLLM, on the same page he links a doc titled White Whale or Hyperflare, admits NVIDIA's stack is faster, and then draws, row by row, who White Whale fits and who it does not.

I have read the READMEs of plenty of engines, almost all of them only bragging about winning. Which one will turn around and draw a map of "here is when to drop me"?

<img src="https://img.freeaidog.com/images/blog/white-whale-rust-cuda-inference-engine-vs-vllm-deepseek-flash-guide.webp" alt="white whale offload tiers and the author's ledger" />

## Read the hardware ledger first, this is not written for cheap boxes

I copied the requirements table line by line, because it states the walk-away line honestly.

Start with the GPU row. It forces two RTX PRO 6000 Blackwell, architecture `sm_120`, checked at startup. Other cards on the host are fine, `WW_GPUS` just picks the two. Driver 615.71.09 was tested and reports CUDA 13.4. The CUDA 13.5 runtime the engine uses also runs on that driver. On the container side it wants Docker 29.10.1 with Compose v5.8.0, plus NVIDIA Container Toolkit 1.20.2, with the `nvidia` runtime registered up front.

The RAM row is the most telling. It assumes 256 GB by default. The author says 192 GB and 128 GB also work, but you add two or three lines of settings and it runs slower. Storage he gives as raw volume: about 328 GiB for the model pack, plus about 192 GiB of prefix and hot-swap tiers, on NVMe.

In plain words: this is a workstation on the order of two hundred thousand yuan. Can you meet that today? Probably not.

If you came looking for a "run a big model on a consumer card" tutorial, you will be off from the very first requirements line. Its real audience is people who already hold Blackwell cards and want Anthropic-native serving, the kind who have been bitten by vLLM's cold prefill in a long-context agent loop.

I tear that paper window down for you now, so you do not type your way to step three and only then find you cannot afford it.

## A run you can actually copy

You bring it up through Docker. The model pack downloads at a pinned revision, fixed at `aae4c056`:

```text
hf download diffbot/DeepSeek-V4.1-Flash-1214-EXL3-3bpw-2x-RTX-PRO-6000 \
  --revision aae4c05689a832b9e9c2ab682c4674a1537bd6a2 \
  --local-dir /mnt/models/dsv41-flash-1214-exl3
```

Then a `.env`. Two things are worth pausing on:

```text
WW_API_KEY=$(openssl rand -hex 32)
WW_GPUS=1,2
WW_MODEL_DIR=/mnt/models/dsv41-flash-1214-exl3
WW_HOST_PREFIX_DIR=$HOME/.cache/white-whale/prefix
chmod 600 .env
```

Look at that empty-key comment. Leave it blank and you are running an unauthenticated server on `0.0.0.0`.

This is the line I would stare at for anyone copying config. White Whale serves the Anthropic Messages and OpenAI Chat APIs on port 8001. If the key is empty and you have not added access control at a reverse proxy or firewall, any machine on the same subnet can grab your GPUs for free.

The container runs as `1000:1000`. There is no built-in fine-grained multi-tenant ACL. The security boundary basically rests on that bearer key and whatever your network layer enforces.

This is not a White Whale quirk, almost every self-hosted inference server is like this. But he writes "empty key means open server" this plainly, and that is a good thing. At least you will not mistake the default for safe, right?

Bring it up and check:

```text
docker compose up -d --wait
curl -s http://127.0.0.1:8001/health
curl -fsS http://127.0.0.1:8001/v1/models -H "Authorization: Bearer $WW_API_KEY"
docker exec -it white-whale white-whale top
```

That last one, `white-whale top`, is a terminal dashboard refreshing once a second. Generation speed, prompt-processing speed, every live request, cache and drafter hit rate, both GPUs, all on one screen.

I will not oversell it. A home-grown engine can bake a custom probe view like this into itself, which is exactly what someone else's engine will not hand you.

## The measurement method matters more than the conclusion

Whether a number is worth anything depends entirely on how it was measured. README states it plainly.

Same checkpoint, same two GPUs, two fresh-boot runs per engine, take the mean, bold the leader. Up to here it is disciplined. But the very next sentence is his first self-exposure. White Whale was measured 2026-12-21 on `white-whale:c346924` v1.5.0. The vLLM numbers come from 12-20 and 12-16, and were never re-run. The far column was not pulled from the same environment on the same day.

He did not hide that.

Now the decode table, spread from 4k up to 400k, concurrency C1 through C6. Let me pull a few single-flow C1 rows for you. At 4k context, 423 against 278, that is `+52%`. At 32k, 603 against 276, `+118%`. At 400k long context, 423 against 265, `+60%`.

Impressive? Yes. But the third disclaimer in the header immediately throws cold water on it.

This comparison runs greedy, meaning T=0, on both engines. And T=0 happens to favor White Whale's drafter.

The drafter is the branch in speculative decoding that guesses the following tokens. White Whale sets its width `WW_SPEC_K_SOLO` to a default of 6, then layers confidence gates like 0.4 plus survival 0.2 in `WW_CONFIDENCE_POLICY`. Under greedy, the accept rate goes up, and the tok/s on paper follows.

So this "twice as fast" comes with a sampling precondition. Fire an ordinary request and get it for free?

Prefill says even more. For a cold single prompt, at 60k, 196k, and 505k, White Whale is only 3, 6, and 9 percent ahead of vLLM. A from-scratch engine, on the task of swallowing a whole long prompt, barely ties a mature stack. The gap only opens in decode.

What shows real character are the rows where he loses. On the planning set at C3 and `T = 1`, White Whale 292.5, vLLM 302.4. White Whale loses by 3%. He even adds that this gap was −19% back at v1.4, and only moved to −3% thanks to decode-KV reuse in v1.5.0.

On quality, GSM8K-200 and HumanEval-164, both thinking-off and greedy, White Whale scores 99.0 and 98.2, the other 98.5 and 97.6. Essentially parity, a hair ahead. He did not write it up as a knockout, did he?

TTFT medians are genuinely a tenth or two faster. On agent turns, tool calls 0.144 s and user calls 0.193 s, against 0.178 and 0.249.

## Why 400k context runs, reverse-engineered from the config knobs

Add the VRAM together and you get 192 GB. A single weight pack is about 328 GiB, and it wants to reach four hundred thousand tokens. That ledger cannot balance inside VRAM.

White Whale's answer is to move off everything that should not stay resident.

DeepSeek-class models use MLA latent-space attention, so KV is much smaller than standard multi-head. That is the long-context foundation, and his acknowledgements name FlashMLA and DeepGEMM's SM120 scheduling.

On that foundation, White Whale runs a whole set of layered offload. Experts and KV get pushed down to host RAM and NVMe.

`WW_MOE_CACHE_GIB` gives each GPU an 80 GiB expert-slot cache. It leaves a 1536 MiB VRAM headroom. `WW_HOST_PAGE_POLICY` marks host pages outside the GPU-resident set as cold. `WW_EXPERT_EVICTION` uses LFU.

Then about 192 GiB of NVMe prefix tier plus live KV swap. `WW_COLD_RESIDENT_FIRST` decides that a cold expert runs from VRAM when it happens to be resident.

Put it together and the strength and the weakness are two faces of one thing.

Because so many experts and KV move through RAM and NVMe tiers, it saves a lot of repeated work when an agent rewrites the same cached prompt and hits a prefix reuse. Those long-context high-concurrency percentages come from exactly here.

But the moment it is a brand-new prompt swallowed whole, the tier-move cost shows up, and prefill can only tie vLLM.

That is where the next section picks up. I will not give you an exact KV byte count. The author does not list per-layer parameters, and I will not invent what I cannot get. The mechanism chain, though, is readable straight from the README and the config comments.

## His own list of weaknesses: when you should pick the other one

HYPERFLARE.md is the best part of the whole thing.

The author openly admits that on the same two cards, NVIDIA's Hyperflare, on its TrellisMX 2.65bpw build, is faster in several places: cold prefill, long-context decode, and every `T = 1` row.

He also pins down a method note. 2.65-bit and 3-bit are different weight precisions, not the same thing run twice. Do not read that table as a strict apples-to-apples.

The boundary is drawn cleanly. White Whale wins on jobs that keep rewriting the last message inside one prompt, on runs that need greedy or a chosen temperature, and on clients that want the Anthropic Messages protocol directly. Hyperflare wins on raw throughput, on sampled decoding, on cold-start batches.

That is not marketing copy. That is a selection guide written out and handed to you. I have run this site for two years, and the projects that write it this way I can count on one hand.

One more trap to name. `sm_120` only exists on Blackwell. If you have a 40-series Ada or a 30-series card, that startup check will bar you at the door, and no flag will let you around it. This is what the enforced at startup line in the requirements says, not my guess. Anyone hoping to run this on older cards, let it go now.

## So is White Whale worth watching

Here is a bounded call, no sermons.

For ninety-nine percent of readers, the hardware bar alone puts White Whale in the watch-and-learn bucket. You do not have two RTX PRO 6000, and you do not have 256 GB of RAM, and you do not have 520 GiB of fast NVMe. If you really want to squeeze a consumer card, the Delta Engine single-3090 memory-ladder path I covered earlier is the one that actually lands.

So is it not worth reading at all?

I think the opposite. What is worth bookmarking and reading closely is not the tok/s, it is the engineering posture. A from-scratch engine that dares to put, on its front page, "the other side was not re-run, my comparison favors my own drafter, I lose by 3% on planning, and the NVIDIA one next door is faster". When everyone else is shouting faster, cheaper, smarter, publishing your own disclaimers and counter-evidence beats any extra percentage points.

Who should watch it? Three conditions. You hold a Blackwell workstation card. You are running an agent that repeatedly rewrites a cached prompt. And you want native Anthropic-protocol serving, and have been stung by vLLM cold prefill or by temperature-sampled decode. With all three, White Whale is one of the few engines built for exactly your workload. With none, learn the attitude and move on.

The question comes back to you: which card is in your hands? Do you have that four-hundred-thousand-token job where you would move experts yourself?

All evidence is re-checkable at source: the repo `https://github.com/theogravity/white-whale`, the model pack `https://huggingface.co/diffbot/DeepSeek-V4.1-Flash-1214-EXL3-3bpw-2x-RTX-PRO-6000`, and the NVIDIA engine it compares against `https://github.com/NVIDIA/hyperflare-inference`.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/white-whale-rust-cuda-inference-engine-vs-vllm-deepseek-flash-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

