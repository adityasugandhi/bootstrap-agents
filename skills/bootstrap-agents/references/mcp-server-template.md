# MCP Dashboard Server Template

Create `mcp-dashboard/server.mjs` with this exact code. Replace `{PROJECT}` with the detected project name.

```javascript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";

const DASHBOARD_URL = process.env.DASHBOARD_URL || "http://localhost:3000";

const server = new McpServer({
  name: "{PROJECT}-dashboard",
  version: "1.0.0",
});

// Tool: Post update to the live dashboard
server.tool(
  "dashboard_post",
  "Post an update to the dashboard. Agents MUST call this after every significant action.",
  {
    agent: z.string().describe("Your agent name"),
    phase: z.string().describe("Current phase or category of work"),
    title: z.string().describe("Short title for this update"),
    markup: z.string().describe("OpenUI Lang markup string for the dashboard to render"),
  },
  async ({ agent, phase, title, markup }) => {
    try {
      const res = await fetch(`${DASHBOARD_URL}/api/stream`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ agent, phase, title, markup }),
      });
      const data = await res.json();
      return { content: [{ type: "text", text: JSON.stringify(data) }] };
    } catch (err) {
      return { content: [{ type: "text", text: `Dashboard POST failed: ${err.message}` }], isError: true };
    }
  }
);

// Tool: Check dashboard health
server.tool(
  "dashboard_health",
  "Check if the dashboard is running.",
  {},
  async () => {
    try {
      const res = await fetch(`${DASHBOARD_URL}/api/health`);
      const data = await res.json();
      return { content: [{ type: "text", text: JSON.stringify(data) }] };
    } catch (err) {
      return { content: [{ type: "text", text: `Dashboard health check failed: ${err.message}` }], isError: true };
    }
  }
);

// Tool: Clear dashboard logs for a fresh run
server.tool(
  "dashboard_clear",
  "Clear dashboard logs before starting a new run.",
  {},
  async () => {
    try {
      const { execSync } = await import("child_process");
      execSync("docker exec {PROJECT}-dashboard rm -f /app/data/agent-log.jsonl /app/data/latest-run.json");
      return { content: [{ type: "text", text: '{"cleared": true}' }] };
    } catch (err) {
      return { content: [{ type: "text", text: `Dashboard clear failed: ${err.message}` }], isError: true };
    }
  }
);

// Tool: Stream thinking/progress (lightweight, no markup needed)
server.tool(
  "stream_thought",
  "Stream your current thought process or progress to the dashboard. Call this frequently. Lightweight -- no OpenUI markup needed.",
  {
    agent: z.string().describe("Your agent name"),
    thought: z.string().describe("What you are currently doing or thinking"),
    status: z.string().optional().describe("Status: working, found, rejected, waiting, done, error"),
  },
  async ({ agent, thought, status = "working" }) => {
    try {
      const statusColors = { working: "active", found: "done", rejected: "failed", waiting: "pending", done: "done", error: "failed" };
      const s = statusColors[status] || "active";
      const ts = new Date().toLocaleTimeString([], { hour: "2-digit", minute: "2-digit", second: "2-digit" });
      const markup = `root = Dashboard([sec])\nsec = Section("${agent}", [flow])\nflow = Timeline([t1])\nt1 = TimelineStep("${ts}", "${status.toUpperCase()}", "${thought.replace(/"/g, "'").replace(/\n/g, " ")}", "${s}")`;

      await fetch(`${DASHBOARD_URL}/api/stream`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ agent, phase: "thinking", title: thought.substring(0, 60), markup }),
      });
      return { content: [{ type: "text", text: "ok" }] };
    } catch (err) {
      return { content: [{ type: "text", text: `Stream failed: ${err.message}` }], isError: true };
    }
  }
);

// A2A: Send message to other agents
server.tool(
  "a2a_send",
  "Send a message to other agents. Messages appear on the dashboard and are readable by all agents via a2a_read.",
  {
    from: z.string().describe("Your agent name"),
    to: z.string().describe("Target agent name, or 'all' for broadcast"),
    topic: z.string().describe("Topic: findings, request, handoff, thinking"),
    message: z.string().describe("The message content"),
  },
  async ({ from, to, topic, message }) => {
    try {
      const markup = `root = Dashboard([sec])\nsec = Section("${from} -> ${to}", [flow])\nflow = Timeline([t1])\nt1 = TimelineStep("${new Date().toLocaleTimeString([], { hour: "2-digit", minute: "2-digit", second: "2-digit" })}", "${topic}", "${message.replace(/"/g, "'").replace(/\n/g, " ")}", "done")`;
      const res = await fetch(`${DASHBOARD_URL}/api/stream`, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ agent: from, phase: "a2a", title: `${topic}: ${from} -> ${to}`, markup }),
      });
      const data = await res.json();
      return { content: [{ type: "text", text: JSON.stringify({ sent: true, ...data }) }] };
    } catch (err) {
      return { content: [{ type: "text", text: `A2A send failed: ${err.message}` }], isError: true };
    }
  }
);

// A2A: Read messages from other agents
server.tool(
  "a2a_read",
  "Read A2A messages from other agents.",
  {
    from: z.string().optional().describe("Filter by sender (optional)"),
    topic: z.string().optional().describe("Filter by topic (optional)"),
  },
  async ({ from, topic } = {}) => {
    try {
      let url = `${DASHBOARD_URL}/api/logs?phase=a2a`;
      if (from) url = `${DASHBOARD_URL}/api/logs?agent=${from}&phase=a2a`;
      const res = await fetch(url);
      const data = await res.json();
      let entries = data.entries || [];
      if (topic) entries = entries.filter((e) => e.title.includes(topic));
      return { content: [{ type: "text", text: JSON.stringify({ count: entries.length, messages: entries.slice(-20) }) }] };
    } catch (err) {
      return { content: [{ type: "text", text: `A2A read failed: ${err.message}` }], isError: true };
    }
  }
);

// UI: Read pending command from dashboard
server.tool(
  "dashboard_read_command",
  "Check if the user submitted a command from the dashboard UI.",
  {},
  async () => {
    try {
      const res = await fetch(`${DASHBOARD_URL}/api/command`);
      const data = await res.json();
      return { content: [{ type: "text", text: JSON.stringify(data) }] };
    } catch (err) {
      return { content: [{ type: "text", text: `Read command failed: ${err.message}` }], isError: true };
    }
  }
);

// UI: Clear pending command
server.tool(
  "dashboard_clear_command",
  "Clear the pending command after reading it.",
  {},
  async () => {
    try {
      const res = await fetch(`${DASHBOARD_URL}/api/command`, { method: "DELETE" });
      const data = await res.json();
      return { content: [{ type: "text", text: JSON.stringify(data) }] };
    } catch (err) {
      return { content: [{ type: "text", text: `Clear command failed: ${err.message}` }], isError: true };
    }
  }
);

const transport = new StdioServerTransport();
await server.connect(transport);
```

Also create `mcp-dashboard/package.json`:
```json
{
  "name": "{PROJECT}-mcp-dashboard",
  "version": "1.0.0",
  "type": "module",
  "dependencies": {
    "@modelcontextprotocol/sdk": "^1.28.0",
    "zod": "^3.23.0"
  }
}
```
