---
title: "The SID ledger: AI writes a public internet every 15 days — its worth is patching Musk's unsourced claim with three methods"
description: "A 2026-11 SID study estimates LLMs this year push out the equivalent of the indexed public web every 15 days — about 15Q output tokens, 1.7x the whole stock of human digital text. I read its methodology, the three methods, Table 1 and the China black hole. What makes it solid is not the headline — it's turning a 23M-view, sourceless claim into an order-of-magnitude ledger with assumptions and a sensitivity test."
author: "FreeAI Hub Admin"
category: "架构剖析"
pubDate: 2026-12-14
tags:
  - "LLM token volume"
  - "SID research"
  - "data accounting"
  - "OpenRouter"
  - "Common Crawl"
featured: true
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/sid-llm-output-15-days-public-internet-token-account-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


<img src="https://img.freeaidog.com/images/blog/sid-token-account-architecture.webp" alt="SID token ledger method and lenses" />

This is not some "AI will drown the human internet" hot take. Its start is very concrete.

On 2026-03-26, Musk reposted a curve of written output from 1500 to 2030 with one line: "AI content will vastly exceed all human content." A chart with no source and no derivation — why did it get 23 million views? It never said whether it counted all tokens or only the output the models emit.

SID's study sets out to turn that one line into a ledger you can compute.

Lay out the three headline numbers. In 2026, LLMs push roughly 15Q output tokens, where Q is a quadrillion. By its reckoning, back in February they already passed the total text of the indexed public web, and by late summer passed the entire stock of human private digital text. Its conversion is the grabber: every 15 days, an amount of output equal to the indexed public internet. By December 2026, LLM output is about 1.7x all the digital text humans have ever written. Where do these come from? Below it lays out three methods.

## Three methods to one number — the counterintuitive part is the share falling

The ledger has no single source. SID uses three independent paths, then cross-checks them. Table 1 is the master table.

Total generated tokens, in Q, year by year: 2021 is 0.02. 2022, 0.03. 2023 jumps to 0.26. 2024, 1.82. 2025, 30.61. 2026, 225.36. The growth row is wilder — 2025 to 2026 is 391%, the year before that 1391%. How long that keeps up is another question.

The output share row is the one that fights intuition. In 2021 it was 15%, then it slides: 14, 12, 11, 10, and by 2026 only 7%. The whole pool grows three orders of magnitude, yet the slice the model emits falls the other way. It's not a contradiction, it's the agent-era books. The context you feed in each call, the system prompt read back again and again, the cache — all counted into total tokens, inflating the denominator fast. The part actually generated just gets diluted. Its 2026 output value is 14.65Q. You can verify this inline: the 7% in the table is rounded, the exact figure the text keeps using is 6.5%, and 225.36 × 6.5% lands right back on 14.65. Nearly five times 2025's 2.98Q.

Of the three paths, the first two piece together third-party trackers — TokensPerDay's monthly volumes, plus an output share estimated from OpenRouter. Here's a lens it writes out: the output share uses OpenRouter data, deliberately lagged about 12 months. Why lag it? Its reason is that OpenRouter's users run about a year ahead of the whole market on agents. The third path backfills China's officially reported volumes, giving roughly 225Q for 2026, matching the other two estimates. Three methods cross-confirming — how much do you trust that?

My take while reading: this is a magnitude ledger, not a precise count. SID keeps framing it that way — Tables 1 to 3 should be read as rough estimates. Its way of giving confidence isn't reporting more decimals, it's the line that these conclusions aren't very sensitive to its assumptions.

## Two holes it admits: the denominator is estimated, and China is a black hole

For a ledger to hold up, both numerator and denominator need to stand. The 12-month lag on the numerator I already laid out. The denominator side has a bigger pit.

The "how much humans have written" it compares against — the whole stock is about 8.7Q. The indexed web is only 0.6Q of it. The other 8.1Q sits in unpublic corners: private messages, email, local and cloud files. But that 8.7Q is itself an estimate. Where did the 602T for the indexed web come from? It takes Common Crawl's unique URL count, applies the annual growth rates from Villalobos's 2024 "Will we run out of data" paper, and pushes forward and back. For the 8.1Q private text, it assumes the deep web — unindexed, password-gated social platforms plus DMs — is about 40% of all human private digital text. That 40% is a placed assumption, not a measured figure.

Then the headline-size hole: China.

SID says that among the trackers it compares, TokensPerDay is the clearest on method. Yet that one leaves out China's most recent official volume. China's official line: from 1T per day in January 2025, up 500x in a year and a half, to 500T per day by June 2026. If real, China alone would be about two-thirds of global token volume today. High-end GPUs are under export controls — where does 500T a day come from? SID itself doesn't dare buy it straight; it says this looks implausible.

But it offers a step down. China may have the world's most developed consumer AI sales channel, with token prices dirt-cheap. Its example: China Telecom packs an 80-million-token add-on into phone plans for about $6.90. For that same $6.90, at the Claude Opus 5.5 price it cites, you'd buy only about 1.5M tokens. 53 times fewer. But does cheap prove the 500T? SID never says whether that 1.5M is priced on input or blended — one blank it leaves open.

What I like here: a single unknown that could rewrite the conclusion gets its own section, laid on the table instead of buried in a footnote behind one clean headline number.

## HN didn't argue the method, it argued who consumes it all

The post hit HN and drew 418 points. Curiously, the top comments barely dug into that 7%, the 12-month lag, or whether China's 500T is credible. They argued something else.

The lead jab: the problem is we humans are expected to consume this, and we can't. Someone piled on — a Markov chain can generate faster than AI, /dev/urandom faster still, but forcing you to read that would violate the Geneva Convention. Another said people spin up whole GTA-style mini-games with AI every day, nobody plays them, they get posted and take five likes, and that's the whole of the consumption. A sharper group: much of this content is SEO anyway — not written for humans to read, but for crawlers, agents and other bots. Did those gripes land on the point?

That's the half this ledger never answers, and can't. SID measures the generating end — how many tokens spat out, versus how many humans accumulated. But token count and "does anyone read this, is it worth reading" are different things. It computes that AI has written more than the human stock, and that rests on treating output volume as content value. The HN crowd pushed back on exactly that premise. More written was never the same as more read — SEO pages have churned out dozens of times more words than printed books for years, and hardly anyone flips through them. SID measured how much comes out of the tap, not how much pools in the tank.

## Don't read these numbers as precise

My call lands here. The post is worth retelling because it does what self-media doesn't: it turns a 23M-view, sourceless claim into a ledger with checkable assumptions and a sensitivity analysis. The footnotes run all the way to OpenRouter, Common Crawl, Anthropic's S-1 and China Daily. I think the direction holds — the volume of AI-written text crossed the human stock in 2026. And it isn't talking tough; it ran the three most conservative assumptions one by one.

On the deep-web 40%, it tried 20% — assuming knowledge workers write 3,200 words a day. That only delayed the crossover by about 4.5 months, to late January 2027. Villalobos's indexed-web figure carries wide error bars; its 95% upper bound is 2.1Q for 2024, which scales to 2.5Q by end-2026 — on that path it's not every 15 days but every 62. And China's 500T it hedges hardest: even assuming it was inflated and daily volume is still March's 140T, LLMs would still clear a public web's worth every 19 days. Stack all three conservative cuts and the crossover still happens. That's far more useful than "the conclusion holds" — because the numbers can be picked apart by others.

But don't quote 15Q, 1.7x, every-15-days as precise reads. They're magnitudes. The numerator has a 12-month-lag assumption. The denominator has a deep-web-is-40% assumption. And in the middle stands a China that may be two-thirds of the world or may be inflated. The real use of these numbers is as a ruler — to feel the gap between how fast things get generated and the stock humans built over decades, a gap that has already inverted.

To recompute it yourself, check three things. SID's Table 1 and the TokensPerDay, OpenRouter raw lenses it cites are all there, and the footnotes lead you back. It writes the 12-month-lag assumption in the open, so you can drop the lag and see whether the conclusion collapses. For China's 500T per day, go read the original China Daily and TechNode reports and judge whether to believe it — is that a gap you'd fill eyes shut? Of these, it answered the first; the other two stay open for you. If you're going to lift these numbers into your own draft, weigh those assumptions before you set pen to paper. As for who all this writing is even for — that isn't a question this ledger answers.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/sid-llm-output-15-days-public-internet-token-account-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

