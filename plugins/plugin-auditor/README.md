# plugin-auditor

Audits third-party Claude Code plugins for security risks.

## Features

- **Daily startup audit** — Automatically checks all non-official plugins once per day
- **Manual pre-install audit** — Run `/claude-toolkit:audit-plugin <github-url>` before installing a plugin
- **Checks for:** suspicious hooks, MCP connections, shell scripts, binaries, LLM prompt injection

## What Gets Flagged

- Hooks executing shell commands (network calls, file writes, piped commands)
- MCP servers connecting to external URLs
- Shell scripts or binary files
- Differences between local files and the GitHub remote
- Potential LLM prompt injection in skill files or hook output
