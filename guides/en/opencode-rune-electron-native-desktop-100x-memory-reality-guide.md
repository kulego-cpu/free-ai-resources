---
title: "OpenCode swapped Electron for its own Rune, but the numbers read backwards: 100× becomes 14.6×, 40MB becomes 255MB"
description: "OpenCode v2.6.0 says it dropped Electron and moved the desktop to a self-built framework called Rune, headlining up to 100× faster, as low as 40MB, zero Chromium at launch. I read that 923-point, 539-comment thread line by line and went through the changelog to the bottom. A few of those numbers do not hold: the 100× has no matched measurement, one user logged 255MB, zero Chromium still pulls down an engine of over a hundred megabytes, and a machine missing a couple of instruction sets cannot install it at all."
author: "Admin"
pubDate: 2026-12-18
category: 架构剖析
tags: ["opencode", "rune", "electron", "memory", "native-desktop"]
lang: en
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/opencode-rune-electron-native-desktop-100x-memory-reality-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


## Lay out the numbers first

On December 17 OpenCode shipped v2.6.0. Loud title: Goodbye Electron. The desktop moved from Electron to their own framework, Rune. Rune is written in Rust. The pitch runs long — up to 100× faster, as low as 40MB CPU and 90MB GPU in Windows Task Manager, installers up to 40% smaller, zero Chromium at launch.

Let me set the record straight first. Anything tagged up to or as low as is the official changelog's own wording. I have not installed v2.6.0; my machine is a Mac, and every figure below is copied out of that 923-point, 539-comment thread or the changelog itself.

The interesting bit: what people measured in the comments does not match the headline numbers. Not by a little.

<img src="https://img.freeaidog.com/images/blog/opencode-rune-electron-native-desktop-100x-memory-reality-guide.webp" alt="OpenCode v2.6.0 four headline numbers read backwards: 100x to 14.6x, 40MB to 255MB, zero Chromium to a hundred-meg engine, native to self-drawn widgets" />

First, an open question — what even is Rune? udbhavs asks it too. Did they move TypeScript to Rust, or is it another runtime like Bun? Nobody gives a clean answer. What is confirmable: it has its own repo at github.com/anomalyco/rune. sieve says Anomaly is building its own language too. Humans is blunter, calling it a marketing stunt they ship every couple of months. A company that writes coding agents, rewriting a framework and maybe a language on the side — that alone should make you park the "100× faster" before you buy it.

## Someone actually went looking for the 100×

The headline says up to 100×. seizethecheese did not let that slide. He went hunting for the evidence and pasted the hardest thing he could find.

It is a Windows warm-start, Electron-versus-Rune table. First frame 556ms to 38.1ms, about 14.6×. Editable-and-input-ready has its own bump. Neither near a hundred.

So the best public number is somewhere in the teens, and only for startup. The 100× in the title has no matched measurement. resonious nails how "up to" works: it claims up to 100×, so anything under 100× is technically accurate.

The real bottleneck is not here anyway. breuleux is blunt: the actual wait is the model answering. A snappier UI gets diluted to almost nothing in daily use. faangguyindia adds a jab: how many times a day do you even open this harness? Once, then everything after is waiting on the model. 14.6× or 100×, you are measuring a few hundred milliseconds of startup. The tens of seconds you spend waiting on the LLM — it does not save a single one.

## How 40MB gets measured

The memory line deserves the same prying. Official says as low as 40MB CPU, 90MB GPU. searealist looked at his own machine: 255MB at startup. He guessed a big chunk is the 4K image buffers for rendering the UI. But he could not say whether that 255 is resident set or includes GPU mapping, and I have no machine to check for him. Either way, that same part is where Electron's memory comes from too. So he lands a line: this 40MB claim is deliberately misleading. Did those saved gigabytes actually land on your machine?

Go one layer down and a long stretch of the thread is saying the same thing — saving memory is often a bookkeeping choice. adastra22 and vlovich123 both point out the system webview already sits in memory. Tauri uses it and counts it against itself, so it looks light. Electron ships its own Chromium, so it lands in the app's bill. incrudible goes flat: the "gigabytes saved" is fake, the cost just moves to another process. This fight already ran years ago when Tauri showed up. Rune just served it again. Same memory, a different accounting rule, and it swings by several times — so who is this 40MB even measured for?

Then "zero Chromium at launch." The changelog itself leaves the seam. It says: enable the browser feature and, shortly after start, the desktop downloads a browser engine of about 134 to 186MB in the background. Not loading at launch is one thing. Once you want a browser, it still downloads. Zero Chromium describes the default cold-start frame, not the app being free of any browser engine.

There is a subtler wording problem. dinkblam, in two comments, points out that Rune does not use the operating system's native controls; it draws its own windows, buttons, menus and text fields. If it draws them itself, then "native desktop" in the title does not hold. It is closer to a self-drawn UI that skips Chromium, not a native app that calls system widgets.

## The old-machine gate matters more than speed

Read to the bottom and you find the conditions that matter more than 100×. The changelog's breaking section is explicit; here are the key ones.

Desktop needs macOS 13.0 or newer. Windows 10 1803 or newer. Linux glibc 2.31 or newer. The harder line: the installer outright rejects x64 CPUs without SSE4.2 and POPCNT, and Intel Macs without AVX. That old ThinkPad you still use, that Intel MacBook not yet retired — they may not install this build at all.

The embedded Web UI has its own bar. It wants a browser with WebAssembly JSPI: Chrome or Edge 137+, Firefox 153+, Safari 27+. Want to run opencode serve and connect by browser? Too old won't work. Hard stop.

Plugins are a clean break this time. Old Electron and SolidJS-era GUI plugins all have to move to Psychoscript. The import path shifts from `@opencode/plugin/gui` to the gui-experimental set. The old GET plugin/gui endpoint no longer returns code, only local paths. Server and tui entrypoints still run. The GUI ones, you fix yourself.

I kept one concrete bug. A user on Windows hit a 35-second startup, HTTP 500, unable to reach the local server. They went through the issues and suspected antivirus blocking localhost. Changelogs do not write things like this. It is exactly what makes you swear in the first minute after install. These gates sound petty. Who do they filter out? People still on old hardware. Convenient, isn't it?

## My read

I am not against dropping Electron. Slack and Spotify have long been the heaviest Electron apps around, a few hundred megabytes without trying, and that has been worth complaining about for years. Plenty of people shout that Electron should die — not without reason. Memory getting re-accounted is real, and slashtom has it right: AI made memory expensive, which forced everyone to care about footprint again.

But on this version's specific numbers, my read is one line. The direction is fine; don't take the numbers at face value. They label it "up to," so you discount it as "up to." That should be common sense.

100× is an up-to, the best public figure is teens and startup-only; 40MB is tied to the system webview's bookkeeping rule, and someone actually measured 255; zero Chromium only means that frame without the browser feature, and turn it on and you still pull hundreds of megabytes. If anyone is blackening OpenCode, it is the changelog and these measurements doing it themselves — 40 is the official number, 255 is someone else's, and the two don't convince each other. Each talks past the other.

If you want a reason to copy their homework, check two concrete things first. One, whether Rune is actually stable. somewhatrandom9 and gwerbin both grumble in the thread that OpenCode is full of half-done features. This release ships a pile of experimental flags; maturity is its own question. Two, the accessibility regression jarjoura raises. Self-drawn widgets mean it has to rebuild what screen readers get from the OS for free. For people on assistive tech, that is a real downgrade. Not something a small patch wins back.

Every figure here carries its source — changelog wording or a named user's measurement. Whether your old machine is on the rejected list, and what Task Manager really shows after install: rather than ask me, open it once and look.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/opencode-rune-electron-native-desktop-100x-memory-reality-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

