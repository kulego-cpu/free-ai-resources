---
title: "llama.cpp 多卡集群不想每改一次就 ssh 一串 flag？Llamad 给了个网页控制面"
description: "把 70B 量化模型用 llama.cpp 的 rpc-server 切层铺到几台 NVIDIA 机器上，过去只能照官方多卡文档手敲一长串 -m、--rpc、-ngl、-sm、-ts、--host、--port，还看不到每台卡剩多少显存。Llamad 把这套拆成三个仓库加一个 React 网页控制面。我把它的 README、OpenAPI 契约、Coordinator-only 与 Coordinator+Agent 对照表逐行抠过，并拿 llama.cpp 官方多卡文档交叉核对，讲清它到底解决什么、命令怎么抄、以及一堆别当成熟件上的理由。"
author: "小可"
category: "平民硬件"
pubDate: 2026-12-23
lang: zh
featured: true
tags: ["llama.cpp", "rpc-server", "GPU-集群", "分布式推理", "FastAPI", "React", "本地推理"]
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/llamad-distributed-llama-cpp-gpu-cluster-web-control-plane-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


# llama.cpp 多卡集群不想每改一次就 ssh 一串 flag？Llamad 给了个网页控制面

用 llama.cpp 把量化 70B 切层摊到几张卡。官方多卡文档给的活儿就一句话：手敲下面这串，每台再自己盯显存。

```text
-m  --rpc  -ngl  -sm  -ts  -c  -fa  -ctk  -ctv  --host  --port
```

作者 masalinas 嫌这套太磨人，索性给分布式 rpc-server 配了个网页控制面，起名 Llamad。

我把他的 README 和 OpenAPI 契约一行行抠过。那张 Coordinator-only 与加 agent 的对照表，我逐格看了。又拿 llama.cpp 官方多卡文档做了交叉核对。

下面这些端口和命令，都能回作者仓库查到出处。我的判断，我标条件。

再给你一句不太好听但真实的观察。这项目太新，HN 只有 1 分、0 回复，全网我扒不出第二个跑过它的人。所以我不是在转述谁踩过的坑。我在拆作者自己写的东西。越没人验证过，越该较真，对吧？

<img src="https://img.freeaidog.com/images/blog/llamad-distributed-llama-cpp-gpu-cluster-web-control-plane-guide.webp" alt="Llamad 集群拓扑与要点" />

## 它把这事拆成了三块

README 写得清楚，是三个仓库。

第一块 `llamad-store`。放权威契约。一份 OpenAPI 3.1.0 规范管 `/api/v1` 加 SSE。四份 OpenSpec 能力说明，分别管 REST 接口、GPU 节点 agent、网页门户、容器交付。再加基于 profile 的 Compose 包，和一份生成的技术 PDF。

第二块 `llamad-server`。Python 加 FastAPI。一个包两个入口，coordinator 和 agent。它用 no-shell 起子进程，轮询 llama-server 的 `/health`，解析 Ollama 的 manifest 和 blob，还有 `.gguf` 文件。状态落 SQLite，显卡遥测走 pynvml，拿不到再退回 nvidia-smi。

第三块 `llamad-portal`。React 加 TypeScript 加 Vite。套在 Nginx 后面做不缓冲的 SSE 代理。

四个视图：GPU Nodes、Deployments、Models、Presets。带 tensorSplit 的滑块、实时命令预览、SSE 日志抽屉。

端口你也得记一下，配防火墙和反代用得着：

```text
portal 5173   coordinator 8080   llama-server 8081
rpc-server 50052   agent 9090
```

## 两条起法，命令可以直接抄

官方推荐 Docker Compose。每台 GPU 节点先备好 Docker 和 Compose v2。还得有 NVIDIA Container Toolkit。

```text
cd llamad-store/deploy
cp .env.example .env
# 填 DOCKERHUB_NAMESPACE、AGENT_TOKEN、LLAMAD_SERVER_TAG，tag 取 cuda12.8 或 cuda12.4

# 协调节点起 coordinator 加 portal
docker compose --profile coordinator pull
docker compose --profile coordinator up -d

# 每台远端 GPU worker 起 agent 加 rpc-server
docker compose --profile agent pull
docker compose --profile agent up -d
```

裸机也行。先装 Python 3.11 配 uv，再装 Node 20 配 npm。

可有个硬前提。机器上这两个二进制，你得先编好。llama-server 和 rpc-server。它不替你装 llama.cpp。

每台 worker 起 agent：

```text
cd llamad-server && uv sync
AGENT_TOKEN="一个集群密钥" RPC_SERVER_BIN="/path/bin/rpc-server" \
RPC_SERVER_HOST="0.0.0.0" RPC_SERVER_PORT=50052 \
uv run llamad-agent --host 0.0.0.0 --port 9090
```

协调节点起 coordinator，模型目录指你现成的 Ollama 或 GGUF 位置：

```text
AGENT_TOKEN="同一个密钥" LLAMA_SERVER_BIN="/path/bin/llama-server" \
RPC_SERVER_BIN="/path/bin/rpc-server" \
OLLAMA_MODELS_DIR="/usr/share/ollama/.ollama/models" \
GGUF_MODELS_DIRS="/path/to/gguf" DB_PATH="./data/llamad.db" \
uv run llamad-coordinator --host 0.0.0.0 --port 8080
```

portal 就 `npm install` 再 `npm run dev`，浏览器开 5173。coordinator 不在同机，就设 `VITE_API_BASE_URL`。测试也齐：后端 pytest，前端 npm test 加 build，契约 openspec validate。

## 那张对照表，才是这项目真正的说明书

README 有张表，比任何架构图都值得看。它对比只用 coordinator 和加上 agent。

只用 coordinator，你能起 llama-server、看它的日志。但探 `:50052` 只有一个最朴素的 TCP 探活。远端的显存、温度、利用率，看不到。要起某台的 rpc-server，你得 ssh 上去手来。有 shell，就有风险。

加上 agent，这几格全变了。rpc-server 的进程态、PID、SSE 日志都有了。pynvml 实时把 VRAM、温度、利用率推上来。rpc-server 能从界面直接起停。执行也走 no-shell。

看出设计意图了吗？agent 不是锦上添花。它才是把一堆机器管起来的关键。没有 agent，你顶多有个薄看板。有 agent，才谈得上控制面。作者把这张对照表摊开写，等于把选型的账替你算了一遍，这不够厚道吗？

## 安全这块，作者声明得清楚，我也补两句边界

README 明写了几条。

```text
agent 不收 HTTP 传进来的可执行路径或任意 shell
RPC_SERVER_BIN 用本地环境变量钉死
每个 /agent/v1 请求都要 Bearer <AGENT_TOKEN>
coordinator 用 no-shell create_subprocess_exec 加 modelPath 白名单
端口冲突返 409 PORT_IN_USE
```

这套设计我没法在真实流量下替你验，只能按成立条件读。

但逻辑是自洽的。把"能跑什么二进制"的权力关进本地 env。接口就只能起钉死的东西。最典型的 RCE 面，确实被堵住了。

可有个点 README 没展开，我得说。那个 AGENT_TOKEN 是一台集群一个共享密钥。coordinator 和所有 agent 用同一个。这等于集群内部横向互信。token 一旦泄露，任意节点的 rpc 起停都暴露。

它没有节点级最小权限的样子。要跨不可信网络，至少把 9090 架在 TLS 加 IP 白名单后面。这个判断我担着，行吗？

## 别当成熟件上生产的几条理由

软肋我一条条摆，不替它藏。

HN 1 分 0 回复，社区背书几乎为零。你踩到的坑，多半没人踩过。

仓库没有 LICENSE 文件。我在 README、根目录翻遍 LICENSE、COPYING 那几个常见名，都是 404。代码能读、能 clone、能自己跑。但严格讲，默认保留所有权利。个人折腾、自建集群用，没人在意。可你要商用或二次分发，LICENSE 都没有，敢裸奔吗？先找作者把许可要明白。

它绑 NVIDIA Linux。pynvml 和 nvidia-smi 摆在那。A 卡用户这套遥测直接没了。

而且它不装 llama.cpp。你得先自己编译好那两个二进制。开箱即用？不是它的定位。

示例里的远端节点是个学术机域名。作者像是拿实验室集群自己造的调度台。这类东西对多机摊大模型很对味。可你要是只有一块 24G 卡，根本用不上 RPC 切层。硬上反而添乱。

三仓库加 OpenSpec 加契约，工程做得很重。重是优点，也是上手门槛。这心智负担，你受得了吗？

## 到底谁该拿它上手

给个带边界的判断。

该上的：你手边攒了两三台带 NVIDIA 卡的机器。想把量化 70B 切层铺开。又烦透了每调一次就 ssh 敲那串 flag。还想在网页上盯着每台显存。这画像，Llamad 不就是照着它做的吗？

不该上的：只有一块卡的。指望它顺带把 llama.cpp 装好的。在意开源许可证的。前一种，拿 plain llama.cpp 官方 RPC 文档手搓更稳。后一种，在没有 LICENSE 的现实下，别把它塞进要分发的产品里。

真要试，我建议这么走。

先一台 coordinator。本机挂个 llama-server。跑一下 openspec validate 和 pytest，确认契约与逻辑通。

再挂第二台 agent，看遥测和 rpc 起停在 portal 上是不是真活。别一上来就三台齐铺，稳一点不好吗？

一句收口。它不是把一个成熟工具重新包装。它更像被 ssh 长命令和"看不见远端显存"烦透的人，认真造了张控制面。还诚实写了张"哪块得靠 agent"的对照表。在满屏 demo 视频的时代，这种把短板和依赖一起摊开的项目，值不值得你拿一台闲置机试半天？我倾向于值。你呢？

仓库与一手文档在 `github.com/masalinas/llamad`，产品门面在 `liquidcomputing.io/products/llamad`，那条冷清的原帖在 `news.ycombinator.com/item?id=51012273`。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/llamad-distributed-llama-cpp-gpu-cluster-web-control-plane-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

