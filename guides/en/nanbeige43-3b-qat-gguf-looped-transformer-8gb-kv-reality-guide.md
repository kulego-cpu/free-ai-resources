---
title: "Opening up Nanbeige4.3-3B: a 3B looped transformer that squeezes weights to 2.60 GiB yet claims 512K"
description: "The vendor GGUF lists Q4_K_M at 2.60 GiB and a 512K context. I pulled its config and hand-computed the KV cache bill — the real cost of 'fits an 8GB card' lives in KV, not the weights."
author: "FreeAI Hub Admin"
category: "架构剖析"
pubDate: 2026-12-12
tags:
  - "Nanbeige"
  - "GGUF"
  - "QAT"
  - "KV cache"
  - "llama.cpp"
  - "looped transformer"
featured: true
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/nanbeige43-3b-qat-gguf-looped-transformer-8gb-kv-reality-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


<img src="https://img.freeaidog.com/images/blog/nanbeige43-3b-architecture.webp" alt="Nanbeige4.3-3B architecture and the VRAM bill" />

The same HF card puts two numbers side by side. `Q4_K_M` weights at 2.60 GiB, context up to 512K. My gut said hold on. A 3B body daring to claim 512K? Meant to squeeze into an 8GB card? Put those two together and either there is real substance, or the copy is betting you never ran the math.

I pulled all three READMEs and the `config.json`. I did not download that 2.6G of weights to bring a server up. What I checked was not how fast it runs, but whether the numbers it reports hold together. Verdict up front: they do. The water in "fits an 8GB card" sits in the KV cache column, not the weight size.

## How it stretches a 3B

Structure first, that is the root of the audacity. `config.json` writes `num_hidden_layers` as 22, and right beside it `num_loops` as 2. This is a Looped Transformer — the same 22 layers walk around twice at inference, trading looped depth for extra stacked parameters. 44 effective layers, weights stored once. How does a 3B with no embedding growth dare to arm-wrestle the 9B and 15B tier? Not parameter count. That loop.

The attention block lines up with the same frugality. 48 query heads, `num_key_value_heads` only 8, standard GQA, KV cut straight to one sixth. `rope_theta` pushed to 1.2e8. That is a rotary frequency prepared for very long context, not a number a 4K toy would use.

On the training side the vendor gives OPD, On-Policy Distillation, distilled down from its own 33B, slotted between SFT and RL. Scores are entirely self-reported in thinking mode, across 41 benchmarks. I looked specifically at the long-horizon ones. Terminal-Bench 2.1 reads 68.57. SWE-bench Pro reads 67.85. DeepSWE reads 21.24. Then scan the ≤4B baselines on the same row, and DeepSWE mostly crawls between 0 and 0.88. That gap is… genuinely sharp.

One thing I have to say plainly. The opponent column uses desensitized aliases on the official card, so I will not pin down which shipping model each one is, I only cite the relative position the card gives. I believe the numbers were run. How they were framed, and which columns were left blank, is the vendor's hand.

## The KV bill I ran is the point

Weight size is the visible account. What actually eats VRAM is that KV for the context. I hand-computed it from the real config values: 22 layers, 8 KV heads, `head_dim` 128, 2 bytes per FP16 number. Result, laid out here: 65K context, KV cache about 5.50 GiB; pushed to 512K, about 44.0 GiB.

Get it? Q4_K_M weights are only 2.60 GiB. But open a real 65K context with KV still on default FP16, and the cache alone is 5.5G, plus weights heading for 8.1G. Your 8GB card, after loading the model and leaving headroom for the OS, gets punched through the moment KV grows. That is a whole order of magnitude off the illusion "2.6G small model" sells.

So the vendor's quantized KV cache is no decoration. The README table lists Q4_K_M's trained target as exactly `K: q5_1, V: q5_1`. Apply my formula and the 65K KV drops from 5.5G to about 1.9G, plus 2.6G weights, landing around 4.5G. That is when an 8GB card can actually reach a long session of tens of thousands of tokens. "Fits 8GB" is true only on the premise that KV is quantized too. Skip their `-ctk q5_1 -ctv q5_1`, hammer long context with default FP16, and you are the one who explodes.

And 512K? FP16 cache alone is 44G, Q8 still 22G. That is not a laptop job, it is a datacenter-VRAM job. Claiming 512K is not a lie — but that is a different hardware tier, nothing like "2.60G weights, runs on 8GB". Do not picture swallowing 512K on your gaming laptop.

## Running it locally, and the speedup you cannot eat

The paths are broad. Ollama carries all four tiers, the laziest one:

```bash
ollama run nanbeige/Nanbeige4.3-3B:q4_k_m
```

llama.cpp takes this form. It requires `llama.cpp >= v0.4.0` with nanbeige architecture support compiled in:

```bash
llama-cli -hf Nanbeige/Nanbeige4.3-3B-GGUF:Q4_K_M \
  --jinja -ngl 99 -fa on -c 32768 \
  -ctk q5_1 -ctv q5_1 \
  --temp 0.6 --top-p 0.95 --top-k 20 \
  --chat-template-kwargs '{"enable_thinking": true, "preserve_thinking": true}'
```

`-fa on` with `-ctk`/`-ctv` is what makes quantized KV take effect; the bill above already explains why that matters. For tool calls the vendor recommends `tool_call_format="xml"`. For agentic work the temperature is 1.0, plain Q&A drops to 0.6.

There is also a thing called DFlash2 worth pulling out alone. It is not an ordinary autoregressive draft, it is a block-diffusion draft. The vendor reports 1 anchor with 7 candidates per step, GSM8K accept length 6.15, MBPP 6.12, overall 4.49, claiming lossless and an output distribution aligned to the base model. Sounds great, right?

The catch is in the plumbing. DFlash2 ships only two routes, one SGLang, one vLLM. The vLLM side is `vllm serve` plus `--speculative-config`, with `--gpu-memory-utilization 0.8`. So on the llama.cpp and Ollama road — the laziest one on a personal machine — you cannot eat this diffusion draft's decoding speedup. Want that speed, and you have to stand it up inside vLLM or SGLang, which usually means a real GPU. Same habit I keep hitting with new architectures: the speedup in the paper, and the road to actually use it, screen you first.

## Who it fits

One 8GB card, you want a local agent that writes code and uses tools, and it has to hold tens of thousands of tokens of long session. This Q4_K_M with quantized KV is a genuine step up, not a painted pie. Around 4.5G of occupancy, headroom preserved.

If your heart flutters at 512K and you picture a laptop gulping a whole codebase — wake up, that is 22G to 44G of KV. To harvest DFlash2's several-fold decode gain, stand up vLLM or SGLang first; the llama.cpp road has no seat for it yet.

In this writeup I did not download weights to serve it, and did not measure real tok/s, so I will not quote you a throughput. What I did is another thing: feed `config.json`'s real values into the KV formula, once through, to test whether its claim holds — 2.60G weights, runs on 8GB, plus quantized KV. The account balances. The long-horizon scores it reports, I cite as vendor-self-reported and did not reproduce.

To decide for yourself, check three things. Is Q4_K_M really 2.60 GiB? Above it sit Q6_K at 3.47, Q8_0 at 4.13, BF16 at 7.77, all listed. Is `num_loops` really 2? After `-ctk q5_1 -ctv q5_1`, can your 8GB card carry the context length you actually want? The first two are laid out in the HF file list and the config. The third, only your card can answer.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/nanbeige43-3b-qat-gguf-looped-transformer-8gb-kv-reality-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

