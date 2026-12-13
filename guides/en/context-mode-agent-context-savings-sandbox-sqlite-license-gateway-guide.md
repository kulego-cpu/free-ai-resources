---
title: "context-mode: token saving built as reproducible engineering — the 99.4% is the hook, the 77.2% it did not hide is the proof"
description: "context-mode uses a local plugin to keep a coding agent's tool output out of the context window, indexing it in SQLite FTS5 and pulling it back on demand. I read the full 700-line README, the bench definition and the security section, and curled the repo and npm. The byte-saving is real — but the license is ELv2 source-available, not OSI open, and the Gateway is a separate subscription. Sort those two out first."
author: "FreeAI Hub Admin"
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

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/context-mode-agent-context-savings-sandbox-sqlite-license-gateway-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


<img src="https://img.freeaidog.com/images/blog/context-mode-architecture.webp" alt="context-mode mechanism and boundaries" />

A coding agent reads one big file, runs one command, and hundreds of KB of output get dumped straight into its context window — money you pay for by the token. Doesn't that bug you? context-mode cuts that step. The tool still runs, but the whole output goes into a SQLite index on your machine, and the agent only gets the slice it asks for.

38078 stars. 1.12 million npm downloads. Created 2026-02-23. Numbers its README reports. I curled the repo page and the npm registry. Latest 2.2.17, last publish yesterday. That's not a farm of stars — real people use it daily. But does daily use mean you can adopt it blind?

Let me set two lines straight first, so this doesn't read as a mooch tutorial. First, the license is ELv2. README calls it source-available. The code is open on GitHub, but it is not OSI open-source. Second, the plugin being free and local is one thing; next to it sits Context Mode Gateway, a separate hosted service with its own account and subscription. Don't mix the two — I'll keep them apart below.

## How it actually intercepts the output

You think it whispers "please read fewer big files" into the prompt? Too soft. It does something harder: a PreToolUse hook cuts the call before the tool truly runs. The how-it-works section in the README lays the chain out in detail.

On install, each agent's own command drops the MCP server, the hooks and a few skills into its config folder. Claude Code is two lines:

```sh
claude plugin marketplace add mksglu/context-mode
claude plugin install context-mode@context-mode
```

Before each tool call, a PreToolUse hook walks a fixed order. The user's own deny list. WebFetch, curl and wget. Inline HTTP, build commands. A full-file Read past OUTPUT_CAP, those 16384 bytes. And shell like cat, tail that dump a whole file. On a match, the hook stops the call and replies with the exact ctx_ call to use instead. Say ctx_execute.

The stalled work runs in a local sandbox through the MCP server. Full output goes into a SQLite FTS5 index. The agent pulls what it needs later via ctx_search. But if the output never entered the context, how does the agent know what it just dropped? After compaction, what comes back is not a huge transcript but a state block of at most 2048 bytes. Nine tools in all. The ones that do the work: ctx_execute, ctx_batch, ctx_index, ctx_search, ctx_resume — you'll touch these daily. The other four lean ops: ctx_stats, ctx_doctor, ctx_upgrade, ctx_purge — of which ctx_doctor you run once after install.

It runs like this. You have the agent read a big file as usual. Halfway it gets pushed back by the hook, switches to ctx_execute. The code runs in the sandbox, and only what it prints enters context. Afterwards `context-mode doctor` prints PASS or a fix command, item by item. Once installed, does it truly stop touching the network? That claim needs a discount — the next section covers it. The prerequisite is Node 24.15.0 or later. On Windows, also Git for Windows — the shell tools run in Git Bash, and doctor checks it.

## The numbers are self-reported, and it kept the ugly one

What really makes this project stand is that it set a measuring rule for every headline number. It doesn't just throw out "saved 99%."

The rule, written down. Only rows with raw output over 10KB. Median of 5 runs per row. Measured with ctx_bytes against raw_bytes. 1KB counts as 1024 bytes. 36 such rows, six categories, a median of 99.4% of output bytes kept out of context. The bench ran on 2.0.0-next.23, macOS arm64, 2026-11-01. It even links a results file you can recompute yourself.

Across six categories, Sandbox 99.5%. Hook redirect 99.8%. Session total 98.8%. But one category stands out — Retrieval, that is ctx_search pulls, only 77.2%. Why list that weak spot? It gives the reason itself: a search reply has to carry the matched text back, so it can't save to 99%.

That 77.2% makes me trust it more than the five 98s. Anyone who's run things knows — once a report says "every metric is 99%," there's usually water in it. Listing one category's shortcoming right in the table is what engineering honesty looks like.

There's also a real terminal shot. ctx_stats reports 82.5% kept out. Note that's the all-time-plus-this-session lens, not the same as that "median over rows ≥10KB" 99.4%. The former counts all the small outputs too. Can you just copy such numbers into your own writeup?

## The security chapter is the best part — but Gateway is a different matter

It says the plugin is zero telemetry, works offline after install. I believe it, because it laid out exactly how many network calls it makes, each with its source file. Four kinds. One fetch when you have the agent grab a URL via ctx_index. One read of npm dist-tags when you run doctor, with git ls-remote as fallback. The npm i -g when you upgrade, or the gh issue create when you file a bug. The last kind is your own install command.

Harder still is the D-PRIVACY-NET-1 guard test. It scans the source for HTTP clients, sockets, DNS lookups, git network calls, gh and npm spawns. If someone adds a new network point, the test flags it. All so that table stays true. It's a small thing. How many tools bother? The URL fetch also does SSRF guarding. README says it blocks private and link-local addresses, checks each address a hostname resolves to, connects to the checked one, and checks again at each redirect. ctx_purge deletes indexed data by session, source or project. Local and hosted — can you tell the line apart? Just tell them apart.

Gateway is a whole different road, don't blend it in. It's a separate hosted service, its own account and subscription. The plugin only handles tool output, only on your machine, and is complete on its own. Gateway handles the whole conversation, every request, across sessions and agents, 11 features. The key line sits in the docs — with the Gateway on, your requests pass through its server. The plugin's own data stays local, but the traffic path changes. Those "how much money saved" screenshots are the author's own account over 30 days; read them as one person's usage.

## Should you run it, a stance

Sort out which one you actually want. One project, one machine, you just don't want every command flooding the context — that's the plugin. Local, free, zero telemetry, runs offline after install. `context-mode doctor` checks itself, ctx_stats tells you how much really got kept out. I couldn't find anything hollow here.

If you're after cross-session, multi-machine, team billing — that's the Gateway. It's a subscription, requests go through its server. Want absolute privacy, don't turn it on, or own that boundary before you do.

Then the license. ELv2 is source-available. README also says free for personal and company use. But that's not the same as MIT's modify-and-resell-as-you-please. If you really mean to fork it, secondarily develop it, fold it into your own product, read that license first. Don't take the word "open" for granted.

One thing you have to weigh yourself: it saves context bytes and token cost, it does not make the agent smarter. The saving is real. The cost? Tool output is kept out, so the model only sees the slice it ctx_searches back, not the rest. It forgets what got compacted unless it searches again. For jobs like "read a dozen files, run a batch of commands, and let the results flood the window until the model drowns" — it's genuinely good. For jobs that need the model to see everything then judge — whether pull-back is enough, you think that through.

If you're moving on it, check these. Install just the local plugin first, run some real work, and see what ctx_stats says the kept-out really is, and whether something you needed never got searched back. Don't rush the Gateway subscription. If you mean to depend on it long, take that bench file README links and recompute the 77.2% row by its own rule. As for ELv2's commercial terms, read the LICENSE before you touch its code. Of these, README answers two; the rest is on your work. Has your agent's context actually been flooded by output like this?

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/context-mode-agent-context-savings-sandbox-sqlite-license-gateway-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

