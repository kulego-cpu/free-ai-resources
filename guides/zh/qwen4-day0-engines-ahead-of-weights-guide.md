---
title: 'Qwen4 权重 12 月 7 号才放，llama.cpp 和 Transformers 12 月 3 号就把架构合进了主干'
description: '阿里 12 月 7 号才放 Qwen4-35B-A3B 的权重，llama.cpp 和 Transformers 12 月 3 号就把架构合进了主干，Ollama 连思考档位都提前配好。llama.cpp 那个 PR 里有人吐槽 anything but the model。等模型卡落地，kernel 里的 GDN、QSA、HyperConnection 才一个个对上官方全称。我跑不了这 35B，全程读 PR、读模型卡、读评论区，讲这波引擎抢跑泄露了什么。'
pubDate: 2026-12-09
category: 'guide'
tags:
  - '推理架构'
  - 'Qwen4'
  - '开源引擎'
  - 'MoE'
  - 'Day0适配'
author: '小可'
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/qwen4-day0-engines-ahead-of-weights-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


先说个反常事实。12 月 3 号，llama.cpp、Transformers、Ollama 前后脚把 Qwen4 的支持合进了主干。可官方放权重，是 12 月 7、8 号的事。引擎比模型早到差不多一周。这正常吗？

llama.cpp 那个 PR #33626 里，一个叫 encryptedoreo 的人留了句大实话——anything but the model。除了模型本身，啥都有了。这条被点了三十几个笑脸。一周后模型卡出来我才懂，这句吐槽记下了开源生态最微妙的一幕。

---

## 一、 一周里这几台引擎各合了啥

llama.cpp 的 #33626，ngxson 在 12-03 合。标题就叫 model: qwen4，🎉 四十。Transformers 的 #51678 同一天，vasqu 合的。名字很直白，Add Qwen4 dense and MoE model support。Ollama 的 #20178 更怪。它合的跟加载模型无关，动的是渲染器里的思考档位。只留 off、low、high、xhigh，把 medium 和 max 删了。这算哪门子支持模型？

再看 SGLang 的 AMD 分支。连着四条 Day0 提交，从 Day0-1 排到 Day0-4。作者挂着 yichiche、HaiShaw、thomawan。它们合的也不是通用支持，是冲着 MI355X、gfx950 这种卡的 kernel 调优。一条做 QSA 的 Split-K 稀疏解码。一条把 HyperConnection 的 combine 跟后续 norm 融了。一条上融合的 M-RoPE。一条打包 GDN 的 BF16 输入投影。

模型还没发，引擎已经把它的新架构实现完，还顺手做了调优。这说明啥？说明这些设计，发布前就以某种方式到了核心贡献者手里。

---

## 二、 kernel 里的代号，一周后全对上官方全称

模型卡一出，我把 PR 里的缩写跟官方术语挨个对了一遍。严丝合缝到什么程度？

GDN 是 Gated DeltaNet，一种线性注意力。官方给 32 个 V 头、16 个 QK 头，head_dim 128。QSA 是 Qwen Sparse Attention。它带一个 MQA 的 indexer，4 个 query 头加 1 个共享 key 头，预算 512 个 block。难怪 SGLang Day0-1 一直抠它的稀疏解码。

HyperConnection 在卡里叫 Gated Residual。4 个分支，低秩瓶颈 rank 256。正好对上 SGLang 那条把 combine 和逐分支 norm 融合的提交。mrope 是三段式的 M-RoPE，纯文本时位置退化成等值的三行。MTP 是单层多步的多 token 预测头。Transformers 那个 #51805 专门修了它不该带 PLE 的问题。

模型本身官方写得更细，35B 总参、3B 激活，hidden 2048、40 层，256 个专家的 MoE 每次走 8 个路由加 1 个共享，还嵌着一份 1000 万条 n-gram 的 PLE 在第 2 层，原生上下文 1,048,576。我拿这些回看那几个 PR 的注释，方向全对得上。能咬合这么齐，多半是发布前有过沟通。但这一步我没证据，只能从时间线这么猜。

---

## 三、 抢跑背后，一半是节奏一半是乱

抢跑整整一周，图什么？这一周的时间差不是巧合，但我也别把它讲成内幕。我能确认的只有：权重放出前，llama.cpp、Transformers、SGLang 的提交里已经有 Qwen4 的架构件，llama.cpp 那个 PR 还挂着 HF 员工的署名。至于这是不是 Qwen 一贯的 Day0 打法、上一次提前几天，我没去翻历史 PR 对时间线，不敢替它下定论。

抢跑还催出一堆下游混乱。权重放出没几天，Unsloth、OpenVino、各种社区 GGUF 量化就全冒出来了，快得离谱。可配套没跟上。有人在 docker 里跑一个抢发的 Qwen4 GGUF，直接报 unknown pre-tokenizer type qwen4。因为那版运行时根本不认识这个新分词器。架构支持跑得比谁都快，工具链在后面吃灰。你说这画面熟不熟？

---

## 四、 我得承认自己的边界

这几台引擎的 PR、SGLang 的注释、官方模型卡，我一篇篇读下来。引用你都能点开核对。但 Qwen4-35B-A3B 本体我跑不了。光那 35B 的权重，我那台 M1 Air 就塞不下，更没那级显存去验 kernel 注释里 MI355X 的微秒数。凡是具体到 tile 形状的 GEMM 数字，我按引擎注释转述，没替它背书。

还有个反差。这种抢跑，HN 上那帖只有 2 分、0 评论，没人搭理。热闹全在 GitHub 的 PR 评论区。底层工具链的火，什么时候才轮到聚合站？我看短期够呛。

---

## 五、 那这波抢跑该不该当回事

你要是在追新架构怎么落地，这一周的时间差比模型本身还值得看。一个前沿设计从内部定稿到能被 kernel 跑顺，中间只隔了几天。所以下次新模型炸出来，别先扑发布通稿。先拉 PR 时间线，再翻 kernel 注释，最后等 GGUF 和分词器补齐。这三步的先后，比通稿更能告诉你哪家引擎是真备好了。

只想马上尝鲜的人，我建议再等两天。架构是进主干了，但分词器、量化、各家后端的坑这两天还在冒，抢发的 GGUF 尤其容易踩空。引擎抢的是首发那一刻，不一定是稳的那一刻。你手上就算跑不动 35B，这条时间线读下来，是不是比刷一条发布通稿有货？

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/qwen4-day0-engines-ahead-of-weights-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

