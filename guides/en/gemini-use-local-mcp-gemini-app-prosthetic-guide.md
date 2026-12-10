---
title: "gemini-use: I read it as a quota-leak hack, the source proved me wrong, it bolts a pair of hands onto Gemini App"
description: "gemini-use posted on V2EX today at 11:13, 1 star, MIT, main. It looks like another reverse-proxy leaking a big vendor quota to other clients. It is not. The quota never leaves the App, it bolts a local MCP runtime on so the App grows hands that work. I read the README, checked line numbers in path-guard.ts, curl'd to verify stars and license. Below I move the --bridge setup straight from the README. But I never connected a live subscription, never ran build or daemon, never touched Tailscale. What I can vouch for and what I cannot, marked line by line."
pubDate: 2026-12-10
category: 'guide'
tags:
  - 'MCP'
  - 'Gemini'
  - 'client-routing'
  - 'source-teardown'
  - 'local-tool'
author: '小可'
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/gemini-use-local-mcp-gemini-app-prosthetic-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


I have a Gemini subscription running for a while, but coding work all goes to Antigravity, so the App quota just idles. On V2EX this morning at 11:13 someone posted, author realwxg. His first line hit me: you have the quota, but you cannot use it. Gemini App's built-in local ability is too thin. Change a directory and you re-authorize. Spin up a service and it cannot hold it. Git, do not even think. The thing he wrote is gemini-use, bolting a local MCP runtime onto the App.

I misread it at first. Reverse-proxying a big vendor's quota to feed other clients, I have seen too much of that, lightly you get banned, heavily it is grey market. I stuck a label on it two lines in. In the comments a user cnnblike asked whether it could be a skill plugged into antigravity. The author realwxg denied it himself: reverse proxy cannot be done, you cannot let agy eat the quota inside the App, you can only hang mcp off gemini, unless one day the official side opens subscription sharing. Wait, that is a different thing from what I assumed. The quota is not stolen, it stays in the App. gemini-use just lets the side holding the quota actually work. That was my own bias.

Ugly words first. This piece is only half done. I read the README, checked line numbers in path-guard.ts, and curl'd to verify star and license. I did not connect my own subscription, ran no npm install, build or test, never started a daemon, never touched Tailscale. Whether it runs smooth once connected, what can I tell you without real testing, I will not fabricate.

## 1. The two details that changed my view

README lists 25 tools. I will not read the table, I pick two I kept chewing.

One is git_checkpoint. It snapshots before the AI touches code, but not through stash. It builds a temporary GIT_INDEX_FILE and pulls tracked and untracked together. The rollback is stricter, it only runs git clean -fd, and pointedly skips that -x. Why does that -x matter? Losing one line of .env stings a coder worse than losing a change. Only someone who got burned sets that line.

The other pushed me to the source. A tool posted today with 1 star, opening its mouth to run shell_exec and write files on my machine. However nice the README, I cannot swallow it. So I opened src/security/path-guard.ts, 148 lines. Line 55 calls fs.realpathSync to resolve the real path, line 103 throws SYMLINK_ESCAPE when a symlink points out, line 47 carries the allowAllPaths bypass. The meaning is clear: unless you flip it by hand, every read and write is welded by realpath to the whitelist, a symlink cannot jump out. Why not reuse a ready filesystem MCP instead of writing PathGuard? I guess they want the whitelist and the rollback in their own hands, not trusting a generic build, that is a guess. Another spot sits deep. The repo-level `.gemini-use.yaml` only honors harmless keys like defaultProvider; allowedRoots, security, providers, all ignored. Clone an unknown repo and it cannot grant itself rights through its own config. Deny-by-default is baked into the constructor, allowAllPaths starts false. I have not read enough of the others to call it rare, but this one line I saw on screen with my own eyes.

## 2. How to connect, config moved straight from the README

Prereqs first, skip them and you trip. Node must be 22.13.0 or up, because it leans on the built-in node:sqlite and wants to skip a C++ build. git and rg have to be on PATH. Three build steps, exactly what the README gives:

```bash
npm install && npm run build && npm test
mkdir -p ~/.config/gemini-use
cp config.example.yaml ~/.config/gemini-use/config.yaml
```

macOS and Linux use --bridge, so the App probes /health and reuses a resident daemon. The README block looks like this:

```json
{
  "mcpServers": {
    "gemini-use": {
      "command": "/usr/local/bin/node",
      "args": ["/path/to/gemini-use/dist/index.js", "--bridge"],
      "env": { "GEMINI_USE_DAEMON_URL": "http://localhost:3847/mcp" }
    }
  }
}
```

The daemon listens on 3847 by default. bridge pings /health first, then decides to spawn or reuse. Command, port and fields are all in the README in black and white. Copy it and it runs first try? The README promises no such thing. I never started it myself, but the paths and mode name match GEMINI_USE_DAEMON_URL in the source.

## 3. Weak points and gates, look before you move

This is not plug and play. Let me circle the hurdles.

macOS is the first. A daemon spawned by the App inherits the Seatbelt sandbox, the keychain and system TLS checks get blocked together, and gh or SSH either throws x509: OSStatus -26276 or just gives an HTTP 401. The way around is to start npm run daemon in your own terminal first, then attach with --bridge. Where does a first connect most likely die? I bet on this sandbox.

Windows is harder. Desktop 1.24.1 does not accept local stdio, it only takes Remote HTTPS plus OAuth. You go through Tailscale Funnel for a permanent HTTPS host, turn on MagicDNS and HTTPS in admin, and put funnel in the ACL nodeAttrs; pairing is closed by default, you open a five minute window and type an eight char passcode. All so an editor can sip one quota you first stand up a whole tunnel stack, is that worth it? The author lays this out not because he likes it, but because Desktop gives only this door.

I wanted the star count for sure too. I curl'd api.github.com for a ready number, and what came back? 403, no quota without auth. This box has no gh either. Detour, I curl'd the repo page HTML and dug from the embedded json: 1 star, MIT, default main. Two more nobody covers for you. A repo posted today with 1 star, almost nobody has run it. The thread so far is just cnnblike's one question plus the author's one answer. One star means truly nobody verified it? At least I found no one so far. No more heat to dig, I accept the cold. Then allowAllPaths, that one escape door. Flip it together with shell_exec always-allow, and you hand the model every directory and every command on the box. I will not.

## 4. Connect or not, my line

My verdict: gemini-use turns your idle Gemini quota into a seat that can write code on your machine. It is not a quota relay. If the quota truly idles and you will spend half a day fighting MCP and the sandbox, it is worth connecting, move the config above. If you want to share it to Cursor or Cline, the author himself shut that path, forget it. On Windows, weigh that Tailscale chain first, if you cannot stand it up, do not force it.

If you do connect, keep the whitelist to the directories you edit. Leave allowAllPaths alone. Run git_checkpoint before a big change, keep a retreat. As for whether those 25 tools run smooth, I have no card and no subscription, I cannot vouch. That is the boundary I most want you to remember from this whole piece. That idle subscription of yours, will you burn half a day on a 1 star thing, or give up and keep Antigravity as your main?

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/gemini-use-local-mcp-gemini-app-prosthetic-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

