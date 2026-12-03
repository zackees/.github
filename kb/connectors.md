# Connectors Knowledge Base (`zackees`)

Reference for MCP and runtime connectors automatically wired by `clud` across Claude, Codex, and Antigravity sessions.

## Core Connectors

| Connector | Server / Tool | Purpose |
| --- | --- | --- |
| **Agent Bulletin Board** | `clud` MCP (`board_read`, `board_post`, `board_status`, `board_repos`, `board_whoami`) | Cross-agent coordination, steering messages, and worktree lease checks so parallel agents never stomp each other. |
| **Computer Use (Desktop/Browser)** | `cua` MCP (`list_windows`, `click`, `type_text`, `browser_*`) | Drive GUI apps and real browsers when no CLI/API exists. Load the `clud-computer-use` skill before desktop actions. |
| **Secret Catalog** | `lokr` MCP (`secret_status`, `list_secrets`, `request_secret`) | Check credential presence by name without reading secret values (`clud --allow-secrets`). |
| **GitHub / CI** | `gh` CLI (cached via `clud`'s ETag read broker) / `ghd` | Inspect PRs, issues, rulesets, and CI runs within GitHub API budgets. |
| **Session Dashboard / App Menu** | Gear icon in terminal overlay or `clud ui` | Inspect live process trees, active `SOUL.md` bindings (`Souls` tab), board occupancy, and session logs. |
