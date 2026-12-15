---
title: "llm.asm: an 8422-star bare-metal assembly AI OS — the code is real, but those Verified numbers only the author has checked"
description: "Someone wrote a zero-Linux, zero-CUDA Ring-0 system in pure x86-64 assembly and hand-built Ampere SASS, claiming Qwen4-35B-A3B runs at 145 to 150 tok/s on a single 3090. I dug through the repo — files, contributors, today's commits, and that HN thread. The hard facts I can check and the self-reported figures you can only trust, kept in separate piles here."
author: "FreeAI Hub Admin"
category: "架构剖析"
pubDate: 2026-12-15
tags:
  - "bare-metal"
  - "x86-64 assembly"
  - "NVIDIA SASS"
  - "llama.cpp"
  - "MoE"
  - "UEFI"
featured: true
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/llm-asm-bare-metal-nasm-sass-ring0-35b-moe-verified-claims-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


<img src="https://img.freeaidog.com/images/blog/llm-asm-architecture.webp" alt="llm.asm bare-metal architecture and verifiable boundary" />

Start with something counterintuitive. This project's HN thread has 3 points and 0 comments. I curled that item to confirm. Yet the same GitHub repo, pulled at the same time, shows 8422 stars, 1258 forks, 1054 files, MIT. Something claiming pure assembly, bare-metal 35B MoE — and almost nobody watching. That gap says more than any performance number in it.

What llm.asm wants to do is cut out the gigabytes of Linux, Python, PyTorch, CUDA runtime and kernel drivers the modern AI stack drags in. Replace it with a pure x86-64 NASM UEFI Ring-0 executable. Bring the GPU up from cold silicon, run a big model, and let that model rewrite the live OS and build native apps on the spot. The tagline: Beyond Linux, Beyond CUDA, Beyond the Operating System.

My stance is blunt. A thing like this — "hand-build everything from zero" — don't kneel, don't sneer, just dig through the repo first. Once you dig, you find two lines. One I can match with my own eyes — the files, the contributors, today's commits. The other only the author has run. Mix the two into one pile, and aren't you just being led by the nose?

## What I could verify

Start with the hard material — checkable without running anything.

The file scale is real. I pulled the git tree — 1054 blobs. Of those, 167 .asm, 166 .inc, 272 .py, 26 .c. The biggest single file, `kernels_sm120_decode.asm`, is 350 KB on its own. This isn't a README with some screenshots — it's ten thousand lines of assembly stacked up.

And it's not one person's act. The contributors list runs eight or more. The lead, alesha-pro, 151 commits. Then JayYun98 53, Afloat16 31, StephenGenusa 27, KevinGriffin-new 25, bschrib 25, plus jpr5 and qsb300. A hand-written SASS project sustaining a dozen signed contributors is rare.

What changed my read most was the commits. I looked at today, 12-15 — over a dozen in a row, all at this granularity —

```text
fix(math): reconstruct exp_f64 across the finite range
fix(sampling): recover stable softmax at tiny temperatures
fix(export): quantize subnormal FP32 Q8 scales without overflow
fix(verify): honor FP32 Qwen3.5 block scales
fix(verify): reject failed Qwen3.5 emulator runs
```

Can a star-farmed repo write this? No. What are they picking at? Subnormal floats, finite ranges, low-temperature softmax stability — the edges nobody bothers with. On this alone, I lean toward believing the bottom layer is genuinely running, genuinely computing.

The repo also spans seven modules, each with an exact byte count. 01 is a 33,248 B Qwen3 CPU engine. 02 is a 50,668 B bootable CPU bare-metal OS. 04 is a 75,424 B AMD SVM Type-1 hypervisor. 06 is a 119,256 B, 19,363-line NASM zero-app system. It ships `make verify-static` to check zero dynamic libs, zero libc, non-executable stack, and each module carries differential-parity and ISA checks under scripts and tests. That self-checking skeleton is laid out for people to run.

## But those numbers are all self-verified

The next layer you can only trust the author for. I mark each one.

A README section is titled right there Verified Bare-Metal Performance. Under it, one table. A single RTX 3090, 22,398 of 24,576 MiB, holding Qwen4-35B-A3B, 64K context. Short-context decode 145 to 150 tok/s, peak 153.5. Prefill 3,093 tok/s. Plus a SASS Audit line — 26,641 slots, 0 violations, counted by its own sass-toolchain. Below, a Linux static ELF versus llama.cpp CUDA, written as decode +46.3%, prefill +9.8%. The CPU table also says 18% to 36% faster than llama.cpp.

So where's the catch? This Verified is Verified by its own verifier, not by third-party review. That 0 violations is counted by its own tool. That +46% was run on its own machine. And the repo sits at 3 HN points with no discussion — meaning almost no second machine, no second person has run it or checked its numbers. The README even leaves an unfilled placeholder comment at line 18, roughly "put the bare-metal live-coding and hot-reload demo video/GIF here" — still empty.

There's a deeper doubt worth raising for the reader. One repo doing seven hardcore low-level jobs at once. Bare-metal GPU inference. Live-patching Linux kernel faults inside a Type-1 hypervisor. Stuffing an INT8 recurrent net into eBPF as a guard. Training MiniGPT from zero. And self-evolving. That ambition is oddly huge. Any single one of these would keep a team chewing for half a year. So even with real files and real commits, that each module reaches the completion README boasts about has no external evidence. That question mark stays.

## Whether it's worth your time

Know which layer you want to test.

The cheapest path is 01. No 3090, runs on CPU. Export the weights into a `.asmbin`, then `./build/asm-llm -m ... --chat -t 16`. README says Qwen3-0.6B hits 126 tok/s on EPYC. Lowest bar — and whether you believe that +18% over llama.cpp, you bump into it and find out.

As for that showiest line, 3090 bare-metal 35B MoE — do you even have a 24 GB card? If not, stop there. If yes, build that UEFI ISO, use q35 plus OVMF, VFIO the GPU into the VM, and give RAM at least 1.5× the model size. That setup isn't light. Until it's up, 145 tok/s is still just a row in a table.

Don't rush the "farmed stars" label. 1054 files, a dozen signed contributors, still fixing subnormal overflow today — real people built that, not bought stars.

But don't take that row of Verified as fait accompli either. The performance, the SASS zero-violations, the self-evolving, all seven modules aligned — it's all the author proving himself. Those 3 HN points are the evidence nobody reproduced.

And a last admission. I have no 3090, didn't build that ISO, ran not a single bench. Every performance figure above is secondhand.

My call lands here. Most likely real people spent real effort stacking an intimidating low-level library — the code and commit history hold. But right now it's selling performance and ambition that no third party has checked. 8422 stars, and HN is as cold as if nobody came. Doesn't that gap itself deserve one more question? Never mind whether it's a revolution. Just ask the plain one — on this machine today, which piece can I actually run myself? Bump into it from that 01 CPU path. Run it, then come back and talk about 149. Can't run it, that number stays just a number. So it goes.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/llm-asm-bare-metal-nasm-sass-ring0-35b-moe-verified-claims-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

