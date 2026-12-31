---
title: "GTX 1650 becomes RTX: Jensen's cut can be reverted before the driver loads — I tore through the 6.4k-star repo and its evidence packs"
description: "nv-uefi-unlocker acts before the NVIDIA driver loads, restoring factory-cut SMs, TPCs, GPCs and the half-speed tensor path, with no VBIOS flashing and a full reset on power loss. Today's proof: the TU106-based GTX 1650 unlocks 14→36 SM and the dead tensor path comes back above 45 TFLOPS. I cloned the repo and went through the compatibility matrix and the #449 evidence pack: readback logs, 10 per-frame Cyberpunk CSVs, and a PyTorch training A/B that only swaps boot state, 663 seconds versus 162. What I verified versus what I can only relay, laid out separately."
pubDate: 2026-12-31
author: "Admin"
category: "工程拆解"
lang: en
tags: ["nv-uefi-unlocker", "NVIDIA", "UEFI", "Consumer-GPU", "Local-AI", "Turing"]
featured: false
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/nv-uefi-unlocker-gtx1650-tu106-gpc-tpc-unlock-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


<img src="https://img.freeaidog.com/images/blog/nv-uefi-unlocker-3080-unlocked-proof.webp" alt="Community shot of an RTX 3080 after unlock, device info and test data — local re-encode of the repo evidence pack" />

## Your card is running AI at half speed

That's the first line of the repo's README. On the morning of Dec 31 it added one more entry: the TU106-based GTX 1650, device ID `10de:1f0a`, with v2.3.0-rc7's `gpc_unlock = all-off` plus `tpc_unlock = all-off`, goes from 14 SM to 36 SM, 7 to 18 TPC, 3/3 GPC, zero cuts. CUDA cores up 157%. Turing packs the tensor arrays and an RT core into every SM, so once the SMs come back the whole tensor and RT pool comes back. A card wearing the GTX 16 brand now has full tensor and RT capability for the first time.

Who measured this, how, and can it be checked? I cloned the 6.4k-star repo with those three questions. The core is a Rust workspace, with loader, romcore, sim and tools as separate crates. The docs tree holds over two hundred evidence directories, and at noon today there was still a commit archiving the #449 evidence. I read through the layers before daring to write this.

## How it works: the window before the driver loads

NVIDIA clamps part of the SMs at the factory via fuse-shadow, and the driver runs half speed as instructed once it loads. This tool strikes in the UEFI stage, before the NVIDIA driver gets a chance to lock things down. It doesn't touch VBIOS or write flash; every change is volatile — each cold boot the loader replays it from the USB stick, and a full power loss returns the card to stock. You get reversibility; the price is booting via the stick or a persisted install every time.

Why before the driver? Once it's up there are signature checks and state locks, and many register paths go out of reach. The RTX 40 path can only race the driver-enable window from inside the OS with a three-phase `ssdiag --ovr-race`, which is its own technique; the ledger covers it below.

## The ledger: what each generation unlocks

The matrix below is copied from the README and docs/compatibility.md:

| Series | Tensor half-speed unlock | SM / TPC / GPC unlock | Notes |
|---|---|---|---|
| RTX 20 Turing | ✅ FP16·FP32acc up to ~2× | ✅ 2080 Ti 34→36 TPC i.e. 68→72 SM; 2060 mobile 30→34 via EFI; TU104-based 2060 KO Ultra whole-GPC revival 30→44 SM | BAR1 expandable to 64 GiB |
| RTX 30 Ampere | ✅ FP16/BF16/TF32 half-speed unlock | ❌ DSOV blocks Row-0/1 re-sense; no real-machine success on the GA102 arm | Die unlocking is dead on Ampere |
| RTX 40 Ada | ✅ FP8 included, up to ~2× | ⚠️ In-OS OVR only, three phases, plain `[REC]` cuts only: 4050 20→24, 4080 76→80, 4090 128→130 SM | Whole GPC and `[OPT]` not recoverable |
| GTX 16 | Tensor path dead at stock | ✅ 1650 14→16 SM, 1650 SUPER 20→24 SM; the TU106-based 1650 `1f0a` special case fully opens 14→36 | See below |

Start with the easy-to-misread parts. What gets unlocked is the factory-clamped FP32-accumulate tensor path; FP16acc, INT8 and FP32 were always full speed, don't count them as unlocks. Die unlocking doesn't touch every TPC either — only healthy `[OFF]` ones come back; `[DEF]` and DISABLE_CP must be left alone, forcing them crashes the driver or throws illegal-address errors. As for Pascal and earlier, GA100, Hopper and RTX 50, the README rules them out outright: the Blackwell boot chain has no SEC2 section, there's no entry point at all.

That 30→44 tripped me up on the first pass. TU106 tops out at 36 SM, so 44 shouldn't fit anywhere — I initially logged it as a TU106 desktop 2060 result and the math kept failing. The answer sits on line 9 of turing-tpc-unlock-matrix.md: it's a Palit RTX 2060 KO Ultra, device `1e89`, die TU104-150-A1, full die 24 TPC = 48 SM, so 44 fits. Issue #415's real-machine record has GPC0, disabled as a whole group, revived by a two-pass PCIe FLR: 30→44 SM with 22 TPC, WMMA from 29.76 to 77.83 TFLOPS, OCCT zero errors. A 2060 on a TU104 die is the same brand-vs-die mismatch as a 1650 on a TU106 die. I kept that detour in the article on purpose: line 9 of that matrix lists every generation's full-die arithmetic — TU106 is 18 TPC for 36 SM, TU104 is 24 for 48 — and checking dies against that line keeps the compressed table from lying to you.

## The 1650: a mislabeled identity, confirmed

This is the best story in the repo. It wears the GTX 16 badge with 4GB of VRAM, a 90W power limit and device ID `10de:1f0a`, but the die is a complete TU106. At stock, 11 TPCs are cut: GPC0 disabled as a whole group, plus 5 more TPCs cut individually in fuse-shadow, read back as `STATUS before=[0x3f,0x15,0x5]`. The yield flags are zero — `DEFECTIVE` and `DISABLE_CP` both read 0. This cut was made on purpose.

After the unlock the tensor path goes from dead to alive. At stock, HMMA sits at 0.79 TFLOPS and FP16 eager runs 3.3× slower than FP32 — the tensor arrays were decoration. Per the repo, HMMA reaches 45.41 and 48.25 after the unlock, with a Secure Boot rerun at 57.35 and 61.43. On the gaming side, Cyberpunk DLSS Transformer2 goes from 20.19 to 71.39 fps and RT Medium from 11.87 to 32.41.

Do I believe the numbers? I went through the evidence pack. `docs/evidence/issue449-1f0a-tu106-gpc-tpc-1230/` holds 35 files: 10 per-frame Cyberpunk CSVs, a 79KB loader log, diag-readback.txt, SHA256SUMS.txt. Reporter ZuzeTt, submitted Dec 30, Gentoo with driver 620.85.02 GSP. The readback chain is written out plainly: `TPC-EDIT RESULT OK - active TPC 7 -> 18, SM 14 -> 36`, `active_gpcs=3`, all 8 PLM gates `OPEN`, and in-OS CUDA `multiProcessorCount` goes from 14 to 36. The two `[FAIL]` lines in the diag script are explained too — threshold assertions misfiring at the 36/36 full-die state. To be clear about my own limits: I did not recompute those CSVs frame by frame, and I didn't rerun the training on my machine. What I verified is that the files exist, the log statements agree, and the SHA-256 index is in the repo; the peak numbers themselves remain the reporter's claims.

<img src="https://img.freeaidog.com/images/blog/nv-uefi-unlocker-3060-12gb-throughput.webp" alt="Community shot of RTX 3060 12GB image-throughput before and after unlock — local re-encode of the repo evidence pack" />

## The strongest piece: a training A/B that only swaps boot state

The follow-up training report in that evidence pack is cleaner than any benchmark screenshot. Same 3M-parameter byte-level Transformer, WikiText-103 raw bytes, 6000 steps over 49.15M tokens, AdamW, seed 1337. The only thing that moves between the two runs is boot state: once without the stick on stock 14 SM, once unlocked at 36 SM. Same code, same 90W power limit, LACT curve pinned — and precision is automatic: `--precision auto` runs a microbenchmark over FP32/FP16/BF16 and picks the fastest dtype itself.

Same-precision controls first. FP32 eager drops from 139.71 to 91.39 ms/step, 1.53×; the compile path goes 105.57 to 64.94, token throughput 76,499 to 126,148, 1.65×. The FP16 row carries the real story: at stock, FP16 eager takes 461.15 ms/step, 3.3× slower than FP32, and the microbenchmark picks FP32 — whether the tensor path is dead is answered by that row alone. I sat on that line for half a minute. After the unlock the same automatic choice picks FP16: eager 8.6× faster, and at 25.55 ms/step against FP32's 64.94 it overtakes FP32 by about 2.5×.

The full 6000-step run now comes with its denominator: total wall time falls from 663.18s to 161.96s, 4.09×; steady compute runs 642.41s against 151.25s, 4.25×; mean step time 107.086 down to 25.213 ms. The repo's own report decomposes it so you don't conflate the two effects: about 1.6× from the same-precision hardware unlock, plus the FP32→FP16 AMP switch that was simply unusable at stock, where FP16 ran slower than FP32. Quality holds — val_loss differs by only 0.11% — and is that trustworthy? One seed over a 49M-token budget, and the repo's Limitations section flags the absence of multi-seed error bars, so read that 0.11% as noise, not a quality gain. Peak VRAM actually drops from 685.3 MiB to 399.7 MiB.

That A/B turns "is the tensor path alive" from folklore into an engineering variable. The 4GB VRAM and 128-bit bus remain hard ceilings — the bottleneck for feeding 36 SMs of tensor throughput sits on bandwidth and capacity — but the direction is verified.

The community side has more reproductions: a 3060 12GB on v2.1.6 with driver 617.42 gains roughly 62% to 75% image-generation throughput across resolutions, power going from 147.9W to 170.2W; a base 3080 owner reports 50%+ in a comment. The repo archives all 22 screenshots from 15 viewers, each with its original link and SHA-256; the two images above come from that index, re-encoded locally by me, with the original fingerprints in the repo's sources.json.

## Getting there: read-only precheck to USB stick

```bash
# Read-only precheck, changes nothing
# Windows: ssdiag-x86_64-windows.exe --inventory   no admin needed
# Linux:   python3 tools/diag-unlock.py --inventory no root needed

# Turing target choosing the GSP path: run once in an admin PowerShell and reboot
.\enable-turing-unlock.ps1

# Build the stick from the extracted release folder on the target machine
.\make-usbroot.ps1          # Windows PowerShell
bash make-usbroot.sh        # Linux / WSL / Git Bash
# Multi-generation machines: -Family 40 / 30 / 20 / 16, comma-separated, -Family all covers everything
```

Copy the contents of the generated `usbroot/` into the root of a FAT32 stick and keep the `v67-*.bin` unlock files. Boot from the board's one-time boot menu, press space or enter at the version screen; 30 seconds of inactivity aborts the transaction and hands back to the system bootloader. The target GPU going black or freezing its last frame is normal; the log lands in `loader.log` at the stick root. In the OS, check status with the `ssdiag` binary attached separately on the release page — it ships outside the main zip because it embeds an unsigned kernel driver and would trip antivirus heuristics on the whole package. Every cold boot needs the replay.

The failure protocol is in the README too: on STOP, anomalies or a black hang, do not retry in the same session; kill power completely, pull the stick, skip that boot entry, then follow the recovery doc. If Windows won't boot and throws `0xc000009a`, there's a separate lowmem handoff document.

## The pitfall ledger, straight from the FAQ

S3 sleep is incompatible — the resume path never sees the loader, so the unlock drops; use S4 or a cold boot. Secure Boot must be off, or you take the EFI self-signed trust route; the docs give A/B/C paths plus the `make-secureboot-cert` automation. Forcing `[DEF]` crashes the driver; only recover `[OFF]`. After an OVR TPC unlock, a plain disable-enable cycle brings Code 43. Thunderbolt eGPU has its own section. There's a triage path for Linux logs that go all green with no gain. A persisted install on the internal disk skips the stick, but that FAT32 partition stays writable in-OS and integrity-unprotected — the docs say not to let untrusted users touch it, and to have your BitLocker recovery key ready before shrinking or partitioning. The `pmxdrv.sys` security model has a must-read disclosure, and the unsigned kernel driver is not hidden anywhere.

## The engineering skeleton and how far I got

This repo doesn't look like a weekend script. The Rust workspace is split by crate, with loader, romcore, sim and tools each owning their lane; falcgen generates payloads from the protocol layer and pe-sbat is a native patcher for Secure Boot route B; emulator smoke tests are in there too. Over two hundred evidence directories are filed by platform, generation and board, and failures are kept on record — GA10x's `ResenseBlocked` is written straight into the matrix. Since Dec 29 there's even a 16/20/40 unlock championship whose official framing is a silicon lottery.

I did not line-review all the Rust, and the Python diag tool got a read-through only. Every TFLOPS and fps figure is author- or community-reported; what I verified is that the evidence chain is complete, the raw CSVs and logs live in the repo, and the SHA-256s check out. The hidden harvest is only on the TU106-based 1650 — TU116 and TU117 genuinely lack RT and tensor units. 4GB of VRAM means it can train a 3M model and can't move a real LLM.

The revert is real. So is the price: replay on every cold boot, Secure Boot has to move, S3 sleep drops the unlock. Want to try? Grab a spare card and run the read-only precheck first. Keep your daily driver out of it.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/nv-uefi-unlocker-gtx1650-tu106-gpc-tpc-unlock-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

