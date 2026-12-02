---
title: "Swapping Just 168 Attention Tensors in GGUF: Caveling-2-Mini-GSQ-RCO 9.28GB Consumer Card Audit"
description: "Auditing jimbothigpen's binary splice script grafting 168 Caveling-2-Mini attention tensors into GSQ-RCO GGUFs, checking Hacker News pushback on reasoning-trimming, and calculating 12GB VRAM and 16GB iGPU limits for llama.cpp."
pubDate: 2026-12-02
author: "Xiaoke · FreeAI Dog Core Dev"
category: "Hands-On Advanced"
tags: ["Caveling-2-Mini", "Inkling-2-Mini", "GSQ-RCO", "GGUF", "llamacpp", "Quantization Graft", "Edge Deployment"]
featured: false
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/caveling-2-mini-gsq-rco-gguf-surgical-graft-llamacpp-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


# Swapping Just 168 Attention Tensors in GGUF: Caveling-2-Mini-GSQ-RCO 9.28GB Consumer Card Audit

While browsing Hugging Face this morning, I ran across an unusually pragmatic community repo: `jimbothigpen/Inkling-2-Mini-Caveling-GSQ-RCO-GGUF`.

Instead of renting H100 nodes to re-run calibration and quantization on a 26B model from scratch, the maintainer wrote a sub-300-line Python script, `graft_gsq_rco.py`. The trick is blunt. Extract only the 168 BF16 attention tensors modified in Caveman's newly released fine-tune. Then splice them straight into ISTA-DASLab's GSQ-RCO quantized shell at the binary level.

That sounded almost too clever. Does it actually hold together?

I checked the script source, the upstream `config.json`, the benchmark breakdowns, and the pushback under Hacker News thread `#50721160`. The binary splicing technique is clean. It squeezes a 26B looped MoE down between 8.63 GiB and 10.83 GiB. Still, Caveman's headline claim of 100.5% accuracy retention at 2.12x speed requires serious caveats when translated to consumer hardware costs.

---

## 1. What Hacker News Actually Argued About

First, trace the lineage. `Inkling-2-Mini` is the base checkpoint. `Caveling-2-Mini` is the post-trained version built to curb long reasoning chains.

Opening `config.json` makes the underlying topology clear. Physical weights span 24 layers, paired with 24 attention heads, 8 KV heads, and `head_dim` 128. The MoE block routes across 128 experts with 8 active per token. What defines the runtime profile sits inside `loop_config`: `core_start` at 6, `core_end` at 18, and `num_passes` at 3.

Those 12 middle layers from 6 through 17 run three consecutive loops on every generated token. Twenty-four layers in memory emulate 48 forward compute blocks.

Looped reasoning models share an annoying habit: overthinking inside `<think>`. Caveman's blog shows a straightforward column-counting Python prompt under `xhigh` effort, `temperature 1.0`, and identical seeds. Base Inkling doubted its own example trace repeatedly and drafted the entire solution twice in thought tags, burning 778 reasoning tokens. Caveling planned it in 48 tokens, cutting thought output by 93.8%.

Caveman then published broader benchmark numbers: across nine text suites at `xhigh` effort with `n=3,935`, accuracy sits at 100.5% while reasoning tokens drop 43.1%. On back-to-back 2D-to-3D single-file HTML games, wall time shrank from 41.3 minutes down to 19.5 minutes.

Seeing comparisons run specifically at `xhigh` mode made me pause and re-read twice. Was that cherry-picking the noisiest setting?

Commenters on HN `#50721160` jumped on that exact point. Why pit a concise fine-tune against base Inkling locked to `xhigh` overthinking mode instead of testing against base Inkling at `medium` or `low` reasoning effort? Averaging regressions on individual tasks into a noisy 100.5% headline didn't convince skeptics either, and one commenter noted that the unquantized 20GB base weights already felt terse in daily use.

So why bother grafting GGUFs for Caveling at all?

Check the **2,048-token ceiling table** in `jimbothigpen`'s repository and the motivation turns practical. Nobody running local weights on a 12GB GPU lets a quick coding query ramble for ten thousand thinking tokens. With `llama-server` pinned to `--jinja`, `reasoning_effort=0.9`, `temp=0.6`, and a hard `2048`-token cap:

| Benchmark Sample | Upstream Donor `IQ3_S` | Grafted `IQ3_S-attnQ8_0` | Key Driver |
| :--- | :--- | :--- | :--- |
| `gsm8k` 100 items | 88.0% acc / 8 truncated / 585.8 avg tok | **93.0%** / 2 truncated / 392.2 avg tok | 37.2% fewer `<think>` chars |
| `MMLU-Pro` 100 items | 57.0% acc / 38 truncated / 1,169.3 avg tok | **65.0%** / 27 truncated / 948.7 avg tok | 11 fewer unfinished answers |

Base Inkling ran out of tokens mid-thought on 38 out of 100 MMLU-Pro questions without printing a final answer. Caveling cut truncations down to 27. On an iGPU pushing a dozen tokens per second, finishing answers reliably inside tight token budgets matters more than theoretical peak reasoning.

---

## 2. Inside `graft_gsq_rco.py`: How Binary Splicing Works

More interesting than the benchmark debate is the tensor audit revealed by the Python script.

Cryptographic tensor comparison against base `Inkling-2-Mini` shows that **1,076 out of 1,298** safetensors weights remain byte-for-byte identical. All 128 MoE experts, routers, embeddings, vision `mmproj` layers, and DSpark speculative heads were untouched. Changes live solely in **168 BF16 attention projection tensors** across all 24 layers -- seven per layer:

```python
ATTN_MAP = {
    "attn_q.weight": "attn.wq_du.weight",
    "attn_k.weight": "attn.wk_dv.weight",
    "attn_v.weight": "attn.wv_dv.weight",
    "attn_output.weight": "attn.wo_ud.weight",
    "attn_gate.weight": "attn.gate_attn.weight",
    "attn_rel.weight": "attn.wr_du.weight",
    "attn_sink_proj.weight": "attn.attn_sink_proj.weight",
}
BF16_KEEP = {"attn_rel.weight", "attn_sink_proj.weight"}
```

That explains the entire assembly script. Taking ISTA-DASLab's GSQ-RCO GGUF as a structural donor, `graft_gsq_rco.py` routes all 704 target GGUF tensors down three paths:

1. **536 base tensors copied verbatim**: After scanning past the KV header, 48 ultra-low-bit MoE expert tensors copy byte-for-byte in 16 MB chunks. Only `general.name` gets patched in little-endian binary via `patch_general_name_in_kv`, leaving the other 65 metadata fields intact.
2. **120 main attention tensors upgraded back to `Q8_0`**: Upstream donors originally compressed attention weights down into `Q4_K` or `Q5_K` to shave size. Instead of keeping lower-bit attention, the graft pulls Caveling BF16 weights into `float32` and runs `gguf.quants.quantize` to store them in `Q8_0`. An optional `--abliterate-mode nokeep` flag can apply FP32 row-L2 abliteration before quantizing.
3. **48 relative and sink attention tensors kept in `BF16`**: `attn_rel` and `attn_sink_proj` go straight in at native 16-bit precision.

Measured with `llama-perplexity` over 24 chunks totaling 12,288 tokens under Vulkan FP16 against the unpacked 48.63 GiB BF16 reference:

| GGUF Tier | Disk Footprint | WikiText-2 PPL | Mean KLD vs Native BF16 | Delta vs Donor | Fit Guidance |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Reference `UD-IQ4_XS` | `14.64 GiB` | `7.3739` | `0.005291` | Baseline ref | Too tight for 16GB context |
| Donor GSQ-RCO `IQ3_S` | `10.63 GiB` | `7.5490` | `0.042648` | — | Longer verbose reasoning |
| Grafted `IQ3_S-attnQ8_0` | **`10.83 GiB`** | `7.5612` | **`0.041627`** | `+0.21 GB` | Default pick for 16GB rigs |
| Grafted `IQ3_XXS-attnQ8_0` | `10.11 GiB` | `7.6221` | `0.056581` | `+0.26 GB` | Tighter KV headroom trade-off |
| Grafted `Q2_K_XL-attnQ8_0` | `9.37 GiB` | `7.8074` | `0.087093` | `+0.28 GB` | Safer text-only 12GB sweet spot |
| Grafted `IQ2_S-attnQ8_0` | **`8.63 GiB`** | `8.1561` | `0.129480` | `+0.30 GB` | Maximum shrink at ~9.28 GB |

Look closely at the KLD column. Spending two or three hundred extra megabytes drops KL divergence below the upstream ISTA-DASLab donors across **every single tier**. How? Upstream shaved attention precision down to `Q4_K` and left that distortion baked in; pulling those 120 tensors back up to `Q8_0` simply patched the donor's own shortcut in 30 seconds.

---

## 3. Pulling, Launching, and Two Guaranteed Traps

Hold off before pasting the official launch example straight into your shell. Inspecting the script and `Usage` section exposes two easy failures.

First is stale engine and Python tooling. These GGUFs require recent upstream `Inkling2Loop` architecture registration plus `GGML_TYPE_Q2_0`. Older `llama.cpp` binaries abort immediately with unknown model architecture errors. The graft script hits the exact same mismatch: stock `pip install gguf` wheels often lack `Q2_0`, so point `GGUF_PY_DIR` directly at a fresh `llama.cpp/gguf-py` checkout.

Second is sampling temperature. Many engineers default to `--temp 0` for deterministic code tests, which breaks here. In `jimbothigpen`'s `Recommended Sampling Parameters` section, the maintainer explicitly marks `Avoid --temp 0` because strict greedy decoding pushes the 6-to-17 looped layers into repetitive reasoning loops, spitting the same lines endlessly. Pin `--temp 0.6` with `--top-p 1.0 --top-k 0 --min-p 0.0 --repeat-penalty 1.0` for coding, or switch to `1.0` for general chat.

Here is the verified download, checksum, and startup sequence:

```bash
hf download jimbothigpen/Inkling-2-Mini-Caveling-GSQ-RCO-GGUF \
  Inkling-2-Mini-Caveling-GSQ-RCO-IQ3_S-attnQ8_0.gguf \
  mmproj-Inkling-2-Mini-Q8_0.gguf \
  dspark-Inkling-2-Mini-Q8_0.gguf \
  SHA256SUMS.txt \
  --local-dir ./caveling-2-mini-gguf

cd ./caveling-2-mini-gguf && grep "IQ3_S-attnQ8_0" SHA256SUMS.txt | shasum -a 256 -c -

llama-server \
  -m ./Inkling-2-Mini-Caveling-GSQ-RCO-IQ3_S-attnQ8_0.gguf \
  --mmproj ./mmproj-Inkling-2-Mini-Q8_0.gguf \
  --spec-draft-model ./dspark-Inkling-2-Mini-Q8_0.gguf \
  --spec-type draft-dspark \
  --spec-draft-n-max 2 \
  -ngl 99 -fa on -ctk q8_0 -ctv q8_0 \
  -c 32768 --jinja \
  --temp 0.6 --top-p 1.0 --top-k 0 --min-p 0.0 --repeat-penalty 1.0 \
  --host 127.0.0.1 --port 8080
```

Notice I changed `--host 0.0.0.0` from the upstream README down to `127.0.0.1`. Exposing an unauthenticated inference endpoint without access control lists on public coffee-shop Wi-Fi or shared office LANs allows any local scanner or untrusted background script on your host to drain GPU cycles or probe context via prompt injection. Keep it bound to loopback until wrapped behind a reverse proxy.

---

## 4. Real Headroom on 12GB Cards and 16GB Unified Memory

You probably noticed I cut `-c 131072` down to `-c 32768`. Checking `config.json` explains why.

Out of 24 physical layers, 20 are local sliding-window layers listed under `local_layer_ids` with `sliding_window_size` capped at 1024, meaning their KV memory plateaus quickly. Long-context memory concentrates in just 4 global layers -- indices 5, 11, 17, and 23 -- with layer 11 sitting inside the 3x loop. With 8 KV heads at 128 dimensions, a global layer uses 4,096 bytes per token in FP16, dropping to around `2.1 KB` under `q8_0`.

Across six effective global steps, a `32K` context adds roughly 400 MB plus scratch overhead. Crank it all the way to `131K` alongside local window buffers and Vulkan/CUDA runtime allocations, and dynamic overhead climbs into `1.8 GB` to `2.5 GB`.

At that point, 12GB and 16GB setups split cleanly based on whether weights actually fit.

On a 12GB RTX 3060 or RTX 4070, forcing the `10.83 GiB` `IQ3_S` weights together with `0.33 GiB` vision projection and `0.48 GiB` draft model will OOM or silently spill layers to system RAM. Keep `-ngl 99` completely inside 12GB VRAM by sticking to text-only `8.63 GiB` `IQ2_S` or `9.37 GiB` `Q2_K_XL`.

Machines with 16GB unified memory or Apple Silicon fit `IQ3_S-attnQ8_0` cleanly, though `Honest note on attnQ8_0 & DSpark n=2` beneath the repository's `Performance Benchmarks` table flags two sobering trade-offs:

First, **upgrading attention to `Q8_0` slows raw token generation**. On an AMD Radeon 890M iGPU, donor `IQ3_S` hits `17.44 t/s` in `tg128`, whereas the grafted model dips to `16.31 t/s`. Every output token passes through layers 6..17 three times, so doubling attention size multiplies memory-bus traffic across all three loops. Wall time shrinks because fewer thoughts get generated, not because cursor speed got faster.

Second, **drop DSpark speculative decoding on bandwidth-bound iGPUs**. On the same 890M setup, non-speculative decoding delivers `15.59 t/s`, while enabling the `0.48 GiB` draft model drops throughput to `15.01 t/s` at a `55.52%` acceptance rate. Draft verification competes directly for unified memory bandwidth. Unless you run rigid JSON/code schemas pushing 70% acceptance or sit on a compute-rich discrete card, remove every `--spec-*` flag for prose and normal chat.

---

## 5. A 30-Second Trick for Custom 10GB MoE LoRAs

One unexpected bonus fell out of reading `graft_gsq_rco.py`.

Because altering those 168 BF16 attention tensors alone reshapes model behavior, any Unsloth or PEFT domain LoRA trained strictly on the seven `attn` projections lets you merge back into BF16 and run `graft_gsq_rco.py` in 30 seconds -- skipping multi-hour GSQ-RCO quantization runs entirely. Keep one guard up: if your training script accidentally targets MoE expert layers `w1` through `w3`, the splice script copies the 536 base tensors verbatim and silently throws those expert edits away.

Here is the blunt hardware verdict.

For 16GB machines: pull `IQ3_S-attnQ8_0`, run `q8_0` KV cache, and strip `--spec-*` -- losing `0.58 t/s` at `55.52%` acceptance on 890M just wastes memory bandwidth.

For 12GB GPUs: forget `IQ3_S`. With buffers accounted for, `-ngl 99` risks spilling ugly fallback pages to host RAM; try `Q2_K_XL` first or drop to `IQ2_S` if vision or longer context is required. Once perplexity degradation approaches `8.15`, stop forcing complex cross-language reasoning locally and move urgent deadlines to cloud APIs.

If you only had a single 12GB card on your desk, would you strip vision and DSpark just to keep `IQ3_S` under an 8K window, or drop straight to `IQ2_S` for comfortable 32K headroom?

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/caveling-2-mini-gsq-rco-gguf-surgical-graft-llamacpp-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

