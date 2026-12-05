---
title: "15B Total, 2.5B Active: Breaking Down MiniCPM5-15B-A2.5B's 8.49GB Quantization Ledger and 12GB VRAM Setup"
description: "Based on Hugging Face model cards, config.json, and GGUF blob sizes, analyzing openbmb/MiniCPM5-15B-A2.5B's 160-expert MoE architecture, 524K KV Cache math, long-context weaknesses across 36 benchmarks, and llama.cpp b12847 speculative decoding pitfalls."
pubDate: 2026-12-05
author: "Xiaoke · FreeAI Dog Core Dev Team"
category: "Budget Hardware"
tags: ["MiniCPM5", "MoE", "GGUF", "llama.cpp", "DSpark", "EdgeAI"]
featured: true
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/minicpm5-15b-a2-5b-local-moe-12gb-vram-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


# 15B Total, 2.5B Active: Breaking Down MiniCPM5-15B-A2.5B's 8.49GB Quantization Ledger and 12GB VRAM Setup

Once edge models hit the 15B class, what chokes consumer PCs is usually VRAM capacity and long-context degradation.

Today I went through the file list, `config.json`, and GGUF repos for `openbmb/MiniCPM5-15B-A2.5B` on Hugging Face, and skimmed the `r/LocalLLaMA` threads as well. The official pitch is loud — `15B` total, `2.5B` active per token, `123/126` CMO 2026 gold medal, `32` self-evaluated on IMO 2026, plus compatibility with Claude Code and Codex.

Look closely at the actual file sizes, config numbers, and 36-benchmark chart, though, and is it really that one-sided? Not quite. It does lead on math proofs and several agent benchmarks. Yet its long-context and instruction-following gaps sit right there in its own comparison table. Shove the `8.49 GB` `Q4_K_M` file onto an 8GB card and it still blows VRAM.

---

## 1. What `config.json` Actually Shows

The Hugging Face API safetensors count puts total parameters at `15,002,556,640` — `15,002,552,320` in `BF16` and `4,320` in `F32` — under Apache-2.0.

The layout inside `config.json` is straightforward:

- `28` layers total, `hidden_size` `2,048`, vocabulary `130,560`.
- Layer `0` is a dense MLP with `intermediate_size` `8,192`. Layers `1` through `27` switch to MoE.
- Each MoE layer holds `160` routed experts, activating `16` routed plus `1` shared expert per token, with `moe_intermediate_size` `512` and `routed_scaling_factor` `3.66`.
- Attention uses gated GQA with `32` query heads, `2` KV heads, `head_dim` `128`, `max_position_embeddings` `524,288`, and `rope_theta` `5,000,000`.

Why can a 15B model claim `524K` context? Run the KV Cache arithmetic first.

At FP16, each value takes `2` bytes. One token across all 28 layers requires:

$$2 \times 28 \text{ layers} \times 2 \text{ heads} \times 128 \text{ dim} \times 2 \text{ bytes} = 28,672 \text{ bytes}$$

That works out to `28 KB` per token. An `8,192`-token window needs `224 MiB` in FP16; `32,768` tokens take `896 MiB`; even `131,072` tokens sit around `3.5 GiB`. Turn on `Q8_0` KV cache and `32K` drops to roughly four hundred-plus megabytes.

28 KB per token sounds wild. Still, what shrinks is the cache, not the weights. Cutting KV heads to 2 is why it can advertise 524K. Those `8.49 GB` of weights did not lose a single byte.

---

## 2. How Much VRAM GGUF Actually Takes

Hearing "3 GB RAM at `30 tokens/s` on mobile" makes it tempting to assume any 8GB desktop GPU can run this at full speed. Those are two completely different formats.

Pulling exact byte sizes from the Hugging Face `blobs` API gives the real picture:

| Repo and Quant File | Actual Size | Target Runtime | Consumer Hardware Fit |
| :--- | :--- | :--- | :--- |
| `MiniCPM5-15B-A2.5B-BF16.gguf` | `27.97 GB` | `llama.cpp` | 32GB+ VRAM or 64GB unified memory |
| `MiniCPM5-15B-A2.5B-Q8_0.gguf` | `14.87 GB` | `llama.cpp` | 24GB VRAM card or 24GB Mac |
| `MiniCPM5-15B-A2.5B-Q4_K_M.gguf` | `8.49 GB` | `llama.cpp` | Starts at 12GB VRAM; OOMs on full 8GB offload |
| `MiniCPM5-15B-A2_5B-Q4_K_M-LCO.gguf` | `8.56 GB` | `llama.cpp-omni` | On-demand expert paging for phones / low RAM |
| `MiniCPM5-15B-A2_5B-Q3_gud-LCO.gguf` | `6.35 GB` | `llama.cpp-omni` | Entry floor for 8GB RAM devices |
| `MiniCPM5-15B-A2.5B-DSpark.gguf` | `822.5 MB` | `llama.cpp` | Speculative draft head; needs ~0.8GB extra |

That puts 8GB desktop GPUs in an awkward spot. An RTX 3060 8GB or RTX 4060 8GB only has `8,192 MiB` of VRAM. `Q4_K_M` alone is `8.49 GB` before CUDA overhead, the `822.5 MB` DSpark draft head, or compute buffers. Force `-ngl 99` and you either OOM immediately or spill layers back to system RAM over PCIe.

Mobile works differently. An iPhone 18 Pro Max hits `30 tokens/s` under ~`3 GB` RAM thanks to `LES 1.0`, native prefetch-routing training, and `llama.cpp-omni`'s LCO on-demand paging, which boosts expert-prefetch accuracy by about `11%`. Standard desktop `llama.cpp` does not use that flash-paging path.

At minimum, you want a `12GB` VRAM card or `16GB` unified-memory host. On an RTX 3060 12GB or RTX 4070, `8.49 GB` weights plus `822.5 MB` DSpark and `32K` `Q8_0` KV cache sit just over `10 GB`, comfortably inside VRAM.

---

## 3. Where the Benchmarks Shine and Where They Slip

The `README-cn.md` SVG packs 36 benchmarks into one chart. Most shares only crop the top math and agent scores. Both the wins and the weak spots sit in the same table:

| Benchmark | MiniCPM5-15B-A2.5B | Qwen3.6-35B-A3B | Qwen3.5-35B-A3B | Gemma-4-26B-A4B-it |
| :--- | :--- | :--- | :--- | :--- |
| 36-Benchmark Avg | `64.4` | `59.9` | `58.7` | `55.1` |
| `AIME 2025` / `2026` | `97.3` / `95.8` | `92.3` / `89.2` | `91.9` / `91.7` | `88.3` / `87.5` |
| `IMO-ProofBench` | `64.1` | `28.0` | `30.7` | `19.5` |
| `LiveCodeBench v6` | `82.1` | `73.0` | `74.5` | `76.0` |
| `SWE-Bench Verified` | `68.4` | `67.8` | `66.4` | `58.4` |
| `SWE-Bench Pro Verified` | `52.2` | `47.3` | `41.7` | `20.9` |
| `τ³-Bench Telecom` | `96.9` | `97.4` | `84.0` | `39.5` |
| `LongBench v2 128K` | `51.1` | `59.4` | `60.6` | `58.5` |
| `MultiChallenge` | `53.5` | `56.1` | `59.4` | `58.8` |
| `IFBench` | `64.3` | `66.7` | `73.0` | `83.7` |
| `NL2Repo` | `27.3` | `29.2` | `25.9` | `22.2` |

Competition proofs and code patches are genuinely strong. `IMO-ProofBench` hits `64.1`, more than double `Qwen3.6-35B-A3B`'s `28.0` and `Qwen3.5-35B-A3B`'s `30.7`; `SWE-Bench Pro Verified` reaches `52.2`. OpenBMB ran JustRL-II long-horizon RL and distilled 22 expert teachers via multi-teacher on-policy distillation, lifting agent scores by `7.85` points over the SFT baseline.

Yet long context and strict instruction following trail visibly. Despite supporting `524K`, `LongBench v2 128K` scores only `51.1`, while both `Qwen` models clear `59`. Why the gap? `IFBench` also sits at `64.3` — nearly 20 points behind `Gemma-4-26B-A4B-it` at `83.7` — and `MultiChallenge` trails both 35B MoEs.

2.5B active parameters really do save compute. The trade-off is just as real: `51.1` on `LongBench 128K` means throwing 150k-token financial filings or strict nested JSON schemas at it will break faster than on larger models.

Browsing `r/LocalLLaMA` turns up plenty of rough edges too. One user testing chess reasoning watched it spin endlessly in thinking blocks; folks wiring up JSON tool calls hit gibberish once schemas got moderately complex. Is there localized benchmark overfitting? Some commenters suspect so — I cannot verify that claim. Still, run ten rounds on your own business prompts before trusting it in a pipeline.

---

## 4. `b12847` Deployment Snags

First check your binary version: the model card requires `llama.cpp b12847` or newer, or `minicpm5_moe` fails immediately on load.

Here is the `12GB`-VRAM launch command with `Q4_K_M` and DSpark, bound to `127.0.0.1` so unauthenticated ports never leak onto the LAN:

```bash
# Download Q4_K_M weights and DSpark draft model
hf download openbmb/MiniCPM5-15B-A2.5B-GGUF MiniCPM5-15B-A2.5B-Q4_K_M.gguf --local-dir ./minicpm5
hf download openbmb/MiniCPM5-15B-A2.5B-DSpark-GGUF MiniCPM5-15B-A2.5B-DSpark.gguf --local-dir ./minicpm5

# Start llama-server on b12847+ with DSpark
./build/bin/llama-server \
  -m ./minicpm5/MiniCPM5-15B-A2.5B-Q4_K_M.gguf \
  -md ./minicpm5/MiniCPM5-15B-A2.5B-DSpark.gguf \
  -a MiniCPM5-15B-A2.5B \
  --spec-type draft-dspark \
  --spec-draft-n-max 2 \
  --spec-draft-p-min 0 \
  --n-gpu-layers-draft 99 \
  -ngl 99 -fa on -ctk q8_0 -ctv q8_0 \
  --min-p 0 -c 16384 --jinja \
  --host 127.0.0.1 --port 8080
```

Three settings trip people up right away.

Start with `--min-p 0` — do not skip it. `llama.cpp` defaults `min_p=0.05`, which turns `MiniCPM5` thinking chains and tool calls into repetition loops. The official docs explicitly tell you to disable it.

Over on DSpark, do not copy `--spec-draft-n-max 7`. The docs list `7` as the ceiling, then add right below: on quantized weights like `Q4_K_M`, draft acceptance drops. Setting `2` actually runs faster.

Also never mix thinking and non-thinking sampling parameters. Thinking mode uses `1.0 / 0.95 / 0.0`, adding `repetition_penalty 1.05` if loops appear; non-thinking mode switches to `0.7 / 0.80 / 20` plus `presence_penalty 1.5`. Run long derivations with non-thinking settings and output dries up fast.

---

## 5. What Hardware Fits and What to Skip

If you have a 12GB–16GB desktop GPU or a 16GB–24GB unified-memory Mac, this model is worth trying for single-file refactors, shell generation, and medium scripts. `2.5B` active plus DSpark feels noticeably snappier than 30B MoEs.

If you are stuck on an older 8GB card, skip the hybrid-offload slowdown. And if your daily workload is 150k-token audit docs or strict nested JSON extraction, `51.1` on `LongBench v2 128K` tells you everything — move straight to `Qwen3.5-35B-A3B` or a cloud API instead.

---

When running local coding assistants, what blocks you more often: running out of VRAM, or watching instruction adherence fall apart past 10k tokens?

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/minicpm5-15b-a2-5b-local-moe-12gb-vram-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

