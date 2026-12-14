---
title: "Bellbird: a 2-star beta that dares to shove a 2.0B voice model onto a phone NPU for 2.3 hours of screen-off reading"
description: "Bellbird is a personal open-source offline Android reading engine that runs VoxCPM2 2.0B straight on the phone's NPU, feeds Legado and other readers, with zero INTERNET permission. I read its README and BENCHMARKS.md in full — the author posted real-device power, TTFA, peak memory, even SHA256. It's only 2 stars, built two days ago, first version verified on Snapdragon 8 Elite alone. Whether to install — the ledger is below."
author: "FreeAI Hub Admin"
category: "架构剖析"
pubDate: 2026-12-14
tags:
  - "on-device TTS"
  - "VoxCPM2"
  - "Android NPU"
  - "KleidiAI"
  - "offline"
  - "Legado"
featured: true
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/bellbird-ondevice-voxcpm2-2b-android-npu-offline-tts-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


<img src="https://img.freeaidog.com/images/blog/bellbird-architecture.webp" alt="Bellbird phone NPU voice engine and chip ledger" />

First, a no-hype framing. Bellbird is not some tens-of-thousands-star tool polished by a crowd. I curled its GitHub API. 2 stars. Created 2026-12-12, two days ago. Currently v0.1.0-beta.1. The first APK recognizes one chipset.

But what it does is worth a look. It takes the **2.0B VoxCPM2 speech model and runs it offline directly on an Android phone's NPU**. Then registers it as a system TTS engine, feeding readers like Legado, Jingdu Tianxia, Moon+. Screen-off continuous listening, all along with **zero INTERNET permission**. The core is Rust plus Arm KleidiAI plus NPU ABI v3.

Why does a two-day-old personal beta deserve a teardown? Because it keeps a BENCHMARKS.md under the README. Real-device power, first-audio latency, peak memory, which chips aren't verified yet — each one listed. That willingness to lay the numbers out is rarer than products that only look good packaged.

## The hard ledger is the point

The author gives single-device real measurements, units marked finely. I relay them as-is. The lens is clear: **he measured these himself on a Xiaomi 15 and a Redmi K60**. I have no such phone, didn't reproduce. How much you trust the figures, you weigh yourself.

The default Full-NPU, B=1 path: prefill 112 ms, first-audio TTFA 232 ms, speed RTF 0.625 — under 1 means faster than real time, so 1.60×. Peak resident memory 717 MB, whole-device unplugged power 4.41 W.

The one closest to daily use is the Legado screen-off read. 1.2× speed, about 89% NPU duty, whole-device power 3.59 to 4.44 W. In battery terms, about 21% drained per hour. The body climbs from 37°C to 42.8°C, peaks at 44.1°C, ran for 2.3 hours. Pause it, and it snaps straight back to 0.15 W, drain to zero. He named that zero background leak.

Then the design I read twice. The author opens a B=4 batch path. It packs four sentences together and amortizes weight loading across them. Power drops to 2.50 W, another 40% under B=1. The body actually cools 0.3°C during playback. The cost? RAM rises to 2.2 GB.

The real architectural teeth hide in the Redmi K60 row. It runs on Snapdragon 8+ Gen 1, Hexagon v69 — and the author flags a hard fact: **this NPU has no native W4A16 instruction**. So the six-step W8A16 scheme hits a hardware compute floor. Best case 1.37 RTF, 3.18× faster than pure CPU, yet it can't break 1.0. What do you do without the instruction? He doesn't jam W8 into the HTP to spin; he goes a 2-step MeanFlow distillation. That causal chain — which chip lacks which instruction, so it must lean on distillation rather than stacking precision — is the most engineer-written thing in the whole README.

## What those two 0.00% actually measure

The README headline throws **0.00% CER, 0.00% SER**, very flashy. But what these measure needs saying.

CER is character error rate, SER is sentence error rate, Pinyin SER is at the pinyin layer. The author's method: feed the synthesized speech back into a SenseVoice-Small model, blind-transcribe to text, diff against the source, count misread characters. DEL=0 means no dropped characters. It measures "did it read every character right and whole," not "does the voice sound good, does it sound like a real announcer."

Isn't that distinction the key one? CER at zero means it reads accurately, skips nothing, doesn't blur. But whether the timbre sounds natural or suits your taste is a separate matter — you can't stamp that with a percentage. The author doesn't overreach either — he gives studio-clean 48 kHz, no clipping, no pops, verifiable engineering notes, not a verdict of "pleasant." When you read it, don't auto-complete 0.00% CER into "perfect audio."

The support side, he draws clearly too. There's a Device Map, keyed by SoC, not brand. Snapdragon 8 Elite — that is SM8750 — is Verified. The 8+ Gen 1 in the Redmi K60 is also Verified. But the newer 8 Elite Gen 5, 8 Gen 3 are only Compat, first real-device reports not in yet. What about MediaTek Dimensity? Kirin, Exynos, Google Tensor? Basically CPU fallback ready, plugin slot open, waiting on community. In plain terms — **NPU acceleration is, hard cash, only verified on two or three flagship chips**. Other models either take Arm KleidiAI's pure-CPU offline synthesis or still wait for someone to fill the table.

## Whether to install, set expectations first

Do you actually want it? Think first. If your phone happens to be Snapdragon 8 Elite — Xiaomi 15, OnePlus 13, iQOO 13 and that batch — you want offline Legado listening before bed and won't hand reading data to any cloud, then this zero-permission, on-device NPU route hits the need dead-on. You can also drop in a few seconds of audio for zero-shot voice cloning, or describe a new voice in plain text and save it to a local voice library.

Not on Snapdragon 8 Elite? Install that 2.5 MB, zero-permission Bellbird-Detect.apk, spend a minute verifying. See whether your SoC is Verified, Compat, or CPU-fallback only. The APK itself is 1.59 GB — you think that's a light download? The 2.0B model ships whole inside the phone, no cloud-slimming. Clear space before installing.

Three things I put on the table. One, this is a two-day-old, 2-star personal beta, not a community-validated mature solution. The author is still collecting device reports; installing it means you're running alongside a very early project. Two, the license is a bit twisted. README and the LICENSE link both say Apache 2.0, yet the GitHub API reads it as NOASSERTION. Most likely the LICENSE file isn't auto-detected. For real commercial use, click in and look first. Three, power, latency, the 0.00% — all self-reported on one or two of the author's devices. I couldn't reproduce; swap your phone, your temperature, the numbers move.

My call lands on one contrast. It's new, it's personal, the support is narrow — those are short planks, and I won't paper them over. Yet a two-day-old beta is willing to throw TTFA, peak memory, watts, temperature curves all into the repo. It even states "which chip lacks native W4A16 and can only lean on distillation," and ships a chip table that marks untested ones as Compat. The download even carries SHA256SUMS to verify. For a repo two days old, the numbers, the figures, the checksum are all there — the ledger is squared first. What it set out to do is plain: a 2B voice model on the phone, listening fully offline. This isn't a slide deck — a real device ran 2.3 hours of screen-off reading.

If you do move in, check these. Is your SoC actually Verified in the Device Map? If not, run Detect.apk first and expect CPU fallback. After install, run a screen-off stretch on your own Legado and feel how the 21%/h lands on your device, and how hot it gets. Can you trust that CER zero for how it sounds? Go to its listen page and let your ears decide. Of these three, README answers the first; the other two are up to your phone and your ears.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/bellbird-ondevice-voxcpm2-2b-android-npu-offline-tts-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

