---
title: "Why a 35B Q4 Model Takes 32.77 GB: Inside unsloth/Qwen4-35B-A3B-GGUF's 20B Engram Table and 18GB RAM Setup"
description: "Pulling the full shard list of unsloth/Qwen4-35B-A3B-GGUF reveals the BF16 release actually weighs 105.06 GB. That extra 20B Engram table can sit on an NVMe SSD on demand, letting 3-bit quants run inside 18GB of RAM."
pubDate: 2026-12-04
author: "Xiaoke · FreeAI Dog Core Team"
category: "Consumer Hardware"
tags: ["Qwen4", "GGUF", "MoE", "Engram", "Unsloth", "ConsumerHardware"]
featured: true
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/qwen4-35b-a3b-gguf-local-moe-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


# Why a 35B Q4 Model Takes 32.77 GB: Inside unsloth/Qwen4-35B-A3B-GGUF's 20B Engram Table and 18GB RAM Setup

I stared at my terminal for two seconds when pulling the file list for `unsloth/Qwen4-35B-A3B-GGUF` today.

By normal math, a 35B model at Q4_K_M takes just over `20 GB`. Yet Unsloth's `UD-Q4_K_M` weighs `32.77 GB`, `Q8_0` hits `55.87 GB`, and the three `BF16` shards add up to `105.06 GB`.

Did Unsloth mispackage the shards? Checking the model card's parameter breakdown explained where the extra gigabytes live.

---

## 1. 35B Is Only the Backbone; 57B Sits on Disk

`Qwen4-35B-A3B` is not one monolithic block. It combines three pieces:

- **MoE backbone**: `35B` total parameters across 256 experts, activating 8 routed experts plus 1 shared expert per token for `3B` active compute;
- **Engram n-gram table**: a full `20B` parameter lookup table covering 10 million bigrams and trigrams at layer 2;
- **MTP head and vision encoder**: an extra `2B` multi-token prediction head, with `mtp-Qwen4-35B-A3B-Q8_0.gguf` weighing `1.87 GB` on its own.

Add them up and `57B` parameters sit on disk. No wonder Q4 lands at `32.77 GB`.

---

## 2. How a 28GB 3-Bit File Fits Into 18GB RAM

Squeezing a 28GB file into 18GB of RAM sounded impossible to me at first too.

Unsloth's README states right at the top that 3-bit quants run on `18GB` of system memory. How? The key is that `20B` Engram file—it is a static n-gram lookup table, not dense matrix multiplication weights. Using `llama.cpp` `mmap`, the runtime pins that table on SSD and reads entries on demand, taking almost zero VRAM.

HN commenter `mekpro` summed it up well: those `20B` embeddings cost zero VRAM while boosting intelligence, making the trade worthwhile. Artificial Analysis v5.0.2 backs that up, putting `Qwen4-35B-A3B` at `25` with just `3B` active parameters, right behind `Mistral Large 4` at `26`.

There is a catch. Running a long session for ten-plus minutes keeps Engram randomly reading off your SSD. Could an unheatsinked laptop NVMe drive throttle under sustained heat? I am not sure. The README skips thermals, so keep `iostat` open if you run long sessions.

---

## 3. Shard Sizes Across Quant Tiers

Pulling all 51 GGUF shards from the Hugging Face API and summing by folder gives the real footprint:

- `UD-IQ1_S`, `19.81 GB`. Fine for testing on 16GB RAM, though do not expect long conversations once it finishes loading.
- `UD-IQ2_XXS` and `UD-IQ2_S`, `21.79 GB` and `23.79 GB`. Fits inside 24GB Apple Silicon machines, leaving tight headroom for long context.
- `UD-IQ3_S` and `UD-Q3_K_XL`, `27.76 GB` and `28.76 GB`. This is the range that anchors the 18GB Engram offload setup.
- `UD-Q4_K_M`, `32.77 GB`. Sitting on `32GB+` RAM? This tier handles coding cleanly.

---

## 4. Pulling and Running From the Terminal

If you prefer `llama.cpp` directly over Unsloth Desktop, `Qwen4` uses a `40`-layer hybrid layout supporting a native `1,048,576` context window, with just `2` KV heads on sparse attention to keep KV cache growth tame.

Here is how to pull `UD-IQ3_S` and run a quick 16K test:

```bash
pip install -U huggingface_hub
huggingface-cli download unsloth/Qwen4-35B-A3B-GGUF \
  --include "UD-IQ3_S/*.gguf" \
  --local-dir ./qwen4-35b-iq3s
llama-cli -m ./qwen4-35b-iq3s/UD-IQ3_S/Qwen4-35B-A3B-UD-IQ3_S-00001-of-00002.gguf \
  -c 16384 -ngl 99 -fa on \
  -p "Write a Python script to count JSON keys in a directory"
```

Two gotchas before starting. First, make sure your `llama.cpp` build includes the latest `qwen4_moe` architecture support, or older binaries will exit with an unknown architecture error. Second, skip `UD-IQ3_S` on 8GB or 12GB machines—even with Engram on SSD, the active MoE layers will thrash swap. If 8GB cannot hold `35B`, sticking to a dense sub-`8B` model makes far more sense, right?

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/qwen4-35b-a3b-gguf-local-moe-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

