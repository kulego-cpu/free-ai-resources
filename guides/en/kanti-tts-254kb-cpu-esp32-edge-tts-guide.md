---
title: "254KB of English TTS on an ESP32: the Kanti Tiny sample-for-sample account"
description: "Kanti Tiny packs English text-to-speech, engine included, into 254KB. Plain C99, no runtime allocation, 24kHz mono, Apache-2.0. Its make test uses a fixed seed to compare sample counts and checksums across 50 sentences, and desktop, emulators and real C3/P4 boards produce the same samples. This breaks down how it stays this small, the three commands to hear a line, which boards are measured versus estimated, and the catch that the no-PSRAM path has not run on real hardware yet."
pubDate: 2026-12-30
author: "Admin"
category: "工程拆解"
lang: en
tags: ["Kanti-TTS", "Text-To-Speech", "ESP32", "Edge-AI", "Offline-AI", "C99"]
featured: false
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/kanti-tts-254kb-cpu-esp32-edge-tts-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


<img src="https://img.freeaidog.com/images/blog/kanti-tts-254kb-cpu-esp32-edge-tts-guide.webp" alt="Kanti Tiny — type a sentence and hear it, 254KB engine included, desktop and browser preview" />

## 254KB, engine included

Kanti Tiny squashes English text-to-speech down to 254KB, engine and all. Plain C99, zero malloc at runtime, 24kHz mono output, Apache-2.0. The repo kantiai/kanti-tts was created on December 27, and it passed 200 points on Show HN within two days.

I doubted it at first. A synthesizer that small usually trades away audio quality or only strings phonemes together. I kept the piece after reading the implementation and the tests. It didn't try to jam a neural net onto a microcontroller. It went a different way: do the heavy lifting up front into tables, then at runtime only look up and do a little math, and pin the random seed. Fix the seed, make every step deterministic, and the output becomes verifiable sample by sample.

## Small, and it never touches the heap

Two parts. g2p handles phonemes, kt handles synthesis, compiled separately. `kt_init()` runs once and expands a table of about 238KB into memory. Then every `kt_say()` call hands the `sink` callback at most 192 signed 16-bit samples. You write them to a WAV or feed them straight to your audio driver.

Fixed-length buffers, written in place. No malloc, no recursion blowing the stack, and it avoids libc paths that quietly allocate. Why care? Cortex-M, RISC-V and ESP32 chips have no MMU, and the heap is already scarce. If runtime behavior is predictable ahead of time, that gets you closer to what a microcontroller actually is than "how many gigabytes did we quantize the model into".

## What I actually look at is make test

```sh
make test
```

It takes the seed `0x5EED1234`, synthesizes 50 sentences from test/sentences.txt one by one, and compares each line's sample count and checksum against reference results. Only when every one passes does it print `50 of 50 sentences match, sample for sample`.

So what makes this worth anything? The native desktop build, a whole set of emulators for S3 and older ESP32, and the real C3 and P4 boards all land on identical samples. When you swap chips, you can pin the difference to a specific sample instead of guessing. For a voice component that has to live in firmware and might move to another board later, that beats any benchmark. Can desktop behavior move to an ESP32 unchanged? The test was designed around exactly that, and that is how they verify it.

## Three commands to hear a line

On macOS or Linux, get a C99 compiler ready, Clang or GCC, plus GNU Make. Then:

```sh
git clone https://github.com/kantiai/kanti-tts
cd kanti-tts
make kanti
./kanti "Your coffee is ready." kanti.wav
```

Drop `kanti.wav` into a player. For auto playback, `make say` tries `afplay` then `aplay`. The kantiai.com homepage has a browser box where you can type and listen first, before deciding whether to clone.

## The board ledger: measured versus estimated

BOARDS.md is blunt. Only C3 and P4 have run on real hardware. Most others come from emulators plus instruction counts, then estimated. The author warns outright that an emulator is not real chip speed, and asks you to open an issue with the board, the sentence and the seconds it took. Don't read an estimate as a measurement.

| Board | Fits | RAM bytes | Seconds of compute per second of speech | Basis |
|---|---:|---:|---|---|
| ESP32-P4 with PSRAM | Yes | 531,696 | 0.50 | real board, Olimex, all 50 sentences right |
| ESP32-C3 | Yes | 293,580 | 6.0 | real board, tables in flash, 9 runs all matched |
| ESP32-S3 N16R8 | Yes | 535,872 | 0.56 to 0.97 | dual-core estimate, 8MB PSRAM emulator |
| ESP32-S3 N8R2 | Yes | 535,872 | 0.60 to 1.09 | dual-core estimate, 2MB PSRAM |
| Teensy 4.1 | Yes | 518,384 | 1.4 to 7.2 | Cortex-M7 core-level estimate |
| NUCLEO-H743ZI2 | Yes | 518,384 | 1.8 to 8.9 | Cortex-M7 core-level estimate |
| Pico 2, Arm cores | Yes | 518,384 | 7.9 to 33 | Cortex-M33 core-level estimate |
| Pico 2, RISC-V cores | Yes | 518,400 | 14 to 85 | RISC-V core-level estimate |
| Old ESP32 WROVER | Yes | 518,400 | 5.0 to 23 | single core, slow |
| ESP8266 / STM32F407 / nRF52840 | No | | | won't fit |

Under 1 means the chip is faster than real-time playback, which is where the dual-core S3 lands. P4 measures 0.50, comfortable headroom. C3 is a low-end single core; 6.0 means synthesizing takes several times the audio duration in compute, so a button that speaks half a second late is fine, a live back-and-forth is not. Pico 2 on RISC-V wants 14 to 85, basically only good for pre-rendered long audio.

## What about no PSRAM

Boards like the S3 N8 without PSRAM have their own path. You expand the tables on your computer, burn them into flash and read them directly, so that RAM goes unused. It saves about 238KB of RAM and costs about 46KB more flash. With both cores, `kt.c` reserves about 275KB of RAM instead of about 513KB. In the emulator, this path also matched all 50 sentences sample by sample.

There's a version wrinkle too. Desktop and S3 build with ESP-IDF v5.5.2 and its gcc 14.2.0, while the no-PSRAM test program switched to v6.1.1. And the catch up front: this path has not run on a real board, and the author lists its speed as unknown. Being able to compile and verify behavior is not the same as being able to ship on hardware. Keep a question mark.

## Beyond C

Python: `pip install kanti-tts`. Node or browser: `npm install kanti-tts`, examples in kanti-sdk. Android has Kanti Voice, which reads web pages and works as a system voice, code in kanti-android-voice. What stays consistent is the API and the sample behavior. Is performance consistent too? No. Real board speed still only exists for C3 and P4; every other board you run yourself.

## What not to expect

English only. Chinese isn't supported yet. 24kHz mono is a clean synthetic voice, don't compare its naturalness to a cloud large model. The early 16kHz clip on the site sounds rougher, and the author draws that line himself. Flash sits in the 257 to 281KB range, and then you add your own program, Wi-Fi and audio output on top. Don't look only at the headline 254 and order the smallest-flash chip.

Should you put it in a product? Two hard gates first: English only, and whether you can accept its naturalness. Real speed is only measured on C3 and P4; the rest you have to run yourself. Pass both and it earns a spot in your toolkit. If not, keep using the cloud.

## Sources

- Site and browser preview https://kantiai.com/
- Engine and tests https://github.com/kantiai/kanti-tts
- Board matrix docs/BOARDS.md, no-PSRAM path docs/ESP32-S3.md
- Python and Node SDK https://github.com/kantiai/kanti-sdk
- Android https://github.com/kantiai/kanti-android-voice
- HN thread https://news.ycombinator.com/item?id=51104266

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/kanti-tts-254kb-cpu-esp32-edge-tts-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

