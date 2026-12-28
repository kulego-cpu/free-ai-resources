---
title: "为 AMD RDNA3 手写一个 Vulkan 推理引擎，Stoker 的 2.5 倍到底从哪来——我把它自己的物理天花板算了一遍"
description: "TimGasch 的 Stoker 在 README 写 Qwen4 35B-A3B 在一张 RX 7800 XT 上跑到 144 t/s、对 llama.cpp 三倍。我把它 ARCHITECTURE 的实测带宽和 RESULTS 逐行摊开算，稠密单用户解码上限只有 1.46 倍，真增益全押在专家放置和投机解码上。"
author: "FreeAI Hub 站长"
category: "架构剖析"
pubDate: 2026-12-28
tags: ["Stoker", "Vulkan", "AMD RDNA3", "MoE", "llama.cpp", "Local-LLM"]
featured: true
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/stoker-amd-rdna3-vulkan-moe-expert-placement-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


<img src="https://img.freeaidog.com/images/blog/stoker-vulkan-amd-rdna3-architecture.webp" alt="Stoker 架构：稠密带宽天花板、MoE 专家放置与投机解码三段账本" />

第一眼，我读岔了。

README 最狠那行，IQ3 量化的 35B-A3B 跑 144.3 tok/s。旁边 llama.cpp 只有 48.7。再往下翻，9B 那栏更夸张：211.4 对 129.7。一张 16GB 的 RX 7800 XT，凭什么把 llama.cpp 按在地上？

我带着这个问号去翻 `docs/RESULTS.md`。best-to-best 一换口径，211.4 就不是 2.5 倍了。它是 `MTP 5` 投机解码的结果，还标着旧 build。

把投机关掉那一行呢？9B 的 Stoker 是 87.1。llama.cpp 反而 87.3。

稠密模型不开投机，居然还略输？打平，甚至倒贴。那 144 和 105 的三倍又是哪来的？快不起来的锅不在算子。你把 llama.cpp 的算子全换成 Vulkan 手写，也就那样——显存账本怎么记，才是那道坎。这事值得单独拆一篇。

## 作者自己先认下的天花板

`ARCHITECTURE.md` 开头没吹。这份文档直接摆出一张物理天花板表，用的是作者实测的两个数：显存读带宽 607 GB/s、f16 矩阵算力 71 TFLOP/s。

```text
稠密 Qwen3.8-9B，Q4_K_M，每 token 读 5.07 GB 权重
平解码天花板 = 607 / 5.07 ≈ 120 t/s
此处最好的原生值 = 82 t/s，Vulkan 后端
结论：平解码最多再涨 1.46 倍；想更多，必须一遍过多个 token
```

607 除以 5.07 是 119.7。对 82，就是 1.46 倍。这个数是作者亲手写进文档的，我只复核了一遍。

这张表点破了很多人不愿认的一件事：稠密模型在 7800 XT 上单用户解码，就是显存带宽的奴隶。你把算子写出花来，也翻不过 1.46 这座山。

那 9B 的 1.63 倍又是怎么挤出来的？正踩在这条线之后。1.63 倍靠的是 `MTP` 一遍验证好几个 token，把「读一遍权重」这笔固定开销摊薄。投机一关，打回 87 的原形，跟 llama.cpp 没差。

所以有人拿 211 来吹 AMD 白捡三倍。你会不会先反问一句：关没关投机？是不是旧 build？

## 三倍，到底从哪来的账

增益藏在 Qwen4 35B-A3B 那两行。105.6 对 42.1，2.5 倍。144.3 对 48.7，3.0 倍。

这是 MoE。名字里那个 `A3B`，意思是每次只激活约 3B 参数。可 256 个专家的总权重，远塞不进 16GB。

llama.cpp 的常规做法，是把冷专家甩进内存、用到再搬。一趟往返，就慢下来。

Stoker 换了个思路。它给每个专家定一个家，显存，或者钉死的系统内存。一张 64 位 GPU 地址表告诉每个 kernel 这专家到底在哪。冷专家就直接用 PCIe 读过来，28.6 GB/s，不走 CPU 算，也没有逐层回主机的往返。

稠密权重流式过 PCIe 行不行？作者直接判了死刑。那样只有 5.8 t/s。大模型只剩 MoE 放置这一条路走得通。

那到底哪些专家该留显存，谁说了算？靠一个用计数衰减的策略，半衰期大约 140 个 token。新冒头的热专家先复制一份进暂存区，只有持续命中的，才跟冷门专家换位置。所有搬运挂在一条 copy queue 上，跟模型计算并行跑。

这策略不是拍脑袋定的。作者录了一段真实 trace，扔进 `sim_policy.py` 跑仿真，140 这个半衰期就是从那儿逼出来的。

这么一套在线调度，llama.cpp 里有现成对等吗？翻遍那张决策表，作者给的答案是没有。2.5 到 3.0 倍就是这么挣出来的。瓶颈不在算子，也不在 Vulkan 换掉 ROCm 那点带宽差——256 个专家里谁配占显存、谁该钉到内存，作者是把这事当成边跑边调的活来干的。

## 几条值得抄的决定

`ARCHITECTURE.md` 的决策表，是这篇里我会反复回看的部分。每一条都写了为什么不选另一条。

底座这块，作者没去改 llama.cpp，是另起炉灶从零写。理由给得硬：打补丁那条别人试过，只比原生投机快约 16%。而这份增益来自另一套权重排布和融合阶段，根本塞不进 ggml 的张量格式。

权重的排布，用的是 `K4T64`、`K6T64` 两种自研 tile。加载时从 GGUF 无损重排，测试逐位校验相等。64 行交织，让一个 64 宽子组每读一次拿到连续的 1 KiB，每条 lane 占一行。这是奔着显存访问粒度去的，跟省空间没关系。

激活没用 int8。改用 16 位分块定点，两个 4×8 点积顶一个，误差从 int8 的 1e-2 压到 4e-5，几乎白送。因为瓶颈在内存，不在算力。

长上下文，作者动了三刀。4-bit KV cache 走 Hadamard 旋转。一个头 256 值分 16 级，每 64 值一个缩放，从 512 字节压到 136。这一刀省得狠。

稀疏注意力最多看 512 个 4-token 块。块分在矩阵核上算，分数位做直方图取精确 top512。并列怎么处理？一律落到最低块——就为了让每次跑都能复现。

还有旋转角，用整数乘一个双精度算出来的频率。作者专门注明：32 位浮点在一百万位置能偏到 0.1 弧度。最后这条我服气。别人长上下文翻车，多半就栽在这种小误差被位置慢慢放大的暗坑。Stoker 却把成因和量级，直接写进了文档。

## 上手之前

这是一份两天前才建的仓库。`releases` 页是空的，没有预编译二进制。你得在 Windows 上装 Vulkan SDK、带 C++ 工具链的 VS Build Tools 和 Python 3.11+，确认 SDK 设好了 `VULKAN_SDK`，再自己编译。

```powershell
python build.py
python tests/test_models.py
.\stoker.cmd add ".\models\Qwen3.5-4B-Q4_K_M.gguf" --name qwen
.\stoker.cmd serve qwen
```

命令是 `stoker.cmd`，不是 `stoker`。那张任务表全按 PowerShell 写的。服务默认监听 `http://127.0.0.1:8080`。想让冷专家放钉死内存去跑大 MoE，32GB 起步的系统内存，是作者那张唯一验证过的配置。

README 顶上那句警告得当真。Alpha。只在一张 7800 XT 16GB 加 32GB 内存的 Windows 上测过。其它配置，一律没碰。

## 那它到底该不该上

手里是 RDNA3 的 A 卡、要在 Windows 上跑超显存的 MoE，Stoker 值得一试。这是少数把 MoE 当在线调度问题认真做、还把物理天花板和失败账一起摊开的实现。跟之前拆过的给 llama.cpp 打 RDNA3 汇编补丁、或者 RX 9070 XT 搭 Strata 那两条不是一路：那是改现成引擎，这是另起炉灶。

但边界得拎清。稠密打不过 llama.cpp：9B 关投机 87.1 对 87.3，Inkling 2 Mini 只有 0.97 倍。数字跨了好几个 build，贪婪那组新版还没重跑。多用户同跑、9B 断点存档、其它模型家族，作者明写还没做。基准脚本又依赖一个私有 job coordinator，普通人对不上环境，压根没法一键复现那张表。

还有一个我在仓库里没找到答案的问题。那个半衰期 140 token、靠一段 trace 仿真选出来的专家驻留策略，换一块显存不同的卡、换一个专家命中分布完全不同的模型，会不会当场失配？作者只给了一张 7800 XT 的成绩，README 那句「其它配置未验证」也还挂在页面上。第二张 A 卡的真实数字什么时候来，恐怕比 README 那个 144 更值得等。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/stoker-amd-rdna3-vulkan-moe-expert-placement-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

