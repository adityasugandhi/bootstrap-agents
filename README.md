# bootstrap-agents

A Claude Code skill that scaffolds complete multi-agent orchestration infrastructure for any project in a single command.

## What It Creates

```
mcp-dashboard/server.mjs          # MCP server with 8 tools (dashboard_post, stream_thought, a2a_send, etc.)
dashboard/                         # Real-time Next.js dashboard with OpenUI components, SSE streaming, chat panel
ws-server.mjs                     # WebSocket command relay (spawns claude -p, streams events)
docker-compose.yml                # Dashboard container setup
.claude/agents/                   # 6 infrastructure agents
.claude/settings.json             # Safety hooks (ESLint, .env blocker, build gates)
.claude/skills/openui-dashboard/  # OpenUI markup reference
.mcp.json                         # MCP server registration
```

## Agents Included

| Agent | Model | Purpose |
|-------|-------|---------|
| **guardian** | sonnet | Anti-pattern scanner, creates hooks, runs on 5m cron |
| **infra-doctor** | haiku | Health checks all infrastructure at session startup |
| **supervisor** | haiku | Monitors agent compliance, flags silent agents |
| **project-manager** | opus | Triage hub, reads error reports, spawns fixers |
| **edge-case-architect** | opus | Preflight analysis before major tasks |
| **rate-limiter** | haiku | Enforces configurable rate limits |

## Dashboard Features

- Real-time SSE streaming of agent activity
- OpenUI Lang component rendering (Stat, DataTable, Timeline, Alert, etc.)
- Chat panel with Claude (MarkDownRenderer for formatted responses)
- Agent Flow graph visualization (@xyflow/react)
- Command input with WebSocket connection
- Dark/light theme from system preference
- 3-panel layout: sidebar, main content, chat

## MCP Tools

| Tool | Purpose |
|------|---------|
| `dashboard_post` | Post OpenUI markup updates to dashboard |
| `dashboard_health` | Health probe |
| `dashboard_clear` | Wipe logs for fresh run |
| `stream_thought` | Lightweight progress streaming (no markup needed) |
| `a2a_send` | Agent-to-agent messaging |
| `a2a_read` | Read messages from other agents |
| `dashboard_read_command` | Poll for user commands from UI |
| `dashboard_clear_command` | Clear pending command |

## Installation

### Via SkillSync MCP

```
skillsmp_install_skill("adityasugandhi/bootstrap-agents")
```

### Manual

Copy the `SKILL.md` and `references/` directory to `.claude/skills/bootstrap-agents/` in your project, then run `/bootstrap-agents`.

## Usage

In any Claude Code session:

```
/bootstrap-agents
```

The skill runs 4 phases automatically:
1. **Dashboard + Servers** — MCP server, Next.js app, WS relay, Docker
2. **Agents + Hooks** — 6 infrastructure agents, safety hooks
3. **Skills + Memory** — OpenUI dashboard skill
4. **Config** — .mcp.json, CLAUDE.md startup, .gitignore

## Prerequisites

- Node.js >= 18
- Claude Code CLI
- npm or pnpm

## Session Startup

After bootstrapping, every new Claude Code session auto-spawns:
- **guardian** on 5-minute cron
- **infra-doctor** one-shot health check
- **supervisor** on 5-minute cron

## What This Does NOT Create

This creates generic infrastructure only. Add your own:
- Domain-specific agents
- Domain-specific skills and slash commands
- Business logic

## Tech Stack

- Next.js 16 + React 19
- @openuidev/react-lang (OpenUI component rendering)
- @openuidev/react-ui (MarkDownRenderer, ThemeProvider)
- @openuidev/react-headless (Chat hooks)
- @xyflow/react (Agent flow graph)
- @modelcontextprotocol/sdk (MCP server)
- WebSocket (ws)
- Zod (validation)

## License

MIT
