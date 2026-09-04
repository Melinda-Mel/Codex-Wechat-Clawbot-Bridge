---
name: wechat-clawbot-codex
description: "Configure, verify, diagnose, or optimize a local WeChat ClawBot that delegates coding tasks to Codex through OpenClaw."
---

# 微信 ClawBot Codex

Use this skill for the local workflow: WeChat ClawBot → OpenClaw → a conversation
model → Codex CLI → WeChat result. This is a local-machine integration, not a
public webhook service.

## Verify before claiming success

Inspect the installed OpenClaw service and current channel/model status before
changing configuration. A working result requires all three:

1. WeChat channel is connected.
2. Codex runs in its separately authenticated worker home, not the desktop
   session's ambient credentials.
3. A test task creates the requested file and its completion message appears in
   the WeChat conversation.

Do not claim that a message was delivered based only on a task exit code or a
gateway log. Ask for a screenshot if delivery cannot be observed directly.

## Safe local configuration

Keep the gateway bound to loopback. Do not enable a public URL, LAN binding,
Tailscale exposure, or port forwarding unless the user explicitly asks.

Never request, print, copy, or place model/API keys in prompts, logs, Skill
files, or shell history. Preserve existing configuration and create a backup
before a meaningful configuration change. Restart the gateway only after a
validated edit, then recheck service status.

## Codex worker behavior

For scratch work, use an isolated temporary directory initialized as a minimal
Git repository before launching Codex. Run file-writing jobs with the
`workspace-write` sandbox; a read-only run cannot create files.

For a small, explicitly named file task, require only: Codex completes, the
target file exists, and its content matches the request. Avoid byte-level
checks, network diagnostics, or a second retry unless there is an actual error.
For larger project work, use a verified project worktree and preserve the
user's existing changes.

Tell the user promptly when Codex starts, then send one concise result on
completion or failure. Do not spam progress updates.

## Diagnose slowness

Separate the delay into: chat-model routing, Codex cold start, and Codex
execution. A persistent “typing” indicator is not proof of failure. Check the
task record and actual worker output before changing anything.

Prefer a fast conversation model for routine routing while keeping Codex as the
executor. If an existing conversation keeps an older model selection, start a
new chat session before measuring the improvement.
