---
title: "context-mode：把省 token 做成可复现工程，亮点是那个 99.4%，更值钱的是它没藏 77.2%"
description: "context-mode 用一个本地插件，把 coding agent 的工具输出挡在上下文之外，塞进 SQLite FTS5 再按需回捞。我把 700 行 README、bench 定义、安全章全读了，也 curl 了仓库和 npm。省字节是真，但 license 是 source-available 不是开源、Gateway 是另收订阅的托管服务，这两条得先摆平。"
author: "FreeAI Hub 站长"
category: "架构剖析"
pubDate: 2026-12-13
tags:
  - "context-mode"
  - "MCP"
  - "SQLite FTS5"
  - "coding agent"
  - "context window"
  - "ELv2"
featured: true
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/context-mode-agent-context-savings-sandbox-sqlite-license-gateway-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


<img src="https://img.freeaidog.com/images/blog/context-mode-architecture.webp" alt="context-mode 机制与边界" />

一个 coding agent，读个大文件、跑条命令，几百 KB 的输出就这么全灌进上下文窗口，而你还得为这堆东西按 token 掏钱。这事你不烦？context-mode 干的，是把这步截下来。工具照跑，可全量输出进你机器上的一份 SQLite 索引。agent 只拿它开口要的那一小段。

38078 颗星。112 万下载。2026-02-23 建仓。README 自报的数。我 curl 了仓库页和 npm registry。最新版 2.2.17，最后一次 publish 就在昨天。这数字不是刷子，是真有人天天在用。可天天有人用，就等于你闭着眼能上？

但我先把两条底线摆出来，免得这篇读成一个白嫖教程。第一，license 是 ELv2。README 自己叫 source-available。源码在 GitHub 摊开着，可它不是 OSI 那种标准开源。第二，插件本地免费归免费，可旁边挂着一个 Context Mode Gateway，那是单独要账号、单独订阅的托管服务。这两条混不得，我后面分开说。

## 它到底怎么把输出截走的

你以为它靠一句提示词劝 agent 少读点？太软了。它做得更硬：一个 PreToolUse hook 在工具还没真跑起来之前，就把调用截下来。README 的 how it works 把链路写得挺细。

装的时候，每个 agent 自己的安装命令会把 MCP server、hook 和几个 skill 塞进它的配置目录。Claude Code 就两行：

```sh
claude plugin marketplace add mksglu/context-mode
claude plugin install context-mode@context-mode
```

每次工具调用前，一个 PreToolUse hook 先按固定顺序过一遍。用户自己的 deny list。WebFetch、curl 和 wget。内联 HTTP、build 命令。超过 OUTPUT_CAP 那 16384 字节的整文件 Read。还有 cat、tail 这类把单文件整个吐出来的 shell。命中了，hook 就把调用拦下，回一段话，指名 agent 该改用哪个 ctx 开头的调用。比如 ctx_execute。

被拦下的活儿，由 MCP server 在本地 sandbox 里跑，全部输出进 SQLite 的 FTS5 索引。agent 之后要哪段，再用 ctx_search 去捞。可输出没进上下文，那 agent 怎么知道自己刚丢过什么？会话被压缩之后，回来的不是一个巨大的 transcript，是一块最多 2048 字节的状态。一共九个工具。真正干活的是 ctx_execute、ctx_batch、ctx_index、ctx_search、ctx_resume，这几个你会天天碰。剩下四个偏运维——ctx_stats、ctx_doctor、ctx_upgrade、ctx_purge，其中 ctx_doctor 装完跑一遍就够。

跑起来是这样。你正常让 agent 读大文件。读到一半被 hook 顶回来，改调 ctx_execute。代码在 sandbox 里跑完，只有打印那点进上下文。装完之后 `context-mode doctor` 会一项项打 PASS 或修复命令。装完就真一点不联网了？这话得打个折，下一节说。前置要 Node 24.15.0 以上。Windows 还得装 Git for Windows——shell 工具走 Git Bash，doctor 会帮你查这个。

## 数字是它自报的，且它没藏那个难看的

真正让这项目立住的，是它给每个头条数都定了口径。不是甩一句「省 99%」就完事。

它把规则写死在 README 里。只算 raw 输出 10KB 以上的行。每行取 5 次的中位数。用 ctx_bytes 对 raw_bytes 量。1KB 按 1024 字节算。36 个这样的行，分成六类，中位数是把 99.4% 的输出字节挡在上下文外。bench 跑在 2.0.0-next.23、macOS arm64、2026-11-01。它还给了能自己复算的结果文件链接。

六类里，Sandbox 99.5%。Hook redirect 99.8%。Session total 98.8%。可有一类扎眼——Retrieval，也就是 ctx_search 回捞，只有 77.2%。为什么偏把这块短板列出来？它自己给了原因：搜索的回复本来就得带上命中的原文，省不到 99% 那么狠。

这个 77.2% 比那五个 98 分以上更让我信它。真跑过的人知道，一旦开始报「每个指标都 99%」，多半有水分。把一个类别的短板明晃晃列在表里，是工程诚实的样子。

还有个终端实拍。ctx_stats 报 82.5% kept out。注意这是全时段加本会话的口径，跟那个「≥10KB 行取中位」的 99.4% 不是一回事。前者把所有小输出也算进去了。一个 README 同时摆着 99.4% 和 82.5%，是因为它们量的不是一回事。这种口径差异，你敢直接抄进自己的评测？这细枝末节，比单独一个漂亮的数有用。

## 最见功力的是安全那一章，可 Gateway 是另一码事

它说插件 zero telemetry、装完离线能用。这句我信，因为它把「到底发了几次网络请求」列成了表，还一条条贴了源码文件。一共四类。你让 agent 用 ctx_index 抓 URL 时的一次抓取。你跑 doctor 时读一次 npm 的 dist-tags，拿 git ls-remote 兜底。你 upgrade 时跑的 npm i -g，或者报 bug 时的 gh issue create。剩下那类，是你自己那条安装命令。

更狠的是那条 D-PRIVACY-NET-1 守卫测试。它扫源码里的 HTTP client、socket、DNS 查询、git 网络调用、gh 和 npm 的 spawn。谁新塞一个联网点进去，测试就把它揪出来。为的就是让那张表一直为真。就这点事。可有多少工具肯这么较真？把「我不乱联网」这句话，变成一条会挂 CI 的测试。这比写一百行隐私承诺都硬。你手上那套工具，有几个敢这么写？

那个 URL 抓取还做了 SSRF 防护。README 写它会拦掉 private 和 link-local 地址。对主机名解析出的每个地址先查，连已查过的地址，每次 redirect 再查一遍。ctx_purge 能按 session、source 或 project 把索引数据删掉。这些都是能翻到具体 ts 文件的，不是口号。

但 Gateway 完全是另一条路，别和上面混。它是独立的 hosted 服务，自己一套账号和订阅。插件只管 tool output，只管你这台机器，它自己就够用。Gateway 管的是整个对话、每个请求、跨 session 跨 agent，一共 11 项功能。关键那句在文档里写着——一旦开了 Gateway，你的请求会经过它的服务器。插件那份数据还留在本地，可流量路径变了。本地和托管，这条线你分得清吗？分清就行。它给的那些「省了多少钱」的界面截图，也是作者自己账号 30 天的数，让你当一个人的用量看。

## 该不该上，我给个态度

先分清楚你到底要哪个。一个项目、一台机器，就想别每次跑命令都把上下文撑爆。那用 plugin。本地、免费、zero telemetry，装完离线能跑。`context-mode doctor` 自己体检，ctx_stats 告诉你真实挡掉多少。这条我读下来挑不出虚的。

冲着「跨会话、多台机、团队账单」去，那是 Gateway，它是订阅，请求走它服务器——想要绝对私有就别开它，或者先把这条边界认了再上。

license 这块得单拎出来。ELv2 是 source-available。README 也说个人和公司都免费用。可这跟 MIT 那种随便改、随便商用，不是一回事。你真要 fork 它、二开、塞进自家产品，先去读那条 license。别拿「开源」两个字想当然。

但有一件事，你得自己拿捏：它省的是上下文的字节和 token 的钱，没让 agent 更聪明。省字节是真省。代价呢？工具输出被挡在外面，模型只看得见它主动搜回来的那一段，看不到其余。它不记得你压掉的东西，除非再去 ctx_search。读一堆文件、跑一堆命令、结果全堆进窗口把模型淹死——这类活，它实在。要模型通览全量再下判断的活，回捞够不够，你自己想清楚。

真要上手，先照这几样核。先只装本地 plugin，跑一段真实工作，看 ctx_stats 那个 kept-out 到底多少、有没有该看的没搜回来。别急着开 Gateway 订阅。想长期依赖，就去 README 给的那个 bench 文件按它口径自己复算一遍 77.2% 那档。ELv2 的商用条款，读一遍 LICENSE 再决定要不要动它的码。这几件，README 答两件，剩下的看你的活。你那套 agent 的上下文，真被这些输出撑爆过吗？

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/context-mode-agent-context-savings-sandbox-sqlite-license-gateway-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

