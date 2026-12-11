<div align="center">

🌐 [简体中文](./README.md) · **English**

# WeChat ClawBot × Codex
### Codex WeChat ClawBot Bridge

**Send a WeChat message. Your local Codex actually does the work — and the result comes back.**
**在微信里发一句话，让本机的 Codex 真正把活干完。**

**ClawBot** → **OpenClaw** → **Model** → **Codex CLI** → **WeChat reply**

[![Codex Skill](https://img.shields.io/badge/Codex-skill-111111?style=flat-square&logo=openai&logoColor=white)](./SKILL.md)
[![WeChat](https://img.shields.io/badge/WeChat-ClawBot-07C160?style=flat-square&logo=wechat&logoColor=white)](#requirements)
[![OpenClaw](https://img.shields.io/badge/OpenClaw-gateway-D96B43?style=flat-square)](#requirements)
[![Loopback Only](https://img.shields.io/badge/network-loopback%20only-9B3B48?style=flat-square)](#security)
[![MIT](https://img.shields.io/badge/license-MIT-6E6A63?style=flat-square)](./LICENSE)

**"The task exited 0" is not the same as "the message reached my WeChat."**<br>
The chain has four links: WeChat ClawBot, the OpenClaw gateway, a conversation model, and the Codex CLI. If any one of them breaks, the symptom is often just "WeChat keeps showing typing…" while the logs look perfectly fine.<br>
This skill does exactly one thing: it helps you make those four links **actually connect, actually verify, and actually debug** — from configuration to the `workspace-write` sandbox to a three-part answer for "why is it so slow."

[Why this skill](#why) · [What it does](#features) · [30-second install](#quick-start) · [Under the hood](#how-it-works) · [Security](#security)

<sub>Loopback only · no public / LAN / port-forward exposure · no API keys recorded anywhere</sub>

</div>

---

> **TL;DR** — A Codex skill for the local WeChat ClawBot → OpenClaw → conversation model → Codex CLI → WeChat loop. It proves delivery by an actual completion message in WeChat rather than a task exit code, runs file-writing jobs under a `workspace-write` sandbox in an isolated git directory, keeps the gateway on loopback, backs up configuration before changing it, and splits "it's slow" into model routing, Codex cold start, and Codex execution.

<a id="why"></a>

## 😮‍💨 Why this skill?

Wiring an AI into WeChat is genuinely appealing: **you type one line on your phone and Codex on your computer does the work.** Once it runs, though, the problems are almost never "can it run" — they're "which link is actually broken":

| Real-world trap | How this skill fixes it |
| --- | --- |
| **It looks connected but nothing comes back.** The task log says success; WeChat shows nothing. | **Three-condition acceptance:** the WeChat channel is connected, Codex runs in its own separately authenticated worker home, and a test task actually creates the file **and** its completion message appears in the WeChat conversation. Anything less is not success. |
| **A read-only sandbox can't write files.** Codex reports "done", yet the target file doesn't exist. | **Enforce `workspace-write`:** file-writing jobs must use a writable sandbox; a read-only run simply cannot create files. |
| **Public exposure "for convenience":** the gateway bound to `0.0.0.0`, plus port forwarding or Tailscale. That puts local code execution on the internet. | **Loopback first:** bind `127.0.0.1` by default; no public URL, LAN binding, or port forwarding unless you explicitly ask. |
| **Keys leak into prompts or logs.** A quick `echo $API_KEY` while debugging and the secret lives in shell history forever. | **A strict no-secrets discipline:** never request, print, copy, or place model/API keys in prompts, logs, skill files, or shell history. |
| **"It's slow" with no idea where.** Routing, Codex cold start, and Codex execution blur together, so you change the wrong thing. | **Three-part diagnosis:** split into conversation-model routing, Codex cold start, and Codex execution before touching anything. A persistent typing indicator is not proof of failure. |
| **A config edit breaks the gateway.** No backup, no validation, straight to restart — and it won't come up. | **Back up, validate, then restart**, and recheck service status afterwards. |

It doesn't sell the fantasy of "a universal AI inside WeChat." It guarantees that **when you say "it's set up", it truly is.**

---

<a id="features"></a>

## ✨ What it does

### 1) ✅ Verify before claiming success

Before changing any configuration, the skill inspects the installed OpenClaw service and the current channel/model status. A working result requires all three:

1. **The WeChat channel is connected.**
2. **Codex runs in its own separately authenticated worker home**, not with the desktop session's ambient credentials.
3. **A test task actually creates the requested file, and its completion message appears in the WeChat conversation.**

> A task exit code or a gateway log is **not** delivery evidence. When delivery cannot be observed directly, the skill asks for a screenshot instead of guessing.

### 2) 🔒 Safe local configuration

- Keep the gateway bound to **loopback**. Do not enable a public URL, LAN binding, Tailscale exposure, or port forwarding unless the user explicitly asks.
- Never request, print, copy, or place model/API keys in prompts, logs, skill files, or shell history.
- **Back up before a meaningful configuration change**, preserving existing settings.
- Restart the gateway only after a validated edit, then **recheck service status** rather than assuming it came back.

### 3) 🧪 Correct Codex worker behavior

- **Scratch work:** initialize an isolated temporary directory as a minimal Git repository before launching Codex, so your project stays clean.
- **File-writing jobs must use the `workspace-write` sandbox.** A read-only run cannot create files — this is the most common source of false success.
- **Small, explicitly named file tasks:** accept on exactly three things — Codex completes, the target file exists, and its content matches the request. No byte-level comparison, no network diagnostics, and no second retry unless there is an actual error.
- **Larger project work:** use a verified project worktree and preserve the user's existing changes.
- **Communication rhythm:** tell the user promptly when Codex starts, then send one concise result on completion or failure. No progress spam.

### 4) ⏱️ Diagnosing slowness with three buckets

"It's slow" is almost always three different things conflated:

| Where it's slow | How to tell | What to do |
| --- | --- | --- |
| **Conversation-model routing** | A long pause between sending the message and Codex starting | Use a faster conversation model for routine routing; keep Codex as the executor |
| **Codex cold start** | The wait right after the process launches, before the first token | It's startup cost — don't misread it as slow execution |
| **Codex execution** | Time actually spent doing the task | Read the task record and real worker output, not the typing animation |

> A persistent "typing" indicator is **not** proof of failure. Check the task record and actual worker output before changing anything.
> If an existing conversation keeps an older model selection, **start a new chat session** before measuring the improvement — otherwise you're benchmarking the old config.

### 5) 🎯 How to trigger it

- Call `$wechat-clawbot-codex` in Codex.
- "Check the connectivity between WeChat ClawBot, OpenClaw, and Codex."
- "WeChat isn't receiving results — find out which link is broken."
- "Codex is running in a read-only sandbox and the file wasn't written."
- "Why is it so slow between my WeChat message and Codex starting?"

---

<a id="quick-start"></a>

## ⚡ 30-second install

### 1. Install into your Codex skills directory

The repository root **is** the skill, so clone it straight into the target folder:

```bash
git clone https://github.com/Melinda-Mel/Codex-Wechat-Clawbot-Bridge.git \
  ~/.codex/skills/wechat-clawbot-codex
```

Restart Codex, or call `wechat-clawbot-codex` in a new conversation.

### 2. Confirm all four prerequisites

```text
□ OpenClaw is installed and running
□ The Tencent WeChat OpenClaw plugin is installed and logged in
□ The Codex CLI is logged in separately (not borrowing the desktop session)
□ A usable conversation model provider is configured
```

If any of these is missing, the chain won't work. The skill checks the current state first instead of editing config blindly.

### 3. First prompt: inspect, don't change

```text
Use $wechat-clawbot-codex to check WeChat ClawBot → OpenClaw → Codex connectivity.
Tell me link by link which parts are healthy and which are not, and change nothing yet.
```

### 4. Run one minimal real acceptance test

```text
In an isolated temp directory, have Codex create hello.txt containing "clawbot ok",
then confirm: the file exists, the content is correct, and the completion message
actually appears in my WeChat conversation.
```

That single prompt covers the three places where false success hides: writable sandbox, real Codex execution, and real WeChat delivery.

---

<a id="how-it-works"></a>

## 🛠️ Under the hood

```text
┌──────────────────────────────  The chain  ──────────────────────────────┐
│                                                                         │
│   WeChat app                                                            │
│      │  you send one message                                            │
│      ▼                                                                  │
│   WeChat ClawBot                      ← Tencent WeChat OpenClaw plugin  │
│      │                                                                  │
│      ▼                                                                  │
│   OpenClaw gateway (bound to loopback) ← local service, not a webhook   │
│      │                                                                  │
│      ▼                                                                  │
│   Conversation model (routing and phrasing)                             │
│      │                                                                  │
│      ▼                                                                  │
│   Codex CLI (separately authenticated worker home)                      │
│      │  runs inside a temp git dir or a project worktree                │
│      │  workspace-write sandbox                                         │
│      ▼                                                                  │
│   Result message delivered back to the WeChat conversation              │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

**The skill's own decision loop:**

```text
Inspect current state (service / channel / model / Codex auth)
      │
      ├─ something missing → say which link, make the minimal change (back up first)
      │
      ├─ chain looks healthy → run one test task
      │                          │
      │                          ├─ file exists + content correct + WeChat got the message → success
      │                          └─ any condition fails → isolate the broken link, then fix
      │
      └─ slow → split into routing / cold start / execution, fix the right one
```

**Why emphasize "separately authenticated worker home"?** Because a desktop Codex session's ambient credentials aren't necessarily inherited by a background worker. If the worker borrows the desktop session's credentials, everything can look fine locally while the real background execution fails authentication — the most subtle failure mode in this chain.

---

## 📁 Repository layout

```text
Codex-Wechat-Clawbot-Bridge/
├── SKILL.md      # the skill itself: verification, config, worker behavior, diagnosis
├── README.md     # Chinese README
├── README.en.md  # English README (this file)
└── LICENSE       # MIT
```

Where it lives once installed:

```text
~/.codex/skills/wechat-clawbot-codex/   # the repository contents go here
```

---

<a id="security"></a>

## 🔒 Security & privacy

This chain connects "execute code on this machine" to "triggerable from WeChat," so the boundaries must be explicit:

- **Loopback by default.** No public URL, no LAN binding, no Tailscale exposure, no port forwarding — unless you explicitly ask.
- **No key handling.** Never request, print, copy model/API keys, and never let them appear in prompts, logs, skill files, or shell history.
- **Back up before changing.** Any meaningful configuration edit is preceded by a backup that preserves your existing settings.
- **Controlled write scope.** File-writing jobs run in a `workspace-write` sandbox; scratch work uses a one-off temp directory, project work uses a separate worktree, and your existing changes are preserved.
- **Validate before restarting.** Restart the gateway only after the edit validates, then recheck service status.
- **No credentials in this repo.** No API key, no token, no account data.

> ⚠️ This is a **local-machine integration**, not a public webhook service. If your goal is "anyone can invoke my machine through WeChat," that is not the design goal here — think carefully about the exposure surface before you build it.

---

## 🚧 What it doesn't do

| Does not | Why |
| --- | --- |
| ❌ Install or log in to OpenClaw / the WeChat plugin for you | Environment prerequisites, done by you |
| ❌ Bind your WeChat account or scan the login QR | Account operations are always human tasks |
| ❌ Expose public access by default | The safe default is loopback; exposure must be explicit |
| ❌ "Prove" delivery from logs | Only a real completion message in WeChat counts |
| ❌ Bypass Codex's separate authentication | The worker must run in its own authenticated environment |

<a id="requirements"></a>

## 📋 Requirements

Installed and configured already:

- **OpenClaw** (local gateway)
- **The Tencent WeChat OpenClaw plugin** (WeChat channel)
- **Codex CLI**, logged in **separately**
- **A usable conversation model provider**

---

## 🤝 Contributing

Issues and PRs welcome:

- **Debugging cases** — hit an unusual false-success or authentication issue? Add it to the verification section of `SKILL.md`.
- **Platform support** — OpenClaw service management differs across systems; documentation improvements are welcome.
- **Chain evolution** — when the WeChat plugin or OpenClaw changes channel behavior, update how status is read.
- If it saved you that afternoon of "the log says success, WeChat has nothing," a ⭐️ helps the next person find it.

## 📄 License

[MIT](./LICENSE) © Codex-Wechat-Clawbot-Bridge contributors

<div align="center">
<sub>WeChat is a trademark of Tencent; OpenClaw and Codex belong to their respective owners. This is an independent third-party skill and is not affiliated with any of them.</sub>
<br><br>
<sub>If it's not in the chat, it didn't happen.</sub>
</div>
