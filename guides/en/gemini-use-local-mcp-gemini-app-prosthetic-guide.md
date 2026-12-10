---
title: gemini-use Architecture Notes - A 1 Star Runtime That Bolted Local Limbs onto Gemini App in Nine Releases Over Three Days
description: I tore down gemini-use against its README, DESIGN.md, nine releases and the whole source tree. It does not touch quota. It bolts a cross platform MCP runtime onto the Gemini App that already holds the quota. Grown from 15 tools to 25, how the symlink escape and repo level RCE that the v0.1.0 review confessed got welded shut one by one, what issues three and five reveal about the built in OAuth pairing, and who this thing is actually for.
pubDate: 2026-12-10
author: FreeAI Hub Admin
category: 架构剖析
tags:
  - MCP
  - Gemini
  - Agent Architecture
  - OAuth
  - Source Teardown
  - Architecture Notes
featured: false
---

> 📌 **Original Source**: This article is syndicated from [FreeAI Dog Official Platform](https://freeaidog.com/blog/gemini-use-local-mcp-gemini-app-prosthetic-guide/). For live LLM availability radar, latency benchmarks, and interactive API testers, visit the official site: [https://freeaidog.com/](https://freeaidog.com/).


For three days I kept my eye on a repo with one star, gemini-use.

V2EX, this morning 11:13, the author realwxg posted it. My first read said I knew this one already. Yet another thing that reverse proxies a big vendor quota out to feed other clients. I have seen too many of those. Lightly you get banned, heavily it is grey market.

After I finished the README, DESIGN.md, the nine releases and the entire source tree, the direction is the opposite.

It does not touch quota. In package.json the author writes it straight, The local prosthetic body for Gemini App. Bolt a set of local limbs onto the App. The quota still sits in the App's hand. What gemini-use does is let that hand finally reach your local files, terminal and git.

<img src="https://img.freeaidog.com/images/blog/gemini-use-architecture.webp" alt="gemini-use three tier runtime topology with PathGuard boundary" />

## 1. The release cadence is the real story

Repo created 12-07, already at v0.7.3 by 12-10 today. Three days, nine releases, fifteen commits.

I have scrolled past plenty of repos with a shiny README that never move for months. This one is not that.

Tool count is the tempo. v0.4.0 ships 15 tools. v0.6.0 grows to 21. v0.7.0 jumps to 25 in one step. Every release changelog lists which tool was added, which hole was fixed, how many tests were added. The author is really using it for his own work and open sourcing it on the side.

DESIGN.md is what made me take it seriously. That is the author's own P0 to P2 spec. In it he confesses, straight up, the seven problems a v0.1.0 review caught: hardcoded engine, path symlink escape, unbounded memory concatenation, orphan process tree leaks, fs_edit regex dollar breakage, git stash create missing untracked files, and repo level config RCE.

Writing your own first version's holes into a design doc, one by one, is behavior worth tearing down on its own.

## 2. PathGuard: the whitelist is welded, one escape hatch only

src/security/path-guard.ts, 148 lines.

On startup it runs fs.realpathSync over every whitelisted root to normalize. Existing files take the real path directly. New files walk up to the nearest existing parent and check there. A symlink trying to jump out? Line 103 throws SYMLINK_ESCAPE.

The POSIX root slash, the Windows drive root, the case insensitivity of APFS and NTFS, each gets a special case. This is not a guard bolted on with a copy pasted startsWith.

The only bypass is allowAllPaths. It is false from the constructor, hardcoded at line 49. Unless you flip it by hand, every read and write stays welded inside the whitelist.

The repo level RCE hole is plugged even better. Open a repo of unknown origin, and its bundled .gemini-use.yaml may only override three harmless keys: defaultProvider, defaultIsolation, maxOutputChars.

As for allowedRoots, allowAllPaths, security, providers, mcpServers, stateDir, every field that could raise privileges or smuggle a command is ignored, with a stderr warning logged.

Why single this one out? Because a malicious repo cannot grant itself rights through its own config. The lifeline stays in your global config.

## 3. The Git safety net: three counterintuitive details

git_checkpoint does not go through stash.

It builds a temporary GIT_INDEX_FILE, then runs read-tree HEAD, add -A, write-tree, commit-tree in order. Tracked and untracked together, captured into a ref under refs/gemini-use/checkpoints/. The whole way it never touches your own stash stack.

git_rollback is more restrained. It only runs git clean -fd, and pointedly leaves off -x.

Why is that worth a sentence? Losing one line of .env stings a coder worse than losing one change. That omitted -x is a call only someone who got burned makes.

git_diff blocks argument injection, fixed on purpose in v0.7.1. Any base ref starting with a dash is rejected as INVALID_INPUT. It also forces --no-ext-diff and --no-textconv, aligning with git_inspect. This landed in the release's Security Fix.

The shell side works the same way. On macOS and Linux it probes zsh, bash, sh, and uses an EXIT trap to write the current directory into a 0600 temp file to remember cwd. What on timeout? process.kill with a negative pgid takes the children down in one sweep.

On Windows it picks pwsh or powershell. taskkill with /T /F reaps the whole process tree, plus windowsHide to kill the flashing console. That is how the orphan process hole got filled.

Unbounded memory lands in the log buffer. In RAM it keeps only 20 percent head plus 80 percent tail, the full event stream goes to jsonl. On restart it reconciles zombie processes, ps on Unix like, tasklist on Windows. Task state lives in Node's built in node:sqlite, so there is zero C++ compile. The price is Node must be 22.13.0 or up.

## 4. Built in OAuth: the community issues say more than the README

v0.7.0 ships a full built in OAuth 2.0, to wire remote HTTPS up to the Windows desktop.

Say the standard names straight from the README and you know this is no toy. RFC 9728 oauth-protected-resource. RFC 8414 authorization-server. /oauth/register via DCR. /oauth/authorize forcing PKCE S256, plus RFC 8707 resource, plus CSRF. token and revoke both present.

The pairing window is closed by default. To connect, you must hand open a five minute window in the terminal. You verify an eight character one time passcode, Crockford Base32 encoded. Brute force locks, approval closes it immediately. Tokens are stored as hashes only in oauth.db, never in plaintext.

What actually convinced me is the three issues the community filed.

Issue three, filed by @huaiyanchen. OAuth pairing on Windows desktop 1.24.1 simply would not go through.

The author's v0.7.2 fix shows real craft. It allows three exact callback hosts: oauth-redirect, oauth-redirect-sandbox, oauth-redirect-test, all under googleusercontent. But strictly scoped to non-empty /r/ and /a/ paths.

What about the wildcard domain *.googleusercontent.com? Still rejected. URLs carrying userinfo or fragment? Rejected too. And it raised the per client redirect_uris cap from 5 to 10.

My read: the author did not take the lazy route and open a wildcard. Between letting the desktop connect and not leaving an open callback, he cut an exact boundary.

Issue five is finer. OAuth clients split into confidential and public. v0.7.3 gives them two totally different refresh strategies.

Confidential clients with a client_secret, including the Gemini Desktop App, keep a stable refresh token instead of rotating on every refresh. Why? To cure the false reuse_detected disconnects that distributed backends hit when they retry concurrently.

Public PKCE clients do the opposite: strict single use rotation, and on detecting reuse the whole token family is revoked. Plus a family_created_at column caps the refresh family at 90 days.

Handling public and confidential separately is not something you get by copying an OAuth tutorial. It means he understood where each client type's leak surface actually is.

## 5. Real config payload: one line on macOS, a whole stack on Windows

macOS is the easy one. The App connects to local MCP natively, --bridge recommended. It probes local /health, spawns a daemon if none, and multiple sessions reuse it.

```json
{
  "mcpServers": {
    "gemini-use": {
      "command": "/usr/local/bin/node",
      "args": ["/path/to/gemini-use/dist/index.js", "--bridge"],
      "env": {
        "GEMINI_USE_DAEMON_URL": "http://localhost:3847/mcp"
      }
    }
  }
}
```

Three build steps, verbatim from the README.

```bash
npm install
npm run build
npm test
```

One hurdle you cannot skip. If the App spawns the daemon directly, it inherits the macOS Seatbelt sandbox. It cannot reach the login keychain or the system TLS trust store. Run gh or SSH and you get x509: OSStatus -26276, or a plain HTTP 401.

The author's workaround: start npm run daemon in your own terminal first, then let --bridge reuse it. My bet is a first connect stalls right here.

Windows is the heavy part. Desktop 1.24.1 only accepts remote HTTPS MCP plus OAuth, the local stdio door is not open. To use it you drag out Tailscale Funnel for a permanent HTTPS host.

```text
node ./dist/index.js remote init
node ./dist/index.js oauth pair
node ./dist/index.js oauth status
node ./dist/index.js oauth revoke-all
```

remote init does four things behind one command. It runs tailscale funnel --bg 3847 for a fixed host. It initializes the hash-only oauth.db and tightens NTFS rights with icacls. It registers the GeminiUseDaemon login task for silent autostart. If 443 is taken, it falls back to 8443.

The ops side is complete, oauth and service subcommands all there. revoke-all can, offline, kick every remote client in one shot.

Is that worth it? I ran the numbers. For one idle subscription you stand up a whole tunnel plus OAuth plus autostart stack first. The author writes the Windows path this long not because he likes to fuss. The official desktop left only this one door.

## 6. Who it fits, and one command you must remember

First, where my judgment's material stops. I worked against the author's README, DESIGN.md, package.json and the changelogs of the nine releases, plus the bodies of issues three through five.

The release notes are all test counts and fix entries. v0.7.1 says tests went from 70 to 79. v0.4.0 was 13 suites, 32 cases.

Throughput or latency benchmarks? Not one posted. That part genuinely has no number yet. Do not treat this piece as a performance sign off.

The community has barely plugged in either. 1 star, 1 fork, issues only up to five. One author pushing hard, nine versions in three days, heat still at day zero.

Who it fits: someone whose Gemini quota truly idles and wants to turn the App from asking one question into a local workbench. Someone who wants the App to directly schedule agy, Claude Code, Codex, Kimi, Aider, t3code. Bolting limbs onto the App is its real positioning.

Who should not even think about it: anyone wanting to reverse proxy the quota out to Cursor or Cline. The author shut that path himself in the comments. Quota never leaves the App; the only direction is hanging MCP off gemini outward.

One last hard word. It is not a hack to freeload an interface. It is the local prosthetic for a client that is rich in quota but has no hands. The design density is worth a serious architecture teardown.

But if you truly wire it to the public net, confirm one thing before you start. Do you remember where the oauth revoke-all command lives? An OAuth pairing face that grew in three days dares to ship a window closed by default; it had better also leave you a one-shot unplug door.

---

> 💡 **Source & Live Radar**：
> - Originally published on [FreeAI Dog Official Blog](https://freeaidog.com/blog/gemini-use-local-mcp-gemini-app-prosthetic-guide/)
> - For real-time free LLM endpoint health check and latency benchmarks, visit [FreeAI Dog Availability Radar](https://freeaidog.com/radar/)

