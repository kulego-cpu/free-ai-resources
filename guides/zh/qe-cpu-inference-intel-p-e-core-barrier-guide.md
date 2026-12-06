---
title: '纯 CPU 推理引擎 qe 拆解：Intel 大小核 Barrier 尾延迟如何把解码拖慢一半'
description: '一台无独显 Intel Core Ultra 7 265 配 128 GB DDR5 跑 90 GB 权重，llama.cpp b12110 解码只剩 7.65 tok/s。本文按 haschka/qe 官方仓库 README.md、ideas.md 剖面记录与 HN 50774037 原帖，拆清原子行游标调度、5568 MiB 带宽账本与适用边界。'
pubDate: 2026-12-06
category: 'guide'
tags:
  - 'CPU推理'
  - 'llama.cpp'
  - 'Intel大小核'
  - 'Qwen3.8'
  - '性能优化'
author: '小可'
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/qe-cpu-inference-intel-p-e-core-barrier-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


没有独立显卡。

主机是 Intel Core Ultra 7 265，插满 128 GB DDR5 内存。里面躺着 90 GB 模型权重。据 `haschka` 在仓库 `README.md` 记录，用 `llama.cpp` b12110 加 `-ngl 0 -t 20 -fa on` 拉起推理，贪心解码只有 `7.65 tok/s`。每吐一个字，等 `130.7 ms`。

撞上这个速度，常见做法是买张二手 RTX 3090，或者把量化位宽往下砍。`haschka` 在 HN 编号 `50774037` 原帖里走了另一条路。他先用本地 `Qwen3.8-Flash-Next` 写了一个 C 语言引擎 `qe`。随后配合 Claude 做剖面调优。按仓库实测表，同一台无独显主机下，`qe` 贪心解码拉到 `15.3 - 15.6 tok/s`。单步压到 `64 - 65 ms`。512-token 预填充从 `51.33 tok/s` 提到 `87 - 93 tok/s`。

我手头没有 Ultra 7 265 配 128 GB DDR5 的真机。90 GB 权重跑分在本地没法复测。下文全部数字与归因，均对照 `haschka/qe` 官方 `README.md`、`ideas.md` 实验日志与 HN 原帖核对。标题里那个两倍数字反倒其次。真正关键的，是作者在 `ideas.md` §7.30 记下的现场账：单步 `88.4 ms` 里，有 `32.5 ms` 全耗在 Barrier 门口等最后一颗能效核。

---

## Barrier 上的 32.5 ms

Intel Core Ultra 7 265 一共 20 个物理核心。8 颗 P-core 性能大核，12 颗 E-core 能效小核。`qe` 默认开 19 个工作线程。

早期版本在作者机器上也不快。解码停在 `10.9 - 11.3 tok/s`，单步 `88.4 ms`。按常理排查，很容易怀疑 AVX 向量核没写够快，或者预取没对齐。算子真慢成这样吗？

`make decode` 剖面结果一出来，锅不在算子。`88.4 ms` 里有 `32.5 ms` 是主线程站在线程池 Barrier 上空等。早先稠密 GEMV、MoE 专家切片、Block Indexer 与注意力单元，全按线程数量把输出行均分给 19 个线程。8 颗 P-core 算完自己的份额就停了。整步计算偏偏要等最慢的那颗 E-core 抠完最后一行才准放行。

`htop` 满格骗人。`htop` 的 utilization 统计的是 runnable。Barrier 上自旋的那段也算进 running。看着 19 格全满，真要看损耗还得打剖面。

### 原子游标和分发合并

碰到大小核不均，第一反应是 `taskset` 绑核，或者干脆 `-t 8` 只跑大核。问题在 12 颗 E-core 的算力就这么扔了，值不值？作者没走这条路。

仓库里没去重写数学核，只改了两件事：

- **原子行游标取代静态均分**：凡是输出行互不依赖的阶段，全部改成从原子计数器动态领下一批行。P-core 算得快就多领几块。E-core 算得慢就少领几块。最后几乎同时收尾。
- **同输入阶段合并分发**：同一步内读取同一份输入张量的算子，打包进一次图分发。按作者记录，单步 Dispatch 次数从 `953` 次降到了 `461` 次。

改完之后，Barrier 尾延迟从 `32.5 ms` 降到 `2.1 ms`。单步从 `88.4 ms` 压进 `64.0 ms`，解码升到 `15.6 tok/s`，输出 logits 与改之前逐字节一致。

---

## 5568 MiB 与 DDR5 带宽墙

既然改调度就能翻倍，那继续压榨 SIMD 或重写汇编，纯 CPU 能不能冲到 `30 tok/s`？

看作者在 `ideas.md` §0 算出的物理账就清楚了。每生成一个 Token，CPU 要从内存条拖过 `5568 MiB` 权重与状态数据。用 `make alu` 和 `make fast` 在这台 128 GB 主机测出极限流式带宽，卡在 `76 - 79 GB/s`。

`5568 MiB ÷ 78 GB/s ≈ 71 ms`。这是纯搬运的下限。`qe` 把 `libggml` 都踢了，链接只剩 `LDFLAGS += -pthread -lm -ldl`，还是撞在这条线上。所以 `15.6 tok/s` 到头了，双通道 DDR5 带宽就在那摆着。

这里还有两个反直觉默认值，翻 `ideas.md` §7.31 才能看懂。

一个是 `QE_EXP2_SIMD=0`。我刚读仓库时也纳闷，这宏是不是写反了？作者算过账：一次前向要算 `114,048` 到 `322,992` 次指数。放到 19 个线程上，总共只占 `88 ms` 步长里的 `7 - 20` 微秒。打开 SIMD `exp2` 近似，宏观看提速只有 `1.000x`，精度却掉 `0.67 nats`。默认关了。

另一个是投机解码 `--mtp`，在 2026-11-25 之后也默认关掉。CPU 内存带宽本来已经吃满。再多挂一个草稿头去抢带宽？作者实测反而拖慢 `12%`。

---

## 原帖实测数字对照

以下数据全部抄自 `haschka/qe` 在 Intel Core Ultra 7 265 配 128 GB DDR5、单进程独占、19 线程下的对比表。对照方 `llama.cpp` 分别用 `b12359` 测预填充与图像编码，用 `b12110` 测解码：

| 测试项目 | 测试口径 | qe 原帖记录 | llama.cpp 对比 | 差值 |
| :--- | :--- | :--- | :--- | :--- |
| Prompt 预填充 | 512-token batch | 87 - 93 tok/s | 51.33 tok/s | 1.7 - 1.8x |
| 贪心解码 | 单路序列 | 15.3 - 15.6 tok/s | 7.65 tok/s | 2.0x |
| 长文本预填充 | 32k / 128k 上下文 | 85.6 / 82.1 tok/s | 未列同口径 | 随长度微降 |
| 长文本解码 | 32k / 128k 上下文 | 14.9 / 14.5 tok/s | 未列同口径 | 单步 67.0 / 68.8 ms |
| 小图视觉编码 | 640x480 照片 300 行 | 1.0 s | 2.1 s | 2.1x |
| 大图视觉编码 | 5760x2160 截图 4056 行 | 69 s | 77 s | 1.1x |

注意最后一行。`5760x2160` 截图的视觉编码，`qe` 耗了 `69 s`。对比 `llama-mtmd-cli` 的 `77 s`，只快 `1.1x`。大图编码计算密度极高，把调度省出的毫秒数盖过去了。算力变成主矛盾后，两套引擎回到同一起跑线。

---

## 三件会直接劝退你的事

打算把 `qe` 搬回自己机器上试跑前，有三件硬限制会直接卡住你：

1. **模型写死成一种**：代码只认 `qwen4exp`。48 层、2560 维、512 选 10 路由专家与 `qwen3vl_merger` 全写死了。塞进其它 GGUF？打开时直接拒绝。视频和音频也不支持。
2. **多并发不加速**：`--batch 8` 把 8 个请求塞进同一步解码做到 `18.0 tok/s`。但它不管预填充。两个客户端同时喂 512 tokens 提示词，耗时仍接近串行两遍的 `1.00 - 1.02x`。
3. **跨机性能没保证**：分块阈值与宏开关全针对这台 Ultra 7 265 调出来的。换到 AMD Ryzen、纯大核 Xeon 或老 DDR4 上能跑多快？没跑本机微基准前谁都没法打包票。照搬甚至可能慢过 `llama.cpp`。

另外，HN 评论区里 `omucuarcu` 提到模型选型。他拿 27 项投资核对清单测过。Qwen 3.8 和 Qwen 4.0 在复杂判断上的稳定度，不如早期 Qwen 3.6 35B。这条跟 `qe` 调度无关，拿它干业务活前值得自己翻原帖核一下。

---

## 先跑探针，别急着下 90 GB 权重

手头有大内存桌面机，想查自己机器有没有大小核 Barrier 尾延迟？不用一上来就拖 90 GB 权重。仓库把微基准拆成了免权重目标，克隆下来几秒就能摸清本机带宽与线程调度底线：

```bash
git clone https://github.com/haschka/qe.git
cd qe

make alu
make walk
make pool
make moe
```

跑完之后，硬件边界基本一眼到底。内存不满 `128 GB`？老实回去用 `Qwen4-35B-A3B` 或小体积 GGUF。拿 `16 GB` 内存硬扛 90 GB 权重，只会把固态盘磨到卡死。纯大核服务器或云虚机没有 E-core 拖后腿。优先调好 `llama.cpp` 的 NUMA 绑核与 `-t` 物理核数更划算。多人并发服务呢？继续留在 `vLLM`、`SGLang` 或 `llama-server`，单机实验引擎扛不住并发预填充排队。

---

### 参考与一手信源

1. `haschka/qe` 官方仓库与设计笔记：`https://github.com/haschka/qe`
2. Hacker News 原帖讨论与作者说明：`https://news.ycombinator.com/item?id=50774037`

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/qe-cpu-inference-intel-p-e-core-barrier-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

