---
title: 'Inside qe: How an Intel P-Core and E-Core Barrier Tail Cut CPU Inference Speed in Half'
description: 'Running 90 GB weights on a GPU-less Intel Core Ultra 7 265 with 128 GB DDR5 left llama.cpp b12110 stuck at 7.65 tok/s. We audit haschka/qe README.md, ideas.md profiling logs, and HN thread 50774037 to break down atomic row cursors, the 5568 MiB DDR5 bandwidth ledger, and hard limits.'
pubDate: 2026-12-06
category: 'guide'
tags:
  - 'CPU Inference'
  - 'llama.cpp'
  - 'Hybrid CPU'
  - 'Qwen3.8'
  - 'Performance'
author: 'Xiaoke'
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/qe-cpu-inference-intel-p-e-core-barrier-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


No discrete GPU.

The host is an Intel Core Ultra 7 265 desktop packed with 128 GB of DDR5, holding 90 GB of model weights. According to `haschka` in the `qe` repository `README.md`, running `llama.cpp` b12110 with `-ngl 0 -t 20 -fa on` pinned greedy decode at `7.65 tok/s`. Every emitted token meant waiting `130.7 ms`.

Hitting that wall usually sends people shopping for a used RTX 3090 or slashing quantization bits. In HN thread `50774037`, `haschka` took another route. He used a local `Qwen3.8-Flash-Next` instance to bootstrap a bare-metal C inference engine named `qe`, then iterated on profiling with Claude. On the same GPU-less box and the exact same checkpoint, `qe` pushed greedy decode to `15.3 - 15.6 tok/s`, or `64 - 65 ms` per step. Prompt ingestion at a 512-token batch rose from `51.33 tok/s` to `87 - 93 tok/s`.

I do not have an Ultra 7 265 with 128 GB DDR5 on my desk, so I cannot re-run the 90 GB benchmark locally. Every number and root-cause claim below comes directly from `haschka/qe`'s `README.md`, `ideas.md` §0 and §7.30–§7.37 logs, and the HN thread. The 2x headline is not the interesting part. What caught my eye is the accounting entry in `ideas.md` §7.30: out of an `88.4 ms` decode step, `32.5 ms` vanished at a thread-pool Barrier waiting on the slowest efficiency core.

---

## 32.5 ms Lost at the Barrier

Intel Core Ultra 7 265 packs 20 physical cores: 8 P-cores and 12 E-cores. By default, `qe` spawns 19 worker threads.

Early builds were sluggish on the author's box too, hovering around `10.9 - 11.3 tok/s` at `88.4 ms` per step. Usual instincts point straight to AVX vector kernels or prefetch alignment. Were the math kernels actually that slow?

Output from `make decode` cleared the kernels. Out of `88.4 ms`, the master thread spent `32.5 ms` stalled at the thread-pool Barrier. Dense GEMVs, MoE expert slices, Block Indexer scoring, and attention units were all split evenly across 19 threads by row count. The 8 P-cores finished early and sat idle while the entire pipeline waited for the slowest E-core to wrap up its last row before advancing to the next layer.

A full `htop` bar lies here. `htop` reports runnable utilization, and spinning on a Barrier counts as running. Seeing all 19 cores pinned at 100% tells you nothing about useful work until you profile the stages.

### Atomic Row Cursors and Merged Dispatches

The textbook reflex on hybrid CPUs is `taskset` pinning, or passing `-t 8` to stick to P-cores. That throws away 12 E-cores worth of compute. The author skipped both.

Instead of rewriting kernels, `qe` changed two scheduling rules:

- **Atomic row cursor over equal slicing**: Any pass with independent output rows now pulls its next chunk from an atomic counter. Fast P-cores naturally walk more rows, slow E-cores walk fewer, and all threads converge at roughly the same millisecond.
- **Merged stage-graph dispatches**: Operations in the same step reading the same input tensor share one dispatch. Per the author's log, dispatches per step dropped from `953` to `461`.

After that change, Barrier tail latency dropped from `32.5 ms` to `2.1 ms`. Step time fell from `88.4 ms` to `64.0 ms`, lifting decode to `15.6 tok/s` with byte-identical logits.

---

## 5568 MiB and the DDR5 Wall

Once scheduling fixes double throughput, it is tempting to ask whether assembly tuning or SIMD shortcuts could push CPU decode to `30 tok/s`.

The byte ledger in `ideas.md` §0 shuts that down. Generating a single token forces the CPU to stream `5568 MiB` of weights and state across DRAM. Running `make alu` and `make fast` on the 128 GB host measured a hard streaming ceiling of `76 - 79 GB/s`.

`5568 MiB ÷ 78 GB/s ≈ 71 ms`. That is the pure transfer floor. Even after stripping `libggml` and linking only `LDFLAGS += -pthread -lm -ldl`, `qe` hits that same DRAM wall. `15.6 tok/s` is not unfinished optimization; it is dual-channel DDR5 running out of bandwidth.

Two counterintuitive defaults in `ideas.md` §7.31 reinforce this.

First is `QE_EXP2_SIMD=0`. On first read it looks like an accidental flag flip. The author's ledger shows why it is off: one forward pass asks for `114,048` to `322,992` exponentials, taking `7 - 20` microseconds across 19 threads inside an `88 ms` step. Switching to approximate SIMD `exp2` yields `1.000x` wall-clock gain while costing `0.67 nats` of accuracy. Off by default.

Second is speculative decoding via `--mtp`, also disabled by default after 2026-11-25. With DRAM bandwidth already saturated on CPU, running a draft head steals memory bandwidth and slows net throughput by `12%`.

---

## Reported Numbers: qe vs llama.cpp

All figures below come from `haschka/qe` on an Intel Core Ultra 7 265 with 128 GB DDR5, single-process exclusive, 19 threads. Baseline `llama.cpp` runs used `b12359` for ingestion and vision encoding, and `b12110` for decode:

| Benchmark | Workload | qe Reported | llama.cpp Baseline | Ratio |
| :--- | :--- | :--- | :--- | :--- |
| Prompt ingestion | 512-token batch | 87 - 93 tok/s | 51.33 tok/s | 1.7 - 1.8x |
| Greedy decode | Single sequence | 15.3 - 15.6 tok/s | 7.65 tok/s | 2.0x |
| Long-context ingestion | 32k / 128k context | 85.6 / 82.1 tok/s | Not listed | Slight decay |
| Long-context decode | 32k / 128k context | 14.9 / 14.5 tok/s | Not listed | 67.0 / 68.8 ms/step |
| Small image encode | 640x480 photo, 300 rows | 1.0 s | 2.1 s | 2.1x |
| Large image encode | 5760x2160 screenshot, 4056 rows | 69 s | 77 s | 1.1x |

Look closely at the bottom row. On a `5760x2160` screenshot, `qe` took `69 s` versus `77 s` on `llama-mtmd-cli` — barely `1.1x` faster. Dense vision compute dwarfs thread-dispatch overhead, putting both engines back on near-equal footing.

---

## Three Hard Dealbreakers

Before cloning `qe` to replace your daily stack, three hard constraints apply:

1. **Single-architecture lock-in**: The code hardcodes `qwen4exp` — 48 layers, 2560 width, 512 routed experts with 10 active, n-gram PLE table, and `qwen3vl_merger`. Pass any other GGUF and `qe` refuses to open it. Video and audio are unsupported.
2. **No multi-client prefill scaling**: Passing `--batch 8` steps 8 decodes together at `18.0 tok/s`, yet does nothing for prompt ingestion. Two concurrent 512-token clients still take `1.00 - 1.02x` the sequential wall time.
3. **Host-specific tuning only**: As `README.md` warns, chunk thresholds and flags were tuned for this exact Ultra 7 265 box. Moving to AMD Ryzen, homogeneous Xeon servers, or older DDR4 without re-running the repo's microbenchmarks can run slower than `llama.cpp`.

Separately, HN commenter `omucuarcu` raised a model-quality caveat: on a 27-point investing checklist, he found Qwen 3.8 and Qwen 4.0 less consistent on judgment calls than older Qwen 3.6 35B. That has nothing to do with `qe`'s scheduler, yet it is worth checking the thread before committing production workflows.

---

## Probe Your Hardware Before Pulling 90 GB

If you own a high-RAM desktop and want to check whether hybrid-core Barrier tail latency is biting your setup, skip the 90 GB checkpoint download first. The repo isolates its hardware probes into zero-weight targets:

```bash
git clone https://github.com/haschka/qe.git
cd qe

make alu
make walk
make pool
make moe
```

Those four commands map out your real limits in seconds. Under `128 GB` RAM? Stick to smaller GGUFs like `Qwen4-35B-A3B` instead of thrashing an NVMe drive with swap. On homogeneous servers or cloud VMs without E-cores, tuning NUMA binding and physical `-t` counts in `llama.cpp` buys more than atomic row cursors. For multi-user serving, stay on `vLLM`, `SGLang`, or `llama-server`.

---

### References

1. `haschka/qe` repository and design notes: `https://github.com/haschka/qe`
2. Hacker News discussion thread `50774037`: `https://news.ycombinator.com/item?id=50774037`

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/qe-cpu-inference-intel-p-e-core-barrier-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

