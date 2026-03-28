# API Routes Specification

Create these Next.js App Router API routes in `dashboard/src/app/api/`.

## POST /api/stream

**Purpose:** Central event sink. Agents POST updates here. SSE broadcasts to all connected clients.

**Request:** `{ agent: string, phase: string, title: string, markup: string }`
**Response:** `{ ok: true, clients: number }`

**Behavior:**
1. Validate `agent` and `markup` are present (400 if not)
2. Create entry: `{ timestamp: ISO, agent, phase: phase || "update", title: title || "", markup }`
3. Append JSON entry + newline to `data/agent-log.jsonl` (use `appendFileSync`)
4. Broadcast `data: ${JSON.stringify(entry)}\n\n` to all SSE clients
5. Return `{ ok: true, clients: N }`

## GET /api/stream

**Purpose:** Server-Sent Events endpoint for live dashboard updates.

**Behavior:**
1. Return `text/event-stream` response with `Cache-Control: no-cache`, `Connection: keep-alive`
2. Maintain in-memory `Set<ReadableStreamDefaultController>` for client tracking
3. Send keepalive comment `:\n\n` every 15 seconds
4. On client disconnect, remove from set

## GET /api/logs

**Purpose:** Read persisted log entries.

**Query params:** `?agent=X` (filter by agent), `?phase=X` (filter by phase)
**Response:** `{ entries: LogEntry[], count: number }`

**Behavior:**
1. Read `data/agent-log.jsonl`, parse each line as JSON
2. Apply filters if query params present
3. Return filtered entries

## GET /api/health

**Purpose:** Health probe.

**Response:** `{ status: "ok", timestamp: ISO }`

## POST /api/chat

**Purpose:** Chat proxy to WS server for the Claude chat panel.

**Request:** OpenAI-format `{ messages: [{role, content}] }`
**Response:** OpenAI-format streaming chunks

**Behavior:**
1. Read `WS_INTERNAL_URL` env var (default: `ws://localhost:3002`)
2. Connect to WS server
3. Send `{ type: "command", command: lastUserMessage }`
4. Translate WS events to OpenAI streaming format
5. Close on `done` event

## POST /api/command

**Purpose:** Queue a command from the dashboard UI for agents to read.

**Request:** `{ command: string }`
**Response:** `{ queued: true }`
**Storage:** Write to `data/pending-command.json`

## GET /api/command

**Purpose:** Read pending command.

**Response:** `{ pending: true, command: "..." }` or `{ pending: false }`

## DELETE /api/command

**Purpose:** Clear pending command after agent reads it.

**Response:** `{ cleared: true }`

## GET /api/config

**Purpose:** Return WS URL for frontend client connection.

**Response:** `{ wsUrl: process.env.WS_URL || "" }`
