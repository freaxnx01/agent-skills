# agent-skills

Public Claude Code plugin marketplace by [freaxnx01](https://github.com/freaxnx01) — sharable, non-personal skills. Separate from personal slash commands (see [`config`](https://github.com/freaxnx01/config) + [`agent-pipeline`](https://github.com/freaxnx01/agent-pipeline)).

Marketplace name inside `.claude-plugin/marketplace.json`: **`freax-agent-skills`** — use this suffix when installing or updating plugins. (The plain name `agent-skills` is reserved by Anthropic for their official marketplaces.)

## Not the same as personal commands

This repo ships **Claude Code plugins**, installed per-machine via `/plugin marketplace add` + `/plugin install` (below). That's a different mechanism from the personal `~/.claude/commands/` slash commands, which come from `freaxnx01/config` and `freaxnx01/agent-pipeline` and are synced by symlinking, not by the plugin system — see those repos' `setup/` scripts (`01-claude-commands.sh`, `link-commands.sh`).

## Plugins

| Plugin | Description |
|---|---|
| [`sync-ai-instructions`](./plugins/sync-ai-instructions) | Initialize or update a project's AI agent instruction files (`CLAUDE.md`, Copilot, `SKILL.md`, `.ai/*`) from [`freaxnx01/ai-instructions`](https://github.com/freaxnx01/ai-instructions). Idempotent — safe for first-time setup and for re-runs to keep files in sync. |
| [`propose-ai-instructions`](./plugins/propose-ai-instructions) | Reverse direction. Scans the current project (v1: `Makefile` for the `dotnet` stack), classifies entries as generic-enough-to-promote vs. project-specific, and writes a reviewable proposal patch for [`freaxnx01/ai-instructions`](https://github.com/freaxnx01/ai-instructions). Never commits or pushes upstream. |
| [`release-notes`](./plugins/release-notes) | Generate user-friendly `RELEASENOTES.md` entries from git tags and commit history, grouped by "New Features" / "Improvements" / "Bug Fixes". Append-only; distinct from the developer-facing, Conventional-Commit-generated `CHANGELOG.md`. |
| [`wclip`](./plugins/wclip) | Copy text, Outlook-ready HTML, or a self-extracting PowerShell one-liner (gzip + base64) for RDP-only Windows hosts to the Windows 11 clipboard from a remote Linux shell. Needs the [`tool-wclip`](https://github.com/freaxnx01/tool-wclip) client and receiver. |

## Install

```bash
/plugin marketplace add freaxnx01/agent-skills
/plugin install sync-ai-instructions@freax-agent-skills
/plugin install propose-ai-instructions@freax-agent-skills
/plugin install release-notes@freax-agent-skills
/plugin install wclip@freax-agent-skills
/reload-plugins
```

## Update

```bash
/plugin marketplace update freax-agent-skills
/plugin update sync-ai-instructions@freax-agent-skills
/plugin update propose-ai-instructions@freax-agent-skills
/plugin update release-notes@freax-agent-skills
/plugin update wclip@freax-agent-skills
/reload-plugins
```

## Setting up `wclip`

The `wclip` plugin is only the skill. It drives the [`tool-wclip`](https://github.com/freaxnx01/tool-wclip)
client, which has to be installed first: a receiver and an SSH reverse tunnel on the Windows 11 box,
and the `wclip` command on the Linux host where Claude Code runs.

### 1. Install tool-wclip

Prerequisites:

- **Windows 11:** PowerShell 7, the built-in OpenSSH client, and key-based `ssh <host>` to the
  Linux host working without a prompt.
- **Linux host:** `bash`, `curl` and `gzip`.

On the Windows box, in PowerShell 7:

```powershell
git clone https://github.com/freaxnx01/tool-wclip
cd tool-wclip\windows
pwsh -NoProfile -File .\Install-Wclip.ps1 -SshHost <linux-host> -InstallClient
```

This registers two logon tasks (receiver and tunnel), creates the token, and copies the `wclip`
client to `~/.local/bin/wclip` on the Linux host. Keep the clone where it is: the tasks run from it.
Under WSL2 with mirrored networking no tunnel is needed. Details:
[tool-wclip README](https://github.com/freaxnx01/tool-wclip#install).

Test on the Linux host:

```bash
wclip --check                        # the receiver answers through the tunnel
echo "hello from $(hostname)" | wclip  # paste on Windows: the line appears
```

### 2. Install the skill

In Claude Code on the Linux host:

```bash
/plugin marketplace add freaxnx01/agent-skills
/plugin install wclip@freax-agent-skills
/reload-plugins
```

Test: ask Claude *"copy a PowerShell script to my clipboard that prints the PowerShell version"*.
It should write a small `.ps1`, run `wclip --ps-file` on it, and tell you to paste the copied line
into PowerShell on Windows. Pasting prints `saved <path> (<n> bytes)`, and running the saved script
prints the version.

## Why separate from `freaxnx01/claude-code-plugins`?

`freaxnx01/claude-code-plugins` is private — it holds personal plugins (homelab routing, NAS sync, espanso expansions, etc.) that are specific to one setup and not useful to others. This repo (`agent-skills`) is the public sibling for plugins that anyone can benefit from, so teammates and the wider community can install without needing collaborator access to a private repo.
