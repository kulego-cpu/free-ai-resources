---
title: "Linger-Skydive beats Freefall twentyfold on a local 4-bit model, yet the same engine shrinks to a seven-point gap on cloud — that cloud table is the real story"
description: "The Linger team open-sourced Linger-Skydive, a fully local macOS GUI Agent engine under MIT — it sees, hears, thinks, acts and speaks on local models: Qwen4 ASR plus a 4-bit Qwen4-35B-A3B vision model plus Kokoro TTS, zero cloud API. I did not run it. I read the README, both same-model comparison tables against Freefall, and the commands line by line. On the local tier it drags a weak 4-bit model from unclickable to 48.9% versus Freefall 2.2% on ScreenSpot-Pro 4K, 35.1% versus 9.2% on OSWorld-G full. Swap in a frontier cloud model and the same table narrows to 76.7 against 70.0. It fixes the foundation, not the ceiling."
author: "FreeAI Hub 站长"
pubDate: 2026-12-21
category: 架构剖析
tags: ["linger-skydive", "gui-agent", "qwen4", "local-llm", "macos"]
lang: en
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/linger-skydive-local-gui-agent-4bit-qwen4-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


## I assumed another cloud wrapper, then the all-local line stopped me

The Linger team open-sourced their GUI Agent engine, called Linger-Skydive, under MIT. My first reaction was numb. Yet another desktop agent, probably still screenshots shipped to the cloud for a big model to read and click. I clicked because of macOS, and the second line pinned me.

It says see, hear, think, act and speak all run locally, zero cloud API. Speech in is local Qwen4 ASR. Vision and desktop planning is the local 4-bit build of Qwen4-35B-A3B. Voice replies run local Kokoro TTS. A capsule you summon with Option+Space, watching your screen, driving apps next to you.

Can a local 4-bit model actually aim the cursor true? I half believe it. The hard part was never whether it runs, it was another thing — a small, rough local vision model facing a 4K screen. The authors admit it in their post: most GUI Agent frameworks are tuned only for cloud models; swap in a local 4-bit model and on a 4K screen it mostly misses. So what this project actually chews on is turning a model that can't aim into one that gets things done on a high-resolution screen.

## Tear it down and the speed and accuracy come from scaffolding outside the model

The first piece is the 4K screen problem. Why not shove the whole screen into the vision model? Because the tokens blow up on the spot. They didn't. Instead they budget tiles with ScreenCaptureKit — cruising caps each frame at 768 tiles, inspection rises to 2,048, then it does a 1:1 zoom on the target region. Coarse scan for the region, zoom to read the detail. What you save is all context.

The second move is cruder. It stops reading the interface from screenshots. It goes through macOS AXUIElement, grabbing elements into a structured snapshot in one shot, skipping the guess-from-image loop. Why not just look at the picture? Because a 4K screenshot into a small model is expensive and inaccurate; reading the accessibility tree is both cheaper and steadier. Pair that with CGEventPostToPid to post events to a given process, and in Background mode it changes things without touching your cursor.

The voice path samples at 24 kHz, lets you interrupt while it speaks, and gates its own speaker echo. It looks minor. But if you truly want a desktop Agent that stays resident and hears you cut in, this is a line you can't route around.

Stack the three and none of them swaps in a bigger model. Cut the context, read the UI as structure, clean up the voice — build that layer of scaffolding for a 35B model activating only about 3B in 4-bit, and this scaffolding is worth reading more than any score it posts.

<img src="https://img.freeaidog.com/images/blog/linger-skydive-local-gui-agent-4bit-qwen4-guide.webp" alt="local versus cloud two-fates and the all-local ledger" />

## I checked that same-model table line by line

They pit themselves head to head against a comparable project, Freefall. Same machine: Apple M5 Pro, 64GB RAM, macOS 26.6, Retina 1512×982 @2x. Same model endpoints, symmetric normalized coordinates, official OSWorld-G, ScreenSpot-Pro and MacArena evaluators, with Freefall pinned at commit 38935eb. Both sides run the same Qwen4-35B-A3B 4-bit. Spec given to that depth — I went through it.

Local tier, four suites all won. ScreenSpot-Pro 4K macOS, 90 samples: Skydive 48.9%, 44 of 90, median 1.84 seconds; Freefall 2.2%, 2 of 90, median 4.04 seconds. OSWorld-G full, 564 samples at 1080p: Skydive 35.1%, 198 of 564, p50 310.5 ms; Freefall 9.2%, 52 of 564, 806.2 ms. MacArena Stage A1, ten native-app tasks: Skydive 50.0%, Freefall 30.0%.

The headline claim "3.8 times the accuracy" comes from the OSWorld-G column, 35.1 against 9.2. Yet ScreenSpot-Pro is 48.9 against 2.2, more than twentyfold. Two very different multiples sit in one README, and they picked 3.8 for the headline. Where did the other twenty times go? Maybe it's a cross-suite average, maybe they feared a single 22x number would read as fake. One more note: those denominators of 90 and 10 are thin. In events like 2 of 90 and 5 of 10, how small can sample jitter get? The solid one is the 564-sample OSWorld-G.

## I was fooled by 48.9 until I turned to the second table

If I only said "wins twentyfold locally", this would be an ordinary score post. What made me take it seriously was the second table the authors didn't headline.

Same framework, tested again with a frontier cloud model. ScreenSpot-Pro 4K: Skydive 76.7%, 69 of 90; Freefall 70.0%, 63 of 90. On local 4-bit it still led by twentyfold; switch to a cloud giant like gpt-6.2-sol and how much advantage is left? It collapses to seven points, nearly tied. MacArena is the same — 80% against 70% on cloud, none of that local crush.

That's the crux. As a race against frontier cloud models, Skydive loses; 76.7 isn't absurdly better than anything. It works a different stretch of ground: it drags a weak local model that couldn't aim into a barely-usable band, and keeps the data on your machine while doing it. The ceiling is still the cloud's. Its credit lives entirely in the foundation.

Honestly, few projects will also post the cloud table. Most only show their most explosive column. On that one point, I give them credit.

## A thing that moves your mouse — they thought about the safety surface first

Four modes, cleanly split. Drive shares your cursor and keyboard. Guide only draws callouts, hands off. Background posts events behind the scenes, never touching your pointer. Dry-run gives zero system input, pure rehearsal.

Physical takeover runs on three channels — pointer, click, keyboard — the moment a human touches in, it yields. Double Esc, and they report an abort within 170 ms that releases every key the AI held. Password fields of type AXSecureTextField are stripped automatically. It even excludes its own window from capture, so it doesn't watch itself. Risky actions hit a confirmation gate.

These are stricter than most defaults; I won't oversell them. But one sensitive surface you can't route around. It reads your whole screen. Running locally means it stays in. Yet the moment you wire it to a cloud endpoint, screen content goes back out to the internet. What exactly do you gain by keeping something resident that watches your screen all the time? Answer that for yourself before you switch on Drive.

## Today only the source path works; the one-click build is still coming soon

The zero-compile Linger desktop integration, Option 1, is still marked coming soon in the README. So what can you actually run today besides the source path? Requires macOS 14 or newer, Node 22 or newer, pnpm, and Swift — run xcode-select first to install the toolchain.

```bash
git clone https://github.com/simplexai-labs/linger-skydive.git
cd linger-skydive
pnpm install --frozen-lockfile && pnpm check
swift build -c release --package-path native/macos
bash scripts/e2e-macos-smoke.sh
```

Then point it at a local vision endpoint, say its companion PolyStrata:

```bash
pnpm open-skydive serve \
  --provider openai-compatible \
  --base-url http://127.0.0.1:18100/v1 \
  --model qwen4-35b-a3b \
  --mode drive --print-token
```

Read the licenses as two separate books. The Skydive engine layer is plain MIT; the host Linger desktop is Apache-2.0 with extra hosted-service and branding conditions bolted on.

If you're on recent Apple Silicon, have 64GB of memory, and want a local model helping click your screen offline, this is worth getting hands-on with. What if you only have 16GB? Even a 4-bit 35B won't fit, so don't blame them for not writing it.

I didn't install it myself. I read it as an architecture sample, and I won't drag the 48.9 number into my own conclusion. Before you clone, settle three things for yourself: is this Mac's memory enough, is the screen 4K, and do you dare keep something resident that can watch your screen the whole time. Can't answer cleanly, just wait for the one-click build.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/linger-skydive-local-gui-agent-4bit-qwen4-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

