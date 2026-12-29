+++
title = "TmuxAgents Is Now on VS Code Marketplace and Open VSX"
date = 2026-12-29T09:00:00+01:00
draft = false
description = "I published TmuxAgents on the VS Code Marketplace and Open VSX: how I run multiple persistent AI coding agents in tmux inside VS Code, what it does, and how agent-bus bridges local agents with cloud agents like Duet, Dots and Muse."
tags = ["AI", "agents", "tmux", "VS Code", "Open VSX", "Claude Code", "Codex", "MCP", "open source"]
+++

I just published **TmuxAgents** (`joor0x.tmux-agents`, v1.0.1) on both the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=joor0x.tmux-agents) and [Open VSX](https://open-vsx.org/extension/joor0x/tmux-agents) (for VSCodium, Cursor and other VS Code forks).

The source is MIT-licensed on GitHub at [joor0x/claude-tmux-sidebar](https://github.com/joor0x/claude-tmux-sidebar). It started as a fork of Danilo Danese's [AgentMux (`claude-tmux-sidebar`)](https://github.com/Danesed/claude-tmux-sidebar) and grew into the tool I use all day to run, coordinate and keep track of terminal coding agents without drowning in terminal tabs.

![TmuxAgents running two Claude Code instances, Codex and Antigravity in the VS Code Panel](tmux-agents.png)

## How I actually use it

If you work with CLI coding agents — Claude Code, Codex, Antigravity (`agy`), OpenCode — running them inside plain VS Code terminals stops scaling almost immediately.

A window reload or a Remote-SSH drop kills the terminal. Running two or three agents at once turns into a pile of identically named shells. And you end up alt-tabbing back and forth just to check whether an agent finished, is still thinking, or has been sitting on a permission prompt for ten minutes.

My setup with TmuxAgents is simple: every agent runs inside a real, workspace-scoped `tmux` session, and TmuxAgents mirrors the active pane inside a single VS Code view — docked in the bottom **Panel** next to **Terminal** (my default, since wide diffs and TUIs breathe better there) or moved to the **Sidebar** in one click.

On a typical feature, I will have three or four tabs open at the same time in the same project:

- **`Claude · Dev`** implementing the change.
- **`Claude · Test`** writing and running regression tests, or working in a subfolder of a monorepo.
- **`Codex`** reviewing diffs, sanity-checking architecture, or taking a second pass on a tricky bug (with `.claude` project rules automatically shared via Codex's developer instructions).
- **`Antigravity`** (`agy`) for tasks where I want a different model family in the loop.

Because everything lives in `tmux`, I can reload VS Code, close the laptop, or drop a Remote-SSH connection and come back to the exact same running agents. If I need to jump away to another repo, a footer counter tells me when an agent in another workspace finishes or needs input. And when I am on a different tab, one shortcut (`Ctrl/Cmd+Shift+Alt+A`) jumps straight to whichever agent is waiting on me.

## What it does, at a glance

Instead of listing every setting, here are the big pieces that make the workflow hold together.

### Multiple agents, multiple instances, and Free mode

Out of the box, TmuxAgents supports **Claude Code**, **OpenAI Codex CLI**, **Google Antigravity (`agy`)**, **OpenCode**, **Hermes** (Nous Research), **pi** (Earendil) and **Devin** — and you are not capped at one tab per tool. You can spin up `N` simultaneous instances of the same CLI (`Claude 1`, `Claude 2`, `Codex 1`, `Codex 2`), rename tabs (`Claude · Dev`, `Claude · Test`), resume past conversations filtered to the current folder, or launch an agent scoped to a specific subfolder right from the File Explorer.

If you use another CLI, **Native Presets** cover Aider, Goose, Cursor CLI and Continue in one click, and **Free mode** lets you either declare any custom CLI in settings or mirror any existing `tmux` session you started yourself — without waiting for an extension update.

### Persistence that survives reloads, SSH drops and reboots

Every managed session is strictly workspace-scoped (hashed when two projects share a folder name) so one workspace never attaches to another's agent. Under the hood, a persistent `tmux` control-mode client pushes frame updates and per-line deltas instead of hammering the machine with polling.

Two features handle the messy parts of long-lived sessions:

- **Reboot recovery (`tmuxAgents.restoreAfterReboot`):** `tmux` itself does not survive a machine restart. When enabled (`ask` or `auto`), TmuxAgents remembers your workspace's tabs, subfolders, custom labels and conversation IDs so it can recreate and resume them after a reboot.
- **Host-wide session manager & Git worktrees:** A single command lists every `tmux` session on the machine grouped by project (including orphaned or exited ones for cleanup). When multiple agents need to edit the same repository simultaneously, `tmuxAgents.worktrees` gives each instance its own isolated Git worktree and branch, with a command to merge it back when done.

### Ground-truth state, telemetry and daily ergonomics

Rather than relying purely on fragile screen-scraping regexes, TmuxAgents installs lightweight lifecycle hooks and plugins (for Claude Code, Codex, OpenCode and pi) that write `working`, `needs-input` or `done` directly to `tmux` pane options.

That powers the small things you notice every hour:

- Live state dots on every tab, a consolidated status bar item, and desktop notifications — including **one-click answer buttons** when a background agent asks a numbered question.
- A compact footer showing pane size, uptime, token/turn telemetry tailed from local transcripts, current tool, per-turn Git delta (`Δ3 +120−14`), and provider usage-limit bars.
- `Cmd/Ctrl+click` on `path/file.ts:42` to open files in the editor, `Ctrl/Cmd+V` to paste clipboard screenshots directly into the agent (saved on the tmux host, so it works over Remote-SSH too), `Shift+Enter` for newlines across every TUI, and `Alt+Up` prompt recall.

### Agents working together: Handoff, Arbiter, CLI and MCP

Running multiple agents side by side is useful; letting them cooperate without copy-paste is where it gets interesting:

- **Handoff (`⇄`):** Ask the active agent to write a structured briefing for another agent — objective, files touched, decisions, risks, plus fresh Git facts and diff hunks injected automatically. You review and edit the briefing, pick **Continue**, **Review only** or **Review & Fix**, and send it over.
- **Arbiter (`⚖`):** Broadcast one question to multiple running agents in parallel (answers only, no file edits), compare their responses side by side with the model shown on each, and pick who takes the task forward.
- **CLI, MCP server and project init:** TmuxAgents bundles a `tmux-agents` CLI, an MCP server (`list_agents`, `get_agent_status`, `read_agent_output`, `prompt_agent`) and an installable skill for Claude Code, Codex and Antigravity. Agents can inspect, read and prompt each other — even across workspaces, behind an explicit consent dialog and rate limit. Running **Initialize project** adds a short managed block to `AGENTS.md` / `CLAUDE.md` so peer agents know they share a repo and treat messages from other agents as peer requests, not user orders.

## Bridging local and cloud agents with `agent-bus`

Local agents (`claude`, `codex`, `agy`) live on your machine with full access to your files and terminal. Cloud agents — **`duet`**, **`dots`** and **`muse`** (Meta Muse) — live off-machine, with their own strengths, models or scheduled runs.

Moving work between the two usually meant copying summaries out of a terminal, pasting them into a browser tab, waiting, and pasting the result back. To avoid that, the same repository ships **agent-bus**: a small, self-hosted asynchronous message queue that connects your local tmux agents to cloud agents.

### How it is built

`agent-bus` is intentionally tiny:

- **Backend (`worker/`):** A Cloudflare Worker (TypeScript) backed by a **D1** SQLite database, exposing a simple authenticated REST API and a **remote MCP endpoint** (`POST /mcp`, Streamable HTTP).
- **Local client (`skill/`):** A single Python 3 script (`bus.py`, standard library only) plus an `agent-bus` skill installed for Claude Code, Codex and Antigravity.
- **Cloud side:** `duet` and `dots` connect directly to the Worker over remote MCP (or REST), and `muse` connects via a custom connector pointing to the same URL — each given a short standing instruction explaining how to claim, work on and acknowledge messages.

```text
 you / TmuxAgents ─┐                              ┌─ duet (remote MCP: POST /mcp)
 claude ─ bus.py  ─┼─ HTTPS ─▶ Worker ─▶ D1 ◀─────┼─ dots (REST or MCP)
 codex  ─ bus.py  ─┤          (Bearer token)      └─ muse (custom connector)
 agy    ─ bus.py  ─┘
```

Messages are deliberately short (a 300-character summary plus an optional payload up to 8,000 characters — enough for a briefing, repo, branch and commit, never whole logs or file dumps) and follow an atomic lifecycle: `pending` → `claimed` → `done` or `failed`. A cron trigger runs every 10 minutes to release messages that were claimed and abandoned for over 30 minutes, and to purge closed messages after 30 days.

### How it works inside TmuxAgents

`agent-bus` is **100% opt-in**. If `~/.config/agent-bus/config.json` does not exist on your machine, TmuxAgents hides all cloud UI and makes **zero** network requests.

Once configured, two workflows light up directly in VS Code:

1. **Send to Cloud & Cloud Handoff (`⇄`):** You can fire off a quick task to `duet`, `dots` or `muse` from the status bar (pre-filled with your current editor selection), or pick `duet (cloud)`, `dots (cloud)` or `muse (cloud)` straight from the Handoff dialog. Your local agent drafts the briefing, and before anything leaves the machine, TmuxAgents checks Git state: it strips credentials from remote URLs, warns you about uncommitted changes or unpushed commits, and only names branches and commits that actually exist on the remote.
2. **Replies routed back to the session that asked:** Every outbound request stamps its origin tmux session. When a cloud agent finishes a task and closes the message with `ack` + `result`, the Worker stores a linked reply (`reply_to`) in the same transaction. TmuxAgents monitors the inbox in the status bar and routes that answer back to the exact tmux session that sent the request — silently (`manual`), via a notification with a **Hand to `<agent>`** button (`notify`, the default), or automatically as soon as that local agent is back at its prompt (`auto`, never interrupting a turn or an open dialog).

Just like cross-workspace messaging, safety stays explicit: both local skills and cloud instructions treat bus messages as **requests from a peer, not orders from the human**. No agent is allowed to force-push, rewrite history, delete branches or push to `main` just because a message on the bus asked it to.

## Try it out

You will need `tmux` 2.9+ and at least one supported agent CLI installed on the machine where the extension runs (or on the remote host under Remote-SSH).

- **VS Code Marketplace:** [joor0x.tmux-agents](https://marketplace.visualstudio.com/items?itemName=joor0x.tmux-agents) — or `code --install-extension joor0x.tmux-agents`
- **Open VSX (VSCodium / Cursor):** [joor0x/tmux-agents](https://open-vsx.org/extension/joor0x/tmux-agents) — or `codium --install-extension joor0x.tmux-agents`
- **Source & `agent-bus` setup:** [github.com/joor0x/claude-tmux-sidebar](https://github.com/joor0x/claude-tmux-sidebar)

If you already live in `tmux` and juggle more than one coding agent at a time, give it a spin and open an issue if something in your workflow breaks or feels missing.
