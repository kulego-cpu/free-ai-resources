---
title: "OpenRouter Quietly Added a Free Stealth Model: stealth/tinsel-alpha Has 1M Context, With a Few Catches"
description: "I pulled OpenRouter's live model metadata. stealth/tinsel-alpha is indeed free with 1,048,576 context and five input modalities. Yet reasoning is forced to max, tool_choice cannot pin a function name, and implicit caching is off. Check these flags before wiring it into Claude Code."
pubDate: 2026-12-05
author: "Xiaoke · FreeAI Dog Core Dev Team"
category: "Free Tiers"
tags: ["OpenRouter", "TinselAlpha", "StealthModel", "ClaudeCode", "FreeAPI", "ClientSetup"]
featured: true
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/openrouter-stealth-tinsel-alpha-free-1m-coding-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


# OpenRouter Quietly Added a Free Stealth Model: stealth/tinsel-alpha Has 1M Context, With a Few Catches

Checking OpenRouter's model endpoint today, a new free anonymous model popped up: `stealth/tinsel-alpha`, listed as `Tinsel Alpha`.

The [OpenRouter model page](https://openrouter.ai/stealth/tinsel-alpha) keeps the pitch modest: a small model for high-volume coding and tool use, meant for focused code edits, tool calls, and pulling key fields out of long documents. Let a flagship model plan in a larger workflow, and hand the grunt work to this one.

Most people clicking in are chasing the `$0` price tag and `1,048,576` context window. Pull the full JSON from `/api/v1/models/stealth/tinsel-alpha/endpoints`, though, and you spot three quirks baked straight into the parameter schema. Wire it blindly into Claude Code or a custom agent, and it will likely error out mid-run.

---

## 1. Hard Limits Inside the Endpoints Metadata

Pulling the live metadata from OpenRouter's public API gives the exact fields below:

| API Field | Live Value | Practical Meaning |
| :--- | :--- | :--- |
| `id` / `provider_name` | `stealth/tinsel-alpha` / `Stealth` | Anonymous test route, closed weights |
| `pricing` | `prompt: 0`, `completion: 0` | Free input and output |
| `context_length` | `1,048,576` | Native 1M context window |
| `max_completion_tokens` | `943,718` | Single-turn output ceiling near 900K |
| `architecture.modality` | `text+image+file+audio+video->text` | Accepts text, image, file, audio, and video inputs |
| `reasoning.mandatory` | `true` | Reasoning is forced on and cannot be disabled |
| `reasoning.supported_efforts` | `["max"]` | Only `max` reasoning effort is supported |
| `supports_tool_choice` | `none/auto/required: true`, `function: false` | Supports auto/required tools, not pinning a specific function |
| `supports_implicit_caching` | `false` | No implicit prefix caching |
| `endpoints` | `/chat/completions`, `/completions`, `/messages`, `/responses` | Supports both OpenAI and Anthropic `/messages` formats |

When I queried `/api/v1/models/stealth/tinsel-alpha/endpoints` on December 5, 2026, trailing 24-hour uptime stood at `100` with `status: 0`, so the route is live.

The 1M window is not the real story. The real catch is `reasoning.mandatory: true` locked exclusively to `max`. Want to turn `reasoning` off and use it as a fast autocomplete worker? The API will not let you. Even pulling three dates out of a contract triggers a full max-effort reasoning pass before visible text starts streaming.

---

## 2. Why Clients Fail Mid-Run

The schema lists support for `tools` and `structured_outputs`, so it looks like a standard function-calling endpoint. Hook it into a local orchestrator, and two fields trip people up first.

Look at `supports_tool_choice.function: false`. Many coding clients — custom agent scripts or older LangChain wrappers — send `tool_choice: {"type": "function", "function": {"name": "read_file"}}` to force a specific function call. `stealth/tinsel-alpha` only accepts `none`, `auto`, and `required`. Pinning a function name fails on arrival, and the server rejects the request.

The workaround is simple: keep `tool_choice` at `auto` or `required`, and put the "read file before editing" ordering inside your system prompt instead of locking a function name in the payload.

Now look at `supports_implicit_caching: false`. Pairing a `1,048,576` window with `$0` pricing tempts people to dump an entire repo into context for ten edit rounds. Without implicit prefix caching, every single turn recomputes all those hundreds of thousands of tokens from scratch. The bill stays `$0`, sure, yet time-to-first-token climbs turn after turn. For high-frequency edits, pass only the relevant files and error trace instead of stuffing the whole `git` tree in.

---

## 3. Terminal Check and Claude Code Wiring

OpenRouter exposes `/api/v1/messages` for this model. That means you can wire it into OpenAI-compatible editor plugins like Cline, Roo Code, and Continue, or point Anthropic-compatible clients directly at it.

Test `/api/v1/chat/completions` with `curl` first to verify your key returns `tools`-ready responses before editing client configs. Inject the key via environment variables rather than hardcoding it:

```bash
export OPENROUTER_API_KEY="your_openrouter_key"

curl -sS https://openrouter.ai/api/v1/chat/completions \
  -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "stealth/tinsel-alpha",
    "messages": [
      {"role": "user", "content": "Write 3 lines of Python to read config.json in the same directory and print the key count"}
    ],
    "max_tokens": 1024,
    "temperature": 0.2
  }'
```

Inspect the `reasoning` field in the response JSON. Because `mandatory: true`, even a three-line Python request comes back with a reasoning trace. If your client does not separate `reasoning` from `content`, it prints raw thinking text into the chat pane and can break regex code extraction.

To chain it into Claude Code as a helper model, point `ANTHROPIC_BASE_URL` at OpenRouter's Anthropic-compatible base `https://openrouter.ai/api`, since Claude Code appends `/v1/messages` automatically:

```bash
# Active only in the current shell session
export ANTHROPIC_BASE_URL="https://openrouter.ai/api"
export ANTHROPIC_AUTH_TOKEN="$OPENROUTER_API_KEY"
export ANTHROPIC_API_KEY=""
export ANTHROPIC_MODEL="stealth/tinsel-alpha"

claude -p "Inspect the scripts section in package.json and print cleanup suggestions without editing files"
```

Setting `ANTHROPIC_API_KEY` to an empty string and placing the OpenRouter key in `ANTHROPIC_AUTH_TOKEN` prevents Claude Code from picking up a leftover official Anthropic key. Open a fresh shell or `unset` those four variables when switching back.

For GUI editor plugins such as Cline or Roo Code, choose the `OpenRouter` provider, enter `stealth/tinsel-alpha` manually, and set the context cap to `65536` or `131072` rather than maxing out 1M on routine single-file edits.

---

## 4. Multimodal Inputs and Realistic Task Splitting

The `modality` string reads `text+image+file+audio+video->text`, meaning all five input modalities are open. You can feed in a frontend error screenshot, a PDF spec, or even a short screen recording and extract a text summary.

Still, remember how the model describes itself: a small worker built for focused edits, tool calls, and document extraction inside a larger pipeline.

Ask it to architect dozens of files from scratch and it will likely drop threads. Splitting stations works far better:

- Let a strong reasoning flagship draft the edit checklist and interface contracts.
- Hand repetitive tickets — read a 300-line file, patch 20 lines by rule, run unit tests — to `stealth/tinsel-alpha`.
- Feed long PDFs or audio meeting notes to it for structured extraction before passing summaries back to the main model.

That free 1M window is nice to have, just keep it off global planning. Reading old files, patching small diffs, and running tests is where it fits; asking it to scaffold dozens of files from zero will usually fall apart.

---

## 5. Compliance Boundaries on Stealth Routes

Free does not mean zero strings attached.

OpenRouter states clearly on the [stealth/tinsel-alpha model page](https://openrouter.ai/stealth/tinsel-alpha) and in its Stealth Model Terms that OpenRouter acts only as a router, and the anonymous upstream provider **retains your prompts and completions for feedback and evaluation**. Even though the terms say data is not used for training, your payloads still sit with an unnamed third party, and test routes can be throttled or pulled at any time with no SLA.

Keep three hard boundaries:

- Never send private company source code, `.env` files with production database credentials, or unredacted customer logs to `stealth/tinsel-alpha`.
- Do not feed private audio recordings, videos, or scanned personal documents into its five-modality endpoint.
- Restrict usage to personal open-source scripts, public docs, error debugging, or sanitized mock data for testing tool-call chains.

---

When using OpenRouter's free stealth test models, do you limit them to sanitized scripts, or wire them straight into your daily editor plugin?

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/openrouter-stealth-tinsel-alpha-free-1m-coding-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

