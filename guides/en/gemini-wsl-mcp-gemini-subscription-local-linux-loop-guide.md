---
title: "Fighting PowerShell while coding Rust on Windows and already paying for Gemini? gemini-wsl-mcp turns your WSL2 into its remote hands"
description: "gemini-wsl-mcp uses Gemini web and mobile's official +Custom connector to turn your WSL2 or Linux box into a remote MCP server, so Gemini runs read, write, git, cargo, and bash on that machine, and reaches routers and VPS over SSH, on your existing subscription with no extra API fee. It is MIT, 17 commits, and uses OAuth 2.0 plus PKCE rather than cookie reverse engineering. I read the README line by line and confirmed the commands, the connector setup, the 12-tool Safe versus Unrestricted matrix, and the security design, and I flag the easy-to-miss preconditions."
author: "小可"
category: "实战进阶"
pubDate: 2026-12-24
lang: en
featured: true
tags: ["gemini", "wsl2", "mcp", "local-dev", "tailscale", "agent", "free-api"]
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/gemini-wsl-mcp-gemini-subscription-local-linux-loop-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


# Fighting PowerShell while coding Rust on Windows and already paying for Gemini? gemini-wsl-mcp turns your WSL2 into its remote hands

Coding Rust on Windows, what is the most annoying part?

Not compiling. It is PowerShell quoting, CRLF, and paths. One Makefile can spin you around.

If you already have a Gemini web or mobile subscription, say Google AI Pro or Ultra, gemini-wsl-mcp is worth a look. It plugs Gemini's official +Custom connector into your WSL2 or Linux box. Then Gemini runs edit, build, test, autofix right on that machine. And it reaches your routers and VPS over SSH on the side.

No extra API fee. Is that not nice?

Let me set the boundary. I did not run the full OAuth flow with my own account. The commands and config come from its README. Where I infer, I mark the condition.

<img src="https://img.freeaidog.com/images/blog/gemini-wsl-mcp-gemini-subscription-local-linux-loop-guide.webp" alt="Gemini connector chained back to your Linux box" />

## What link does it actually wire up

The chain the author cqkking builds goes like this.

```text
Gemini web / mobile + official Custom connector
    -- HTTPS Streamable HTTP + OAuth 2.0 Bearer -->
HTTPS ingress via Tailscale Funnel or Cloudflare Tunnel or Caddy / Nginx
    -- 127.0.0.1:8765 -->
remote MCP server on WSL2 / Linux VPS / ARM board, systemd + 60s watchdog
    --> local dev env read / write / git / cargo / bash
    --> over Tailscale SSH or standard SSH, SCP to routers and VPS
```

Tailscale is the first choice. With it you need no public IP, get automatic HTTPS, and skip port forwarding.

No Tailscale? Fine too. Cloudflare Tunnel, Caddy, Nginx, the author ships templates for each.

One detail I like. It uses stateless HTTP plus OAuth tokens on disk. So a Windows reboot or a service crash costs nothing. systemd brings it back, Gemini's next tool call resumes, no re-auth. That kind of self-heal, do you not want it?

## Three steps, commands you can copy

The author gives a one-shot install.sh.

```bash
git clone https://github.com/cqkking/gemini-wsl-mcp.git ~/gemini-wsl-mcp
cd ~/gemini-wsl-mcp
bash install.sh --workspace /home/$USER/projects
```

Safe Mode by default, it auto-detects Tailscale and turns on Funnel. Setup builds a Python venv, generates strong random credentials, registers systemd and that 60s watchdog, then prints your connection details.

Then go to `gemini.google.com/customize/connectors`. Click +Custom. Set the MCP Server URL to your public domain plus /mcp. Expand advanced settings and paste OAUTH_CLIENT_ID and OAUTH_CLIENT_SECRET. On the approval page enter the ADMIN_PIN it gave you. Approve, then Connect.

After that, `@YourConnectorName` in any Gemini chat drives your WSL2 workspace and remote hosts.

To manage remote machines, edit hosts.json.

```json
{
  "router": "root@my-router.tail12345.ts.net",
  "vps-prod": "ubuntu@vps.example.com",
  "vps-custom-port": { "target": "root@203.0.113.10", "port": 2222 }
}
```

## The twelve tools, the permission matrix is the point

The README lists 12 MCP tools, split into Safe and Unrestricted tiers.

The browsing and editing set is list_dir, read_file, search_text, write_file, replace_in_file. Safe mode touches only inside WORKSPACE_ROOT. Unrestricted opens any path.

git_cmd and run_dev_cmd cover cargo, pytest, npm, make, go. Safe runs them through a subcommand allowlist.

The sharpest one is wsl_shell. It executes arbitrary `bash -lc`. In Safe mode it is off by default.

ssh_exec, scp_upload, scp_download handle cross-host work. Safe only reaches hosts you listed.

This table states the risk levels plainly. Default Safe welds shut "files stay in the workspace, commands pass an allowlist, arbitrary shell is off, SSH only hits registered hosts". Do you tear that layer down just to save clicks? That is a separate question.

## The security design is careful, but the real risk is at the edge

It stacks four defenses by default.

```text
OAuth 2.0 + PKCE S256 plus ADMIN_PIN, unauthenticated calls rejected
Safe Mode path containment in WORKSPACE_ROOT, subprocess shell=False with allowlists
.env and on-disk tokens created chmod 600 and gitignored
DNS-rebinding blocked via TransportSecuritySettings Host pinning
```

That is solid work at the transport and auth layer, finer than most self-hosted tools.

But the real risk is not in transport. It is at the tool edge.

You hand a live bash and a batch of SSH hosts to a cloud model to call as tools. Even in Safe mode, a malicious instruction buried in a repo file or a web page could drive ssh_exec against a host in hosts.json. Switch to Unrestricted and it is wide open.

My call, from common sense not the README: keep secrets out of hosts.json, do not put machines with cloud keys or SSH private keys in there, and run Unrestricted only on a disposable box. This is the inherent cost of exposing a shell-and-SSH agent to public input, no clean connector removes it. Do you accept that risk ledger?

## Read the preconditions before you lean on it

It is very new. 17 commits, one author. I searched online and could not find a second person who ran it smoothly and wrote it down. Fine to pilot, do not make it team infrastructure yet, agreed?

What trips people first?

The +Custom connector itself. Google rolls it out per account and region. Many accounts have no +Custom entry in Gemini settings at all. For those people the whole thing is moot. Check that your account can see the entry before you touch the install script.

You also need a public HTTPS ingress. A Tailscale account with Funnel, or your own domain plus a reverse proxy. Home broadband behind CGNAT is easiest through Tailscale.

One more thing, Safe mode bans wsl_shell, so anyone expecting arbitrary bash gets blocked on first try. Flip UNRESTRICTED_MODE in .env and restart to get that freedom, and that switch is exactly the gate on the risk above.

Pure Linux desktop users gain little. You already have a shell. It mainly serves two crowds, the Windows people, and those who want to drive remote machines from a phone or web chat.

## So who should wire it up

A bounded call, no sermon.

Should wire it: you write Rust or Go on Windows and are done with PowerShell and WSL path grief. You already pay for Gemini. You want to send one line from your phone and have it run build and test on a local Linux, then push the artifact to an OpenWrt router. That profile is exactly who gemini-wsl-mcp fits.

Should not: pure Linux desktop. An account with no +Custom. Anyone unwilling to expose a box to public HTTPS. The first two are hard gates you cannot clear. The last one, you should refuse yourself, right?

If you try it, go this way.

Start in Safe Mode, WORKSPACE_ROOT wrapping one throwaway project, confirm OAuth re-login-free resume and the watchdog truly work on your machine and the edit, build, test loop closes.

Add one test remote host to start, keep production out of hosts.json. Only once the chain is stable decide whether to trade that for Unrestricted on a dedicated box.

To be blunt, it invents nothing new. It takes a connector that already officially exists, wires the missing path back to your local Linux through MCP, and does the unglamorous work of least privilege and self-healing restarts. MIT, commands public, gotchas written in the README. For a 17-commit solo project that restraint is rare. If your hands already hold the Windows-plus-Gemini combo, is it not worth half an hour to hook it up and try? I lean yes.

Primary repo `github.com/cqkking/gemini-wsl-mcp`, V2EX thread `v2ex.com/t/1267191`.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/gemini-wsl-mcp-gemini-subscription-local-linux-loop-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

