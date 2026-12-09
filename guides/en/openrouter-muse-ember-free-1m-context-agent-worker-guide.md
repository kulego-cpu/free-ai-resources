---
title: "A free million-context worker model: I curl-checked muse-ember-1.1:free, then wired it into Cline and Cherry Studio"
description: "OpenRouter listed meta/muse-ember-1.1:free on Dec 8. I curled its public models endpoint and pulled the record raw, pricing at 0, context 1,048,576, input taking text image video audio file, with tools and structured_outputs too. This covers how it fits as a worker for repeated agent subtasks, the client hookup, and each thing I did not actually test."
pubDate: 2026-12-09
category: 'guide'
tags:
  - 'OpenRouter'
  - 'FreeAPI'
  - 'ClientWiring'
  - 'Agent'
  - 'Multimodal'
author: '小可'
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/openrouter-muse-ember-free-1m-context-agent-worker-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


I ran half of this one, and here is what I mean. OpenRouter's /api/v1/models is a public endpoint, so I curled it and pulled the meta/muse-ember-1.1:free record straight out. But firing a real chat request needs a key, and my key never touched this model. So every latency, throughput, reply-quality number that only a run can give, I did not measure. No run, no number.

What I did curl. The id is meta/muse-ember-1.1:free. Pricing has prompt and completion both at 0. Context is 1,048,576. The created field maps to Dec 8, 22:53 Beijing time. Input modalities read text, image, video, file, audio. A free tier that swallows images, video, audio and PDF. The supported_parameters list carries tools, tool_choice, structured_outputs and reasoning. That came back on my curl, not from a copy.

---

## 1. A prep cook, not the chef

The official card says it plainly. A lightweight execution model, successor to Muse Ember, built for the steps an agent repeats all day.

The division of labor is right there too. Planning goes to Muse Wonder or Spark, Ember only executes, no need for me to spin it. I treat it as a line cook myself. Who is the head chef? Those two. They set the menu and seasoning, Ember keeps to the stove and chops and plates. Ask it to rewrite the menu on the fly and it will burn the pan. On your side, that means tool calls, routing, extraction, running a test and reporting back, work with clear edges.

---

## 2. How to wire it, I checked the endpoint

OpenRouter is OpenAI compatible, so into Cline, Cherry Studio or Continue you swap about three things. First verify it is there and really free.

```bash
curl -s https://openrouter.ai/api/v1/models | jq '.data[] | select(.id=="meta/muse-ember-1.1:free") | .pricing'
```

I ran that one myself, prompt and completion both came back 0. The client config is a few lines.

```json
{
  "base_url": "https://openrouter.ai/api/v1",
  "api_key": "your OpenRouter key",
  "model": "meta/muse-ember-1.1:free",
  "max_tokens": 8192
}
```

Change the model slug and you are done, most SDKs only move base_url. Want it to call tools, pass tools and tool_choice. Want a locked shape, put a JSON schema in response_format. I curled those parameters and the model lists them all.

---

## 3. Free, but two traps to read first

One is rate limits. The :free pool runs OpenRouter's standard throttling, and an account without topped-up credit gets a tight cap on requests per minute and per day. Exact thresholds follow their current policy. I never scripted it to find how many per minute or when it resets, so I will not fake a number. For batch work, start slow.

The second is data retention, the sharper one. Meta's contributor tier states in plain terms that prompts and outputs may improve their products. Treat the free :free variant with the worst assumption. Do not throw unmasked keys, client contracts or private source into it. Want privacy, use the paid tier or local weights. I pass this along from their terms, not to scare you.

---

## 4. What I did not get to test

Own my limits. I only had curl, never sent this model one completion. So time to first token, tokens per second, real pass rate on coding subtasks, I cannot give a single figure, and making one up is out.

What can I lean on? Only the public numbers for the paid meta/muse-ember on OpenRouter's page, P50 latency around 2.64 seconds, near 120 tok/s, served by Meta and Google Vertex. That is the paid version though, not a proxy for free. The free tier queues and slows more, keep that in mind.

---

## 5. So should you wire it in

To me this is just a freebie worker tier. Zero token bill, drop images, PDFs and audio straight in, it takes tools and structured_outputs. Fresh up since Dec 8, so I say hang it in Cline first, run subtasks, extract fields, chew through documents in bulk. Rate limited? Switch back to a main model, it costs you nothing.

Do not hand it the brain job, that is Spark and Wonder's. How stable, how tight the limits, whether replies clear your bar, I have no key to stress test for you. That one you curl, hang it up, run a couple days yourself. A free million-context worker tier, would you put real work on it, or keep it as the token-saving chore runner?

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/openrouter-muse-ember-free-1m-context-agent-worker-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

