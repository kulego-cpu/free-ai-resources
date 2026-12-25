---
title: "Stuck babysitting Claude Code on your desk Mac? Kite wires its chat and approvals onto your Android phone"
description: "Kite is an Android app plus a small daemon on your Mac. The daemon runs Claude Code with your own sign-in, plugins and settings, while the phone streams the chat and answers tool approvals. The phone never signs into Claude, and it reaches the Mac over Tailcat from Tailscale, so mobile data works with no ports opened. MIT, 49 commits, and the author is upfront that it is an independent project, not Anthropic. This piece unpacks how it hooks up, the three-line setup, where auto mode cuts, and what the author admits is still missing."
author: "小可"
category: "实战进阶"
pubDate: 2026-12-25
lang: en
featured: true
tags: ["claude-code", "android", "tailscale", "remote-dev", "agent", "local-tooling"]
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/kite-android-remote-claude-code-mac-daemon-tailcat-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


# Stuck babysitting Claude Code on your desk Mac? Kite wires its chat and approvals onto your Android phone

Claude Code is great. It has one hard flaw.

It chains you to the machine running it. Start a long task and you either sit at the terminal or come back later to look.

Kite solves exactly that. It runs a small daemon on your Mac, driving Claude Code with your own already-signed-in, plugin-loaded setup. The phone shows the streaming chat, answers tool approvals, replies to its questions. The phone never touches the Claude login. It reaches the Mac over Tailcat, from Tailscale, so it works on mobile data with not one port opened.

The author zhan9san states it plainly: an independent project, MIT, not built by Anthropic. It rides your existing Claude Code subscription, inside Anthropic's terms, no loophole. Isn't that far cleaner than the cookie-reverse wild west?

## How it actually turns your Mac into the backend

Two ends, that is all.

On the Mac, a daemon keeps Claude Code running, with your own config, plugins and sign-in. On the phone, an Android app streams the daemon's output as chat. When Claude wants to call a tool or ask something, the phone shows you an approval card.

The link runs over Tailcat. The Tailscale family's bread and butter: no public IP, no port forwarding, automatic encryption. The author's line, Claude Code flies on the Mac while the phone holds the string, fits well.

## Three lines on the Mac, copy it straight

Prerequisites: Claude Code installed and signed in on the Mac, plus Homebrew; Android 8.0 or newer on the phone.

On the Mac:

```sh
brew install zhan9san/tap/kite
brew services start kite
kite pair
```

`kite pair` prints a QR code and a link. On the phone, grab `kite.apk` from releases, open it, and scan that code. No Google Play services, then paste the link `kite pair` prints. Then New chat, pick a folder, let Claude work, and tap approvals on the phone.

The daily commands are right there too.

```sh
kite status      # what the daemon is doing
kite logs        # follow its log
brew upgrade kite && kite restart   # update
```

Multiple Macs, run `kite pair` on each, then tap the Mac's name at the top of the phone to switch.

Want it locked to one directory? Set root in this config file.

```sh
# ~/Library/Application Support/Kite/config.json
{ "root": "~/code" }
# then
kite restart
```

Without root, the phone can start a session in any folder under your home. Whether to tighten that circle depends on what sits on the machine, right?

## The one thing to watch: auto mode meets remote access

That WARNING in the README is worth reading word for word, and the author left nothing out.

Kite is an early beta, and what it really hands over is remote access to your Mac. Whoever holds a paired phone can run commands on that machine as you. Worse, sessions start in Claude Code's auto mode, so many tool calls just run without asking first. Lose the phone, and the fix is on the Mac: run `kite devices`, then `kite devices revoke` on the id.

Read those together and the math is clear.

The phone is only the approval entry point. But auto mode means the bulk of what actually executes may never pass your hand. Once the phone leaves you, a paired session keeps acting on your Mac.

So my call is blunt. Do not install Kite on a box holding production keys, cloud credentials or SSH private keys. Nail root to one small folder. Set a screen lock, since Kite leans on it rather than shipping its own app lock. This is not a Kite defect. It is the built-in cost of adding a remote control channel to an agent that can already run a shell. Does the phone in your pocket deserve that trust?

## The author also lists what is not there yet

The README has a whole Not there yet section.

There are no push notifications. When Claude finishes, or waits on you, nothing pings; you open the app to check. Waiting for a nudge, that does not work yet. You cannot switch model or mode from the phone. There is no in-app lock. And one more, when you sit at the desk and run `claude --resume`, chats started on the phone may not show in the list; the author tracks it as issue 21.

No notifications is the one that stings for this use case. You built a remote control, yet the remote stays silent.

## So who should set it up

Who should: you already pay for Claude Code, you let it run long tasks on a Mac, and you keep wanting to leave the desk yet still catch the next approval. Phone as the remote, Mac as the host, that is the split Kite gives you. Setup is light, three commands.

Who should wait: you are on Windows or Linux only, Kite is Mac-only today. You have no Claude Code subscription, Kite hands you no free quota, it only moves your existing login around. You insist on exposing a production box, then weigh that auto-mode risk above first.

If you do try it, go this way.

Start on a Mac with no sensitive credentials. Install via brew, `kite pair` to a spare phone, nail root to one throwaway folder, confirm the approval flow and `kite status` and `kite logs` all run clean, then talk about daily use. Lock the phone, and memorize `kite devices revoke` so you can cut the link cold the day it goes missing.

All in, Kite chases no hard problem. It fills a small gap. Your already-signed-in Claude Code was missing just one path to your phone that skips the port and NAT fiddling. The daemon plus Tailcat lays that path. Commands open, shortfalls written in the README too. For a 49-commit independent project, laying its own gaps bare like that is rare. So how long have you been chained to that desk, and is one brew line not worth trying?

Repo `github.com/zhan9san/kite`, Tailcat `github.com/tailscale/tailcat`, V2EX thread `v2ex.com/t/1267634`, all re-checkable.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/kite-android-remote-claude-code-mac-daemon-tailcat-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

