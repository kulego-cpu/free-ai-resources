---
title: "35B 模型 Q4 竟然占 32.77 GB：拆解 unsloth/Qwen4-35B-A3B-GGUF 的 20B Engram 账本与 18GB 内存实操"
description: "拉下 unsloth/Qwen4-35B-A3B-GGUF 全量分片体积才发现，所谓 35B 模型 BF16 足足 105.06 GB。多出来的 20B Engram 词表正好能丢给固态硬盘按需查表，让 3-bit 量化档卡进 18GB 内存跑起来。"
pubDate: 2026-12-04
author: "小可 · FreeAI Dog 核心开发组"
category: "平民硬件"
tags: ["Qwen4", "GGUF", "MoE", "Engram", "Unsloth", "平民硬件"]
featured: true
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/qwen4-35b-a3b-gguf-local-moe-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


# 35B 模型 Q4 竟然占 32.77 GB：拆解 unsloth/Qwen4-35B-A3B-GGUF 的 20B Engram 账本与 18GB 内存实操

今天拉 `unsloth/Qwen4-35B-A3B-GGUF` 的文件列表时，我盯着终端愣了两秒。

一个标称 `35B` 参数的模型，按常理算，Q4_K_M 量化也就 `20 GB` 出头。可 Unsloth 仓库里 `UD-Q4_K_M` 实打实占了 `32.77 GB`。`Q8_0` 更是干到了 `55.87 GB`。`BF16` 三分片加起来足足 `105.06 GB`。

是不是 Unsloth 把分片打包错了？我直接去翻了模型卡的参数明细表，这才看懂多出来的体积藏在哪。

---

## 一、 35B 只是主干，硬盘里其实躺着 57B 参数

`Qwen4-35B-A3B` 的参数结构不是一块整铁。它由三块拼在一起：

- **MoE 推理主干**：`35B` 总参数，一共 256 个专家。每轮激活 8 个路由专家加 1 个共享专家。实际参与计算的激活参数只有 `3B`；
- **Engram n-gram 嵌入表**：足足 `20B` 参数。它对应第 2 层里那张 1,000 万条目的 bigram 和 trigram 查表索引；
- **MTP 投机预测头与视觉编码器**：额外带一个 `2B` 规模的 MTP 头。仓库里单独拆出来的 `mtp-Qwen4-35B-A3B-Q8_0.gguf` 占 `1.87 GB`。

账就这么对上了：`35B` 主干加 `20B` Engram 再加 `2B` MTP 头，硬盘上实际躺着 `57B` 体量。Q4 压到 `32.77 GB`，一点都不奇怪。

---

## 二、 为什么 18GB 内存能跑 28GB 的 3-bit GGUF

28G 的文件塞进 18G 内存，我一开始也不信。

Unsloth README 顶部写着 3-bit 档 18G 能跑。怎么把 28G 塞进 18G？关键在那块 `20B` 的 Engram 文件——它是一张静态 n-gram 索引表，不是矩阵乘法的权重；`llama.cpp` 用 `mmap` 把它钉在 SSD 上，查表时顺手读一下，显存几乎不占。

HN 评论区 `mekpro` 算得很清楚：这 `20B` 嵌入层不吃显存，白捡一截智商，值。Artificial Analysis v5.0.2 榜单也给出了跑分佐证。`Qwen4-35B-A3B` 仅靠 `3B` 激活参数拿到 `25` 分，紧贴 `Mistral Large 4` 的 `26` 分。

代价肯定有。长会话连跑十几分钟，Engram 一直在 SSD 上随机读。没散热马甲的笔记本 NVMe 会不会掉速？这事我拿不准。README 里没提温控。自己跑长会话时，最好开着 `iostat` 盯一眼盘温。

---

## 三、 各量化档位分片体积与内存选型参考

我把仓库里 51 个 GGUF 分片拉下来，按文件夹合并后，体积是这么个分布：

- `UD-IQ1_S`，`19.81 GB`。16G 内存想试水可以拿这个，但别指望长对话。加载完基本就只剩喘气的份。
- `UD-IQ2_XXS` 和 `UD-IQ2_S`，`21.79 GB` 和 `23.79 GB`。24G 的 M 系列苹果本能塞进去，不过留给长上下文的余量已经很紧。
- `UD-IQ3_S` 与 `UD-Q3_K_XL`，`27.76 GB` 和 `28.76 GB`。18G 卸载跑法主要就靠这个区间站住。
- `UD-Q4_K_M`，`32.77 GB`。手里有 `32G` 以上内存？这档跑代码才算个体面。

---

## 四、 终端拉取与启动指令

如果不打算装 Unsloth Desktop 桌面端，直接用新版 `llama.cpp` 就能开跑。`Qwen4` 采用了 `40` 层混合架构，原生支持 `1,048,576` 上下文。稀疏注意力部分只有 `2` 个 KV 头，长上下文 KV Cache 增长比传统稠密模型克制得多。

下面以 `UD-IQ3_S` 档位为例。先拉取分片，再挂载 16K 上下文试跑：

```bash
pip install -U huggingface_hub
huggingface-cli download unsloth/Qwen4-35B-A3B-GGUF \
  --include "UD-IQ3_S/*.gguf" \
  --local-dir ./qwen4-35b-iq3s
llama-cli -m ./qwen4-35b-iq3s/UD-IQ3_S/Qwen4-35B-A3B-UD-IQ3_S-00001-of-00002.gguf \
  -c 16384 -ngl 99 -fa on \
  -p "写一个 Python 脚本统计目录下所有 JSON 文件的键数量"
```

动手前有两个坑。第一，确认本地 `llama.cpp` 已经合并最新的 `qwen4_moe` 架构支持。老版本编译出来的二进制会直接报未知架构退出。第二，8GB 或 12GB 内存的老电脑别硬上 `UD-IQ3_S`。哪怕把 Engram 全丢给固态硬盘，剩下的 MoE 活跃层也会把交换分区拖死。8GB 机器跑不动 `35B`，老实换回 `8B` 以下稠密模型不香吗？

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/qwen4-35b-a3b-gguf-local-moe-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

