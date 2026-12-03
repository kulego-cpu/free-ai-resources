---
title: "Codex 与 Claude Code 周额度一天耗光：本地日志审计出 7 天 127 亿 Token 的真实去向"
description: "基于 V2EX 与 Reddit 开发者实测排查案例，拆解 Codex 与 Claude Code 单机 7 天消耗 127 亿 Token 的本地日志审计数据。厘清 1.34GB 磁盘日志与 193K 单轮均值的口径差异，并给出开源只读审计脚本 agent-token-audit 的用法。"
pubDate: 2026-12-03
author: "小可 · FreeAI Dog 核心开发组"
category: "工程实战"
tags: ["Codex", "ClaudeCode", "Token审计", "上下文膨胀", "成本控制", "工程实战"]
featured: true
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/codex-claude-code-token-audit-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


# Codex 与 Claude Code 周额度一天耗光：本地日志审计出 7 天 127 亿 Token 的真实去向

周额度一天见底，第一反应往往是供应商暗改了配额。

前两天在 V2EX 看到一个排查帖，转自 Reddit 的 `r/codex` 板块。有位开发者同时跑 Codex、Claude Code 和本地模型。12 月 1 日，他发现自己的 20x 周额度一天就烧穿了。他没去论坛骂街，而是写了段 Python 脚本，把本机过去 7 天的 Session、Automation 和 Memory 日志全扫了一遍。

扫出来的数字很吓人。单台电脑 7 天累计消耗 `127 亿 Token`。

---

## 一、 127 亿 Token 拆开看：别被均值骗了

脚本把 7 天记录按客户端切成了两块。Codex 这边烧了 `89.7 亿 Token`，占总量的 `70.6%`，算下来单轮均值 `193K` Token。Claude Code 这边烧了 `37.3 亿 Token`，占 `29.4%`，单轮均值 `270K` Token。

`193K` 和 `270K` 这两个数，第一眼看过去像是每轮对话都这么肥。不是。

大量短会话其实只吃几万 Token。真正把均值整个拖上去的，是那几个跑了几十轮不重开的长会话。单轮直接干到接近窗口上限。只要你有一个这样的会话挂在后台跑自动化，一周额度就有一大半是它吃掉的。到底该多久强制重开一次会话？不同项目体量不一样，没法一刀切。

所以别盯着均值看，去翻你自己日志里最长的那个 Session。

---

## 二、 日志里揪出来的四个大头：磁盘体积和注入量是两码事

先看磁盘。一个开着没关过的 Session 文件，体积涨到了 `1.34GB`。

这个数我一开始也看岔了，以为每次请求都在重读这 `1.34GB`。真读早就报错了。它是累计追加的磁盘文件体积，实际被带进上下文的是截断、摘要之后的那一截。问题在于截断逻辑很粗糙，经常把老早之前的无关历史一起切进来。

项目里共享的 Markdown 任务板文件有 `5.1MB`，纯文本。全量注入的话单这一项就上百万 Token，跟前面 `193K` 的均值对不上。我猜客户端是按标题切块检索的，但切块规则没写细，经常把整节带进来。

Automation Memory 文件累计 `3MB`，启动即注入。里面有一大半是早就过期的待办，为什么不按时间戳淘汰？

最后是工具输出。48 小时内产生了超过 `250MB` 的大型工具输出：`npm install` 的进度条、失败测试吐出的几千行堆栈、`git log` 全量打印，几乎没做过滤就直接进对话流了。

说白了就一件事：只进不出。没人管会话什么时候该退出，也没人管 Memory 什么时候该清。

---

## 三、 用 `agent-token-audit` 自己扫一遍

作者把这套排查脚本开源了。仓库叫 `agent-token-audit`，地址在 `https://github.com/arkheiaai/agent-token-audit`。

按仓库说明，它是纯只读脚本，没有网络调用。它专门扫描本机 Codex 和 Claude Code 的历史日志目录。跑之前我习惯先看一眼源码里的路径读取逻辑，确认没有外发请求再执行：

```bash
git clone https://github.com/arkheiaai/agent-token-audit.git
cd agent-token-audit
python3 -m pip install -r requirements.txt
python3 audit.py --days 7
```

如果你最近也觉得额度掉得莫名其妙，建议拿它扫一下自己本机的 Session 体积。大概率能揪出几个几百兆的僵尸会话。

---

## 四、 V2EX 评论区里的几个止血土办法

原帖下面的几条回复，比单纯看百亿数字更实用。

用户 `gybin02` 在 Mac mini 上无头跑 CLI，规矩定得很死：一个小功能一个新会话，任务文档和规则文件只给路径，不塞内容。上下文留在文件系统里，会话本身从不攒。

另一位 `setsuryou` 提到要把长期记忆和当前任务拆开。任务一换或者模型开始绕圈子，立刻新开会话，只带一份极短的说明：当前目标、不要动的范围、相关文件列表。任务板也只保留正在做的几条，做完就归档，不让 `5MB` 的历史记录每轮陪跑。

评论区还有 `lemoncoconut` 把 Opus 的 `autocompact` 阈值手动调到了 `300K`，`dygod018` 则提到 `1M` 上下文下 `400K` 左右触发压缩更稳。这两个阈值哪个更省额度，我没跑够样本，不好下结论。多半还是得看你手头项目的单文件有多大吧？

我自己现在的习惯很简单：Session 文件过几十兆，`/clear`。工具输出连续刷屏，重开终端。额度是自己的钱，没必要拿去喂一段早就过期的历史。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/codex-claude-code-token-audit-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

