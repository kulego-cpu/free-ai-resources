---
title: "ai-wrapped: hand your whole year of AI usage to a local agent for cards — the read-only part is real, but rendering sends data out"
description: "Z40's 2026 year-in-review scans the logs Claude Code, Cursor, Codex and Gemini CLI left on your machine, lets a local agent tally them, and renders a set of cards. I read its 125-line skill.md, pulled the 14,229-line plain-text run.js, and checked the author's own privacy claims. What is genuinely scrubbed, and which step actually touches the cloud — broken down here."
author: "Admin"
category: "架构剖析"
pubDate: 2026-12-15
tags:
  - "AI usage stats"
  - "MCP"
  - "local-first"
  - "coding agent"
  - "data boundary"
  - "Z40"
featured: true
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/ai-wrapped-local-agent-usage-year-in-review-data-boundary-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


<img src="https://img.freeaidog.com/images/blog/ai-wrapped-architecture.webp" alt="ai-wrapped data flow and the local read-only boundary" />

Year's end, and there's a timely little thing called ai-wrapped. It digs out the local logs left by every AI tool on your machine. Claude Code, Cursor, Codex, Antigravity, Gemini CLI, Ollama, LM Studio — all in scope. It assembles them into a "how you and AI spent the year" card set. No login, rendered in the browser.

What actually is it? Plainly: it is not an open-source project you can clone from GitHub. I ran a repo search and found nothing for z40 ai-wrapped or z40 wrapped. The shape is this — a hosted page at `ai-wrapped.z40.io`, plus a CLI script `cli/run.js` you can curl straight down and run.

Two ways to run it. One mounts it as an MCP server and lets your agent drive:

```bash
claude mcp add z40-ai-wrapped -- sh -c 'f=$(mktemp) && curl -fsSL https://ai-wrapped.z40.io/cli/run.js -o "$f" && exec node "$f" --mcp'
```

If you'd rather not touch global config, go the CLI route:

```bash
curl -fsSL https://ai-wrapped.z40.io/cli/run.js | node - --open
```

I curled that run.js. 566 KB, 14,229 lines. It opens with `'use strict'`, then a line reading Self-contained, unobfuscated, zero-install runner. Not minified, not obfuscated. Credit where due: it doesn't make you pipe blind into node. It hands you a script you can download, audit, and only then run. skill.md also states audit-first, MCP optional, and `claude mcp remove` anytime. More honest than the kind of toy that phones home quietly.

## The card step sends data out

The thing worth prying apart is that "local-first, read-only" claim — how far it really holds.

First, what it genuinely keeps. The iron rules at the top of skill.md are concrete. It must never read `.env`, `auth.json`, `oauth_creds.json`, or any credential/secret file. It never collects, stores, or uploads raw chat prompts. I believe that part.

The scanning side emits aggregates only: how many tokens, which timestamps, which model families, and dependency names from `package.json` and `pyproject.toml`. The page also says it submits only anonymous aggregate metrics, for copy and trend baselines. Billing CSVs are parsed in-browser only. The author repeats the same boundary in his own V2EX post. So the conclusion "it doesn't grab your keys or move your actual conversations" holds.

But read-only on the machine doesn't mean nothing leaves the machine. To actually see those cards, the render step hands an anonymous aggregate payload to the hosted page. The author is blunt: only when generating cards on the web does it send a privacy-free anonymous aggregate, for the copy and the trend baseline. Watch the phrase "trend baseline" — to rank you against everyone else, your anonymous stats have to enter its server and merge with theirs. Is that data going out the door? Arguably yes.

One more design point. skill.md lays down an Anti-Cloning rule: the agent must never draw the cards or generate HTML/SVG itself; the data must be handed off to the official page for rendering. On the surface that stops forgery and stops each agent drawing a mess. It also welds shut one thing — you cannot produce this year-in-review purely locally. To get those four cards, you come back to z40's domain. Anti-forgery is the stated reason; locking render and traffic onto their own page is the effect. I'll take the anti-forgery at face value, but I won't wash out that second layer for them.

## It really did the engineering, and there's a fun recursion

Setting the boundary aside, the scan is thorough. Counting against skill.md, the log sources it touches are Claude Code, Codex, OpenCode, Antigravity, Cursor Local, Gemini CLI, AI Studio, Pi — plus Hermes' state.db, OpenClaw's sessions jsonl, and GitHub Copilot CLI's session-store.db.

Not just logs. It reads your local `.git` commit authors and trailers to recognize traces of cloud agents like Devin, Codex Cloud, Jules, Cursor Background, and it scans git branch prefixes. For more reach there's `gh search prs` — though it stresses this stores anonymous counts only, with no repo names, PR titles, or diffs. That restraint is more careful than most things calling themselves "local stats".

After the scan it drops four files in `~/z40-ai-wrapped/`. A full reopenable link. An anonymous JSON. A Markdown year report you can toss into Obsidian. And a private recovery file at mode 0600 holding the reportId and sync code. Cross-device, cross-year accumulation runs on these.

The best part is the author's own confession. He says he's been writing the tool itself with Gemini since late November, burning a lot of tokens — and when he ran his own year report, Gemini hit 42% and Antigravity 39%, topping the chart. In measuring his yearly usage he accidentally ranked himself with a recursive self-rescue. He also surfaced 137 late nights, the latest at 04:59, and a window left uncleaned for 41 days. That self-own reads truer than any marketing point — and it proves the scan really does reach into your actual usage.

## Run it or not — the honest ledger

Know the positioning first. This is z40's hosted product, not something you can fork and self-host. Using it trades "scan locally, upload an anonymous aggregate only" for rendering on their domain. It carries a membership tier too: skill.md has the agent infer whether you're free, Pro, Max, or pay-as-you-go API. So the year-in-review is both a user tool and a funnel onto z40's product line. With those two facts on the table, can we really call it neutral statistics?

Here's the ledger. If you can stomach handing a chat-text-free anonymous usage figure to a cloud service to render, its scrubbing is finer than most peers', the script is downloadable to audit, and one year-end tally is worth it. What if you need zero data leaving? Then the mandatory card upload alone is a dealbreaker — go find a fully local renderer, and give up those cards and the trend baseline.

One more thing I owe you. I curled skill.md, the site, and run.js; I confirmed 14,229 lines of plain text, no GitHub repo, and the author's stated boundary. But I did not actually run that run.js, did not generate my own year report, and did not audit all fourteen thousand lines. The scrubbing logic is relayed from its iron rules, not a conclusion I reached after verifying the code. Keep that straight.

If you do run it, order matters. Don't pipe blind. Download the script first, scan what paths it reads and where it sends, audit, then run.

```bash
curl -fsSL https://ai-wrapped.z40.io/cli/run.js -o /tmp/z40.js
node /tmp/z40.js --open
```

Stripped down, it just gathers the AI footprints scattered across a pile of tools — the ones nobody ever rereads — into a set of shareable cards. Whether that convenience is worth trading for anonymous stats going to the cloud, only you can weigh. It lays the script open so you can audit before running; that beats a heap of toys that quietly connect. That's the ceiling of its credit, though — don't over-praise. As for whether those 14,229 lines are clean, download and scan them; don't endorse the author's read-only claim on his word. After auditing, if you still want those four cards, let the data make its trip; if you're not comfortable, don't use it. Run it or not — that call is yours, and I won't make it for you.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/ai-wrapped-local-agent-usage-year-in-review-data-boundary-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

