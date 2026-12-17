---
title: "llama-swap: when one card can't hold the models you want running at once, it spins a backend up on request and unloads it when idle to free VRAM"
description: "mostlygeek's llama-swap is a Go gateway — one binary, one config — that hangs llama.cpp, vllm, ComfyUI and whisper off a single OpenAI and Anthropic compatible endpoint, starting a backend on demand and auto-unloading it once idle past ttl. I read the README, the issues and the v284 release notes, and did a VRAM arithmetic pass with public weight sizes — how it frees memory, where the cold-start and long-request-timeout traps sit, and to whom it forwarded your API key before v284. I never ran it; performance follows the docs."
author: "Admin"
category: "平民硬件"
pubDate: 2026-12-17
tags:
  - "llama-swap"
  - "llama.cpp"
  - "local models"
  - "VRAM"
  - "OpenAI compatible"
  - "model routing"
featured: true
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/llama-swap-on-demand-model-hotswap-vram-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


<img src="https://img.freeaidog.com/images/blog/llama-swap-on-demand-model-hotswap-vram-guide.webp" alt="llama-swap spinning up backends on request and auto-unloading past ttl to rotate VRAM" />

Start with the arithmetic. You've got a 24G card. You want to rotate three jobs — Qwen3-30B-A3B for code, Flux for images, whisper for transcription. Rough weight sizes from each vendor's page: Qwen3-30B-A3B at Q4_K_M runs a bit over 18G. Flux.1-dev fp8 about 12G. whisper-large-v3 about 3G. That's near 33G added up. The card is 24G. Where do the extra 9G come from? They don't. This isn't a tuning problem; it physically won't fit.

Either you keep one up at a time, `Ctrl-C` it and start the next, back and forth, or you get something to manage that for you. mostlygeek's llama-swap is exactly that. It stands one entry in front, OpenAI and Anthropic compatible. Behind it, it spins up the backend your request names, and once that model sits idle past a timer, it unloads and hands the VRAM to the next.

Let me state this piece's provenance. I read the README, went through the issues and the v284 release notes, and confirmed it's MIT with about six thousand stars. But I never built a running setup on my own machine. So I can't tell you how many seconds a switch takes or how much unload actually saves. Timings below are qualitative; the memory math is mine, from public sizes.

## One binary, one config

Written in Go, zero external dependencies. The README says it straight: one binary and one configuration file. The minimal config is four lines:

```yaml
models:
  model1:
    cmd: llama-server --port ${PORT} --model /path/to/model.gguf
```

`models` holds every entry. `model1` is the ID you call. `cmd` is how to launch the backend. `${PORT}` it fills itself. That's it, it runs. Three ways to install. macOS and Linux: `brew install llama-swap`. Prebuilt binaries: the release page has Linux, Mac, Windows, FreeBSD. Full suite: a unified container — llama-server, ik-llama-server, whisper.cpp, stable-diffusion.cpp all built from source alongside llama-swap, with CUDA 12, CUDA 13 and Vulkan multi-arch tags.

```bash
docker pull ghcr.io/mostlygeek/llama-swap:unified-cuda13
```

It ships a `/ui/` web page. You can try models in a Playground and browse request metrics. Pure CLI isn't hard, but that page spares you guessing from the yaml which model is live right now.

## How the VRAM actually gets freed

The lifecycle is start-on-request, unload-when-idle. A request names a model; if no backend is up, llama-swap starts the process — that's the big VRAM cost. It forwards the request to the real backend, returns it to you. Once the model passes `ttl` untouched, it drops the process and the memory opens up. So you can list five models yet hold only the one in use at any moment. It's not cramming five into the card; it's queueing them, each taking a turn — what it saves is the simultaneity, not the total.

Finer knobs exist. `ttl` sets the idle time before unload. `hooks` preload standing models at startup to dodge the first cold load. `matrix` runs some models concurrently via a small custom DSL. `profiles`, `selectors` and `peers` handle routing across instances. To free memory by hand:

```bash
curl -X POST localhost:8080/api/models/unload   # drop everything running
curl -X POST localhost:8080/api/models/pause    # unload and reject new inference until resumed
```

## Two traps the docs and issues spell out

First, cold start. Switching to an unloaded model means spawning a process and reading weights from disk into VRAM — you're blocked during that. How long depends on weight size and disk speed. I can't measure it, so no seconds. But every switch makes you wait that gap — can you stomach it? People are fighting this timing in the tracker: #97 asks for a delay window between requests, #611 for configurable unload delay and model priority, still moving in recent issues. So how big should ttl be? Honestly it tracks how often you switch — set it short and switching back reloads; set it long and VRAM sits occupied for nothing.

Second, long requests tripping the proxy timeout. llama-swap sits as a proxy between you and the backend. A slow first token or a long request easily hits the timeout. The issue trail is thick here: #735 wants a per-model ackTimeout keep-alive for slow upstreams, #519 and #619 chase configurable HTTP timeouts, #1466 even has an open item saying the real timeout defaults still aren't in the config example. So the defaults aren't spelled out yet. If you run inference that stalls a long time, don't count on no-drop-out of the box.

One more worth knowing, just fixed in v284. The release notes say: before v284, the `Authorization` or `x-api-key` header in your request was forwarded on, as-is, to peers and third-party APIs. v284 strips it by default; passthrough now needs the peer to explicitly set `enablePassthroughAuth`. Local models mean nothing leaks? Exactly the opposite. The old version was handing your keys outward, especially if you ran multi-instance peering or fronted external APIs. Don't leave it exposed — upgrade past v284, then tighten the access surface.

```bash
# preload standing models with hooks to dodge cold start
# external API or multi-instance: confirm you're past v284, don't let it pass keys
```

## What it can't rescue

Say it flat: it fixes "several won't fit at once", not "one model alone exceeds VRAM". That boundary is hard. The model you want to run, weights plus context KV cache, may already exceed 24G on its own — then whether ttl unloads is beside the point; the weights are still there and context still eats VRAM. Run a 32B at Q4_K_M on 24G: weights take a dozen-plus gigabytes, push context to 32k and cache stacks on a few more. That config needs a drop to Q3 or layer-offload first — a swap gateway can't save it.

## Who should run it, and where to start

It fits one kind of person: a card genuinely crowded with models you want, and you're done with manually killing and restarting each swap. If it's one Qwen resident for coding, installing this just adds a layer for you to tune and debug. And if your VRAM is big enough to hold two or three staples at once — why bother with a gateway? Manual switching costs you seconds; skip the noise.

To actually set it up, don't lay out ten models at once. Pick one you use daily and one occasional, get `cmd` and `${PORT}` working, confirm the switch comes up. Then touch `ttl` — don't slap down a few dozen seconds; start generous, watch how often you switch over a few days, then tighten. And how much it really saves — just copy the VRAM number from `nvidia-smi` before and after a switch, doesn't that beat my second-hand account?

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/llama-swap-on-demand-model-hotswap-vram-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

