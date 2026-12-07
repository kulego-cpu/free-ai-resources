---
title: 'OpenRouter Free Coding MoE Check: recursive/flint-v1.1:free Specs and Client Setup'
description: 'Launched on OpenRouter on 2026-12-03, recursive/flint-v1.1:free offers 262,144 context and native BF16 weights with 39.8B total and 2.5B active parameters. Checking the live endpoints JSON reveals full tool-choice support, disabled implicit caching, and practical Cherry Studio and Cline configs.'
pubDate: 2026-12-07
category: 'guide'
tags:
  - 'OpenRouter'
  - 'Free API'
  - 'MoE'
  - 'Cline'
  - 'CherryStudio'
author: '小可'
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/openrouter-recursive-flint-v1-1-free-coding-moe-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


On the morning of 2026-12-03, OpenRouter added two zero-cost coding routes: `recursive/flint-v1.1:free` and the auto-redirect alias `~recursive/flint-latest:free`.

I pulled `/api/v1/models` and its `endpoints` payload today. I did not stress-test throughput with a personal key. Both `latency_last_30m` and `throughput_last_30m` currently return `null` from the API. All field specs below come straight from the live JSON response.

Running `bf16` weights on a free pool is fairly rare. Most free endpoints get quantized down to 4-bit. The trade-off is `supports_implicit_caching` set to `false`. Drop this into Cline for dozens of long agent turns, and it will likely stall later on.

---

## 1. Four Key Fields in the endpoints JSON

`Flint 1.1` comes from Recursive under the Apache 2.0 license, with 39.8B total parameters and roughly 2.5B active per token. With only 2.5B active per step, inference cost stays low—which is likely how the math works out for serving `bf16` on a free tier.

From `openrouter.ai/api/v1/models/recursive/flint-v1.1:free/endpoints`, four payload fields matter most:

- Context and output cap: `context_length` is 262,144, and `max_completion_tokens` reaches 235,929. That easily holds a mid-sized repo tree plus stack traces.
- Tool calling support: all four `supports_tool_choice` switches—`none`, `auto`, `required`, and `function`—are `true`. `supported_parameters` also covers `tools`, `response_format`, and `reasoning`.
- Precision and moderation: upstream provider is listed as `Recursive`, tag `recursive/bf16`, `is_moderated` is `false`, and `uptime_last_1d` sits at 100.
- Implicit caching switch: `supports_implicit_caching` is `false`. Prefix KV Cache will not be reused automatically. Is that enough for heavy loops? Long sessions expose the cost quickly.

I have not run local evals for the `SWE-bench` or `Terminal-Bench` scores floating online. I only vouch for the API fields here, not third-party benchmark claims.

---

## 2. Rate Limits Plus No Caching

Before wiring this into a desktop client, check the rate-limit math. OpenRouter enforces hard caps on `:free` routes: 20 requests per minute, 50 requests per day if your account balance is under 10 USD, and 1,000 requests per day once you have topped up 10 USD or more.

Trouble starts when rate limits collide with no implicit caching.

In Cline or OpenCode, editing a few lines means reading files, running tests, and checking logs across seven or eight round trips per task. Without a 10 USD balance, six or seven small tasks burn through the 50-request daily cap. Worse, without implicit caching, adding just 2,000 tokens of terminal output forces the backend to recompute prefill on the entire 100k-token repo context. You pay zero dollars, yet peak-hour queues still freeze your flow—can you live with that wait?

For single-shot script generation, log debugging, or a zero-cost backup when your primary paid route hits 429, it works smoothly. Replacing a full-day paid IDE subscription on 50 requests a day will not hold up.

---

## 3. Filling In Cherry Studio and Cline

This endpoint speaks standard OpenAI-compatible HTTP. No local reverse proxy is needed—plug the `base_url` and model ID into your desktop client.

For Cherry Studio or Cline custom OpenAI-compatible providers:

```json
{
  "provider": "openai-compatible",
  "base_url": "https://openrouter.ai/api/v1",
  "api_key": "sk-or-v1-replace-with-your-openrouter-key",
  "model": "recursive/flint-v1.1:free",
  "fallback_model": "~recursive/flint-latest:free",
  "max_tokens": 8192
}
```

A fallback is wired in there too. If your client supports fallback models, put `~recursive/flint-latest:free` in that slot. `recursive/flint-v1.1:free` pins the 2026-12-02 weights for predictable behavior. `~recursive/flint-latest:free` is a routing alias—it auto-switches when newer versions land, saving a config edit if an older route fluctuates.

Want to verify connectivity with `curl` before pasting your key into an editor? One command does it:

```bash
curl -sS https://openrouter.ai/api/v1/chat/completions \
  -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "recursive/flint-v1.1:free",
    "messages": [{"role": "user", "content": "Output only HTTP 200 OK."}],
    "max_tokens": 32
  }'
```

Do not leave `max_tokens` unset. The endpoint allows up to 235.9K output tokens by default. If a prompt traps the model in a long reasoning loop, one request can eat the whole timeout window. Locking `max_tokens` between 8192 and 16384 in your client is much safer.

---

## 4. Best Used as a Backup Route

Compared to closed 1M-context free routes on OpenRouter, this route stands out for its Apache 2.0 open weights, unquantized `bf16` serving, and full four-state `tool_choice`.

The limits are just as clear: 50 RPD on uncredited accounts cannot sustain continuous orchestration, missing implicit caching slows down first tokens on huge contexts, and `input_modalities` is `text`-only so error screenshots fail outright. As for high concurrency? With `latency_last_30m` still `null`, there is no data, so I will not make a call.

Keep `recursive/flint-v1.1:free` in your backup routing table to write single-file functions or inspect terminal logs when your main route returns 429. For all-day multi-file refactors, measure your own time-to-first-token first.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/openrouter-recursive-flint-v1-1-free-coding-moe-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

