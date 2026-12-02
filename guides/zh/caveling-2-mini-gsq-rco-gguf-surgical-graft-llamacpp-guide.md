---
title: "只换 168 个注意力张量的 GGUF 手术：Caveling-2-Mini-GSQ-RCO 9.28GB 消费卡适配核算"
description: "审计 jimbothigpen 将 Caveling-2-Mini 的 168 个注意力张量嫁接入 GSQ-RCO 量化 GGUF 的 Python 脚本，核查 HN 对减思考微调的争议，并用 config.json 算清 12GB 显存与 16GB 核显运行 llama.cpp 的实际开销。"
pubDate: 2026-12-02
author: "小可 · FreeAI Dog 核心开发组"
category: "实战进阶"
tags: ["Caveling-2-Mini", "Inkling-2-Mini", "GSQ-RCO", "GGUF", "llamacpp", "量化嫁接", "端侧部署"]
featured: false
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/caveling-2-mini-gsq-rco-gguf-surgical-graft-llamacpp-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


# 只换 168 个注意力张量的 GGUF 手术：Caveling-2-Mini-GSQ-RCO 9.28GB 消费卡适配核算

早上翻 Hugging Face，撞见一个工程味道很冲的新仓。仓主叫 jimbothigpen。

他没按老路子拉几卡 H100 重新跑 26B 量化校准。他直接写了不到三百行的脚本 `graft_gsq_rco.py`。做法也干脆：把 Caveman 刚开源的微调权重里变动的 168 个 BF16 注意力抽出来。接着用二进制拼接，直接塞进 ISTA-DASLab 的 GSQ-RCO 量化底座里。

听着有点投机取巧。效果真能稳住？

我把源码、原始 `config.json` 配置和 Hacker News `#50721160` 下的质疑逐行核了一遍。这套拼装思路把 26B 循环 MoE 压进了 8.63 GiB 到 10.83 GiB 区间。但实际收益远没有那么简单。Caveman 博客喊的“准确率反涨到 100.5%、提速 2.12 倍”，放到消费卡的真实开销里还得打个问号。

---

## 一、 HN 评论区吵的到底是什么

先理清血缘关系。基座是 `Inkling-2-Mini`。后训练减思考版叫 `Caveling-2-Mini`。

翻开 `config.json`，底层数字写得很直白。物理权重共 24 层。注意力配了 24 个头、8 个 KV 头，`head_dim` 为 128。MoE 挂了 128 路专家，每词激活 8 个。关键落在 `loop_config` 三个字段：`core_start` 为 6，`core_end` 为 18。`num_passes` 则是 3。

看明白了吗？第 6 到第 17 这 12 层物理权重，每次吐字都要连转三圈。24 层实体显存，循环展开出 48 个计算块。

循环结构有个绕不开的毛病：在 `<think>` 标签里爱反刍。Caveman 博客摆了一道统计列数的 Python 题。同设 `xhigh` 档、`temperature 1.0`、同种子。原版在草稿区反复怀疑样例数错了，默写完一遍代码才肯收手。这一套折腾烧掉 778 个思考词。微调版只花 48 词列提纲，压缩了 93.8%。

博客随后放出一组大盘数字。`xhigh` 档下 9 项文本均值保留 100.5% 精度，推理词少 43.1%。跑 2D 转 3D 网页小游戏，总耗时从 41.3 分钟降到 19.5 分钟。

看到“在 `xhigh` 档下比减思考”这几个字，我停下来重读了两遍。这里面是不是有挑软柿子捏的嫌疑？

HN 评论区没惯着作者。高赞回复直接戳破口径漏洞。既然嫌最高档废话多，为什么不把 `reasoning_effort` 调成 `medium` 或 `low` 再比？拿微调版打原版的啰嗦档，再拿均值盖掉分项掉分，统计说服力站不住脚。另有玩家留言提到，自己挂 20GB 未量化基座日常用，压根没觉得有多碎嘴。

既然如此，社区还折腾它的 GGUF 嫁接图啥？

去翻 `jimbothigpen` 贴出的 **2048 词上限对照表**，这笔收益就说通了。消费卡玩家很少放任一个小题思考上万词。测试把 `llama-server` 锁死 `--jinja`、`reasoning_effort=0.9`、`temp=0.6`，总预算卡在 `2048` 词：

| 评测集与样本 | 上游母体 `IQ3_S` | 嫁接版 `IQ3_S-attnQ8_0` | 核心变化原因 |
| :--- | :--- | :--- | :--- |
| `gsm8k` 100 题 | 正确率 88.0% / 截断 8 题 / 均耗 585.8 词 | **93.0%** / 截断 2 题 / 均耗 392.2 词 | 思考链字符少了 37.2% |
| `MMLU-Pro` 100 题 | 正确率 57.0% / 截断 38 题 / 均耗 1169.3 词 | **65.0%** / 截断 27 题 / 均耗 948.7 词 | 未回答完被拦腰斩断少 11 题 |

原版在 MMLU-Pro 上有整整 38 题死在思考区没吐出答案。微调版少绕几次弯，截断数降回 27 题。对每秒只蹦十几字的核显来说，能多把答案安稳吐出来才是最要紧的事，哪怕本身总思考容量其实降了一点。

---

## 二、 拆解 `graft_gsq_rco.py` 的手术刀法

比起榜单争议，脚本露出的张量分布才算硬干货。

对比 safetensors 哈希发现，全模型有 1,298 个张量。其中 1,076 个跟原版逐字节一致。MoE 专家、路由器、视觉 `mmproj` 和 DSpark 头全没动。真正改了数值的只有 24 层注意力。每层 7 个 BF16 矩阵，合计 168 个：

```python
ATTN_MAP = {
    "attn_q.weight": "attn.wq_du.weight",
    "attn_k.weight": "attn.wk_dv.weight",
    "attn_v.weight": "attn.wv_dv.weight",
    "attn_output.weight": "attn.wo_ud.weight",
    "attn_gate.weight": "attn.gate_attn.weight",
    "attn_rel.weight": "attn.wr_du.weight",
    "attn_sink_proj.weight": "attn.attn_sink_proj.weight",
}
BF16_KEEP = {"attn_rel.weight", "attn_sink_proj.weight"}
```

脚本的拼装思路也就明朗了。它拿 ISTA-DASLab 的 GSQ-RCO 当母体空壳，704 个目标张量分三路搬运：

1. **536 个底座张量硬拷直出**。跳过 KV 头偏移后，按 16 MB 分块抄入 48 组低比特专家。`general.name` 靠 `patch_general_name_in_kv` 用小端序重写。其余 65 项配置键原样不动。
2. **120 个主注意力升精度回 `Q8_0`**。母体曾为缩体积把部分注意力压到 `Q4_K` 或 `Q5_K`。精度塌了怎么办？这里改从 Caveling 抽出 BF16 转 `float32`。再调用 `gguf.quants.quantize` 全部拔高为 `Q8_0`。脚本留有 `--abliterate-mode nokeep`，允许量化前先做行 L2 投影去审查。
3. **48 个位置与 Sink 权重留用 `BF16`**。`attn_rel` 和 `attn_sink_proj` 直接半精度写入。

下面是 `llama-perplexity` 测出的散度实测表。条件是 24 分片、12,288 词、Vulkan FP16，参照 48.63 GiB 原版：

| GGUF 规格 | 占用空间 | 困惑度 PPL | 相对原生 BF16 平均 KL 散度 | 体积增量 | 适用边界 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 常规参照 `UD-IQ4_XS` | `14.64 GiB` | `7.3739` | `0.005291` | 参照基线 | 16GB 卡留不住上下文 |
| 母体 GSQ-RCO `IQ3_S` | `10.63 GiB` | `7.5490` | `0.042648` | — | 原版偏爱长篇大论 |
| 嫁接 `IQ3_S-attnQ8_0` | **`10.83 GiB`** | `7.5612` | **`0.041627`** | `+0.21 GB` | 16GB 设备默认首选 |
| 嫁接 `IQ3_XXS-attnQ8_0` | `10.11 GiB` | `7.6221` | `0.056581` | `+0.26 GB` | 紧凑型多上下文折中 |
| 嫁接 `Q2_K_XL-attnQ8_0` | `9.37 GiB` | `7.8074` | `0.087093` | `+0.28 GB` | 12GB 卡保守甜点位 |
| 嫁接 `IQ2_S-attnQ8_0` | **`8.63 GiB`** | `8.1561` | `0.129480` | `+0.30 GB` | 极端省空间压缩，约 9.28 GB |

散度那一列值得盯一会儿。四档只多吃两三百兆硬盘空间，误差却全部低于上游 ISTA 母体。这是怎么做到的？翻回 `graft_gsq_rco.py` 才明白原因：母体当初为了极限压体积，把注意力张量顺带砍进了 `Q4_K`，那块精度窟窿本来就留着。嫁接脚本顺道把它们提回 `Q8_0`，恰好把母体当年留下的窟窿堵上了——说到底也是跟着母体借光，三十秒拼完顺手补了个精度补丁。

---

## 三、 拉取部署与两个隐蔽报错点

别急着照抄官网命令。读完源码和说明，前头有两个坑直接就能把终端打红。

第一是依赖版本太旧。权重用到刚合并的 `Inkling2Loop` 架构名；同时还依赖 `GGML_TYPE_Q2_0` 枚举。本机若留着旧版 `llama.cpp`，拉起时必吐未知架构报错。跑 Python 脚本一样挑版本——系统自带 pip 轮子常缺新类型，怎么绕？设好 `GGUF_PY_DIR`，指向新源码树的 `gguf-py` 目录。

第二是采样参数陷阱。测代码图复现，很多人默认敲 `--temp 0`，这次不行。`jimbothigpen` 仓库的 `Recommended Sampling Parameters` 一节直接挂着警告：`Avoid --temp 0`。严格贪心采样很容易让第 6 到第 17 层状态机原地复读。同一截输出会来回打转。代码任务锁 `--temp 0.6` 就行，其余照配 `--top-p 1.0 --top-k 0 --min-p 0.0 --repeat-penalty 1.0`。闲聊再去试 `1.0`。

具体拉取与本地启动流程如下，先验哈希再启端口：

```bash
hf download jimbothigpen/Inkling-2-Mini-Caveling-GSQ-RCO-GGUF \
  Inkling-2-Mini-Caveling-GSQ-RCO-IQ3_S-attnQ8_0.gguf \
  mmproj-Inkling-2-Mini-Q8_0.gguf \
  dspark-Inkling-2-Mini-Q8_0.gguf \
  SHA256SUMS.txt \
  --local-dir ./caveling-2-mini-gguf

cd ./caveling-2-mini-gguf && grep "IQ3_S-attnQ8_0" SHA256SUMS.txt | shasum -a 256 -c -

llama-server \
  -m ./Inkling-2-Mini-Caveling-GSQ-RCO-IQ3_S-attnQ8_0.gguf \
  --mmproj ./mmproj-Inkling-2-Mini-Q8_0.gguf \
  --spec-draft-model ./dspark-Inkling-2-Mini-Q8_0.gguf \
  --spec-type draft-dspark \
  --spec-draft-n-max 2 \
  -ngl 99 -fa on -ctk q8_0 -ctv q8_0 \
  -c 32768 --jinja \
  --temp 0.6 --top-p 1.0 --top-k 0 --min-p 0.0 --repeat-penalty 1.0 \
  --host 127.0.0.1 --port 8080
```

这里我故意改了监听地址。官方 README 写的是 `0.0.0.0`，我换成了 `127.0.0.1`。开发机挂在公共热点或公司内网里，风险立刻就来了。没有鉴权令牌，也没有访问控制列表。直接暴露全网段，同局域网扫描器或本机不可信脚本都能白刷算力，甚至试探注入。缺乏反代隔离前，绑死回环地址。

---

## 四、 算清 12GB 卡与 16GB 核显的实际代价

上面我还做了一处缩水：把官网 `-c 131072` 砍到了 `-c 32768`。太保守了？拿 `config.json` 算完显存开销就明白了。

全模型 24 层里，20 层带着 `local_layer_ids` 局部窗口，上限 1024。这些层不管文档多长，显存都不会继续涨。真正吞吃长上下文的，只有第 5、11、17、23 这四层全局层。第 11 层还包在三倍循环区间里。按 8 个 KV 头、128 维计算，单全局层每词 FP16 占 4096 字节。开完 `q8_0` 后大约降到 `2.1 KB`。

如果六个展开步各自建槽，32K 上下文大概多吃四百多兆。敢照抄官网开满 131K，叠上局部窗口、Scratch Buffer 和驱动开销，动态内存会飙到 `1.8 GB` 甚至 `2.5 GB`。

算到这儿，12GB 和 16GB 两条路直接分开，问题卡死在权重到底塞不塞得进显存。

RTX 3060 12GB 或 RTX 4070 用户硬塞 `10.83 GiB` 的 `IQ3_S`，外加视觉投影和草稿头，能装进显存吗？装不进。必定当场 OOM 掉回系统内存。12GB 卡想全层驻留 `-ngl 99`，老实换 `8.63 GiB` 的 `IQ2_S`。或者选 `9.37 GiB` 的 `Q2_K_XL` 纯文本版。

16GB 统一内存主机或 Mac 倒能整吞 `IQ3_S-attnQ8_0`。不过跑起来也有两笔尴尬代价。仓主在 `Performance Benchmarks` 表下的 `Honest note on attnQ8_0 & DSpark n=2` 写得很直接：

第一，**注意力升 `Q8_0` 反而拖慢了吐字速度**。Radeon 890M 核显实测，纯母体 `IQ3_S` 的 `tg128` 是 `17.44 t/s`；嫁接版跌成了 `16.31 t/s`。毛病在带宽。每吐一个词，中间 12 层循环要把权重读三遍……注意力从 `Q4_K` 拉到 `Q8_0` 翻倍，等于内存总线白白多搬三趟砖。总耗时赢在废话少，单看光标跳字反而变慢了。

第二，**核显别盲目挂 DSpark 草稿头**。同台 890M 机器上，关掉草稿解码能跑 `15.59 t/s`；强挂 `0.48 GiB` 草稿模型却掉到 `15.01 t/s`，接受率只有 55.52%。草稿网络也要抢总线带宽，为什么白白挂着它？除非专攻结构化 JSON 与代码把接受率拉上 70%，或者独显算力富余，普通写文字直接删掉 `--spec-*`。三遍循环本身就吃满了统一内存带宽。草稿头根本挤不出余地。

---

## 五、 30 秒复刻自己的专有小 MoE

扒完脚本代码，我倒是顺带发现一招低成本微调路子。

既然只调 168 个 BF16 注意力就能改底座行为，平时拿 Unsloth 或 PEFT 做领域 LoRA 也有了取巧办法。把 `target_modules` 卡死在那 7 个 `attn` 模块就行。占显存大头的专家层与路由器全绕开。导出 BF16 目录后跑半分钟 `graft_gsq_rco.py`。30 秒即可拼回 GSQ-RCO 壳子里，省下几小时量化校准。顺手把全部专家层也挂进训练行不行？千万别。忘了剔除 `w1` 到 `w3` 权重，脚本拷贝 536 个基底张量时会把改动静默丢弃。

最后给个不客气的选型落点。

16GB 机器直接拉 `IQ3_S-attnQ8_0`，缓存设 `q8_0`。同时把 `--spec-*` 全删掉。在 890M 基准里，加挂这颗草稿模型反而净亏 `0.58 t/s`，纯属白耗总线带宽。

12GB 卡别惦记 `IQ3_S` 了。算完缓存和计算缓冲根本塞不进。硬开 `-ngl 99` 大概率直接 OOM 摔回系统内存，掉速很难看。先试 `Q2_K_XL`，如果多模态和长上下文还要抢位置，再退到 `IQ2_S`。散度一旦爬上 8.15，跨语种复杂推导就别勉强本地算力了。赶工期？直接切云端，别跟 12GB 卡较劲。

手头只有 12GB 卡的话，你会拔掉视觉和草稿头保 `IQ3_S` 精度，还是直接降去 `IQ2_S` 腾出 32K 窗口？

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/caveling-2-mini-gsq-rco-gguf-surgical-graft-llamacpp-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

