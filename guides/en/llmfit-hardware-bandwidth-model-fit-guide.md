---
title: "llmfit turns \"which models run on this machine\" into one command: a 24702-entry catalog and estimates that show their work"
description: "In local model selection the slowest step is rarely the download. It is judging whether the machine in front of you can hold the thing. llmfit estimates from memory bandwidth and hands over the 21.6MB compile-time embedded catalog plus the assumptions behind each number. I cloned the repo and read the core layout, how-it-works, the platform support table and the CHANGELOG. What the 0.55 efficiency factor absorbs, which backend constants it falls back to, and the trap where --ram also rewrites VRAM on Apple Silicon are all below."
pubDate: 2027-01-02
category: "工程拆解"
tags: ["llmfit","Local-LLM","Hardware-Detection","Consumer-Hardware","Rust","GGUF"]
author: "Admin"
lang: en
featured: false
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/llmfit-hardware-bandwidth-model-fit-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


<img src="https://img.freeaidog.com/images/blog/llmfit-hardware-simulation.webp" alt="llmfit hardware simulation panel, a locally re-encoded copy of the image at line 151 of docs/tui.md in the repository" />

Running models locally, the step that eats time is rarely downloading weights. It is the self-doubt before you start. 14B on 8GB of VRAM means starting over eight times out of ten. Stretch the window and you get OOM. Most people solve it by reading threads, memorising one line about 7B fitting in 8GB, installing, and then watching it fall over.

AlexsJones/llmfit takes another road. It does not guess. It computes from memory bandwidth. Rarer still, it spreads the assumptions behind every number on the table too. I cloned the repo and read it through. This post contains only what I could dig out of the files.

## What sits in the repo

Start with the layout. The Rust workspace has five members. core, tui, desktop, web, python, each its own directory. docs lines up alongside: how-it-works, cli, tui, benchmarking, cluster, providers, platform-support, json-output, custom-models. The version lives in version.txt. 1.1.28. The CHANGELOG gives a date, 2026-12-27.

The asset that actually takes space is this file: `llmfit-core/data/hf_models.json`. I counted. 24,702 model records, 22,596,406 bytes. The fields laid out look like this:

```text
architecture, context_length, format, head_dim, hidden_size,
num_hidden_layers, num_attention_heads, moe_intermediate_size,
shared_expert_intermediate_size, quantization, min_ram_gb,
min_vram_gb, license, hf_downloads, hf_likes, _discovered
```

The data comes from the HuggingFace API. It gets embedded at compile time. Why does it still work offline? Because the 24,702 records, their quantisation rungs, context lengths and licences are all baked into the executable. The price is a rebuild on every release and a fatter repository. What you buy back is an unplugged machine producing the same verdict. Is the model you just spotted in those 24,702? If not, docs/custom-models.md offers two routes, one without a rebuild, one into the built-in catalog.

## How the math works

It nails one thing down first: token generation is bound by memory bandwidth. Every token means reading the weights once, completely. So the estimate runs on this formula:

```text
(bandwidth_GB_s / model_size_GB) × efficiency_factor
```

The efficiency factor defaults to 0.55. The docs say that number already absorbs kernel overhead, KV cache reads and memory controller effects. Want to change it? Press A in the TUI to open Advanced Configuration. You may. You also own the consequences.

The bandwidth table covers roughly 80 cards. NVIDIA consumer and datacentre, AMD RDNA and CDNA, Apple Silicon. Resolution order is fixed in three steps: your explicit `gpu_bandwidth_gbps_override` first, then the GPU name table, and if both are empty it falls back to per-backend constants.

| Backend | Speed constant |
|---|---:|
| NPU Ascend | 390 |
| CUDA | 220 |
| ROCm | 180 |
| Metal | 160 |
| Vulkan | 150 |
| SYCL | 100 |
| CPU ARM | 90 |
| CPU x86 | 70 |

What earns Ascend the spot above CUDA? 390 against 220, and the docs give no reason. I sat on that line for a while. The only reading left is that it is an empirical value sedimented from community measurements. CPU x86 sits at 70. Cards whose model name cannot be resolved use these constants, so treat the output as an order of magnitude.

The Asahi Linux passage reads like something someone actually fell into. The same Apple GPU through Mesa's Vulkan is clearly slower on the larger chips. So there it takes the Vulkan constant, or the chip bandwidth estimate, whichever is lower. Marketing pages do not contain sentences like that.

## It does not multiply parameter counts

Parameter count does not convert directly into VRAM. It walks the quantisation ladder from Q8_0 down to Q2_K and picks the highest rung your memory can hold. If nothing fits at full context, it retries at half context.

MoE gets its own arithmetic. Mixtral 8x7B carries 46.7B total parameters, activating about 12.9B per token. The requirement drops from 23.9GB to roughly 6.6GB. The condition is that expert weights can be offloaded. Cluster planning for GLM-5.x now sizes KV through the MLA structure instead, landed in 1.1.28, tracked in issue #1470.

Scoring splits into four dimensions, each 0 to 100: quality, speed, memory fit, context capability. The sweet spot for fit is written as 50% to 80% of available memory. Weights drift with the use case. Chat pushes speed to 0.35, Reasoning pushes quality to 0.55. Anything unrunnable is pushed to the bottom of the list.

## It hands the assumptions over

<img src="https://img.freeaidog.com/images/blog/llmfit-live-benchmark.webp" alt="The Benchmark this model screen running llama.cpp for real, a locally re-encoded copy of the image at line 59 of docs/benchmarking.md" />

I skimmed the recommendation list. What made me write this was a different promise: every estimate carries its own inputs. The README is direct about it, `llmfit info` tells you what a number assumes and how to verify it on your own machine. Whether bandwidth came from an override, the name table or a backend constant is read back in `estimate_basis.gpu_bandwidth_gbps`. That is the field to check. Anyone can reconcile it.

At first I suspected the bandwidth model was optimistically wrong. I put that doubt down after finding the calibration sources: Apple Silicon against llama.cpp public discussion 4167, NVIDIA T4 against 4225, plus community measurements.

The sentence right after that one is the most useful for anyone who has never run a benchmark. The docs state it plainly: setting an override exists so you can reproduce somebody else's number on hardware you do not own. That hits exactly our sore spot. Someone reports tok/s, you have no matching card, and before this you could only choose to believe or doubt. Now you substitute their bandwidth and weight size into the same formula and watch how the number lands.

## Use it as an abacus for a target machine

The CLI override section lists the legitimate cases. `nvidia-smi` is broken. A virtual machine. GPU passthrough. When detection fails, override. Another case: you are evaluating a machine that is not yours at all.

```bash
# simulate the target machine
llmfit --memory=24G --ram=64G --cpu-cores=8 fit
llmfit --memory=24G --ram=64G system --json

# reserve headroom instead of hardcoding sizes
llmfit --memory-percent 90 recommend

# score against a built-in profile, i.e. someone else's machine
llmfit hardware list
llmfit --profile nvidia-rtx-4090 fit

# the everyday set
llmfit recommend --json
llmfit info <model>
llmfit storage
llmfit plan
llmfit doctor
```

Two traps hide in the footnotes. On Apple Silicon `--ram` also rewrites VRAM. Unified memory is one pool to begin with. To move VRAM alone you must use `--memory`. The nastier one: when no GPU is detected, `--memory` fabricates a synthetic GPU entry, so a pure CPU machine ends up holding a conclusion that looks like GPU inference. Without these two in the docs, people file them under sorcery.

Accepted suffixes are G, GB, GiB, M, MB, MiB, T, TB, TiB, case-insensitive. The built-in profiles live under `llmfit-core/data/hardware/`: apple-m3-max-128gb, nvidia-rtx-4090, ryzen-ai-max-plus-395. Unified memory flags, bandwidth and FP16 throughput sit in their own JSON files.

## Installation and supply chain

```bash
# macOS and Linux, tap installs the prebuilt binary
brew install AlexsJones/llmfit/llmfit
# the homebrew-core formula builds from source on macOS versions with no bottle
brew install llmfit
# Windows
winget install --exact --id AlexsJones.llmfit
scoop install llmfit
# MacPorts
port install llmfit
# script install lands in /usr/local/bin, or ~/.local/bin without sudo
curl -fsSL https://llmfit.axjns.dev/install.sh | sh
# Python side
uv tool install -U llmfit
# TUI in a container
docker run -it --rm ghcr.io/alexsjones/llmfit --tui
```

Two details in install.sh earn credit. It reads the latest tag through the releases/latest redirect, and the comment says outright that this avoids GitHub's API rate limits. After downloading it fetches the checksum file and verifies, and a mismatch reports that the download may be corrupted or tampered with, then exits. The licence is MIT. It is published on crates.io.

Windows binaries go through SignPath's Authenticode. The pipeline attaches Windows assets only after sign-windows finishes three things. Signed. Repackaged. Checksums recomputed. What happens if signing is skipped or fails? The zips, plus the PyPI Windows wheels built from them, are held back and never published. It also writes down the unflattering part: releases before v1.1.19 could ship an unsigned Windows artifact, so check the signature before using those.

## It does not dodge the real-run path

The TUI has Benchmark this model. It genuinely runs a round with llama.cpp. The community hands results back with `llmfit bench --share`. The CHANGELOG exposes the governance cost of that pipeline: #1478 is the review of a community-submitted benchmark, #1492 corrects that review's conclusion, both landed in 1.1.28.

`llmfit doctor` says the same thing in another way. It asks you to paste the whole report into an issue, because raw output turns detection mistakes into regression tests. A tool willing to bank its own misreads as assets deserves more trust than whatever tok/s it reports.

## Draw the boundaries

It is an estimator. Benchmarks are yours to run. Does 0.55 still hold on your machine? Only your own measurement answers that, which is exactly why the factor is configurable and the responsibility comes back to you. When bandwidth cannot be resolved it drops to constants, and that precision only suits filtering out options that obviously will not run. Use it instead of a benchmark and you trip on throughput accuracy. If you need a measured throughput to argue with a colleague, it does not provide one. What it provides is an order-of-magnitude verdict under the bandwidth roofline, plus a list of assumptions anyone can re-check. Long-context KV peaks need separate arithmetic; this site keeps computing those from layer count, head count and window size.

The platform side is also pinned down. On Android, Termux and PRoot, CPU and memory usually read fine, GPU autodetection is not supported. Why are mobile GPUs such as Adreno invisible? It depends on the desktop and server probing interfaces, and mobile GPUs are simply not inside them. AMD integrated GPUs need GTT for capacity on Linux, #1472. Do not double-count when RADV has no name for the device, #1489. Panther Lake's Arc B390 and B370 count as integrated, #1460. Identical AMD and Intel cards on Windows must be counted separately, #1510. That list says the detection layer is still growing. Its output is a reading, not a fact, and still needs checking.

On the same track the README points at another road. llm-checker is written in Node.js, hooks into Ollama and pulls models to run them, measuring real throughput. The cost is stated too: no MoE support, every entry converted as dense, so Mixtral and DeepSeek-V3 get overestimated. Which road then? Many machines, or you configure environments for other people, go llmfit. Curious only about how fast your own box really is, go run it.

## Should you install it

So, should you? Depends on the setting. You have more than one machine, or you swap cards often. You build local environments for other people and need to turn "does it run" into an auditable ledger. You do not own the card someone else is quoting, yet must judge whether their number is sane. In those three cases, yes.

If you need exact throughput, do not count on it. If you need long-context VRAM peaks, same. If you want to judge capability on a mobile GPU, same.

The most solid thing here is not the 24,702 records, nor the bandwidth formula. It is that the assumptions get spread out on the table. The real minefield in selection tooling is exactly this: it estimates wrong, and never tells you which number it used.

## References

- repository https://github.com/AlexsJones/llmfit
- formula and factors docs/how-it-works.md
- platform support docs/platform-support.md
- hardware overrides docs/cli.md
- model catalog llmfit-core/data/hf_models.json
- profile JSONs llmfit-core/data/hardware/
- signing and releases README.md, CHANGELOG.md
- comparison route llm-checker

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/llmfit-hardware-bandwidth-model-fit-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

