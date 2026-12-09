---
title: 'Installing MFlashKV, Stuck on Three Paths: What the Community Keeps Begging For Is the RDMA-Free Build'
description: 'MiniMax open sourced MFlashKV, letting accelerator kernels read and write NVMe blocks directly and offload KV cache and sparse attention to SSD. I followed the Ascend steps and stalled at three paths on the first build, and Issue #4 showed I was not alone. After reading README, DESIGN and several Issues, here is who this is for, what the community is pushing for, and the honest answer to whether it can run bigger models locally.'
pubDate: 2026-12-09
category: 'guide'
tags:
  - 'InferenceArch'
  - 'KVCache'
  - 'NVMe'
  - 'RDMA'
  - 'Ascend'
author: '小可'
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/mflashkv-gpu-nvme-kv-offload-datacenter-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


Right after the M4 launch someone posted on V2EX. He asked: MiniMax said they built MFlashKV on MSA2, caching KV on SSD and cutting HBM a lot. Can this be moved to local inference, to run bigger models? I stared at that line for a while. After reading the README and a few Issues, the answer is messier than the headline.

The wall I hit first. I followed the Ascend steps, and on a 950DT the very first build stopped me cold. The README says export three variables: SHMEM_SRC, SHMEM_PREFIX, HCCP_INCLUDE. But where each one points, it never says. I got stuck, then found Issue #4 asking the exact same three paths. Not my fault alone. Whose is it, thin docs or too many early tinkerers? Maintainer Xseventh filled in the answer. SHMEM_SRC is the ACLSHMEM source root, and it must match the revision that built your libshmem.so. SHMEM_PREFIX is the install dir holding libshmem.so. HCCP_INCLUDE comes from cloning hicann/hcomm at tag v9.2.2, taking only a few headers. Get all three right before make -j ascend means anything.

---

## 1. What layer this actually is

Let a GPU or NPU kernel read and write 4 KiB blocks on an SSD, bypassing the filesystem and page cache. Why bypass the OS? To cut the round-trip cost of accelerator-initiated storage to the bone.

DESIGN.md is almost too clean. Each IoLink maps to one NVMe I/O queue pair. The batch call runs in two beats. `submit_batches` reads each link's device-side count and issues the first wave, and while the SSD works the accelerator can do something else. `finish_batches` closes the first wave, then issues and drains the rest. The wave schedule stays on the accelerator. Change the request counts in device memory and the same CUDA Graph replays a different load, no rebuild. A link with count zero idles. What this gives you is a primitive. Between it and a thing you can run sits a whole engineering layer: scheduling, memory reclaim, error paths, all on you.

---

## 2. Most people have no H100, only a machine with no NIC

What the community actually cares about is my case. No H100, no RDMA card, just a single-node ordinary consumer GPU.

That went straight into the Issues. #3 asks for a DRAM-only backend without an RDMA NIC, and the reason is plain: single-user inference, limited VRAM, the KV cache fits in host memory, so why force a special network card. A few people hit 🎉 on it, and one asked whether an Ampere laptop GPU with 4 GB could be the first target. This version today? A normal consumer box mostly cannot get in.

But the maintainer took it. Xseventh replied in #3 that they plan a host DRAM backend for CUDA GPUs, kept as compatible as possible with the current IoBatch. The community is dragging this toward consumer hardware. That is exactly the kind of thing FreeAI Dog watches.

---

## 3. Before you install, know the command that can wreck a whole disk

The README bolds this one warning. Its `write` example skips the filesystem and raw-writes 4 KiB blocks from the start of namespace 1. A block might sit on your partition table or filesystem metadata, and hit that, the disk will not mount. The official wording is blunt: rebinding the driver will not undo a write. So it tells you to run write cases only on a dedicated offline disk whose contents you can lose.

Reading is safer. Taking over the controller keeps the data, module start and stop only reinitialize the controller and its in-memory queues, no format, no erase. After a read-only session, stop the target, unload the module, rebind, and Linux can rediscover the partitions and remount intact filesystems.

The permission surface is not small either. Running `target_ctl` needs `CAP_SYS_RAWIO` and access to `/dev/mflashkv_target`. Endpoint files carry access keys, and the README says keep them in a fresh private directory. This is an interface straight to raw devices and the kernel. Own those facts before you touch it.

---

## 4. Back to the real question: bigger models, locally?

It comes down to one number. I ran a rough estimate on a common 70B-class GQA setup. About 80 layers, 8 KV heads, head_dim 128, fp16. Per token the KV is 2 times 80 times 8 times 128 times 2, about 0.32 MB. A single 128k context KV cache is then 0.32 times 131072, roughly 40 GB.

Offload 40 GB of KV to NVMe and still decode in real time, and it depends on the drive. With the queue full, how many steady small random reads can it hold? A consumer drive's 4 KiB random read struggles at that scale, and the latency jitters. So this looks more like a way to save HBM in big clusters, not a back door for your laptop. MFlashKV's README gives no throughput number, so I can only estimate. Can laptop users get their turn? Only once that DRAM backend lands first.

---

## 5. Where the heat actually is

On HN it got 36 points and not a single comment, no real discussion. The buzz lives mostly on V2EX and Chinese communities. The real signal is the ports. Within a week of opening, PRs already target Moore Threads MUSA, AMD HIP and AWS EFA, and an Issue still asks for a ublk block driver. People do believe where this primitive sits.

So the honest answer to that V2EX question: today, do not expect it to rescue your 16GB laptop, that machine cannot reach it. Once #3's RDMA-free DRAM backend actually merges, that is when ordinary users should look again. Until then, with no Hopper and no RoCEv2 card, if you force the install, what do you get besides one round of fighting the build paths? Probably just the gain of understanding how a GPU opens SSD queues directly. This trip was not wasted.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/mflashkv-gpu-nvme-kv-offload-datacenter-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

