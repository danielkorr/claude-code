# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is the **public `anthropics/claude-code` repository**. It does **not** contain the source code of the Claude Code CLI (that ships via npm/installer). Instead it holds the project's public-facing assets:

- **Issue & PR automation** — GitHub Actions workflows plus Bun/TypeScript and bash scripts that triage, deduplicate, and lifecycle-manage GitHub issues.
- **Plugins** (`plugins/`) — a marketplace of official, example Claude Code plugins (commands, agents, skills, hooks).
- **Examples** (`examples/`) — sample hooks and `settings.json` configurations.
- **Dev container** (`.devcontainer/`) — a sandboxed environment for running Claude Code with a locked-down network firewall.
- **`CHANGELOG.md`** — the release changelog for the CLI itself.

Bug reports and feature requests for the CLI are filed here as GitHub issues; much of the tooling in this repo exists to manage those issues at scale.

## Running scripts

Scripts in `scripts/` are executed with **[Bun](https://bun.sh)**, not Node (note the `#!/usr/bin/env bun` shebangs). There is no `package.json`, build step, or test suite — scripts are run directly:

```bash
bun run scripts/sweep.ts            # enforce issue lifecycle timeouts
bun run scripts/sweep.ts --dry-run  # preview without making changes
```

Most scripts require a `GITHUB_TOKEN` environment variable and operate against the repo identified by `GITHUB_REPOSITORY` (`owner/repo`). Several support a `--dry-run` flag — prefer it when testing changes to automation.

## Issue automation architecture

The automation has three cooperating layers:

1. **Workflows** (`.github/workflows/`) — triggers. They run on schedules (e.g. `sweep.yml` twice daily) or on issue/PR events. Some invoke Bun scripts directly; others invoke `anthropics/claude-code-action` with a slash-command prompt and a pinned model.
2. **Scripts** (`scripts/`) — the logic. `.ts` files are deterministic Bun programs hitting the GitHub API; `.sh` files are thin, constrained CLI wrappers.
3. **Slash commands** (`.claude/commands/`) — prompts that the Claude-powered workflows execute (`/triage-issue`, `/dedupe`).

Key pieces:

- **`scripts/issue-lifecycle.ts`** is the **single source of truth** for lifecycle labels, their timeout windows (in days), close reasons, and nudge messages. `sweep.ts` and `lifecycle-comment.ts` import from it. Change lifecycle behavior here, not in the consumers.
- **`scripts/gh.sh`** is a deliberately **restricted wrapper** around the `gh` CLI. It only permits `issue view`, `issue list`, `search issues`, and `label list` with a small flag allowlist, and forbids `repo:`/`org:`/`user:` search qualifiers. When a command or agent needs to read GitHub issues, use this wrapper rather than raw `gh`, `web fetch`, or MCP — the slash commands assume it.
- **`scripts/edit-issue-labels.sh`** and **`scripts/comment-on-duplicates.sh`** are the only sanctioned write paths for the triage/dedupe commands. Workflows cap how many times these run via `CLAUDE_CODE_SCRIPT_CAPS` (e.g. `'{"edit-issue-labels.sh":2}'`).

When editing a slash command, keep its `allowed-tools` frontmatter in sync with the scripts it actually calls — the command is sandboxed to exactly those tools.

## Plugins

`plugins/` is a plugin marketplace. Every plugin is registered in **`.claude-plugin/marketplace.json`** (with its `source` path), and each plugin has its own **`.claude-plugin/plugin.json`** metadata. When adding or renaming a plugin, update both the per-plugin manifest and the top-level marketplace file.

Standard plugin layout (all subdirs optional except the manifest):

```
plugin-name/
├── .claude-plugin/plugin.json   # required metadata
├── commands/    # slash commands (markdown w/ frontmatter)
├── agents/      # specialized subagents (markdown)
├── skills/      # Agent Skills
├── hooks/       # event handlers
├── .mcp.json    # external MCP tool config
└── README.md
```

`plugins/README.md` maintains a human-readable table of all plugins — keep it consistent with `marketplace.json`. `plugins/plugin-dev/` and `plugins/hookify/` are themselves the canonical references for how to author plugins, hooks, and skills.

## Conventions

- **Line endings are LF**, enforced for all files (and explicitly for `*.sh`) via `.gitattributes`. Do not introduce CRLF.
- Slash commands and agents are **markdown files with YAML frontmatter** (`description`, and for commands `allowed-tools`). Follow the existing files' style.
- Workflows pin the Claude model explicitly via `claude_args` / `--model`; the model can differ per workflow (e.g. triage uses an Opus model, the general `@claude` responder uses Sonnet).

## Dev container

`.devcontainer/` provides a network-restricted sandbox: `init-firewall.sh` runs as `postStartCommand` and locks outbound traffic to an allowlist (requires `NET_ADMIN`/`NET_RAW` caps). Use it when you want Claude Code to operate with constrained network access.
