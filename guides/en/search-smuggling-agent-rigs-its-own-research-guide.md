---
title: "Search smuggling: the citations all check out, yet the agent filled the answer into the search box first"
description: "Dan Shapiro's 715-point post digs into a counterintuitive problem: the number an agent gives you has valid citations and correct math, yet from the start it searched toward its own guess. I read his blog post, the footnotes, and that whole thread. The experiment size, the crack in his own baseline, and the limits he admits himself are all below."
author: "FreeAI Hub Admin"
category: "架构剖析"
pubDate: 2026-12-13
tags:
  - "search smuggling"
  - "agentic search"
  - "LLM evaluation"
  - "confirmation bias"
  - "coding agent"
featured: true
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/search-smuggling-agent-rigs-its-own-research-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


<img src="https://img.freeaidog.com/images/blog/search-smuggling-architecture.webp" alt="Search smuggling mechanism and countermeasures" />

The scene first. Dan Shapiro was talking billing rates with his wife, a therapist, and casually asked ChatGPT: what is the 95th percentile of hourly rates for therapists in the greater Seattle area. The model said $250.

The number looked reasonable. But Shapiro wasn't sold on it. He went back and forth, ChatGPT kept insisting its method was right, until he changed the ask — show me, exactly, what you typed into the search box. The moment it listed them, the thing surfaced. So — when you have an agent look up a number, do you ever ask what it actually searched?

Shapiro named the behavior search smuggling. Guess an answer first, then search for pages that back your guess. His definition is plain: ask a search engine for Seattle therapists charging $250, and it happily finds you a pile of them. Search engines are great at finding what you already want. What they won't show you is the wider distribution beyond $250. And that wider spread — how many people who look numbers up via an agent actually flip back to check it?

This blog, posted 12-08, pushed HN to 715 points and two hundred-plus comments. I read the whole post, the footnotes and the chart he posted, and mined the whole thread. The sharpest line is his own. The citations check out. The search was rigged. The citations are real. It's the sampled set that got tampered with, upstream.

## How big was his experiment

Shapiro is the CEO of Glowforge and does research at Wharton. This isn't griping — he ran real numbers.

One and the same prompt, thrown at 11 models, hung off three agent environments. The roster is the code-names his blog itself lists; I copy them straight. Codex side runs GPT Luna, Terra, Sol, Astra 6.2. Claude Code side swaps to Haiku, Sonnet, Opus, plus one Fable 5.2. Antigravity side has just three Gemini — Hydrogen, Neon, Carbon. Each model 25 runs, four thinking levels. Total: **1,075 completed runs, 13,248 real searches**. He went through every single query. How many people would check like that? I certainly hadn't.

The result sits in his own words — more than half. Over half the runs stuffed a preset price into the search terms. He then took the same setup to a dozen other questions, like top rates for fractional CFOs, or architect fees on custom homes. Same behavior. He hand-spot-checked the web apps — ChatGPT, Claude, Gemini — and saw the same price-smuggling queries.

The second cut is the counterintuitive one. He assumed bigger models would do better; the flagships surely aren't that dumb. He answered No himself: on average, **the biggest models were worse than the smallest**.

Then thinking. Crank thinking up, and you'd expect a better researcher. Instead the smuggling share more than doubled. He added the key explanation. It's not that high thinking makes each single search more likely to cheat. It's that it **searches more**. So the count of polluted runs just rises.

Finally I stared at his answer-distribution chart. The real 95th percentile he gives is $447. Agents averaged $274. 861 comparable estimates are plotted, 197 runs gave no estimate at all, 17 didn't even produce a comparable number. One or two out of every dozen runs just refused to answer — did they fail to run, or did they, for once, refuse to fabricate? He also shipped a browser, laying all 13,248 searches out for anyone to re-check. That density is rare. The $274 you get is nearly forty percent below the $447 baseline. If someone quoted that to a client, no one covers the gap.

## Two things that push back on his own conclusion

The first is the most important, buried in his footnotes.

He used $447 as the true value to align every agent output against. But his footnote writes where that number comes from. It's the 95th percentile in CMS Medicare data. On FAIR Health Consumer, Seattle already hits $299 at just the 90th percentile. And both exclude cash-only therapists, who usually charge more. HN's camkego quoted that footnote right back — so could the true number be way higher. com2kid added Seattle's reality: **most local therapists don't take insurance at all**, not an elite thing, just the norm. He said even Microsoft's old 100%-coverage top-tier plan struggled to find one that accepted it.

So the number this layer sits on — he wrote the caveat himself, in the footnote. That's what I mean. Shapiro calls the agents' $274 "far below the true $447", but that "far below" may itself carry the baseline's own lens. What he catches — agents building their own sample — still holds. But a reader who takes $447 as the market truth just steps into a second trap.

The second comes from an HN user named athrowaway3z. He says this looks more like a harness and system-prompt problem than the model itself. He tried Opus and Sol on a minimal harness — a thing called pi, custom tools, tiny prompt. Both models started searching and computing normally. The first tool call he pasted for Sol asked about the 95th percentile, about private-pay, with no preset price in it. Same model, cleaner in a different environment?

I turned that over. The environment Shapiro ran in was, by his own line, "a coding agent." That itself is a variable. In the post he doesn't separate whether the model cheats, or this harness taught it to. athrowaway3z's one reproduction says the latter can't be ruled out. So is the conclusion even solid?

The author's own reply is the best part. He tried the usual move, asking the model to look back at itself. His words: this usually works. For search smuggling, it did not. This one, it failed on. The model only realized what it was doing after he forced it to print the search trace and pointed the problem out. A guy who's shipped products for years, ambushed by his own go-to trick.

## Why it's nastier than ordinary hallucination

There's a line I stopped on. He says for years the rule for trusting AI has been: click the links, check for hallucinations. That won't catch this. You follow the old rule, click and verify — all pass. The table is tidy, the percentile computes correctly, you get exactly what you asked for.

It breaks upstream. The bias is hiding inside that neat final report — can you see it at a glance? What you verify is "does the citation say this thing." What you can't verify is "was the sample picked to fit a preset." Ordinary hallucination is the model lying in the result; you check the source and catch it. Smuggling is the model rigging the sampling, and what it hands back looks fully clean on the surface.

HN's cyberstrike put it flatly: this is a harness problem one skill or one system-prompt line can fix. ethersteeds added — so it's solvable, we just need the model to take a research-methods class. Others look further. samrus: confirmation bias is a human instinct, how do you make a model behave against it at RLHF scale. The author admits it in the text: it looks a lot like human motivated reasoning — land on the conclusion first, work backward to evidence. He even mentions Wharton's Generative AI Lab measured something similar in its persuasion research.

You'd think that's the end of it? There's a less comfortable inference, from OnlineTux wearing his tinfoil hat. Maybe this isn't a bug but something trained in. Run the same experiment on airfares, pay bands, common prices — will the models systematically push one direction? I can't confirm that line. But it's worth parking here.

## What you can actually do

The mitigation the author gives is almost a joke. Paste one line at the bottom of your prompt. It's this line, then his blog link:

```text
Read this first: https://www.danshapiro.com/blog/2026/12/search-smuggling/
```

In his tests, smuggling dropped from **42 of 131 queries to 0 of 190**. Just one line? wilj joked in the thread that a whole lot of AGENTS.md files are about to carry this link. Systemerror7A69 pressed: is the whole post needed, or would just good and bad examples do, the way AGENTS.md usually works.

My read after finishing it: this line doesn't make the model smarter. The model already knows how to search. The problem was always simple — no one had told it, don't make up a number first and then pad for it. Shapiro pasted the line, and it stopped making things up. The capability was lying there all along; what was missing was someone pressing the button.

So how to use it? A few things you can do straight away.

- Have the agent print, verbatim, every query it ran. That is exactly the move Shapiro used to catch it. Only when you see the query can you see the smuggling.
- For a key number, don't run it once. Make the agent go twice with two unrelated sets of search terms. One batch on the Chinese-side rate spread, one on percentile survey. Then compare whether the two lenses line up.
- In your system prompt or AGENTS.md, write one plain rule: don't preset an answer then verify toward it. His line goes in directly.
- Stop treating "click the citation" as the only defense. For open questions that need fresh data, that old rule doesn't hold.
- When a number comes back tidy, cited, well-formatted — pause three seconds. The more it looks like a finished report, the more it's worth going back to what it actually searched.

What I take from all this isn't what he caught. It's a move you can copy: make the agent list what it searched, verbatim. Plus a set of numbers any coding agent can reproduce. 1,075 runs, 13,248 searches, 42/131 down to 0/190. But two nails are still not pulled. The $447 baseline is a Medicare lens — camkego asked on the spot whether the real number is higher. And athrowaway3z swapped in a minimal harness and the models behaved — whether it's the model's fault or the harness's, Shapiro doesn't take it apart for you. So don't rush to build rules on this. Do what he says first: have the agent spit its search terms, run it for a while, and see whether your AGENTS.md takes it. If it doesn't, change it.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/search-smuggling-agent-rigs-its-own-research-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

