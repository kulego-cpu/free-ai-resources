---
title: "Weave Router: before you mooch the smart routing, look at the stub your self-host boots by default"
description: "A 6k-star per-request model router, one npx command to wire it into Claude Code, Codex, Copilot. I read the README and the self-host section to the bottom, and mined that 216-point Show HN — what you actually get for free, and what you do not."
author: "FreeAI Hub Admin"
category: "架构剖析"
pubDate: 2026-12-12
tags:
  - "model routing"
  - "Claude Code"
  - "Codex"
  - "Cursor"
  - "prompt cache"
  - "self-hosted"
featured: true
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/weave-router-open-source-model-routing-self-host-caveats-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


<img src="https://img.freeaidog.com/images/blog/weave-router-architecture.webp" alt="Weave Router architecture and the self-host edge" />

Let me put the free part and the not-free part apart first.

Weave Router is a proxy that picks a model for each request. It speaks Anthropic, OpenAI, and Gemini APIs, so it hooks straight into the coding tools you already run. The repo is genuinely hot. I curled the GitHub API — 6137 stars, 312 forks, 534 still-open issues, pure Go, last push today. One `npx @weave-os/router --claude` and it goes and edits your tool's config.

The repo description carries its own slogan: route every prompt in 50ms, cut cost 40–70% with just an endpoint change. I cite that as vendor self-reported. I never brought it up in docker, never ran throughput on a real key. That 50ms, that 40–70%, live in its marketing copy.

What I cared about is something more concrete. If you actually self-host it by its own docs, what do you end up with? That is where the word "free" either stands or falls.

## The self-host section, I read it three times

It does give a real fully-self-hosted path, not vaporware. Docker, Go 1.26, one provider key of your own, a local checkout. Line all four up, run `make full-setup`, and the router comes up at `localhost:8080`, dashboard on the same port under `/ui`. Your provider key stays alone in `.env.local`, never in the database in plaintext. On this path, the routing layer itself is Apache-2.0, no fee.

That half-sentence is the only part "free" really holds. Then I turned to the self-hosted HMM section, and I stopped.

It picks models with an HMM classifier. But the docs say it flat out: the optional self-hosted HMM is a barebones version, a frozen version. No training, no online learning, no registry from the managed service.

The next line stings more. When the local compose boots, it hangs on a `smoke/hmmstub` stub classifier. It drops every one of your turns into a single routing group.

Taste what that means. You self-host, default state, no extra step, and it does not do smart routing at all. Everything lands in one group — a transparent pass-through shell. To get real routing you have to hand-run `make up-hmm` to swap in the actual sidecar — and the docs flag that very command `local dev only`.

What you can mooch is a shell: an open-source proxy that hangs off your tools and runs on your own key. To mooch the headline — "it picks the right model each turn" — the self-host default hands you a downgraded unit. The real engine is a frozen old version, and even running it sits under a local-dev label.

One more tail, buried in the architecture note. The HMM sidecar needs a compatible embedding service, and its default config calls straight into Google's embedding API. The "fully local" you pictured — the smart half of the routing still phones out by default.

## Where this bill really blows up is the cache

I went and mined that 216-point Show HN. The hardest wave of pushback in the comments all landed on one spot — prompt cache.

Someone cut it in a line: swap models back and forth and your cache hit rate collapses. Coding agents run on cache more than anything — does this turn into savings or a loss on the invoice? Another leaned on the 5-minute TTL, saying the more models you mix into one conversation, the more cache misses you swallow. The one doing long-chained agentic coding was blunter: Claude Code is a long session that leans hard on prompt cache, cutting models mid-flight at the proxy layer costs a lot you cannot push down. Someone else pressed — any A/B, any benchmark? Could not find one.

This is not haters nitpicking. Routing wants to swap models often; cache wants to glue to one model. The two goals fight by nature. That is a physical collision.

Author adchurch, pressed hard in the thread, kept giving the same answer: we are cache-aware. Once a model starts being used, the threshold to switch away gets raised high. The cost of a cache miss has to be beaten by the savings before a switch is worth it. The typical number he gave: a main agent loop usually settles into 1 to 3 models.

I believe he built that layer. But it also pokes a hole in the marketing line "route every request" — if you truly want cache-friendliness, one conversation probably locks onto one or two models, nowhere near the per-turn hopping you pictured. That is a different picture from "blind open routing." So does it even still count as smart routing?

## Whose money does it actually save

One line has to be clear, or "free" turns into a mislead.

It does not save money by slipping past your Claude or Codex subscription. The author answered plainly: if you have a Claude/Codex sub, it uses your sub, folding the subsidized price into the routing decision. Only when you have no sub, or your allowance is spent, does it fall back to API billing. When you have a sub and it judges Claude is the call? He says this routing layer is basically a transparent passthrough, billed like your normal claude usage.

So where is the saving? In routing the simple subtasks, the work you hand to subagents, down to cheap open-source models, instead of chewing the whole thing at top tier. It does not turn your subscription into unlimited API.

Someone in the comments pressed: does routing programmatically through Claude Code get you banned? The author stressed it goes through the normal subscription path. But how that risk is really drawn, the thread gives no authoritative verdict. I cannot confirm it for him.

Its own hosted tier is the pay-and-don't-fuss route. I followed the weavemax link through and it lands on the weaveos router/max product page, HTTP 200, sitting at $10 per month, first month free. Self-hosting saves the money on the routing-software layer. Hosted sells the "you don't have to babysit HMM, training, registry" convenience. The docs hide neither path.

## Should you run it

If you want a layer in your coding tools that can swap models, runs on your own key, and keeps you from handing requests to a third party, self-hosting is a real road. Apache-2.0, four protocol endpoints, `/v1/route` even lets you peek at a routing decision without sending it. The skeleton is clean.

If you came for "mooch smart routing for free", brace for three buckets of cold water. The smart half of the self-host default is switched off — the stub throws every request into one group. To open the real HMM, you get a frozen old version, still tagged local-dev. It claims local, yet the embedding calls Google by default. That cache collision is physical; it holds it down with cache-aware — and the price of holding it down is not expecting real hopping across models every turn.

One more line for Cursor users. Cursor calls your base URL from its own servers, so `localhost` never reaches. Use hosted, or make your self-host publicly reachable. And Cursor's BYOK needs a paid seat. Did you trip on this one?

My call after reading to the bottom: this is an architecturally honest, engineering-hot real project, and the self-hosted open-source shell is genuinely delivered. But equating the words "self-hosted" with "mooch its headline smart routing" is a marketing read, not a docs read. The docs themselves say the default is a stub. That sentence is more real than the 40–70% in the repo description.

To actually move on it, my next step is to hang it up locally with `--codex --local`, take one key with a sub and one without, and run a long session each. Watch which turn it switches models, and how much the cache drops after. That, only your own bill can answer.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/weave-router-open-source-model-routing-self-host-caveats-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

