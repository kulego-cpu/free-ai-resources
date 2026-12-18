---
title: "OpenCode 把 Electron 换成自研 Rune，账本却得倒着算：100× 变 14.6×、40MB 变 255MB"
description: "OpenCode v2.6.0 宣布抛弃 Electron、桌面端改成自研的 Rune，标题挂着最高 100 倍更快、低至 40MB 内存、启动零 Chromium。我读了那条 923 分、539 条评论的帖子，又逐字翻了官方 changelog。几个漂亮数字被评论区一条条扒开：100 倍找不到依据、40MB 有人实测 255MB、零 Chromium 之外还要后台下个上百兆的浏览器引擎，缺几条指令集的旧机器干脆装不上。"
author: "FreeAI Hub 站长"
pubDate: 2026-12-18
category: 架构剖析
tags: ["opencode", "rune", "electron", "memory", "native-desktop"]
lang: zh
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/opencode-rune-electron-native-desktop-100x-memory-reality-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


## 先把那组数字摆出来

12 月 17 号，OpenCode 发了 v2.6.0。标题很响：Goodbye Electron。桌面端从 Electron 换成了他们自研的 Rune。Rune 用 Rust 写。挂出来的卖点一长串——最高快 100 倍，Windows 任务管理器里低至 40MB CPU、90MB GPU，安装包小最多 40%，启动零 Chromium。

凡带「最高」「低至」的，都是官方 changelog 自己的措辞。v2.6.0 我到现在没装过，手头这台是 Mac，下面每个数都是从那条 923 分、539 条评论的帖子里、或者 changelog 原文里抄来的。

有意思的地方就在这。评论区的实测，跟标题那组数对不上。差得还不小。

<img src="https://img.freeaidog.com/images/blog/opencode-rune-electron-native-desktop-100x-memory-reality-guide.webp" alt="OpenCode v2.6.0 四个标题数字倒查——100×到14.6×、40MB到255MB、零Chromium到后台百兆引擎、native到自绘控件" />

先留个问题：Rune 到底是什么？帖子里 udbhavs 也这么问。是 TypeScript 换成 Rust，还是像 Bun 那样另造一个 runtime？没人给出一句利索的答案。能确认的是它有独立仓库 github.com/anomalyco/rune。sieve 说 anomaly 连自家语言都在造。Humans 更冲，直说这套是他们两月一发的营销噱头。一家做编码 agent 工具的公司，顺手把框架重写了、还捎带造了一门自己的语言——这么大一摊全自研，图的是真快，还是别的？就冲这个，「快 100 倍」你也该先放一放再看。

## 100 倍那条，有人真去翻证据了

标题写 up to 100×。seizethecheese 没放过这个数，他专门跑去翻证据、把能查到的最硬一条原样贴了出来。

那是一份 Windows 热启动、Electron 对比 Rune 的数据。首帧 556ms 到 38.1ms，约 14.6 倍。可编辑、可输入那一档，另有一组提升。都不到一百。

公开能查到的最好数字是十几倍。而且只算启动那一下。100 倍这个标题数，没找到对应的实测。resonious 一句冷嘲点破了 up to 的用法：说是最高 100 倍嘛，那只要没到 100 倍，就都算准。

更要命的是瓶颈压根不在这。breuleux 讲得直白：真正卡的是模型在回话。UI 快这点，日常使用里被稀释得几乎感觉不到。faangguyindia 补了一刀：你一天开几次这个 harness？开一次，剩下全在等模型吐字。14.6 倍也好，100 倍也好，量的都是启动那几百毫秒。等你 LLM 的那几十秒，它一秒没省。这账，你细想就懂。

## 40MB 是怎么量出来的

内存那栏更得掰开。官方说低至 40MB CPU、90MB GPU。searealist 在自己机器上一看，启动 255MB。他猜一大块是渲染 UI 的 4K 图像缓冲。可他也说不清这 255 是常驻还是含了 GPU 映射，我也没机器替他核。不管哪种，这部分恰恰也是 Electron 那笔内存的来源。所以他撂下一句：这个 40MB 是有意误导。那省下来的几个 G，真落到你这台机器上了吗？

再往下一层，评论区一大串其实在说同一件事——省内存很多时候是记账口径的问题。adastra22 和 vlovich123 都提到，系统那套 webview 本来就常驻内存。Tauri 用它，算在自己头上就显轻。Electron 自带一份 Chromium，就算进了 app 的账。incrudible 干脆说，所谓省下几个 G 是假的，只是把开销挪到别的进程。这套争论 Tauri 出现那几年就打过。Rune 只是又把它端了上来。同一块内存，换个记账口径就能差出好几倍，那这个 40MB 到底是量给谁看的？

「启动零 Chromium」呢？这句官方 changelog 自己就留了缝。它写明：只要你启用浏览器功能，桌面端会在启动后不久，后台下一个约 134 到 186MB 的浏览器引擎。不随启动加载是一回事。你一旦要用浏览器，它照样得下。所谓 zero Chromium，说的是默认冷启动那一帧，不是这 app 真跟浏览器引擎绝缘。

还有个更隐蔽的措辞。dinkblam 连着两条指出：Rune 不碰操作系统原生控件，是自己画那一套窗口、按钮、菜单、文本框。既然是自己画，标题里那句 native desktop 就有点站不住。它更像「一个不用 Chromium 的自绘 UI」。不是传统意义上调系统控件的原生 app。

## 旧机器装不上这条，比性能实在

可翻到底你会发现，比 100 倍更该上心的，是那几个冷冰冰的前置条件——它们不会出现在标题里。changelog 的 breaking 段写得很清楚，我挑关键的抄给你。

桌面端要 macOS 13.0 以上。Windows 要 10 1803 以上。Linux 要 glibc 2.31 以上。更硬的一条：安装器会直接拒掉缺 SSE4.2 和 POPCNT 的 x64 CPU，还有缺 AVX 的 Intel Mac。你手头那台老 ThinkPad、那台还没退休的 Intel MacBook，可能压根装不上这版。

内嵌的 Web UI 门槛也高。它要支持 WebAssembly JSPI 的浏览器。Chrome 或 Edge 得 137 以上，Firefox 153，Safari 27。想 opencode serve 之后用浏览器连，太老的不行。就这么硬。

插件这块是断代的。旧的 Electron 和 SolidJS 时代的 GUI 插件，现在全得迁到 Psychoscript。导入路径从 `@opencode/plugin/gui` 换成 gui-experimental 那一套。老的 GET plugin/gui 接口也不再返回代码，只给本地路径。server 和 tui 两类入口还能跑。GUI 那批，自己改。

一条具体的 bug 我留着。有用户在 Windows 上遇到启动卡 35 秒、报 HTTP 500 连不上本地服务。翻了 issue，怀疑是杀软挡了 localhost。这种坑 changelog 不会写。可它才是你装完第一分钟会不会骂人的东西。这些门槛听着琐碎，筛掉的偏偏是还在用旧硬件的人，巧吗？

## 我怎么看

我不反对弃 Electron 这个方向。Slack、Spotify 这类一直是 Electron 应用里挂得最重的，几百兆随随便便，这事早该被吐槽。一堆人喊 Electron 该死。这声喊了有些年头了，怎么到 OpenCode 这儿才格外动人？内存这笔账重新被人算，slashtom 那句我认同：AI 把内存吃贵了，反而逼着大家重新在乎占用。

但落到 OpenCode 这版这几个数，我的读法是一句话。方向可以，数字别照单收。它标了 up to，你就得按 up to 打折看，这本该是常识。

100 倍是 up to，公开能查的最好也就十几倍、还只算启动那一下；40MB 这数跟系统 webview 的记账口径绑死，searealist 实机量到的是 255；至于零 Chromium，不碰浏览器功能那一帧确实不带引擎，可真要用它后台照样拖上百兆。要黑也是 changelog 和这些实测自己先黑的——40 是官方写的，255 是别人量的，两个数谁也说服不了谁。各说各话。

真要把它当抄作业的理由，我劝你先看两件具体的事。一是 Rune 这框架稳不稳。somewhatrandom9 和 gwerbin 都在帖里吐槽 OpenCode 半成品功能多。这版又塞进来一大堆 experimental flag，成熟度得另看。二是 jarjoura 提的无障碍倒退。自绘控件意味着屏幕阅读器那套系统能力它得自己重造。对靠 assistive tech 的人，这是实打实的降级。这不是小修小补能追回来的。

上面每个数我都标了出处，是 changelog 口径还是某个用户量的。你那台老机器在不在被拒的名单里、装上任务管理器又显示多少，与其问我，自己开一眼更快。这版到底值不值得你现在就去试？我到现在没个准主意。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/opencode-rune-electron-native-desktop-100x-memory-reality-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

