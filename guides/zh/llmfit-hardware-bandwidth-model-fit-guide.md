---
title: "llmfit 把「我这台机器能跑哪些模型」变成一条命令：24702 条模型库与它愿意交出的估算口径"
description: "本地选型最费时间的环节，通常是判断这台机器扛不扛得住。llmfit 按内存带宽折算，把 21.6MB 编译期内嵌的模型库和每个读数的假设一起交出来。我把仓库 clone 下来读了 core 分层、how-it-works、平台支持表和 CHANGELOG。效率系数 0.55 折了什么、查不到带宽退到哪套后端常数、Apple Silicon 上 --ram 会连带改 VRAM 这个坑，全在下面。"
pubDate: 2027-01-02
category: "工程拆解"
tags: ["llmfit","Local-LLM","Hardware-Detection","Consumer-Hardware","Rust","GGUF"]
author: "FreeAI Hub 站长"
featured: false
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/llmfit-hardware-bandwidth-model-fit-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


<img src="https://img.freeaidog.com/images/blog/llmfit-hardware-simulation.webp" alt="llmfit TUI 的硬件模拟面板，仓库 docs/tui.md 第 151 行原图的本地重编码版" />

本地跑模型，最费时间的环节很少在下载权重。真正磨人的是动手前那段自我怀疑。8GB 显存上 14B，十次有八次要重来。窗口一拉长就 OOM。多数人的解法是翻帖子，记住某句「8G 能跑 7B」，装完当场翻车。

AlexsJones/llmfit 走另一条路。它不猜，它按内存带宽折算。更少见的是，它把每个读数的假设一并摊开。我把仓库 clone 下来读了一遍，这篇只写我从文件里翻出来的东西。

## 仓库里有什么

先看分层。Rust workspace 五个成员。core、tui、desktop、web、python，各自一个目录。docs 在边上排开：how-it-works、cli、tui、benchmarking、cluster、providers、platform-support、json-output、custom-models。版本写在 version.txt。1.1.28。CHANGELOG 给了日期，2026-12-27。

真正占地方的资产在这个文件里：`llmfit-core/data/hf_models.json`。我数了一遍。24,702 条模型记录，22,596,406 字节。字段摊开是这样：

```text
architecture, context_length, format, head_dim, hidden_size,
num_hidden_layers, num_attention_heads, moe_intermediate_size,
shared_expert_intermediate_size, quantization, min_ram_gb,
min_vram_gb, license, hf_downloads, hf_likes, _discovered
```

数据来自 HuggingFace API。编译期打进二进制。为什么断网也能判定？把 24,702 条记录连同量化档位、上下文长度和许可证一起编进可执行文件，代价是每次发版都要重编、仓库体积也跟着涨，换来的是拔掉网线的机器照样给出同一份判定。24,702 条里有没有你新盯上的那个？没有的话 docs/custom-models.md 给了两条加档路径，一条不重编译，一条进内置目录。

## 账是怎么算的

它先咬死一件事：出 token 卡在内存带宽。每生成一个 token，权重要完整读一遍。于是折算走这条公式：

```text
(bandwidth_GB_s / model_size_GB) × efficiency_factor
```

效率系数默认 0.55。文档说这个数已经折进 kernel 开销、KV cache 读取和内存控制器效应。想改，TUI 里按 A 键开 Advanced Configuration。改可以，改完得自己认账。

带宽表覆盖大约 80 张卡。NVIDIA 消费级与数据中心、AMD 的 RDNA 与 CDNA、Apple Silicon 都在里面。取值顺序写死三级：先看你显式给的 `gpu_bandwidth_gbps_override`，再查 GPU 型号表，两处都空就退到按后端定的常数。

| 后端 | 速度常数 |
|---|---:|
| NPU Ascend | 390 |
| CUDA | 220 |
| ROCm | 180 |
| Metal | 160 |
| Vulkan | 150 |
| SYCL | 100 |
| CPU ARM | 90 |
| CPU x86 | 70 |

Ascend 凭什么压 CUDA 一头？390 对 220，文档没给理由。我在这行停了挺久，只能当它是社区实测沉淀下来的经验值。x86 CPU 只有 70。查不到型号的卡走这套常数，出来的数当量级看就行。

Asahi Linux 那段一看就是被人真踩出来的。同一颗 Apple GPU 走 Mesa 的 Vulkan，在较大的芯片上明显更慢。所以那边取 Vulkan 常数，或者取芯片带宽估算，哪个低用哪个。宣传页不写这种句子。

## 体积不硬乘

参数量不直接换算显存。它按 Q8_0 到 Q2_K 逐级往下试，挑你内存装得下的最高质量档。满窗口一个都塞不下，就退回半窗口再试一次。

MoE 另算一套。Mixtral 8x7B 总参数 46.7B，每个 token 实际激活约 12.9B。显存需求因此从 23.9GB 落到约 6.6GB。前提是专家权重能卸载。GLM-5.x 的集群规划改按 MLA 结构算 KV 尺寸，1.1.28 干的，issue #1470 可查。

打分拆成四维，各 0 到 100：质量、速度、内存贴合度、窗口能力。贴合度的甜点区写在可用内存的 50% 到 80%。权重随用途漂。Chat 把速度抬到 0.35，Reasoning 把质量抬到 0.55。跑不起来的候选一律压到列表底部。

## 它把假设一起交出来

<img src="https://img.freeaidog.com/images/blog/llmfit-live-benchmark.webp" alt="Benchmark this model 界面对着 llama.cpp 真跑，仓库 docs/benchmarking.md 第 59 行原图的本地重编码版" />

推荐列表我扫一眼就过去了。让我决定写这篇的是另一句承诺：每个估算都带着自己的输入。README 写得直接，`llmfit info` 会告诉你这个数字假设了什么、怎么在你自己机器上验。带宽取的是 override、型号表还是后端常数，最后都回读在 `estimate_basis.gpu_bandwidth_gbps` 里。复查就看这个字段。谁都能对一遍。

我一开始怀疑，按带宽折算会不会乐观得离谱。翻到校准来源才把这层疑虑放下。Apple Silicon 对 llama.cpp 公开讨论 4167，NVIDIA T4 对 4225，再加社区实测。

紧跟着那句对没做过基准的人最实用。文档明写：设 override 的用途，就是让你在没有那块卡的机器上复现别人的数字。这条正好治我们的痛处。别人报了 tok/s，你手边没同款卡，以前只能选择信或者不信。现在把对方的带宽与权重体积代进同一条公式，看那个数怎么落下来。

## 当目标机的算盘用

CLI 的覆盖区写了几种正路。`nvidia-smi` 坏了。虚拟机。GPU 直通。检测失效就上覆盖。还有一种，你压根在替别人的机器做评估。

```bash
# 按目标机器模拟
llmfit --memory=24G --ram=64G --cpu-cores=8 fit
llmfit --memory=24G --ram=64G system --json

# 只留头寸，不写死容量
llmfit --memory-percent 90 recommend

# 用内置档案，按别人的机器打分
llmfit hardware list
llmfit --profile nvidia-rtx-4090 fit

# 日常几条
llmfit recommend --json
llmfit info <model>
llmfit storage
llmfit plan
llmfit doctor
```

两个坑藏在脚注里。Apple Silicon 上 `--ram` 会连带把 VRAM 改掉。统一内存本来就是一池水。想单独改显存，只能用 `--memory`。另一条更阴：没检测到 GPU 时，`--memory` 会造一个合成 GPU 条目，纯 CPU 机器于是拿到一份看着像 GPU 推理的结论。这两条不写进文档就会被当成玄学。

后缀接受 G、GB、GiB、M、MB、MiB、T、TB、TiB，大小写不敏感。内置档案躺在 `llmfit-core/data/hardware/` 下：apple-m3-max-128gb、nvidia-rtx-4090、ryzen-ai-max-plus-395。统一内存标记、带宽、FP16 算力都写在各自的 JSON 里。

## 装法与供应链

```bash
# macOS 与 Linux，tap 装预编译包
brew install AlexsJones/llmfit/llmfit
# homebrew-core 公式在没 bottle 的 macOS 上从源码编译
brew install llmfit
# Windows
winget install --exact --id AlexsJones.llmfit
scoop install llmfit
# MacPorts
port install llmfit
# 脚本安装，落 /usr/local/bin，没 sudo 退到 ~/.local/bin
curl -fsSL https://llmfit.axjns.dev/install.sh | sh
# Python 侧
uv tool install -U llmfit
# 容器里开 TUI
docker run -it --rm ghcr.io/alexsjones/llmfit --tui
```

install.sh 里两个细节我加分。取最新版本号用的是 releases/latest 的重定向，注释直说为了躲开 GitHub 的 API 限流。下完先取校验和比对，比对不过直接报「下载可能损坏或被篡改」然后退出。许可 MIT。crates.io 有发布。

Windows 二进制走 SignPath 的 Authenticode。流水线只在 sign-windows 把三件事干完之后才挂 Windows 资产。签完。重打包。重算校验。签名被跳过或者失败怎么办？压缩包连同由它构建的 PyPI Windows wheel 一起扣住不发。不体面的部分它也写了。v1.1.19 之前的发布有可能挂出未签名产物。用那几个版本前先核签名。

## 真跑那条路它没躲

TUI 里有个 Benchmark this model。它会真的拿 llama.cpp 跑一轮。社区用 `llmfit bench --share` 把结果交回去。CHANGELOG 露出这条链路的治理成本：#1478 是社区提交基准的评审，#1492 是对那次评审结论的更正，两条都进了 1.1.28。

`llmfit doctor` 的措辞说明同一件事。它让你把整份报告贴进 issue，因为原始输出能让检测误判变成回归测试。一个工具愿意把误判当资产收着，这件事比它报多少 tok/s 更值得信任。

## 边界说清楚

它是估算器。基准得自己跑。0.55 换到你这台机器上还成立吗？只有你自己的实测能回答，所以它把系数做成可调，把责任交回给你。查不到带宽就退常数，那种量级只适合筛掉明显跑不动的选项。想拿它代替 bench，会在吞吐精度上翻车。你要是一份能拿去跟同事争论的实测吞吐，它给不了，它给的是带宽屋顶线之下的量级判断，加上一份能复查的假设清单。长上下文的 KV 峰值另算，本站按层数、头数与窗口拆，这条不改。

平台面也写死了。Android、Termux、PRoot 这类环境，CPU 与内存通常读得到，GPU 自动检测不支持。Adreno 那类移动 GPU 为什么看不见？它依赖的是桌面与服务器那套探测接口，移动端 GPU 根本不在里面。AMD 核显在 Linux 要靠 GTT 算容量，#1472。RADV 报不出名字时不能重复计数，#1489。Panther Lake 的 Arc B390、B370 归入核显，#1460。Windows 上型号相同的 AMD 与 Intel 卡要分开计数，#1510。这一串说明检测层本身还在长。它的检测结果只是读数，仍需自己核。

同一条赛道，README 自己指了另一条路。llm-checker 用 Node.js 写的，接 Ollama 直接把模型拉下来跑，测的是真实吞吐。代价同样写明：不支持 MoE，所有条目按 dense 折算，Mixtral 与 DeepSeek-V3 会被估高。 两条路选哪条？机器多、要替别人配环境，走 llmfit。只想确认自己这一台到底多快，走真跑。

## 要不要装

那到底装不装？看场景。机器不止一台，或者你常换卡。你在替别人配本地环境，需要把「能不能跑」讲成一本可核对的账。你手边没有别人那块卡，却得判断对方报的数字合不合理。这三种情况值得装。

要精确吞吐的别指望它。要长上下文显存峰值的别指望它。想在移动 GPU 上判能力的也别指望它。

它最实在的地方，在 24,702 条记录之外，也不在那条带宽公式里。它把假设摊开了。选型工具真正的雷区就在这儿：估错了，还不告诉你它用了哪个数。

## 参考来源

- 仓库 https://github.com/AlexsJones/llmfit
- 公式与系数 docs/how-it-works.md
- 平台与支持面 docs/platform-support.md
- 硬件覆盖 docs/cli.md
- 模型库 llmfit-core/data/hf_models.json
- 档案 JSON llmfit-core/data/hardware/
- 签名与发布 README.md、CHANGELOG.md
- 对比路线 llm-checker

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/llmfit-hardware-bandwidth-model-fit-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

