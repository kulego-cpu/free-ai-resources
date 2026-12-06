---
title: 'Running a 27B Agent in 5.93 GB: Ternary-Bonsai-2.5-27B-GGUF Packing Traps, b11556 Garbage Output, and the -np 1 VRAM Cliff'
description: 'Compressed from Qwen3.8-27B to 1.76 bpw at 5.93 GB, Ternary-Bonsai-2.5-27B-GGUF hits 90.5 on AppWorld and 75.6 on SWE-bench Verified. We check HF file sizes, the llama.cpp b11556 Hadamard requirement, and kotyKD RTX 3080 10 GB VRAM notes.'
pubDate: 2026-12-06
category: 'guide'
tags:
  - 'Ternary-Bonsai'
  - 'Ternary Quantization'
  - 'GGUF'
  - 'llama.cpp'
  - 'On-Device Agent'
author: 'Xiaoke'
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/ternary-bonsai-2-5-27b-gguf-agent-local-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


5.93 GB.

The FP16 checkpoint weighs 53.8 GB. Shrunk roughly ninefold, it still holds `75.6` on `SWE-bench Verified` according to Prism ML's model card.

`prism-ml/Ternary-Bonsai-2.5-27B-GGUF` has been sitting on Hugging Face trending for days. Download counts? That endpoint double-counts heavily, so I rarely quote exact numbers. Built on `Qwen3.8-27B` hybrid attention at `1.76 bpw`, it averages `77.2` across five tool-calling benchmarks versus `77.7` for FP16. A 0.5-point gap — within seed jitter, I would not claim it is anything more than noise.

I have not pulled all eight GGUFs down to benchmark every GPU locally. Every file size, fork boundary, and benchmark below comes from the HF file-tree API, `README.md`, `PrismML-Eng/Bonsai-demo`, and `kotyKD`'s thread in `discussions/1`. For anyone on an `8 GB` to `12 GB` GPU, the real tripwire is not the ternary math. It is three look-alike suffixes in the repo: `PTQ1_0`, `PQ2_0`, and `Q2_0`.

---

## Three Suffixes, Two Kernels — Pick Wrong and You Get Silent Garbage

Looking through the Hugging Face tree, this single 27B release ships six main weights plus two vision projectors. Their sizes sit close together, while their runtime rules split sharply:

| Suffix | HF File Size | Target Runtime | Hard Requirement |
| :--- | :--- | :--- | :--- |
| `PTQ1_0` | 5.99 GB / 5.58 GiB | PrismML `llama.cpp` fork | Fastest CUDA decode; upstream PRs `#29672` and `#29676` under review |
| `PQ2_0` | 7.25 GB / 6.76 GiB | PrismML `llama.cpp` fork | Benchmarked Apple Metal target; not in upstream |
| `Q2_0` | 7.67 GB / 7.15 GiB | Upstream stock `llama.cpp` | Requires `b11556` or newer |
| `*-mtp.gguf` | ~0.24 GB larger | Matching backend + draft head | Bundles multi-token prediction head |
| `mmproj-Q8_0` | 0.63 GB / 0.59 GiB | Multimodal vision projector | Skip for text-only setups |

The nastiest trap sits on `Q2_0`. Per the model card warning, stock `llama.cpp` only added the Fast Walsh-Hadamard runtime in `b11556` via PR `#29600`. Do older builds throw an error on load? No. They load `Q2_0` silently and emit pure garbage — it looks like inference is running, yet every token is junk.

Check `llama-cli --version` before trusting any bundled desktop app. For NVIDIA cards wanting the smallest `5.99 GB` `PTQ1_0` file, stock `llama.cpp` rejects the tensor type outright; grab a release from `PrismML-Eng/llama.cpp` or build with `cmake`.

```bash
llama-cli -hf prism-ml/Ternary-Bonsai-2.5-27B-GGUF:Q2_0 \
  -ngl 99 -fa on -c 32768 \
  --temp 1.0 --top-p 0.95 --top-k 20 --min-p 0 \
  -p "Explain quantum computing in simple terms." -n 16384
```

Do not drop two flags here: `--min-p 0` overrides `llama.cpp`'s `0.05` default, and `-n 16384` leaves room for `xhigh` reasoning effort. `low` reasoning effort is disabled. Setting `-n 256` cuts generation mid-thought before an answer appears.

---

## Why a 6 GB File Overflows a 10 GB GPU

With a `5.99 GB` file, a `10 GB` GPU should have plenty of headroom — or so you would assume.

In `discussions/1` under "KV Cache Tip", HF user `kotyKD` hit a wall on an RTX 3080 10 GB. I do not have a 3080 on hand to reproduce it on 4090, so treat this as reported behavior confirmed in that thread. In automatic mode, `llama-server` allocates 4 parallel request slots sharing a unified KV cache. Combined with desktop display usage, total GPU memory climbed to roughly `9.5 GB`, right on the spill edge.

For single-user local serving, pin slots to 1:

```bash
./build/bin/llama-server \
  -m Ternary-Bonsai-2.5-27B-PTQ1_0.gguf \
  -ngl 99 -fa on -c 32768 -np 1 --min-p 0 --port 8080
```

Per `kotyKD`'s follow-up in the same thread, adding `-np 1` brought total VRAM down to about `7.8 GB`. On an `8 GB` card pushing 32K context, `-np 1` alone may still be tight — trim `-c` when needed.

---

## 1.76 bpw vs Conventional 2-Bit GGUFs

Every figure in the table below is transcribed from Prism ML's whitepaper table on the model card — I cannot re-run all seven configurations on one machine, and both `GSQ-RCO` and `Unsloth UD-IQ2_XS` scores come from that same `xhigh` thinking evaluation. Treat them as reference numbers under official settings rather than local guarantees:

| Benchmark | Qwen3.8 FP16 | GSQ-RCO IQ3_XXS | GSQ-RCO IQ2_XS | Unsloth UD-IQ2_XS | Bonsai 2 27B | Bonsai 2.5 27B |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| File Size GB | 53.8 | 10.1 | 8.4 | 7.6 | 5.93 | 5.93 |
| Bits/weight | 16.0 | 3.00 | 2.50 | 2.27 | 1.76 | 1.76 |
| Tool-Call Avg 5 | 77.7 | 75.3 | 65.6 | 75.3 | 67.0 | 77.2 |
| AppWorld | 93.2 | 86.1 | 46.5 | 89.6 | 51.2 | 90.5 |
| SWE-bench Verified | 80.6 | 73.2 | 74.4 | 71.8 | 60.8 | 75.6 |
| Terminal-Bench 2.1 | 70.8 | 66.3 | 53.4 | 53.9 | 52.8 | 60.1 |
| DeepSWE | 30.1 | 27.0 | 17.7 | 17.7 | 0.0 | 27.0 |

The standout failure belongs to `GSQ-RCO IQ2_XS`: 1.4x larger than Bonsai 2.5, scoring `79.5` on `τ²-Bench`, yet collapsing to `46.5` on `AppWorld`. In roughly one out of five tasks, it writes an entire script guessing API calls and marks the task done before seeing output.

Bonsai 2.5 lifts `AppWorld` from `51.2` to `90.5` and `DeepSWE` from `0.0` to `27.0`. Weaknesses remain visible: `BFCL v4` drops `3.6` points behind FP16 at `67.2`, and `Terminal-Bench 2.1` at `60.1` still trails the 1.7x-larger `IQ3_XXS` at `66.3`. General capability across 16 benchmarks averages `82.1` versus `84.3` for FP16.

---

## Choosing Between Mac and NVIDIA Setups

Per the repo's measured tables:

- **NVIDIA GPUs**: Grab `Ternary-Bonsai-2.5-27B-PTQ1_0-mtp.gguf` with `PrismML-Eng/llama.cpp`. MTP speculation yields `1.5 - 1.8x` faster decode, hitting roughly `300 tok/s` on H200/B200 and over `280 tok/s` on RTX 5090.
- **Apple Silicon Macs**: Pick `PQ2_0` on `PrismML-Eng/llama.cpp` Metal rather than the MLX export `Ternary-Bonsai-2.5-27B-mlx-2bit`. On an M5 Pro, MLX measured `348 tok/s` prefill and `21.7 tok/s` decode versus `416 tok/s` and `30.2 tok/s` on `llama.cpp` Metal. MTP is currently flat on M4 Pro.
- **Zero-fork setups**: Pull `Q2_0` on stock `llama.cpp` `b11556+`. H200 decode drops from `150 tok/s` to `109 tok/s`, which is still fine if you want zero custom builds.

Want fast short replies? Switch reasoning effort from `xhigh` to `medium` instead of waiting ten seconds of `<think>` output for a two-line answer.

This post only audited the HF file tree, Prism ML docs, and `kotyKD`'s thread — I did not run `PQ2_0` on an M5 Pro or RTX 5090 myself. If your card yields different numbers, feel free to call it out.

---

### References

1. HF Model Card & File Tree: `https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF`
2. Official Demo & Scripts: `https://github.com/PrismML-Eng/Bonsai-demo`

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/ternary-bonsai-2-5-27b-gguf-agent-local-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

