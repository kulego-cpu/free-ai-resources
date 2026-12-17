---
title: "llama-swap：一块卡塞不下你想同时跑的几个模型，它按请求现拉、闲了自动卸，把显存腾给下一个"
description: "mostlygeek 的 llama-swap 是 Go 写的网关，一个二进制加一份 config，把 llama.cpp、vllm、ComfyUI、whisper 这些本地后端挂成一个统一的 OpenAI 和 Anthropic 端点，按请求现拉后端、超过 ttl 没人用就自动卸载。我读了 README、翻了 issues 和 v284 的发布说明，还拿公开权重体积算了一笔显存账——它到底怎么腾显存、冷启动和长请求超时这两处坑在哪、以及 v284 之前它会把你的 API key 透传给谁。没实机跑，性能以文档为准。"
author: "FreeAI Hub 站长"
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

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/llama-swap-on-demand-model-hotswap-vram-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


<img src="https://img.freeaidog.com/images/blog/llama-swap-on-demand-model-hotswap-vram-guide.webp" alt="llama-swap 按请求拉起后端、ttl 超时自动卸载的显存轮转" />

先摆一笔账。你手上是一张 24G 的卡。想轮着干三件事。写代码挂 Qwen3-30B-A3B，出图挂 Flux，转文字挂 whisper。按各家发布页标称的权重量级粗算：Qwen3-30B-A3B 的 Q4_K_M 差不多 18G 出头。Flux.1-dev 的 fp8 约 12G。whisper-large-v3 约 3G。仨相加逼近 33G。卡只有 24G。中间这 9G 从哪变出来？变不出来。这压根不是调参的事，是物理装不下。

要么一次只起一个，用完 `Ctrl-C` 掉再起下一个，来回折腾。要么找个东西替你管这件事。mostlygeek 的 llama-swap 就是干这个的。它在外面摆一个 OpenAI 和 Anthropic 都兼容的统一入口。背后按你请求里指定的模型现拉起后端，等闲过一阵自动卸，把显存腾给下一个。

说清我这稿的来历。我读了 README、翻了 issues 和 v284 的发布说明，也核了它是 MIT、六千多星。但我没在自己机器上真架一套跑过。所以它切换慢几秒、卸载省多少，我给不出实测。下面延迟都是定性，账是我拿公开体积算的。

## 一个二进制、一份配置

Go 写的，零外部依赖。README 原话是 one binary and one configuration file。最小配置就四行：

```yaml
models:
  model1:
    cmd: llama-server --port ${PORT} --model /path/to/model.gguf
```

`models` 是所有模型条目。`model1` 是你 API 调用里写的 ID。`cmd` 是拉后端的命令。`${PORT}` 它自己填。就这些，跑通了。装法给三条，怕麻烦的图哪个？macOS 和 Linux 直接 `brew install llama-swap`。要现成二进制，release 页有 Linux、Mac、Windows、FreeBSD。要全家桶，它有个 unified 容器。llama-server、ik-llama-server、whisper.cpp、stable-diffusion.cpp 连 llama-swap 一块从源码编进去。CUDA 12、CUDA 13、Vulkan 都出多架构标签。

```bash
docker pull ghcr.io/mostlygeek/llama-swap:unified-cuda13
```

起来之后自带一个 `/ui/` 网页。能在 Playground 试模型，也能翻请求指标。纯命令行不算难，但这界面至少让你不用对着 yaml 瞎猜哪个模型此刻活着。

## 显存是怎么腾出来的

生命周期是「按请求现拉、闲时自动卸」。请求打进来指定某模型，它一看后端没起，就现拉起进程。这一步是占显存的大头。起来后把请求转给真后端，回给你。等过了 `ttl` 时长没人再碰，它把进程卸掉，显存立刻空出来。所以你挂着五个模型的配置，同一刻显存里只坐着正在用的那个。它没把五个塞进卡里，是让五个排队各上一阵——省的是同一刻的常驻，不是总量，对吧？

想拧得更细还有几层。`ttl` 管闲置多久卸。`hooks` 能在启动时就预加载常备模型，躲开第一次冷加载。`matrix` 用一套自定义 DSL 让某些模型并发常驻。`profiles`、`selectors`、`peers` 管路由和跨实例。真想手动腾显存也有接口：

```bash
curl -X POST localhost:8080/api/models/unload   # 卸掉所有在跑的
curl -X POST localhost:8080/api/models/pause    # 卸载并暂拒新推理，直到 resume
```

## 两个坑，文档和 issue 里明摆着

第一是冷启动。切到一个还没加载的模型，你得等它现起进程、把权重从盘读进显存，这段是堵着的。加载多久取决于权重多大、盘多快。我实测不了，给不出秒数。可你每切一次都得空等这么一截，受得住吗？但仓库里有人在替这时机较真。#97 问能不能在请求之间插一段 delay。#611 提可配的卸载延迟和模型优先级。到最近的 issue 还在动。那 ttl 到底设多大才算合适？说白了取决于你切得勤不勤——设短了切回来又重载，设长了显存白占。

第二是长请求撞代理超时。llama-swap 夹在客户端和后端中间当代理。长请求或慢首 token，很容易撞上超时。issues 这条线很密。#735 要给慢上游加 per-model 的 ackTimeout keep-alive。#519、#619 在追可配的 HTTP 超时。#1466 甚至有项专门说，要把模型超时的真实默认值写进 config 示例。摆明了默认值至今没在文档里讲清。你要跑那种憋很久的长推理，别指望开箱就不掉线。

还有一处更该记的，刚在 v284 修掉。发布说明写着：v284 之前，你请求头里的 `Authorization` 或 `x-api-key`，会被原样往外转发。转给谁？peers 和第三方 API。到 v284 才默认剥离，要透传得 peer 显式开 `enablePassthroughAuth`。本地跑模型就一定不泄密？恰恰相反。旧版本等于替你把密钥往外递，尤其你架了多实例互联、或背后接了外部 API。别裸着上，先升级到 v284 之后，再把访问口收紧。

```bash
# 常备大模型用 hooks 预加载，躲冷启动
# 接外部 API 或多实例：确认在 v284 之后，别让它透传密钥
```

## 它救不了你哪种情况

有句话得说死。它治的是「几个模型同时装不下」，治不了「单个模型本身就超显存」。这边界是硬的。你要跑的那个模型，权重加 KV cache 本身就压过 24G。那 ttl 卸不卸都没意义。权重还在那，上下文还要吃显存。比如 24G 上跑 32B 的 Q4_K_M，权重占十几个 G。上下文再拉到 32k，光 cache 又叠上去好几个 G。这种配置你得先降 Q3 或做分层 offload，换个换入换出的网关救不了。

## 谁值得架、从哪一步开始

适合的就一类人：一张卡上确实挤着一堆想用的模型，又受够了每换一个就手动起停。你要就一个 Qwen 常驻写代码，装它纯属给自己多加一层要调、要排错的东西。显存都够用了，还折腾网关干什么？它同时坐下那两三个常用的都绰绰有余，手动切也花不了几秒，这热闹不凑也罢。

真要上，别一上来铺十个模型。先挑一个常用的、一个偶尔用的，跑通 `cmd` 和 `${PORT}`，确认切换起得来。再去动 `ttl`。别拍脑袋设个几十秒，先给个宽裕值，观察你几天到底切几次，再往回收。至于到底省多少——你把 `nvidia-smi` 里切换前后两个状态的显存数各抄一次，不就清楚了？那比我这转述有用得多。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/llama-swap-on-demand-model-hotswap-vram-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

