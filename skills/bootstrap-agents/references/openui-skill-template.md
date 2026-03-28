# OpenUI Dashboard Skill Template

Create `.claude/skills/openui-dashboard/SKILL.md` with this content:

```markdown
---
name: openui-dashboard
description: How to write OpenUI Lang markup for the agent dashboard. Component signatures, examples, logging format.
---

# OpenUI Lang Markup for Dashboard

## Format

One statement per line. Start with `root = Dashboard([...])`. Arguments are positional, not named. Use double quotes only.

## Components

### Layout
- `Dashboard(children: [])` — root container, MUST be first
- `Section(title: string, children: [])` — content group with heading

### Data Display
- `Stat(label: string, value: string, variant?: "success"|"warning"|"danger"|"info")` — KPI metric
- `StatGrid(items: [Stat])` — horizontal grid of Stats
- `DataTable(columns: [Col], rows: [][])` — scrollable table
- `Col(header: string, type?: "string"|"number")` — column definition
- `MetricBar(labels: string[], values: number[])` — horizontal funnel bar

### Flow
- `Timeline(steps: [TimelineStep])` — vertical timeline
- `TimelineStep(time: string, action: string, detail: string, status: "done"|"active"|"pending"|"failed")` — timeline entry

### Feedback
- `Alert(variant: "info"|"warning"|"success"|"danger", message: string)` — callout box
- `Badge(label: string, variant: "high"|"medium"|"low"|"info"|"success")` — tag
- `Link(label: string, url: string)` — external link

## Example

```
root = Dashboard([overview, results])
overview = Section("Status", [grid])
grid = StatGrid([s1, s2, s3])
s1 = Stat("Tasks Done", "12", "success")
s2 = Stat("In Progress", "3", "warning")
s3 = Stat("Errors", "1", "danger")
results = Section("Results", [tbl])
tbl = DataTable(cols, rows)
cols = [Col("Name"), Col("Status"), Col("Score", "number")]
rows = [["Alpha", "Done", "95"], ["Beta", "Running", "72"]]
```

## MCP Usage

Post to dashboard:
```
mcp__{PROJECT}-dashboard__dashboard_post(agent, phase, title, markup)
```

Stream progress (no markup needed):
```
mcp__{PROJECT}-dashboard__stream_thought(agent, thought, status)
```

## Rules
1. Always start with `root = Dashboard([...])`
2. Define components before referencing (or forward-reference)
3. One statement per line
4. Double quotes only
5. Never invent components — only use the ones listed above
```
