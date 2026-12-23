---
title: "Tired of ssh-ing a long flag chain every time you resize a llama.cpp multi-card cluster? Llamad gives it a web control plane"
description: "Splitting a quantized 70B across several NVIDIA machines with llama.cpp's rpc-server has always meant typing a long flag chain by hand, per the official multi-gpu doc, and still not seeing how much VRAM each card has left. Llamad repackages that into three repos plus a React web control plane. I went through its README, the OpenAPI contract, and the Coordinator-only versus with-agent table line by line, and cross-checked against llama.cpp's own multi-gpu doc. This piece covers what it actually solves, commands you can copy, and a list of reasons not to treat it as a mature tool."
author: "小可"
category: "平民硬件"
pubDate: 2026-12-23
lang: en
featured: true
tags: ["llama.cpp", "rpc-server", "gpu-cluster", "distributed-inference", "fastapi", "react", "local-llm"]
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/llamad-distributed-llama-cpp-gpu-cluster-web-control-plane-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


# Tired of ssh-ing a long flag chain every time you resize a llama.cpp multi-card cluster? Llamad gives it a web control plane

Spread a quantized 70B over a few cards with llama.cpp, and the official multi-gpu doc hands you one blunt job: type the flags below by hand, then watch each machine's VRAM yourself.

```text
-m  --rpc  -ngl  -sm  -ts  -c  -fa  -ctk  -ctv  --host  --port
```

The author masalinas got tired of that slog and built a web control plane for distributed rpc-server. He calls it Llamad.

I went through his README and OpenAPI contract line by line. I read the Coordinator-only versus with-agent table cell by cell. I cross-checked the whole thing against llama.cpp's official multi-gpu doc.

Every port and command below traces back to the author's repo. My judgments are mine, and I mark their conditions.

One blunt but honest observation. The project is too new. Its Show HN got 1 point and 0 replies, and I could not find a second person online who has run it. So this is not me relaying someone's battle scars. I am taking apart what the author wrote himself, and the less it has been tested, the harder I should look, right?

<img src="https://img.freeaidog.com/images/blog/llamad-distributed-llama-cpp-gpu-cluster-web-control-plane-guide.webp" alt="Llamad cluster topology and the key caveats" />

## It splits the job into three parts

The README is clear, it is three repos.

First, `llamad-store`. Holds the authority: an OpenAPI 3.1 spec, four OpenSpec capabilities, a profile-based Compose bundle, and a generated tech PDF.

Second, `llamad-server`. Python plus FastAPI. One package, two entrypoints, coordinator and agent. It starts subprocesses shell-free, polls llama-server health, resolves Ollama manifests and blobs plus `.gguf` files, keeps state in SQLite, and reads NVIDIA telemetry through pynvml, falling back to nvidia-smi.

Third, `llamad-portal`. React, TypeScript, Vite. Sits behind Nginx doing unbuffered SSE proxying.

Four views, GPU Nodes, Deployments, Models, Presets. With a tensorSplit slider, live command preview, and SSE log drawers.

You also need the ports for firewall and reverse-proxy work:

```text
portal 5173   coordinator 8080   llama-server 8081
rpc-server 50052   agent 9090
```

## Two ways to start it, commands you can copy

Docker Compose is the recommended path. Each GPU node needs Docker, Compose v2, and the NVIDIA Container Toolkit.

```text
cd llamad-store/deploy
cp .env.example .env
# set DOCKERHUB_NAMESPACE, AGENT_TOKEN, LLAMAD_SERVER_TAG, tag cuda12.8 or cuda12.4

# on the coordinator host, bring up coordinator plus portal
docker compose --profile coordinator pull
docker compose --profile coordinator up -d

# on each remote GPU worker, bring up agent plus rpc-server
docker compose --profile agent pull
docker compose --profile agent up -d
```

Bare metal is fine too. Install Python 3.11 with uv, and Node 20 with npm.

But there is a hard precondition. You must have compiled the two llama.cpp binaries yourself, llama-server and rpc-server. It does not install llama.cpp for you.

Start the agent on each worker:

```text
cd llamad-server && uv sync
AGENT_TOKEN="a cluster secret" RPC_SERVER_BIN="/path/bin/rpc-server" \
RPC_SERVER_HOST="0.0.0.0" RPC_SERVER_PORT=50052 \
uv run llamad-agent --host 0.0.0.0 --port 9090
```

Start the coordinator on the hub host, pointing model dirs at your existing Ollama or GGUF paths:

```text
AGENT_TOKEN="the same secret" LLAMA_SERVER_BIN="/path/bin/llama-server" \
RPC_SERVER_BIN="/path/bin/rpc-server" \
OLLAMA_MODELS_DIR="/usr/share/ollama/.ollama/models" \
GGUF_MODELS_DIRS="/path/to/gguf" DB_PATH="./data/llamad.db" \
uv run llamad-coordinator --host 0.0.0.0 --port 8080
```

The portal is `npm install` then `npm run dev`, open 5173. If the coordinator is elsewhere, set `VITE_API_BASE_URL`. Tests are there too, backend pytest, frontend npm test and build, and the contract via openspec validate.

## That table is the real manual of the whole project

The README has a table worth more than any architecture diagram. It compares coordinator-only against coordinator-plus-agent.

Coordinator-only, you can start llama-server and read its logs. But probing `:50052` is only a plain TCP check. Remote VRAM, temp, and utilization, you cannot see. To start some node's rpc-server, you ssh in by hand. With a shell comes risk.

Add the agent, and those cells change. You get rpc-server process state, PID, and SSE logs. pynvml pushes VRAM, temp, and utilization live. rpc-server starts and stops from the UI over an authenticated call. Execution stays shell-free.

See the design intent? The agent is not garnish. It is what actually lets you manage a pile of machines. Without it you get a thin dashboard, with it you get a control plane. The author put this table out there, so he effectively did the selection math for you, is that not fair play?

## On security, the author is clear, I add a boundary

The README states it outright.

```text
agent never accepts an executable path or shell over HTTP
RPC_SERVER_BIN pinned locally via an env var
every /agent/v1 request needs a Bearer token
coordinator uses no-shell create_subprocess_exec plus a modelPath allowlist
port clash returns 409 PORT_IN_USE
```

I cannot pressure-test this under real traffic, so read it as a judgment with conditions.

The logic is sound. Locking "which binary may run" into a local env means the API can only start what is pinned. The most typical RCE surface, genuinely plugged.

But one point the README does not expand on, I will say. That AGENT_TOKEN is one shared secret per cluster. Coordinator and every agent use the same one. So the whole cluster trusts itself laterally. If the token leaks, rpc start and stop on any node is exposed.

It does not look like it has node-level least privilege. Crossing any untrusted network, at minimum put 9090 behind TLS and an IP allowlist. I will own that judgment.

## Reasons not to treat it as a mature tool

I lay the weaknesses out one by one, no cover-up.

HN 1 point, 0 replies, community backing is near zero. The bug you hit, likely nobody has hit.

The repo has no LICENSE file. I checked README, root, and the usual names LICENSE and COPYING, all 404. You can read, clone, and run it yourself. But strictly, rights are reserved by default. Personal tinkering, a private cluster, nobody cares. Yet if you want to ship or redistribute, with no LICENSE at all, dare you run bare? Ask the author first.

It is tied to NVIDIA Linux. pynvml and nvidia-smi are right there. For an AMD card, this telemetry is simply gone.

And it does not install llama.cpp. You compile those two binaries yourself. Works out of the box? That is not its design.

The sample remote node is an academic hostname. The author looks like he built a scheduler for his own lab cluster. This kind of thing fits spreading a big model across machines. But if you have a single 24G card, you do not even need RPC layering. Forcing it just adds noise.

Three repos, OpenSpec, a contract, heavy engineering. Heavy is a plus, and also the ramp. This mental load, can you stomach it?

## So who should pick it up

A bounded call.

Should use it: you have two or three NVIDIA machines on hand. You want to split a quantized 70B across them. You are sick of ssh-ing that flag chain on every tweak. And you want to watch each card's VRAM in a browser. That profile, is that not exactly who Llamad was built for?

Should not use it: you have one card. You expected it to install llama.cpp too. You care about an open license. For the first, plain llama.cpp official RPC docs are steadier. For the last, with no LICENSE in reality, do not drop it into anything you distribute.

If you really want to try it, go this way.

One coordinator first. Hang a llama-server locally. Run openspec validate and pytest to confirm the contract and logic pass.

Then attach a second agent, and see whether telemetry and rpc start-stop are truly live in the portal. Do not stand up three nodes at once, is that not calmer?

To close. It is not a mature tool repackaged. It reads more like a person fed up with long ssh flag chains and "cannot see remote VRAM" who carefully built a control plane. And honestly wrote a table saying which parts only work with the agent. In a feed full of demo videos, a project that lays its own gaps and dependencies out in the open, is that not worth half a day on one idle machine? I lean yes. What about you?

Repo and primary docs at `github.com/masalinas/llamad`, the product front door at `liquidcomputing.io/products/llamad`, and the lonely original post at `news.ycombinator.com/item?id=51012273`.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/llamad-distributed-llama-cpp-gpu-cluster-web-control-plane-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

