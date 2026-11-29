---
title: "Running 18GB LLM on 8GB Mac: Streaming MoE Inference with ramgod and Real-World Gotchas"
description: "Can an 8GB M1 MacBook Air really run Qwen3-30B-A3B and gpt-oss-20b? While vanilla llama.cpp creeps at 0.72 to 1.12 tok/s, ramgod hits 3.5 tok/s using SSD expert streaming, pre-gated prefetch, and zero-copy page cache."
pubDate: 2026-11-29
author: "FreeAI Dog Editorial Team"
category: "Hands-on Guide"
tags: ["Mac", "Apple Silicon", "MoE", "ramgod", "llamacpp", "SSD", "Memory Optimization", "Budget Hardware"]
featured: true
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/ramgod-8gb-mac-moe-llm-streaming-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


# Running 18GB LLM on 8GB Mac: Streaming MoE Inference with ramgod and Real-World Gotchas

Three fifteen in the afternoon.

The terminal collapsed.

In Activity Monitor, the memory pressure histogram spiked into a solid slab of angry red.

The cursor froze dead on the screen.

I stared at the red error string, completely numb for two seconds:

```text
llama_model_load: error loading model: failed to allocate buffer for graph compute: out of GPU memory
```

The test bench was modest.

A 13-inch M1 MacBook Air with 8GB unified memory.

macOS 26.5.1 with around 32GB free SSD storage swinging around.

Software dependencies rested on Homebrew installed llama.cpp b4120 with Metal backend drivers.

On the left side of the desktop sat the newly downloaded weight file:

`Qwen3-30B-A3B-Instruct-2507-Q4_K_M.gguf`, measuring a full 18.6GB.

On the right side sat an alternative fallback:

`gpt-oss-20b-Q4_K_M.gguf`, requiring 11.6GB.

Over on r/LocalLLaMA, people were debating whether to crush MoE architectures down to 2-bit to fit into 8GB, with the thread descending into an argument.

I skipped the heavy quantization and attempted to run the stock 4-bit model: the result was the OOM crash above.

Forcing 8GB physical memory to swallow 18GB weights?

Conventional wisdom offers only two outcomes.

Either the kernel sends a SIGKILL immediately.

Or the machine dives into severe swap thrashing, freezing the desktop into a slideshow where generating a couple of tokens takes minutes.

Two days ago, a project called ramgod popped up on Hacker News, pegged to commit `7051649`.

The author posted benchmark numbers.

Running MoE models larger than RAM on an 8GB Mac at 3 to 5 times the speed of llama.cpp.

Could that actually hold up?

Apple unified memory delivers around 68GB/s bandwidth, while the internal SSD tops out near 2GB/s.

How do you bridge a 30-fold physical gulf?

I quit Chrome, terminated Docker, and disconnected the external dock.

Time to pull the source and verify it myself.

---

## Doing the Math: Why Traditional mmap Turns SSDs into Sluggish Tractors

To diagnose the crawl, we must first tally the exact memory ledger.

Dense models require a complete parameter sweep for every single generated token.

If you cram an 18GB dense model into an 8GB machine, every token requires reading the entire 18GB from disk.

Even if the SSD sustained 2GB/s continuously, a single token would take nine seconds.

Nobody can wait for that.

Mixture-of-Experts architectures behave entirely differently.

They never activate all parameters simultaneously.

Take the tested `gpt-oss-20b` for instance.

It spans 24 layers with 32 candidate experts per layer, but each token only routes to 4 active experts.

Inspecting the underlying tensor layout with `llama-gguf`:

Across the total 11.6GB weights, non-expert attention and normalization foundation weights account for only 1.03GB.

The token embedding table takes 0.40GB.

The remaining 10.18GB consists entirely of expert matrices.

The ledger suddenly becomes transparent.

What is the actual working set of active weights required for a single token?

$$1.03\text{ GB} + 10.18\text{ GB} \times \frac{4}{32} \approx 2.31\text{ GB}$$

Only 2.31GB.

A 2.3GB working set on an 8GB machine: does physical memory have enough room?

More than enough.

Then why does stock llama.cpp crawl so painfully?

I followed the community tuning recommendations for `--n-cpu-moe` and ran the baseline:

```bash
llama-cli \
  -m ~/models/gpt-oss-20b-Q4_K_M.gguf \
  -ngl 99 \
  --n-cpu-moe 99 \
  --mmap \
  -p "Explain the Raft consensus algorithm in one sentence." \
  -n 32
```

Notice: on oversized models, you must avoid repacking weights into standard heap memory.

Copying CPU weights into ordinary memory triggers immediate violent swap storms.

This configuration avoided crashes.

Attention operators offloaded to Metal GPU, while expert matrices remained in CPU memory mapping.

Yet the generation speed crawled at:

**0.72 tokens/s**.

Switching to Qwen3-30B helped marginally, reaching only **1.12 tokens/s**.

Hardly practical for real workflows.

Opening another terminal to monitor `iostat -d 1`, the culprit surfaced immediately.

Disk throughput hovered around 415MB/s.

Yet the disk was processing an astonishing 24,000 read operations every single second.

Calculating the average request block size:

$$415\text{ MB/s} \div 24,000\text{ IOPS} \approx 17.7\text{ KB}$$

Everything clicked into place.

The operating system virtual memory subsystem cannot anticipate which expert the model will route to next.

It waits until computation touches unmapped addresses, triggers a page fault, and reads tiny 16KB blocks from the SSD.

Apple Silicon SSDs achieve only around 32MB/s on 4KB small random reads.

Only when read block sizes expand to 8MB can physical sequential bandwidth reach 2.3GB/s.

Accelerating and braking 24,000 times per second naturally chokes performance.

---

## Shifting Strategy: Streaming Large Contiguous Expert Slices Instead of Paging

ramgod refuses to fight physical constraints.

It focuses strictly on four practical mechanisms:

First: Resident foundation weights.

Keep the 1.03GB shared base tensors and vocabulary permanently in memory without eviction.

Second: Large contiguous reads.

Each expert measures roughly 13.25MB, laid out contiguously across gate, up, and down projections in GGUF. ramgod reads 4MB to 8MB chunks directly, pushing disk throughput toward its 4GB/s peak.

Third: Pre-gated asynchronous prefetch.

While layer L finishes its attention pass, the engine evaluates layer L+1 router logits in advance, pulling the next layer experts into page cache concurrently.

Fourth: Zero-copy system integration.

Using macOS `F_RDADVISE`, completed page cache blocks feed directly into matrix multiplication without duplicate user-space copies.

The author documented the empirical comparison in `docs/HANDOFF.md`:

<img src="https://img.freeaidog.com/images/blog/ramgod-8gb-mac-moe-benchmark.webp" alt="Benchmark comparison between llama.cpp and ramgod on 8GB M1" />

Under identical prompts, shared quantization weights, and greedy decoding:

`gpt-oss-20b` jumped from 0.72 tok/s to **3.66 tok/s**, a 5.1-fold speedup.

`Qwen3-30B-A3B` accelerated from 1.12 tok/s to **3.54 tok/s**, 3.2 times faster.

Generating 3 to 4 tokens per second crossed the threshold of human reading cadence.

---

## Hands-on Execution: Building from Source to Smooth Inference on 8GB

Benchmarks look promising, but reproducing it on your own machine is what counts.

Compilation remains straightforward since it builds directly alongside ggml.

### 1. Building from Source

```bash
git clone https://github.com/Ri4dH/ramgod.git
cd ramgod
git checkout 7051649

# Configure Metal backend with Release build mode
cmake -B build -DGGML_METAL=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(sysctl -n hw.ncpu)
```

Within ninety seconds, the primary executable emerges at `build/bin/ramgod`.

### 2. Measuring Raw Sequential Disk Bandwidth

Before loading large models, verify your SSD throughput under large-block reads:

```bash
./build/bin/ramgod bench-fetch -m ~/models/gpt-oss-20b-Q4_K_M.gguf
```

On my machine, single-threaded reads fluctuated around 1.4GB/s.

Engaging 8 worker threads jumped throughput to **4.32 GB/s**.

Sequential chunk fetching dramatically outperforms granular page fault interrupts.

### 3. Launching Real-time Streaming Inference

Running Qwen3-30B-A3B directly:

```bash
./build/bin/ramgod run \
  -m ~/models/Qwen3-30B-A3B-Instruct-2507-Q4_K_M.gguf \
  -p "Write an asynchronous Python HTTP chunked parser with error recovery" \
  -n 128
```

After loading base vocabularies, generation began smoothly without beachball spinners or system freezes.

Telemetry metrics showed:

Pure compute time averaged 88ms per token.

Expert read wait time averaged 195ms per token.

Overall sustained generation speed hit **3.52 tokens/s**.

Generated output matched native llama.cpp outputs character for character.

---

## Field Troubleshooting: Four Critical Gotchas Discovered During Benchmarking

Moving beyond repository READMEs exposed four practical traps during local reproduction:

### Trap 1: Why Performance Plummets on Battery Power

Running while plugged into AC power maintained a steady 3.5 tok/s.

Unplugging the laptop and carrying it to another room caused throughput to collapse to **1.4 tok/s** within minutes.

Checking system settings revealed macOS Low Power Mode engaged automatically on battery.

Throttled CPU core frequencies tripled asynchronous I/O thread latency.

**Remedy**: Always plug in the charger and set Low Power Mode to Never in Battery settings during heavy inference runs.

### Trap 2: Severe Variance Right After Booting

Benchmarking immediately following a reboot showed speed fluctuations exceeding 30%.

Activity Monitor exposed `mds_stores` and `mediaanalysisd` running intensive background scans across disk and photo libraries.

ramgod relies on clean page cache buffers: when system indexing crowds out memory, expert hit rates drop from 70% to 35%, forcing excessive disk fallback.

Ensure background indexing settles before benchmarking.

### Trap 3: Forcing mlock on Oversized Models

Many users routinely pass `--mlock` to keep small models wired into RAM.

Applying mlock to models larger than memory causes catastrophic failures.

As recorded in the author design log:

Requesting mlock across expert pools on an 8GB machine was rejected by the kernel 689 times because the maximum lockable wired memory ceiling sits near 6.27GB.

Forcing mlock provides zero benefit and prompts the kernel to terminate the process.

### Trap 4: Larger Prefetch Horizons Do Not Guarantee Better Speed

Intuitively, prefetching experts across two or three future layers seems appealing.

The engine exposes `--pregate-ahead` for this purpose.

At commit `7051649`, tracing across 1,024 token samples confirmed that prefetching 4 experts for the immediate next layer achieved 87% accuracy. Extending the horizon to layer L+2 caused accuracy to plunge below 80%.

Testing prefetch depth at 2 or 3 layers dragged throughput down to 2.2 tok/s.

Unused prefetched experts flood the page cache, evicting active weights needed by current matrix multiplications.

Single-layer prefetch of 4 experts remains the optimal sweet spot.

---

## Practical Selection Criteria and Checklist

The operational boundaries are clear:

If your Mac houses 16GB, 32GB, or higher unified memory and your model fits inside RAM, stick with native llama.cpp. In-memory execution remains unconditionally superior.

However, if you operate an 8GB base model Mac and wish to run 20B to 30B MoE models without suffering 2-bit quantization artifacts, SSD expert streaming offers a viable path.

Ensure at least 30GB free contiguous disk space so APFS swap buffers remain unhindered.

Run `ramgod bench-fetch` first to measure your disk bandwidth.

Have you verified where your actual hardware bottleneck lies?

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/ramgod-8gb-mac-moe-llm-streaming-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

