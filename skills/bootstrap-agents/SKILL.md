---
name: bootstrap-agents
description: Scaffold complete multi-agent orchestration infrastructure for any project. Creates MCP dashboard server, real-time Next.js dashboard, WS command relay, 6 infrastructure agents (guardian, infra-doctor, supervisor, project-manager, edge-case-architect, rate-limiter), safety hooks, and OpenUI skill. Run once per project.
---

# Bootstrap Multi-Agent Infrastructure

You are scaffolding a complete agent orchestration system. Work through all 4 phases sequentially. Do NOT skip steps. Verify each phase before proceeding.

## Setup

Detect the project name: read the nearest `package.json` `name` field, or use the directory name. Store as `{PROJECT}`. Replace all `{PROJECT}` placeholders in reference templates with this value.

## Phase 1: Dashboard + Servers

### 1.1 MCP Dashboard Server

1. `mkdir -p mcp-dashboard`
2. Read `references/mcp-server-template.md` — create `mcp-dashboard/server.mjs` with exact code, replacing `{PROJECT}`
3. Create `mcp-dashboard/package.json` from the template
4. Run `cd mcp-dashboard && npm install`

### 1.2 Next.js Dashboard App

1. Run: `npx create-next-app@latest dashboard --ts --tailwind --app --src-dir --no-import-alias --skip-install`
2. `cd dashboard && npm install @openuidev/react-lang @openuidev/react-ui @openuidev/react-headless @xyflow/react openai ws zod`
3. `npm install -D @types/ws`
4. Read `references/dashboard-library-template.md` — create `dashboard/src/dashboard-library.tsx` following the component spec exactly. Use `defineComponent` and `createLibrary` from `@openuidev/react-lang`. The theme, 13 components, library export, and agent color system must match the spec.
5. Create `dashboard/src/app/layout.tsx`:
   - Import `@openuidev/react-ui/components.css` for MarkDownRenderer styles
   - Add `<link>` for `@xyflow/react` CDN CSS
   - Set metadata: title="{PROJECT} Dashboard", description="Multi-Agent Orchestration"
6. Read `references/api-routes-spec.md` — create ALL API routes:
   - `src/app/api/stream/route.ts` (SSE + JSONL persistence + POST broadcast)
   - `src/app/api/logs/route.ts` (read JSONL with agent/phase filters)
   - `src/app/api/health/route.ts` (health probe)
   - `src/app/api/chat/route.ts` (WS proxy to claude -p)
   - `src/app/api/command/route.ts` (GET/POST/DELETE command queue)
   - `src/app/api/config/route.ts` (return WS_URL env)
7. Create `dashboard/src/app/page.tsx` — three-panel layout:
   - **Left sidebar** (260px): project title, nav tabs (Activity Feed, Agent Flow, Agent Grid), agent list with auto-colors
   - **Main content** (flex): renders log entries via `<Renderer response={log.markup} library={dashboardLibrary} />` from `@openuidev/react-lang`. SSE connection to `/api/stream` for live updates. Tabs filter by phase.
   - **Right chat panel** (380px): uses `ChatProvider` + `useThread` from `@openuidev/react-headless` for Claude chat. Uses `MarkDownRenderer` from `@openuidev/react-ui` for assistant messages. Connects to `/api/chat`.
   - Import `ThemeProvider` from `@openuidev/react-ui`, wrap the app, set mode from system preference
   - Add scoped CSS for `.chat-markdown` to compact markdown in chat bubbles
8. Create `dashboard/src/components/CommandInput.tsx` — WS client input with connection status, suggestions, thinking output panel
9. Create `dashboard/src/components/AgentFlowGraph.tsx` — lazy-loaded `@xyflow/react` visualization of agent activity
10. `mkdir -p data` in project root (for agent-log.jsonl persistence)

### 1.3 WebSocket Command Server

1. Read `references/ws-server-template.md` — create `ws-server.mjs` at project root with exact code
2. Detect `claude` CLI path: `which claude`
3. Set PROJECT_DIR to current working directory

### 1.4 Docker Setup

1. Create `dashboard/Dockerfile`:
   ```dockerfile
   FROM node:22-alpine
   WORKDIR /app
   COPY package.json package-lock.json ./
   RUN npm ci
   COPY . .
   RUN npm run build
   EXPOSE 3000
   CMD ["npm", "start"]
   ```
2. Create `docker-compose.yml`:
   ```yaml
   services:
     dashboard:
       image: {PROJECT}-dashboard:latest
       container_name: {PROJECT}-dashboard
       ports:
         - "3000:3000"
       volumes:
         - ./data:/app/data
       environment:
         - WS_URL=${WS_URL:-}
         - WS_INTERNAL_URL=${WS_INTERNAL_URL:-ws://localhost:3002}
       restart: unless-stopped
   ```

### 1.5 Verify Phase 1

Run `cd dashboard && npm run build`. If it fails, fix errors (max 3 attempts). Do NOT proceed until build passes.

## Phase 2: Agents + Hooks

### 2.1 Infrastructure Agents

1. `mkdir -p .claude/agents`
2. Read `references/agent-templates.md` — create all 6 agents:
   - `.claude/agents/guardian.md`
   - `.claude/agents/infra-doctor.md`
   - `.claude/agents/supervisor.md`
   - `.claude/agents/project-manager.md`
   - `.claude/agents/edge-case-architect.md`
   - `.claude/agents/rate-limiter.md`
3. Replace `{PROJECT}-dashboard` with actual MCP server name in all frontmatter

### 2.2 Safety Hooks

1. Read `references/hooks-template.md` — create `.claude/settings.json`
2. If settings.json already exists, MERGE hooks (don't overwrite existing hooks)

### 2.3 Verify Phase 2

Validate: all 6 agent .md files exist with valid YAML frontmatter. Validate settings.json is valid JSON.

## Phase 3: Skills + Memory

### 3.1 OpenUI Dashboard Skill

1. `mkdir -p .claude/skills/openui-dashboard`
2. Read `references/openui-skill-template.md` — create `.claude/skills/openui-dashboard/SKILL.md`
3. Replace `{PROJECT}` in MCP tool names

### 3.2 Memory Bootstrap

1. Create memory directory (the auto-memory system handles this via CLAUDE.md)
2. No files needed — memory accumulates organically

## Phase 4: Configuration

### 4.1 MCP Registration

Create or update `.mcp.json`:
```json
{
  "mcpServers": {
    "{PROJECT}-dashboard": {
      "command": "node",
      "args": ["mcp-dashboard/server.mjs"],
      "env": {
        "DASHBOARD_URL": "http://localhost:3000"
      }
    }
  }
}
```

### 4.2 CLAUDE.md Session Startup

Append to existing CLAUDE.md (or create one):

```markdown
## Session Startup (MANDATORY)

On EVERY new session, immediately spawn these background agents before doing anything else:

1. **guardian** — continuous monitoring (CronCreate every 5m). Scans for anti-patterns, verifies hooks.
2. **infra-doctor** — one-shot health check. Verifies dashboard, WS server, containers, tunnels.
3. **supervisor** — continuous monitoring (CronCreate every 5m). Monitors agent compliance, flags silent agents.

Also verify MCP tools by calling `mcp__{PROJECT}-dashboard__dashboard_health`. If it fails, check `.mcp.json`.

Do NOT wait for user input. Do NOT ask permission. Just spawn them.
```

### 4.3 Git Configuration

Append to `.gitignore`:
```
data/
.next/
node_modules/
.env
.mcp.json
```

### 4.4 Root package.json

Add scripts to root `package.json` (create if needed):
```json
{
  "scripts": {
    "ws-server": "node ws-server.mjs",
    "dashboard:dev": "cd dashboard && npm run dev",
    "dashboard:build": "cd dashboard && npm run build"
  }
}
```

## Phase 5: Final Verification

1. Run `cd dashboard && npm run build` — must pass
2. Print summary of everything created:
   - File count and paths
   - MCP server name
   - Agent names
   - Hook count
   - Next steps: "Run `node ws-server.mjs` to start the WS relay, then `cd dashboard && npm run dev` for the dashboard"

## What This Does NOT Create

This skill creates generic infrastructure only. It does NOT create:
- Domain-specific agents (you create these for your project)
- Domain-specific skills (you create these for your workflows)
- Domain-specific slash commands
- Browser automation rules
- Any business logic

After bootstrapping, add your own agents in `.claude/agents/` and skills in `.claude/skills/` for your specific use case.
