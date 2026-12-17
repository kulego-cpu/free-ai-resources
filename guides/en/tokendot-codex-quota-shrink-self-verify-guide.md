---
title: "TokenDot: stop counting total tokens — pull out what 1% of quota buys and check for yourself if Codex shrank"
description: "On V2EX someone kept feeling Codex limits were drying up, and finally quantified it with an open-source desktop tool he built, TokenDot — by model, by week, measuring how many tokens each 1% of the weekly quota actually returns. I read the original post and TokenDot's GitHub README, unpacked which folders it reads, how it compares to ccusage and CodexBar, and the blind spots you have to know. Where the method is sharp, and where it can mislead you — worked out here."
author: "Admin"
category: "实操测评"
pubDate: 2026-12-17
tags:
  - "Codex"
  - "Claude Code"
  - "token accounting"
  - "quota"
  - "TokenDot"
  - "open source"
featured: true
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/tokendot-codex-quota-shrink-self-verify-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


<img src="https://img.freeaidog.com/images/blog/tokendot-codex-quota-shrink-self-verify-guide.webp" alt="TokenDot turning 1% of weekly quota into a token yield comparison" />

You're on a $200 Codex or Claude Code plan and the quota keeps feeling like it runs dry. Plenty of people have that feeling; almost nobody can spell it out. The bill gives you one total token count — it can't say whether the month got quietly downgraded, and it can't tell you which model stretches the same money further. A V2EX user under the name luckyning got stuck on this. So he came up with a method: work out how many tokens each 1% of the weekly quota actually returns, and compare by model, week over week. He also open-sourced the desktop tool he built for it, called TokenDot.

Let me put my own boundary up front. I read his post from the 17th and went through the README at `github.com/710leo/tokendot` line by line. But I did not install TokenDot and did not produce my own quota numbers. The 6.3-last-longer-than-6.2, worse-than-Claude-Code claims below are all luckyning's own posts; I haven't verified them. I unpack the method, I don't vouch. Treat even this writeup as second-hand.

## Why the total doesn't tell you much

The intuitive move is to watch the total. But that one number gets stirred by three moving parts. Whether you opened more projects this month, how long each prompt's context runs, whether you left a couple of runaway subagents spinning. Use more, and tokens drain faster. In there you can't tell — did I work harder, or did the plan hand me less?

TokenDot flips the denominator. It measures how many tokens you actually get per 1% of the weekly quota burned. Quota as the ruler, tokens as the reading, week against week. Last cycle 1% bought 30K tokens, this cycle the same 1% only buys 20K, usage barely moved. That isn't something a "busy lately" can explain away.

Strip it down, it turns absolute usage into a quota yield. A fuzzy "runs out fast" lands on a concrete number you can compare sideways and track over time. That step is worth it — it forces a folk-mystery into arithmetic.

## What TokenDot actually pulls in

The README says it's an Apache-2.0 desktop app, on macOS, Windows 10+ and Linux AppImage. It reads the session files each agent already drops on your machine. Codex is `~/.codex/sessions/`, Claude Code is `~/.claude/projects/` — those two I see across other tools too. The rest I read with a skeptical eye. Kimi Code, OpenCode, DeepSeek Harness, and one called Antigravity, whose path sits at `~/.gemini/antigravity-cli/conversations/`. An unfamiliar name paired with a path that precise — why would I vouch for it unseen? `ls` it yourself before trusting. Six agents total; if you moved a folder, point it back with the matching env var. Miss one and its column just shows blank. Bug, or is that by design?

It breaks the stats into layers. Usage splits token flow by agent, model, project and origin — hand-typed, script, subagent — then converts to an estimated cost at API prices. It keeps its own history so the curves survive the agents rolling their own session files away. Speed logs turn time, request time and time-to-first-token as P50 and P90. Quality flags interrupted turns, API errors and tool failures, each linked back to the session. Plan limits watch the 5-hour and weekly caps and ping you when Codex or Gemini announce a global reset — though a reset cuts the cycle's comparison off mid-way.

luckyning's posted conclusion is a few lines. 6.3 Astra is a bit tighter than 6.2 Sol, yet stretches much further than 6.2 Astra, and overall still loses to Claude Code — he's on $200 plans for both Codex and Claude Code. One person, one machine, one cycle window. I take it as a sample that the method runs, not a leaderboard.

The README lines up ccusage and CodexBar on its own, sparing me the "found a gem" act. ccusage is a CLI, claims about twenty coding agents, outputs tokens and cost by day, week and month, and can emit JSON. CodexBar is a menu-bar app spread across roughly a hundred providers, but mostly just reports limits and reset times. TokenDot wires up only six agents, yet one session surfaces usage, cost, speed, errors and limits — it's betting on digging deeper per agent, not going wider. I haven't installed the broader two. But even if I did, would I switch tools just for a "what does 1% buy" angle?

```bash
# Linux via AppImage, macOS drop the .dmg, Windows run the installer
# data all read from local session files; set a var if you moved a dir
export CODEX_HOME="$HOME/.codex"
```

## The blind spots you can't route around

A clever method still has hard edges.

It only sees this one machine, and that's the trap. The author admits it in the post — any usage from other machines or the web isn't counted, so the local number comes out low. If you run local and cloud mixed, that "1% buys how much" chart is skewed, and skewed in a way you won't notice. Until that's solved, don't treat it as audit-grade evidence.

Don't read the cost column as a real bill either. It prices at API rates while you pay a flat plan, so the two not matching is normal — but how big a gap is "normal"? The README doesn't say. What it gives is "these tokens would cost this much via API", fine for side-by-side comparison, useless for an expense report.

After install a column may sit empty until you go enable it. Claude Code needs a setup step before its limit shows, and Kimi's quota toggle is off by default. That kind of small hurdle hides in a README corner — would you think to dig for it? Out of the box, not everything has numbers.

On privacy I'll hand it a point. The README's Your data says the database stores only numbers — token counts, cost, durations, error types, plus the session title, working directory and file path so you can trace back. It doesn't copy prompts or replies into the store. When you open a session it reads from the agent's own file to show you, masks anything that looks like a secret, and keeps nothing. The one opening is if you turn on model analysis: then reviews and reports quote short prompt snippets as evidence, up to 120 characters each, reviews deleted after 14 days, reports cleared by retention. Off by default, and deletable — whether to enable it is your call.

## Who it's for, and who shouldn't count on it

It's for people running these coding agents every day, all sitting on subscription plans, who are tired of "total tokens" being too blunt. If you want to know where the quota went, whether this cycle got quietly cut, and which of your models stretches further, it gives you at least one comparable number. But if what you need is a bill to expense, or your usage spans several machines and the web, its denominator is wrong — don't bother.

To actually try it, point it at the session folders first, don't skip the Claude Code setup step, then let it quietly record a full weekly cycle — one limit-window to compare against the next. Keep it on a single machine for the cleanest read, so the local-only gap doesn't bite you.

How much tighter 6.3 Astra really is than 6.2 Sol, whether your Claude Code holds up — I have no numbers. That's luckyning's, from one person on one machine. TokenDot is open source, installable, and reads your own session files; the rest of the math only counts once it comes off your machine. So who has more ground to stand on — the one staring at totals, or the one watching a 1% yield, when they argue about whether the quota shrank?

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/tokendot-codex-quota-shrink-self-verify-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

