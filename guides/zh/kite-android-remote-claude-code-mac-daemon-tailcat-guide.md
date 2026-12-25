---
title: "Claude Code 只能盯在书桌那台 Mac 上跑？Kite 把它的对话和审批接到你的 Android 手机上"
description: "Kite 是 Android app 加一个跑在 Mac 上的小 daemon。daemon 用你已登录、已装好插件的 Claude Code 起会话，手机负责看流式输出、批工具审批，手机本身从不登录 Claude，走 Tailscale 的 Tailcat 打回 Mac，移动网络也不用开端口。MIT 开源、49 个提交、作者明确写了这是独立项目不是 Anthropic 出品。这篇拆清它到底怎么接、三步怎么装、auto mode 那把双刃剑到底危险在哪，以及作者自己列出的几个还没到位的地方。"
author: "小可"
category: "实战进阶"
pubDate: 2026-12-25
lang: zh
featured: true
tags: ["claude-code", "android", "tailscale", "remote-dev", "agent", "local-tooling"]
---

> 📌 **原创声明**：本文首发于 [FreeAI Dog 官方平台](https://freeaidog.com/zh/blog/kite-android-remote-claude-code-mac-daemon-tailcat-guide/)。如需体验 API 在线实时测速、可用性秒级雷达与端到端延迟监控，请访问主站：[https://freeaidog.com/zh/](https://freeaidog.com/zh/)。


# Claude Code 只能盯在书桌那台 Mac 上跑？Kite 把它的对话和审批接到你的 Android 手机上

Claude Code 好用。可它有个硬伤。

它把你拴在跑它的那台机器前。长任务一开，你要么守终端，要么回来再看。这两种憋屈你没少尝吧？

Kite 解的就是这一件。它在你 Mac 上跑一个小 daemon，用你已经登录、已经配好插件和 settings 的 Claude Code 起会话。手机看流式对话、批工具调用、答它的问题。手机不碰 Claude 登录，走 Tailscale 家的 Tailcat 打回 Mac。移动网络，也不开一个端口。

作者 zhan9san 写得很清楚：独立项目，MIT，不是 Anthropic 出品。它用的是你现成的 Claude Code 订阅，在人家条款之内，不钻空子。这种"把已登录的本机会话安全拉到手机盯"的路子，是不是比那些逆向 cookie 的野活干净太多？

<img src="https://img.freeaidog.com/images/blog/kite-android-remote-claude-code-mac-daemon-tailcat-guide.webp" alt="Kite 手机到本机链路" />

## 它到底怎么把你 Mac 变成后台

拆开就两头。

Mac 端是个 daemon，常驻跑 Claude Code，带你自己的配置、插件、登录态。手机端是个 Android app，把 daemon 输出流成对话。Claude 要调工具或提问，手机上弹一张审批卡。

链路走 Tailcat。Tailscale 这一系的老本行：没公网 IP，不用端口转发，自动加密。作者那句"Claude Code 在 Mac 上飞，手机攥着那根线"，挺贴。

## 三步装完，命令能照抄

前提是 Mac 已装且登录 Claude Code、有 Homebrew；手机 Android 8.0 以上。

Mac 端三条：

```sh
brew install zhan9san/tap/kite
brew services start kite
kite pair
```

`kite pair` 吐个二维码，附一条链接。手机端从 releases 下 `kite.apk` 装上，打开扫码。没装 Google Play 服务，就粘 `kite pair` 打出的那条链接。然后 New chat，挑个目录，让 Claude 干活。工具审批就在手机上点。

日常几条命令也齐，够不够盯住一台机器？

```sh
kite status      # daemon 在干嘛
kite logs        # 跟日志
brew upgrade kite && kite restart   # 升级
```

多台 Mac 就每台各 `kite pair`，手机顶部点机器名切。

想只让它碰一个目录？改这个配置里的 root。

```sh
# ~/Library/Application Support/Kite/config.json
{ "root": "~/code" }
# 改完
kite restart
```

不设 root，手机就能在你 home 下任意目录起会话。这一圈收不收，看你机器上放着什么，对吧？

## 最该盯的那处：auto mode 加远程访问

README 那条 WARNING，值得逐字读，作者写得一点不含糊。

Kite 是早期 beta。它本质是把 Mac 的远程访问权交了出去。谁手里拿着配好的手机，谁就能以你的身份在那台机器上跑命令。更要命的是，会话默认起在 Claude Code 的 auto 模式，很多工具调用根本不先问你、直接就跑。手机丢了，作者的补救是在 Mac 上敲 `kite devices` 看设备、`kite devices revoke <id>` 撤掉。

把这几句合起来读，账就出来了。

手机只是审批入口。可 auto 模式意味着真正执行的那一大截，可能压根没过你的手。手机一离手，配过的会话还能接着在你 Mac 上动。

所以我的判断很直白。别把 Kite 装在放着生产密钥、云凭证、SSH 私钥的机器上。root 圈死到一个小目录。手机本身设好锁屏，Kite 靠的就是屏幕锁，它没有自带的应用锁。这不算 Kite 的毛病，这是"给一个已经能跑 shell 的 agent 再加一条远程控制通道"的固有代价。你兜里那台手机，扛不扛得住这份信任？

## 作者自己也标了几个还没到位

作者没只挑好的说。README 里专门辟了一节，列它还没做到的事。

它没有推送通知。Claude 跑完了、还是在等你批，得你主动打开 app 才看得到。躺着等提醒，这条暂时不行。手机上切不了模型和模式。它不做独立应用锁。还有个坑，你在书桌敲 `claude --resume`，手机上起的会话可能不在列表里，作者把它挂在 issue 21。

没有通知这点挺劝退。Claude 跑完了、还是在等你批，它不会主动喊你，你只能一次次点开 app 看。出门盯梢图的就是个提醒，这下又全落回自己身上了，不是吗？

## 到底谁该把它装上

该不该上，我分开说。

该装的人：你已经有 Claude Code 订阅，习惯让它在 Mac 上跑长任务，又老得离开工位还想盯着下一步要不要批。手机当遥控器、Mac 当主机，Kite 给的就是这套分工。配置不重，三条命令起。

先别上的人：只有 Windows 或 Linux 的，它目前只支持 Mac。手上没 Claude Code 订阅的，它不给你额度，只是搬你已经有的登录。非要拿生产机去试的，前面 auto 模式那点风险你得先认下。

真要上，我建议这么走。

先找一台不含敏感凭证的 Mac。brew 装上，`kite pair` 到备用机，root 死死圈到一个练手目录。确认审批流、`kite status`、`kite logs` 都顺，再谈日常。手机务必设锁屏，顺手记牢 `kite devices revoke`，哪天丢了知道怎么一刀切断。

总的看，Kite 没去啃什么硬骨头。它补的是个小缺口。你已经登录的 Claude Code，就差一条通到手机、又不用自己折腾端口和内网的路。daemon 加 Tailcat 把它铺上了。命令公开，做不到哪也写进 README。一个 49 提交的独立项目，肯这样交个底。你手上正好装着 Claude Code、又被守终端烦够了，一条 brew 命令的成本很低。先在测试机上验，跑顺了再谈日常。你想先让它替你盯住的，是哪台机器？

仓库、Tailcat、V2EX 原帖分别在 `github.com/zhan9san/kite`、`github.com/tailscale/tailcat`、`v2ex.com/t/1267634`，都可回查。

---

> 💡 **原文首发与实时探活**：
> - 本文首发于 [FreeAI Dog 官网博客](https://freeaidog.com/zh/blog/kite-android-remote-claude-code-mac-daemon-tailcat-guide/)
> - 更多免费 API 端点实时探活与端到端延迟测速，欢迎访问 [FreeAI Dog 可用性雷达](https://freeaidog.com/zh/radar/)

