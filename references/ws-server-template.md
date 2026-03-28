# WebSocket Command Server Template

Create `ws-server.mjs` at the project root. This relays dashboard commands to `claude -p` and streams results back.

```javascript
import { WebSocketServer } from "ws";
import { spawn } from "child_process";

const PORT = parseInt(process.env.WS_PORT || "3002", 10);
const CLAUDE_PATH = process.env.CLAUDE_PATH || "claude";
const PROJECT_DIR = process.env.PROJECT_DIR || process.cwd();

const wss = new WebSocketServer({ port: PORT });
let proc = null;

function broadcast(msg) {
  const data = JSON.stringify(msg);
  for (const client of wss.clients) {
    if (client.readyState === 1) client.send(data);
  }
}

function handleEvent(raw) {
  try {
    const evt = JSON.parse(raw);
    if (evt.type === "assistant" && evt.message?.content) {
      for (const block of evt.message.content) {
        if (block.type === "text") {
          broadcast({ type: "thinking", data: block.text });
        } else if (block.type === "tool_use") {
          const preview = JSON.stringify(block.input || {}).substring(0, 500);
          broadcast({ type: "tool_use", tool: block.name, id: block.id, data: preview });
        }
      }
    } else if (evt.type === "tool_result" || evt.type === "content_block_delta") {
      // Tool results — truncate long output
      const text = typeof evt === "string" ? evt : JSON.stringify(evt).substring(0, 1000);
      broadcast({ type: "tool_result", data: text });
    } else if (evt.type === "result") {
      broadcast({
        type: "result",
        data: evt.result || "",
        cost: evt.total_cost_usd,
        duration: evt.duration_ms,
        turns: evt.num_turns,
      });
    }
  } catch {
    // Non-JSON line — treat as raw output
    if (raw.trim()) broadcast({ type: "output", data: raw });
  }
}

wss.on("connection", (ws) => {
  ws.send(JSON.stringify({ type: "status", running: !!proc }));

  ws.on("message", (raw) => {
    let msg;
    try { msg = JSON.parse(raw); } catch { return; }

    if (msg.type === "command") {
      if (proc) {
        ws.send(JSON.stringify({ type: "error", data: "Already running" }));
        return;
      }

      const cmd = msg.command.trim();
      proc = spawn(CLAUDE_PATH, ["-p", cmd, "--output-format", "stream-json", "--verbose"], {
        cwd: PROJECT_DIR,
        env: { ...process.env },
      });

      broadcast({ type: "status", running: true, pid: proc.pid });

      let buffer = "";
      proc.stdout.on("data", (chunk) => {
        buffer += chunk.toString();
        const lines = buffer.split("\n");
        buffer = lines.pop() || "";
        for (const line of lines) {
          if (line.trim()) handleEvent(line.trim());
        }
      });

      proc.stderr.on("data", (chunk) => {
        broadcast({ type: "stderr", data: chunk.toString() });
      });

      proc.on("close", (code) => {
        if (buffer.trim()) handleEvent(buffer.trim());
        broadcast({ type: "done", exitCode: code });
        broadcast({ type: "status", running: false });
        proc = null;
      });
    } else if (msg.type === "kill") {
      if (proc) {
        proc.kill("SIGTERM");
        setTimeout(() => { if (proc) proc.kill("SIGKILL"); }, 5000);
      }
    }
  });
});

console.log(`WS server listening on port ${PORT}`);
```
