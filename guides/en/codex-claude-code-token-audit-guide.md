---
title: "Burned Through a Weekly Codex & Claude Code Quota in One Day: Local Log Audit Reveals 12.7B Tokens in 7 Days"
description: "Based on a developer audit shared on V2EX and Reddit, breaking down 12.7 billion tokens consumed in 7 days across Codex and Claude Code. Clarifying the gap between 1.34GB disk logs and 193K per-turn averages, plus how to run the read-only agent-token-audit script."
pubDate: 2026-12-03
author: "Xiaoke · FreeAI Dog Core Team"
category: "Engineering"
tags: ["Codex", "ClaudeCode", "TokenAudit", "ContextBloat", "CostControl", "Engineering"]
featured: true
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/codex-claude-code-token-audit-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


# Burned Through a Weekly Codex & Claude Code Quota in One Day: Local Log Audit Reveals 12.7B Tokens in 7 Days

When a weekly quota vanishes in a single day, the first instinct is to blame the provider for silently tightening limits.

Two days ago on V2EX, a thread cross-posted from Reddit's `r/codex` caught my eye. A developer running Codex, Claude Code, and local models hit their 20x weekly cap in one day on December 1. Instead of complaining, they wrote a Python script to scan the past 7 days of local Session, Automation, and Memory logs.

The total came back at `12.7 billion tokens` on a single machine in 7 days.

---

## 1. Breaking Down 12.7B Tokens: Do Not Let the Mean Fool You

The script split the 7-day log across both clients. Codex burned `8.97 billion tokens`, or `70.6%` of the total, averaging `193K` tokens per turn. Claude Code burned `3.73 billion tokens`, or `29.4%`, averaging `270K` tokens per turn.

At first glance, `193K` and `270K` make it look like every turn is that heavy. It is not.

Short sessions only eat tens of thousands of tokens. What drags the average up is a handful of long-running sessions left open for dozens of turns, pushing right up against the window limit on every call. Leave one automated session like that running in the background, and it will eat most of your weekly quota. How often should you force a fresh session? That depends on your repo size, and there is no single rule.

So stop staring at the mean. Go check the longest session in your local logs.

---

## 2. Four Culprits in the Logs: Disk Size Is Not Injected Tokens

Start with disk usage. One long-lived session file grew to `1.34GB`.

I misread that number at first too, assuming every request re-read `1.34GB`. That would error out immediately. That `1.34GB` is the append-only log on disk; what actually enters the prompt is the truncated or summarized tail. The catch is that naive truncation often drags stale history back into the active window.

The shared Markdown task board hit `5.1MB` of plain text. Injecting all of that raw would exceed a million tokens per turn and contradict the `193K` average. The client likely chunks it by heading, though loose chunking rules still pull in entire sections unnecessarily.

Automation Memory accumulated `3MB` and gets injected on startup. Most of it is expired to-do items. Why not prune by timestamp?

Finally, tool output: over `250MB` in 48 hours. Unfiltered `npm install` progress bars, multi-thousand-line test failure traces, and full `git log` dumps went straight into the conversation stream.

Put simply, it is append-only with no exit. Nobody is closing sessions, and nobody is pruning memory.

---

## 3. Scan Your Own Machine With `agent-token-audit`

The author open-sourced the script as `agent-token-audit` at `https://github.com/arkheiaai/agent-token-audit`.

According to the repo, it is strictly read-only with zero network calls, scanning local Codex and Claude Code log directories. Before running it, I always check the path-reading code to confirm nothing leaves the machine:

```bash
git clone https://github.com/arkheiaai/agent-token-audit.git
cd agent-token-audit
python3 -m pip install -r requirements.txt
python3 audit.py --days 7
```

If your quota has been disappearing faster than expected, run this on your local sessions. You will probably find a few hundred-megabyte zombie logs sitting there.

---

## 4. Practical Fixes From the V2EX Thread

The replies under the V2EX post were even more useful than the headline number.

User `gybin02` runs headless CLI on a Mac mini with a strict rule: one new session per small feature, passing only file paths for task docs and rules instead of pasting contents. Context stays on disk, never inside the session.

User `setsuryou` separates long-term memory from the active task. Whenever the task shifts or the model starts looping, start a new session with a tiny brief: current goal, what not to touch, and relevant files. Keep only active items on the task board and archive finished ones so `5MB` of history never tags along.

In the same thread, `lemoncoconut` lowered Opus `autocompact` to `300K`, while `dygod018` noted triggering compaction around `400K` on a `1M` window works better. Which threshold saves more quota? I have not run enough samples to say. It likely comes down to how big your source files are.

My own habit now is simple: once a session file passes a few dozen megabytes, `/clear`. Once tool output floods the screen, restart the terminal. Quota is real money, and there is no reason to spend it feeding stale history.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/codex-claude-code-token-audit-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

