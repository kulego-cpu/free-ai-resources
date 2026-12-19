---
title: "Anthropic 的 Rattle 自称 parser 端到端验证，第二天就被找到 3 个 bug——已验证到底验证了什么"
description: "Anthropic 12 月 17 号开源了 Rattle，一门 Rust-like 的依赖类型语言，卖点是端到端正确性验证、连编译器的 O3 后端都自托管验证过，一天冲到 1.3 万星。第二天有人贴出一篇，说在它的语法里找到三个能让文件直接被拒的 bug。我读了 Rattle 的 README、把那篇逐条抠了一遍，又翻了 HN 那条 644 分的讨论。最有意思的不是它有没有 bug，是 README 自己写了：从源码到中间表示那一段是 trusted 的。"
author: "FreeAI Hub 站长"
pubDate: 2026-12-19
category: 架构剖析
tags: ["rattle", "anthropic", "formal-verification", "dependently-typed", "parser"]
lang: zh
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/rattle-anthropic-verified-parser-specification-gap-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


## 一天 1.3 万星，第二天三个 bug

12 月 17 号，Anthropic 开源了 Rattle。Apache-2.0，一天 13406 星、781 fork。第一句定位：一门 Rust-like 的依赖类型语言。

卖点很硬。函数用 requires 和 ensures 写契约，编译器一路把可执行字节都证到位。连 O3 后端都是自托管、验证过的，对标 LLVM O3。目标是 debug 编译比 Rust 快 10 倍，改一行到出二进制不到 100 毫秒。

这套东西为什么值得专门拆？因为 Anthropic 把野心写得很满，而它正踩在一个老问题最敏感的点上。一个号称「已验证」的东西，还能不能有 bug？

能。第二天就有人找到了。

modulovalue，做 specification-derived compiler development 的作者，12 月 18 号贴了一篇，标题直接写「Anthropic 那个已验证 parser 里的三个 bug」。我逐条读了。三个 bug 各是这样：

- 一个 allow 提示属性，放在字符字面量前面会让整个 match 崩掉。同样这个提示放在数字前面，就正常。
- 一个叫 spec 的 trait。spec 这词在别处是普通名字，只在开头当契约关键字。把它放成最后一个 bound、后面还跟一个 bound，trait 声明就崩。
- bounds 后面写一个 for 开头的 target 契约子句。解析器把它当成另一个 higher-ranked bound 吞了，文件直接被拒。挪到没有 bounds 的位置，又正常。

每一个都配了一个 control：只改几个 token，程序就从被拒变成通过。这种细节编不出来，是有人真拿语法试出来的。

<img src="https://img.freeaidog.com/images/blog/rattle-anthropic-verified-parser-specification-gap-guide.webp" alt="已验证只锁代码符合规范不锁规范符合意图" />

## 已验证还能有 bug，这话对不对

先别急着喊翻车。这里有个比 bug 本身值钱的东西。

「已验证」到底验证了什么？我把 README 和那篇对照着看，看明白了。modulovalue 说得直白：Rattle 证的是 parser 和它的 specification 一致，而那份 specification 是一个写成可执行程序的语法。证明成立，parser 也确实照规范在走。可规范写下的意思，和写它的人脑子里想要的意思，差了一点点。被拒的那些程序，按定义就「不属于 Rattle」。

那这算谁的锅——是解析器写错了，还是规范本身就漏了？严格讲 parser 没错。是规范没把作者想要的语法边界写全。

他引了那个数学家猎狮的老笑话。造个小笼子，钻进去，然后把世界的其余部分定义为笼子外面。于是狮子就在笼里了，你在外面。Rattle 的正确性证明有点这个味道——把要证的圈进一个封闭定义，圈外的它不管。

而 Rattle 自己在 README 里，其实把这层说得很老实。我读到一句停了一下。它写：surface language 目前没有定义语义，所以**从 Rattle 源码编译到中间表示 MIR 这一段，是 trusted 的**。是它自己写的。它没宣称每一环都证过。它还有个 threat model 文档，专门列 trusted base 和已知漏洞。

Anthropic 撒谎了吗？没有。边界它标了，还是明文写在 README 里。会让人误的是「formally verified parser」这个标签本身。普通读者看到「已验证」三个字，脑子里跳出来的是这不会有 bug。可它兑现的从来只是——代码符合我写下的那份规范。

这两件事差多远？验证能保证你说到做到。保证不了你说的就是你想要的。

## 那它为什么不直接用现成的

挑刺归挑刺，另一面也得放上来，否则就成了单方面打脸。

HN 那条 644 分、三百多条评论里，pjmlp 问得很冲。他说真要聪明，Anthropic 该一个都不用，直接上 Lean、Dafny、Idris、FStar，这些做依赖类型和形式化验证比 Rattle 早得多。可那样就蹭不到热度了。他还补，这些现成的各有短板，有的不碰 bigint，有的生成代码要落到 C 或 C++ 后端。所以这手多少是搭 Rust 那波的车。

这顶帽子该不该扣，我说了不算。可对面那面也得摆出来。saagarjha 的说法正好反过来：这恰恰是个好信号，说明 Anthropic 觉得 Rust 给的正确性保证还不够硬，得自己往上加。再看仓库里的规模，也不像 PPT。AnTT 那边号称把 Lean 的 Mathlib 几乎整个搬来当库，23 万条定理翻译加检查过。x86-model 那块，甚至能在形式化模型上跑 Linux、跑 GCC、跑 nginx、跑 Doom。

还有一条商业动机，我觉得比技术口水更有解释力。康奈尔的 abirich 一句话点破：如果 Claude 不用干等 Rust 编译器，它就能吐更多 token、写更多代码。编译器卡在那儿，对 Anthropic 不划算。

这话是不是阴谋论？我不敢替它定。但它把「为什么是一家做大模型的公司，去做一门带验证的语言」这条线接通了。README 自己也写了那句愿景：当 LLM 写大多数代码时，形式化验证是保证正确和安全的关键技术。

一个顺手的细节。他们给那套依赖类型理论和证明器起名 AnTT，ant 是蚂蚁，跟 Anthropic 的 ant 对上。这种命名上的小得意，反倒让我对「这是不是一次精心包装的发布」多留个心眼。

## 我怎么看

我不觉得 Rattle 是营销泡沫，也不觉得它是被冤枉的。它是一门真有技术含量的语言。把 LLM 写出来的代码逼进一个机器能判对错的框里，这方向在 AI 大量产码的当下是对的，比多数追热点的项目实在。

但它也是「已验证」这三个字最好的反面教材。modulovalue 那三个 bug 没推翻任何一条定理。它们推翻的是读者对「已验证」的想象。

验证能锁死「程序满足规范」。锁不死「规范满足意图」。Rattle 自己都把源码到 MIR 那段标成 trusted。一个诚实到把 trusted base 写进文档的项目，恰恰说明全链路端到端验证有多难做到。难到连做验证的人，自己都不敢在 README 里吹全验过。

至于 pjmlp 那派的蹭热度，和 saagarjha 那派的不敢保证，我不强行调和。我的判断就一句：方向对，规模真，但把「已验证」当通行证是误读，而这误读一半是它自己的标题给的暗示。要追这类东西，别停在 README 那句端到端正确性。直接翻到第 38 行那句前端编译是 trusted。那才是真话所在的地方。

那三个 bug 的来龙去脉，modulovalue 那篇写得比我还细；README 第 38 行那句 trusted 也在原地。所以你要较真的，是 Rattle 证没证全，还是它把哪一段悄悄留给了信任？答案都在仓库里，点进去比读我这篇快。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/rattle-anthropic-verified-parser-specification-gap-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

