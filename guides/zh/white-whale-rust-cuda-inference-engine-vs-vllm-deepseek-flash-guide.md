---
title: "有人从零写了个 Rust+CUDA 引擎打 DeepSeek Flash，转头又开一篇文档劝你别用他的"
description: "白鲸 White Whale 是一个 ground-up 的 Rust 与 CUDA 推理引擎，跑双卡 RTX PRO 6000 上的 DeepSeek-V4.1 Flash，README 里附了一整张按并发和上下文切开的 decode 对比表，多数档位比作者自己调过的 vLLM 快三成到一倍。真正让我停下来的不是这张表，是它后面单开的一篇 HYPERFLARE.md，逐行告诉你哪些活儿 NVIDIA 的引擎更快、你该选别家。本文逐数核对了它公开的基准与免责，拆清楚这套快在哪、门槛多高、以及你该不该盯。"
author: "FreeAI Hub 站长"
category: "架构剖析"
pubDate: 2026-12-22
lang: zh
featured: true
tags: ["white-whale", "deepseek-v4.1-flash", "rust", "cuda", "vllm", "inference-engine", "kv-offload"]
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/white-whale-rust-cuda-inference-engine-vs-vllm-deepseek-flash-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


# 有人从零写了个 Rust+CUDA 引擎打 DeepSeek Flash，转头又开一篇文档劝你别用他的

先把丑话说前头：这台机子我跑不动。

它要两张 RTX PRO 6000 Blackwell，每张 96GB，启动硬卡 `sm_120`。老卡直接起不来。所以你也别指望我给你现场截图，我没有。

我能做的只有一件事：把作者 theogravity 公开的东西，逐行数过一遍。那张 decode 表、TTFT 中位数、GSM8K 分数，还有 README 里的三条免责，我一条没漏。

数字是他的原始凭证，判断是我的。成立条件我会标清楚，你随时能回源去查。这还不够诚实吗？

民间开发者从零写引擎，去碰 vLLM 和 SGLang 把守的地盘，这能算新闻吗？不算。让我单独写一篇的是另一件事。

他刚证明完自己比 vLLM 快，同一页又挂出一篇《White Whale or Hyperflare》。白纸黑字承认 NVIDIA 那套更快，然后一条条划清楚：白鲸适合谁，又不适合谁。

我翻过不少同类引擎的 README，清一色只写自己赢。哪一个肯回头画一张"我什么时候该被换掉"？

<img src="https://img.freeaidog.com/images/blog/white-whale-rust-cuda-inference-engine-vs-vllm-deepseek-flash-guide.webp" alt="白鲸分层卸载与作者账本" />

## 先把硬件账本摊开，这不是给廉价机写的

我把 requirements 逐条抄了下来，因为它把劝退线写得太老实。

先看 GPU 那行。强制两张 RTX PRO 6000 Blackwell，架构号 `sm_120`，启动检查。别的卡插在主板上无所谓，靠 `WW_GPUS` 挑那两张。

驱动 615.71.09 测过，报的是 CUDA 13.4。引擎跑的 CUDA 13.5 运行时，也能挂在这个驱动上。

容器这侧要 Docker 29.10.1，加 Compose v5.8.0。还要 NVIDIA Container Toolkit 1.20.2，`nvidia` runtime 得提前注册。

内存那行最有料。默认假设 256GB。作者说 192GB 和 128GB 也能跑，但要额外加两到三行设置，而且更慢。

存储他干脆直接给体积：模型包约 328 GiB，前缀与热交换层约 192 GiB，走 NVMe。

翻译成大白话——这是一台二十万级别的工作站。你手上凑得齐这条件吗？

你要把它当成"消费级显卡白嫖大模型"的教程，从第一条 requirements 就会对不上。它真正的用户，是手里捏着 Blackwell 卡、又想要 Anthropic 协议原生的人。

这层窗户纸我先替你捅破。免得你照着命令敲到第三步，才发现自己根本买不起。

## 真能照抄的一段命令

跑起来走 Docker。模型包按固定 revision 下载，钉死在 `aae4c056`：

```text
hf download diffbot/DeepSeek-V4.1-Flash-1214-EXL3-3bpw-2x-RTX-PRO-6000 \
  --revision aae4c05689a832b9e9c2ab682c4674a1537bd6a2 \
  --local-dir /mnt/models/dsv41-flash-1214-exl3
```

再写一份 `.env`。有几处得停一下：

```text
WW_API_KEY=$(openssl rand -hex 32)
WW_GPUS=1,2
WW_MODEL_DIR=/mnt/models/dsv41-flash-1214-exl3
WW_HOST_PREFIX_DIR=$HOME/.cache/white-whale/prefix
chmod 600 .env
```

注意那个空 key 的注释。留空，等于在 `0.0.0.0` 上开了一个无鉴权服务器。

这句我必须替抄配置的人多盯一眼。白鲸对外提供 Anthropic Messages 和 OpenAI Chat 两套协议，端口在 8001。

key 一旦留空，你又没在反代或防火墙上补访问控制，同网段任何机器都能白拿你的卡干活。

容器以 `1000:1000` 运行。没有内置细粒度的多租户 ACL。安全边界基本就靠那把 bearer key，还有你自己网络层的东西撑着。

这不是白鲸独有的毛病，几乎所有 self-host 服务都这样。但它把"空 key 即开放服务"写得这么直白，总归是好事。你至少不会误以为默认就是安全的，对不对？

起服务和自检：

```text
docker compose up -d --wait
curl -s http://127.0.0.1:8001/health
curl -fsS http://127.0.0.1:8001/v1/models -H "Authorization: Bearer $WW_API_KEY"
docker exec -it white-whale white-whale top
```

最后那条是终端仪表盘，一秒一刷。生成速度、prompt 处理速度、活动请求、缓存命中率、两张卡的占用，全摆一屏。

这个我不吹。一个自研引擎，能在自己的探针里塞这种定制视图，恰恰是别人的引擎给不了你的。

## 那张表的测量口径，比结论更重要

一个数字值不值钱，全看它怎么测的。README 写得清楚。

同一个 checkpoint、同两张卡，每引擎各跑两次冷启动取平均，加粗标胜者。到这一步还算规范。可紧接着第二句，就是他第一条自曝。

白鲸是 2026-12-21 在 `white-whale:c346924` v1.5.0 上测的。vLLM 的数字却来自 12-20 和 12-16，压根没重跑。对面那组，不是当天同环境拉出来的。

他没藏。

再看 decode 表。从 4k 铺到 400k，并发 C1 到 C6，我挑几个单流 C1 给你看。

4k 上下文，423 对 278，涨了 52%。32k 档 603 对 276，涨了 118%。400k 长上下文，423 对 265，涨了 60%。

猛不猛？猛。但表头第三条免责，马上泼来冷水。

这套对比两边都用 greedy，也就是 T=0。而 T=0，恰好偏袒白鲸的 drafter。

drafter 是投机解码里负责猜后面 token 的那一路。白鲸把它的宽度 `WW_SPEC_K_SOLO` 设成默认 6。再配上 `WW_CONFIDENCE_POLICY` 里那些 0.4、survival 0.2 的置信门控，贪心下接受率一高，账面 tok/s 自然好看。

所以这个"快一倍"，是带采样前提的。你随手发个请求，也能白捡吗？

prefill 更能说明问题。冷启动一条 prompt，60k、196k、505k 三档，白鲸只比 vLLM 快 3%、6%、9%。一个从零写的引擎，在"把整段长 prompt 吞进去"这件事上，对成熟大工程只是勉强追平。

拉开的只有 decode。而最见诚意的，反而是"输"的那几行。

planning 那组 C3、`T = 1`，白鲸 292.5，vLLM 302.4。白鲸输了 3%。他还补了一句：这个 gap，原本在 v1.4 是 −19%。靠 v1.5.0 的 decode-KV 复用，才修到 −3%。

质量分 GSM8K-200 与 HumanEval-164，都关掉思考走 greedy。白鲸 99.0 和 98.2，对面 98.5 和 97.6。几乎打平，微弱占优。他没写成碾压，对吧？

TTFT 中位数确实快一两成。agent 回合工具调用 0.144 秒、用户调用 0.193 秒，对面是 0.178 和 0.249。这么点差距，跑 agent 的你真感觉得出来吗？

## 为什么 400k 上下文跑得动，得从配置项反推

显存加起来 192GB。可一个权重包就要约 328 GiB，还要跑到四十万 token。这笔账在显存里怎么都不平。

白鲸的答案，是把不该常驻的东西搬走。

DeepSeek 这类用的是 MLA 潜空间注意力，KV 相对标准多头被压得很小。这是长上下文的地基。作者致谢里点了 FlashMLA，也点了 DeepGEMM 的 SM120 调度。

地基之上，白鲸靠一整套分层卸载干活。专家、KV，统统往主机内存与 NVMe 上搬。

`WW_MOE_CACHE_GIB` 给每卡 80 GiB 专家槽缓存。另留 1536 MiB 显存余量。`WW_HOST_PAGE_POLICY` 把 GPU 驻留之外的 host 页标成 cold。`WW_EXPERT_EVICTION` 走 LFU 驱逐。

再加约 192 GiB 的 NVMe 前缀层，以及 live KV 交换。`WW_COLD_RESIDENT_FIRST` 决定冷专家驻留时优先走显存。

把这套拼起来看，它的优势和软肋，其实是同一件事的两面。

正因为大量专家和 KV 靠内存与 NVMe 分层搬动，它在反复编辑同一段缓存 prompt 时，省掉了大量重复活。上面那串高并发长上下文的百分比，就是这么来的。

可一旦是全新的、一次性吞进去的冷 prompt，分层搬运的开销立刻露馅。这时候 prefill 就只能追平 vLLM。

这也正好接上下一节。至于精确的 KV 字节数，我不给你。作者没逐层给参数量，我拿不到就不编。但机制这条链，README 和配置注释里能读出来。

## 它自己写的软肋：什么时候你真该选别家

HYPERFLARE.md 是整篇最有看头的部分。

作者大方承认，同两张卡上，NVIDIA 的 Hyperflare 更快。它用 TrellisMX 的 2.65bpw 版本，赢在三处：冷 prefill、长上下文 decode、所有 `T = 1` 的行。

他还钉了个口径提醒。2.65bit 和 3bit，是不同的权重精度，不是同一件东西对打。别拿那张表当严格 apples-to-apples。

分界线划得很利落。白鲸赢在同一条 prompt 最后一段反复改写的活儿，赢在需要 greedy 或指定温度的运行。

它也赢在要吃 Anthropic Messages 协议的客户端。而 Hyperflare 赢在纯吞吐，赢在采样解码，赢在冷启动大批量。

这不是公关话术。这是把一份选型说明书写好了，递到你手上。我做了两年这站，肯这么写的项目，一只手数得过来。这样的作者，他下一版我打算一直盯。

还有一个坑我得点出来。`sm_120` 是 Blackwell 才有的架构号。你手上要是 40 系的 Ada 或 30 系，启动那道硬检查直接把你挡在门外。改 flag 也绕不过去。

这是 requirements 表里 enforced at startup 那行写的，不是我猜的。买旧卡想跑它的，趁早死心。

## 那白鲸到底值不值得你盯

给一个带边界的判断，不灌鸡汤。

对百分之九十九的读者，这套门槛本身就把白鲸划进了"看个热闹"那一档。你没有两张 RTX PRO 6000，也没有 256GB 内存。你更没有 520 GiB 高速 NVMe。

真要榨消费级卡，前面写过的 Delta Engine 单 3090 内存阶梯那种路子，才落得了地。

可那它就不值得读了吗？

我看恰恰相反。值得你收藏、认真读一遍的，不是那串 tok/s，是它那份工程做派。

一个从零写的引擎，敢把"对面没重跑、我的对比偏袒自家 drafter、planning 上我输了 3%、旁边 NVIDIA 那个比我快"，全摊在首页。

满世界都在喊更快更省更聪明。这种自曝短板的写法，比多刷几十个百分点更值得学。

那么什么人该盯？我列三条。手里有 Blackwell 工作站卡；在跑一个会反复改写缓存 prompt 的 agent；又要 Anthropic 协议原生直连。

三条占全了，白鲸是当下少数专门为你这工况写的引擎。一条没占，看个态度就够了，别折腾。

问题最后回到你身上：你手上是哪种卡？有没有那个四十万上下文、还得自己搬专家的活儿？

一手凭证都能自行复核——仓库 `github.com/theogravity/white-whale`，模型包 `huggingface.co/diffbot/DeepSeek-V4.1-Flash-1214-EXL3-3bpw-2x-RTX-PRO-6000`，对比的 NVIDIA 引擎 `github.com/NVIDIA/hyperflare-inference`。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/white-whale-rust-cuda-inference-engine-vs-vllm-deepseek-flash-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

