---
title: "16GB Mac 跑 1.5B 全参微调：ZipSR-MLX 的 6.79 GB 是稳态数，峰值是 10.262 GiB"
description: "ZipSR-MLX 把 Qwen2.5-1.5B 主干常驻压到 6.784 GiB，端到端峰值实测为 10.262 GiB。我用 PyPI 的 0.1.4 跑了测试与小档基准，对完参数量和版本约束后整理出这份避坑清单。"
author: "FreeAI Hub 站长"
category: "架构剖析"
pubDate: 2026-12-27
tags:
  - "ZipSR-MLX"
  - "MLX"
  - "Apple Silicon"
  - "AdamW"
  - "Qwen2.5"
  - "Fine-tuning"
featured: true
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/zipsr-mlx-masterless-4bit-adamw-16gb-mac-full-ft-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


<img src="https://img.freeaidog.com/images/blog/zipsr-mlx-architecture.webp" alt="ZipSR-MLX 内存路由架构与 16GB M4 实测峰值对照图" />

在 16GB 内存的 Mac 上全参数微调 1.5B，先卡人的往往不是权重。Qwen2.5-1.5B 的 BF16 权重才 3GB 上下。可官方 FP32 AdamW 要留主权重和两份动量。三样加起来每参数 12 字节起步，叠上梯度奔着 16 字节去了。前后向激活再压上来，内存压力很快就会顶格。

昨晚 GitHub 冒出一个叫 `zipsr-mlx` 的项目。标题很抓人——Show HN 上直接写着：无 master 权重的 4-bit AdamW，在 M4 上把 1.5B 塞进 6.79 GB。光看标题确实诱人。协议是 Apache-2.0；实现是纯 Python 加 Metal 着色器；安装包直接上了 PyPI。仓库昨晚 18:22 才创建，二十分钟后 0.1.0 就挂上去了。动作真快。省内存吗？

从昨晚建仓到今天上午，版本号发得飞快。PyPI 上传记录摆在那儿。18:43 发 0.1.0，42 分钟后补了 `0.1.0.post1`，当晚 21:57 发 0.1.1。第二天凌晨 03:20 发 0.1.2，早上 07:06 发 0.1.3，上午 10:34 到了 0.1.4。不到 16 小时连发六版，主分支一共 14 次提交。凌晨三点多还有提交在改内存峰值。

发版这么密，真在算细账？

我建了个隔离虚拟环境，从 PyPI 拉下 `zipsr-mlx==0.1.4`。解释器用 Python 3.12.12。pip 顺手把 `mlx` 解析到了最新的 `0.33.0`。这个版本比 README 建议的 0.30.1 下限高一截。装完我直接跑了 `tests/cpu` 全套测试，50 项全绿。又挑小张量的 Metal parity 和小模型收敛测试跑了 12 项。2.60 秒全部通过，SHA-256 逐位比对也过了。仓库自带的 124M 档 CLI 基准，我也在本机跑了一遍。

至于 1.5B 全参训练的峰值和步耗时，来源是作者 README 第三节的基准表。环境口径是 16.0 GiB 的 Mac mini M4。系统是 macOS 15.3.2；解释器 Python 3.9.6，MLX 0.29.3。把环境跟标题放一起读，很多口径就清楚了。

## 6.79 GB 在正文里搜不到，搜到的是另一列

先拿 6.79 GB 去对 README。正文里搜了一遍 `6.79`，一处都没有。真正对上的是第三节表格的 Active 列：6.784 GiB，个别行写 6.785 GiB。保留两位小数，正好落在 6.78 到 6.79 之间。旁边真正的 Peak 峰值列写的是 **10.262 GiB**。

单位也没对上。表格用的是二进制 GiB；6.784 GiB 折成十进制 GB 是 7.28 GB。差了 0.5 GB 左右。标题写 6.79 GB，等于拿稳态数配了个十进制标签。坑在这。

稳态和峰值差在哪？跑过训练的人都懂。梯度、临时激活和中间缓冲，不会在同一个瞬间停下。单步执行到一半叠出来的尖峰，才决定你会不会撞上 swap。账面余额漂亮，不代表峰值扛得住。

把这张表里的几行摆在一起看：

| 版本与开关 | 稳态 Active | 峰值 Peak | 中位单步耗时 |
| :--- | ---: | ---: | ---: |
| 官方 `stock_adamw_bf16_rtn` | 8.626 GiB | 11.921 GiB | 1404.4 ms |
| `v0.1.0` nocautious | 6.784 GiB | 14.876 GiB | 8328.8 ms |
| `v0.1.2` nocautious | 6.784 GiB | 13.572 GiB | 2438.2 ms |
| `v0.1.3` nocautious 加 consume_grads | 6.784 GiB | **10.262 GiB** | **1055.1 ms** |

第一行和最后一行都好看。再看 `v0.1.0` 那行：稳态 6.784 GiB，峰值冲到 **14.876 GiB**，比官方 BF16 多出近 3 个 G。中位步耗 8328.8 ms，官方那行是 1404.4 ms——步耗是它的 5.9 倍。省稳态把峰值丢了，还搭进去速度。

峰值卡在哪个门槛上？10.67 GiB。README 说 16GB M4 的 Metal 工作集阈值约 10.67 GiB，越过它就开始抢磁盘。这个数我在手头的 8GB 苹果芯片机器上核过。调 `mx.device_info` 查 `max_recommended_working_set_size`，返回 5.333 GiB。这正好是物理内存的三分之二。16GB 的三分之二就是 10.67 GiB，公式对得上。

对上版本记录就清楚了。`v0.1.0` 只省了稳态，临时缓冲照样顶到 14.88 GiB；凌晨几版改的全是峰值。0.1.3 早上 07:06 发出来才压到 10.262 GiB。越过 10.67 GiB 这条线，内存压力一上来，步耗时就从 1055 ms 弹回 2400 ms。

作者总结了三招——清梯度、分块回写、加算子融合。翻译成人话就是：`consume_grads=True` 提前释放梯度，`eval_chunk_size=8` 让每块权重更新完就写回。第三招再融合大 FP32 岛的算子。少一就压不住。那早期几版为什么没一起开？翻提交记录能看到线索：0.1.1 先补策略硬化和断点保存；0.1.2 才加岛后置调度与融合；分块参数又是跟着新版 CLI 一起定型的。功能是一块块叠上去的……

## 本机实测对得上内存账，链式写法却红了屏

光看作者的表不够，我自己跑了 CLI。只挑最轻的 `124m` 档，8GB 机器跑这个很安全：

```bash
python3 -m pip install "zipsr-mlx[lm]" "mlx>=0.30.1"
zipsr-mlx-bench --scales 124m --cache-limit-mb 512 --emit-leaderboard-row
```

落盘 JSON 很干净。Active 是 `0.586`，Peak 是 `0.615`，Cache 是 `0.308`，单位都是 GiB。这三个数跟作者 M4 榜单上的 `0.586 / 0.615 / 0.308` 一模一样。小数点后三位都相同。只要张量尺寸和分块固定，换芯片确实不改常驻体积。

速度就不一样了。这台机器是 Apple M1，8GB 内存，macOS 15.7.9。同一条命令的中位单步耗时是 **194.05 ms**。作者那台 M4 是 **106.94 ms**。M4 快了约 1.81 倍，这正常吗？太正常了。M1 内存带宽约 68 GB/s，M4 约 120 GB/s。比值 1.76 倍上下，优化器更新本来吃的就是带宽。CLI 只热跑 1 步再取 5 步中位数，跑的是纯 2D 主干更新，不含前向和反向图。拿 194 ms 去套真实训练步，会算错预算。

翻 CLI 源码时，我又看到两处小瑕疵。源码在 `src/zipsr_mlx/cli/bench.py`，不长，两百七十多行。问题出在计时函数：`_timed_step_ms` 调 `step_model` 时没传 `consume_grads=True`。单位标得也随意。JSON 字段名叫 `active_gb` 和 `peak_gb`，底层 `_mlx_mem_gb` 除的分母却是 `1024.0**3`。明明是 GiB，印出来成了 GB。这点得留心。所以 CLI 跑出的 1.5b 档 6.884 GiB 峰值，跟端到端的 10.262 GiB 不是一回事——少了词表嵌入，也少了前向激活。

真正让我在键盘前停下来的，是自己撞出来的报错。

我照链式习惯建测试模型，把 `set_dtype` 串在构造后面写进赋值。跑第一步求导直接红了。栈顶停在 `mlx/nn/utils.py` 第 35 行：

```text
AttributeError: 'NoneType' object has no attribute 'trainable_parameters'
```

模型明明刚建出来，传进去的变量怎么成了 None？把 mlx 的 `set_dtype` 源码翻出来就明白了。它原地改参数精度，末尾不返回自身，返回的是 `None`。链式赋值把 `None` 塞给了 `m`。后面调训练参数列表，自然炸。拆成先建模型、再单独一行转精度，立刻通过。在 mlx 0.33.0 下，链式写法踩雷的概率不小。这种报错谁能立刻想到精度转换？我先怀疑模型类写错了。回头顺着调用栈里的 `model.trainable_parameters` 反查变量来源，才看到 `set_dtype` 返回了 `None`。问题不在类定义里。

顺手还验了一个上游接口边界。README 说 `mx.fast.metal_kernel` 不能原地复用输入缓冲。后面附的是上游 `ml-explore/mlx` 的 2547 号 issue。我打开那个页面一看，状态已经是 Closed，`stateReason` 标的是 `COMPLETED`。上游关了单，是不是接口已经放开了？我在 mlx 0.33.0 里传 `donate` 字典试了一下，当场抛错：

```text
TypeError: metal_kernel(): incompatible function arguments
```

打出来的函数签名里还是没有 `donate`。关 issue 和加参数是两码事。这个外部限制在当前新版 mlx 上照样存在。

## 模型默认是 float32 时，它会静默放弃压缩

第二个坑比链式赋值贵得多。我拿四块 256×256 线性层加嵌入层搭了个玩具模型。分别用三种精度跑几步真实更新，直接读 `q_state` 和 `fp32_state` 的统计。结果很直白：

| 模型权重精度 | 进 4-bit 的参数数 | 进 FP32 岛的参数数 | 是否打印警告 |
| :--- | ---: | ---: | :--- |
| `mx.bfloat16` | 262,144 | 262,144 | 无 |
| `mx.float32` | 0 | 524,288 | **一条都没有** |
| `mx.float16` | 0 | 524,288 | 有一条 UserWarning |

`optim/adamw.py` 第 452 行把逻辑写得很死。`_is_group_island` 先看参数类型：不等于 `mx.bfloat16` 就直接返回真。整个张量进 FP32 分支，没有商量余地。float16 好歹还会在代码第 194 行走一次 `warnings.warn`。float32 呢？连这句提醒都省了，安安静静全走 FP32。默认不告警。

能不贵吗？玩具模型，BF16 模式的 4-bit 动量状态只占 `278,528` 字节。平均每参数正好 **1.0625 字节**。全掉进 FP32 岛后，状态字节变成 `6,291,456`。每参数 12 字节。换到词表大的正经模型上，内存会涨成什么样？权重、动量、梯度一起堆上来，你开着 4-bit 优化器却吃出比官方还高的占用。最难受的是，终端里一行提示都没有。

3.0625 B/p 这个数字本身也有前提。它是 2 字节 BF16 权重加 1.0625 字节的 4-bit 动量与缩放。这 3.0625 字节只算进了主干。剩下的参数，全在 FP32 岛按 12 字节养着。

Qwen2.5-1.5B 有多大一块留在岛上？我去 Hugging Face 拉了官方 `config.json`。里面几个关键值很干净：`hidden_size` 1536，`intermediate_size` 8960，`num_hidden_layers` 28。词表是 151936，`tie_word_embeddings` 为真。嵌入和输出头共用一份张量，QKV 带 bias，norm 和 bias 按策略都留在岛上。

我拿这组数列了条算式，跟 README 打印的 `memory_summary` 对了一遍：

```text
单层主干权重 = QKV 三个矩阵 + O 矩阵 + SwiGLU 三个矩阵
             = 1536*1536 + 2*1536*256 + 1536*1536 + 3*1536*8960
             = 46,792,704
28 层主干合计 = 1,310,195,712   —— 与 README 的 zipsr_params 一致

FP32 岛 = 词表嵌入 151936*1536 = 233,373,696
        + QKV 偏置 28*2048 = 57,344
        + 各层与末尾 norm 权重 87,552
        = 233,518,592          —— 与 README 的 fp32_island_params 一致

主干按 3.0625 字节算：3.737 GiB
FP32 岛状态按 12 字节算：2.610 GiB
两项静态底数相加：6.347 GiB，剩余差额是梯度与激活开销
```

算到一位不差，参数量这关作者是干净的。底数也没水分。可底数表摆明了另一件事：静态权重加状态已经吃掉 6.35 GiB。离 10.67 GiB 只剩 4.3 GiB 余量，还没扣激活。前后向图往上一压，序列长度怎么拉得上去？官方 512 档实测能守住 10.401 GiB，前提是开了梯度检查点、序列长度不算长。把窗口拉到 2048 或者 4096，这张表还罩得住吗？README 没给答案……

`is_fp32_island` 还有个细节：按参数路径名字符串匹配。`core/policy.py` 写死的名单是 `embed_tokens`、`wte`、`lm_head` 这类常见命名。另外还有块 128 对齐检查，列维不是 128 的整数倍也退回 FP32。自定义模型的嵌入层要是起个别名，或者词表宽度凑不齐 128，会不会直接把嵌入压坏？作者给了 `fp32_island_fn` 入口让你兜，但得自己传。

`cautious_max_scale` 也别乱拧。它默认是 `None`。`core/policy.py` 的类注释自己写了提醒：设成 `2.0` 会误剪掉 **46.5%** 的健康块。想加有界缩放就用作者测过的 `4.0`。

## 0.5B 反而更吃内存，升级建议里还藏着版本门槛

先看 0.5B 那组四臂。官方 `stock_adamw_bf16_rtn` 峰值只有 **4.084 GiB**、步耗 **504.3 ms**；ZipSR 两个臂全是 **6.763 GiB**、708 到 725 ms。模型小了反而更贵，峰值高出 **65.6%**，步子还慢四成多。作者自己解释了：0.5B 词表相对隐藏层太宽，1.362 亿参数写进 FP32 岛，占去 27.6%。FP32 状态一参数 12 字节，比纯 BF16 状态贵一倍。

`mlx>=0.30.1` 那条升级建议也得先看口径。README 说升级后能修掉 `is_constant` 的判断 bug，再省 2.61 到 3.04 GiB，预计峰值落在 `7.2 到 7.8 GiB`。原文用的是 `expected`，这是公式推的预期值，不是实测跑出的行。1.5B 实测表最后一行仍是 0.1.3 在 `mlx 0.29.3` 上跑出来的数据。

作者为什么自己不用 0.30.1 测？卡点在他那台 M4 的 Python 版本上。表头写明解释器是 **Python 3.9.6**；PyPI 元数据里 mlx 0.29.3 允许 `>=3.9`，到了 **0.30.1 就改成了 `>=3.10`**。官方 v0.30.1 的 Release Notes 也能互相印证：PR #2891 抬 Python 最低版本，PR #2897 才是修编译态输入缓冲捐赠的那笔提交。老环境装不上 0.30.1，硬敲升级命令 pip 只会报找不到发行版。

孤立主干表那个 **74.6 倍**提速，先看分母再决定信不信。500M 档官方 FP32 一步 10847 ms，ZipSR 是 145 ms；可官方那行有效带宽只有 1.29 GB/s，是峰值 14.262 GiB 撞上 SSD swap 的结果，算子本身没有快七十多倍。换到两边都在物理内存里的 124M 档，真实提速是 **3.90 倍**。避开换页崩溃是实打实的价值，只是口径不能混。

训练质量那一栏也别过度解读。第三节只跑 20 步，`seq_len=64`。所有臂第一步 loss 都是 4.3767。到第 20 步官方 BF16 从第 10 步的 1.02 弹回 2.42。ZipSR 谨慎版落到 2.06，不谨慎版落到 2.55。这点步数只能说明没出 NaN。拿 20 步损失断言模型变聪明了，可能吗？长周期退火对比在 README 里本来就是 v0.2 的待办项。

## 真要上手照这份写，别照抄半截命令

手里是 16GB Mac、想微调 1–3B 模型的人，下面这份最小流程可以直接用。三条底线别省：Python 3.10 以上，权重原地转 bfloat16，第零步打印 `memory_summary` 检查 4-bit 参数数大于零。

```python
# 建议在 Python 3.10 或 3.12 独立虚拟环境里执行
# pip install -U "zipsr-mlx[lm]" "mlx>=0.30.1"

import mlx.core as mx
import mlx.nn as nn
from zipsr_mlx import ZipSRAdamW

mx.set_cache_limit(512 * 1024 * 1024)

# 载入模型后原地转精度，分两步写
# model = load_your_model()
# model.set_dtype(mx.bfloat16)

def make_optimizer():
    return ZipSRAdamW(
        learning_rate=5e-5,
        betas=(0.9, 0.999),
        eps=1e-8,
        weight_decay=0.01,
        use_cautious=True,
        eval_chunk_size=8,
    )

def run_steps(model, batches):
    opt = make_optimizer()
    for idx, batch in enumerate(batches):
        def loss_fn(x):
            logits = model(x)
            return mx.mean(logits.astype(mx.float32) ** 2)
        loss, grads = nn.value_and_grad(model, loss_fn)(batch)
        mx.eval(loss, grads)
        opt.step_model(model, grads, consume_grads=True)
        del grads
        if idx == 0:
            info = opt.memory_summary()
            print("zipsr params:", info["zipsr_params"])
            print("fp32 island params:", info["fp32_island_params"])
            assert info["zipsr_params"] > 0, "weights fell back to FP32 island"
        assert not mx.isnan(loss).item(), f"step {idx} got NaN"
    return opt
```

`loss_fn` 里的均方只是占位写法，接 `mlx-lm` 时换成 next-token cross entropy 即可。第零步那个 `assert` 别删，它专抓权重没转精度这个坑。开 512 以上序列长度时，官方用 `grad_checkpoint` 包住首层把峰值控在 10.401 GiB。长序列建议带上。

用 `zipsr-mlx-bench` 交榜单数据前，先看 `--cpu-selftest` 的真实逻辑。名字像纯 CPU 模式，`bench.py` 第 254 行写的却是：带上它只多跑一段 256 个元素的 NumPy 自检。后面 `--scales` 指定的档位照样在 Metal GPU 上建张量。README 给榜单的示范命令直接带了三档，在 8GB 机器上照抄会把 1.5B 也推上显卡。8GB 机器跑得动吗？参数估算项也不严。`_estimate_scale_gb` 只在估算值超过物理内存 90% 时告警。8GB 的 90% 是 7.2 GB，1.5b 估算约 6.7 GiB，刚好不报警。可 Metal 推荐工作集上限只有 **5.33 GiB**。所以 8GB 机器填 `124m` 或 `124m,500m` 就够了。

兼容性上还有一道闸。`ZipSRAdamW` 不走官方优化器的类继承，没继承 `mlx.optimizers.Optimizer`。现成训练器的 `train` 接口塞不进去，循环得自己写——这点 README 在折叠说明里承认了。断点保存倒是干净。它走 `mx.save_safetensors` 加 JSON 元数据，不碰 pickle。恢复校验卡得严。形状或精度对不上就报错；跨版本升级前先拿小模型试恢复。

## 该掏内存钱还是继续用官方方案

说回买机器这件事。手里是 16GB Mac，确实要全参微调 1.5B 到 3B。官方 FP32 放不下、BF16 峰值又顶到 11.9 GiB，0.1.3 之后这套组合确实给了条能跑的路。62 项测试和 124M 档基准我都对过底数，内存账经得起算。

但下面几种情况，关掉页面更省事。

模型只有 0.5B？官方编译版 BF16 AdamW 峰值才 4.08 GiB，单步 504 ms，又快又省。机器有 24GB 以上，1.5B 峰值稳在 11.92 GiB，离 16 GiB 工作集线很远？作者自己承认这种条件下官方方案步延迟更低。只想塞进现成训练器的人，也建议等 `v0.2.0` 的 C++ 扩展。

仓库现状很清楚。星星个位数，Issues 列表空着，社区榜三行全出自那台 M4。内存账算得通，断点格式也干净。没底的是接口稳定度——16 小时发六版，下周行为就可能变。真要拿去跑训练，先锁死 wheel 版本。断点保存和恢复，先拿小模型走一遍。跨版本恢复会不会直接报错？这步省掉，后面返工的是自己。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/zipsr-mlx-masterless-4bit-adamw-16gb-mac-full-ft-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

