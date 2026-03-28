# Dashboard Library Template

Create `dashboard/src/dashboard-library.tsx` with the EXACT code below. This defines the OpenUI Lang markup language that all agents use. Changing component names or props breaks every agent.

Copy this file verbatim — do NOT modify component names, prop schemas, or the library export.

```tsx
// Copy the ENTIRE contents of dashboard-library.tsx here.
// This file is 503 lines and defines:
// - Theme system (getTheme, setCurrentTheme, currentTheme)
// - 13 components: Dashboard, Section, Stat, StatGrid, DataTable, Col, Row, Alert, Badge, MetricBar, Link, Timeline, TimelineStep
// - Library export (createLibrary with root="Dashboard")
// - Agent color palette (12 colors, auto-assigned via hash)
// - AGENTS proxy export for backwards compat
```

The file is too large to embed here. Instead, when executing:

1. Use the OpenUI component architecture from `@openuidev/react-lang` with `defineComponent` and `createLibrary`
2. Create a global mutable theme (dark/light) — NOT React context, just a module-level variable
3. Define these components with these exact Zod schemas:

| Component | Props | Renders |
|-----------|-------|---------|
| `Col` | `header: string, type?: string` | null (meta) |
| `Row` | `cells: any[]` | null (meta, rendered by DataTable) |
| `DataTable` | `columns: Col[], rows: any[][] \| Row[]` | Scrollable table with headers |
| `Link` | `label: string, url: string` | Anchor with external icon |
| `Stat` | `label: string, value: string, variant?: string` | KPI card with dot indicator |
| `StatGrid` | `items: Stat[]` | Flex row of Stat cards |
| `Alert` | `variant: string, message: string` | Callout with left border + icon |
| `Badge` | `label: string, variant?: string` | Pill tag |
| `MetricBar` | `labels: string[], values: number[]` | Horizontal bar chart |
| `TimelineStep` | `time: string, action: string, detail?: string, status?: string` | Timeline entry with dot + connector |
| `Timeline` | `steps: TimelineStep[]` | Vertical timeline |
| `Section` | `title: string, children: Component[]` | Headed content group |
| `Dashboard` | `children: Component[]` | Root flex column container |

4. Export: `dashboardLibrary` (createLibrary), `getTheme`, `setCurrentTheme`, `AGENTS` (Proxy for auto-colors)
5. Agent colors: 12-color palette, deterministic hash-based assignment. Any new agent name auto-gets a unique color.

Theme structure:
```ts
{
  bg: { base, surface, elevated },
  text: { primary, secondary, muted },
  border: { default, focus },
  accent: { indigo, emerald, amber, rose, purple, gray, danger },
  font: "system-ui...",
  mono: "'ui-monospace'..."
}
```
