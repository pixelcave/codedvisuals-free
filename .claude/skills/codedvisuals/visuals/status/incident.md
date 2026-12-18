---
name: codedvisuals-status-incident
description: An incident timeline that steps from investigating to resolved, coloring each update by its status while affected services turn from red to green. The Incident visual in the Status category of CodedVisuals. Use when adding this visual to a marketing or landing page.
---

# Status / Incident

An incident timeline that steps from investigating to resolved, coloring each update by its status while affected services turn from red to green.

- **Registry name:** `@codedvisuals/status-incident`
- **Import path:** `@/components/codedvisuals/status/incident`

## Install if it is not in the project yet

Look for `components/codedvisuals/status/incident.tsx` under the project's source root. If it is already there, just import it. If not, add it with the shadcn CLI:

```bash
npx shadcn@latest add @codedvisuals/status-incident
```

This uses the private registry (one time setup) and installs Motion, lucide-react, and cn if needed. See `SKILL.md` for the full setup and the copy and paste path, and `manual-setup.md` for projects without shadcn/ui.

## Props

Also supports the shared animation props (`animated`, `trigger`, `hover`), presentation modifiers (`fadeOut`, `isometric`), and `className`, all documented in `SKILL.md`. Every prop is optional and falls back to a sensible default.

| Prop | Type | Default |
| --- | --- | --- |
| `updates` | `IncidentUpdate[]` | see Default content below |
| `services` | `string[]` | see Default content below |
| `spotlight` | `number` | `1` |

## Types

```ts
interface IncidentUpdate {
  status: IncidentStatus;
  time: string;
  message: string;
}

type IncidentStatus =
  "investigating" | "identified" | "monitoring" | "resolved";
```

## Default content

The values used when you do not pass the matching prop:

```ts
const DEFAULT_UPDATES: IncidentUpdate[] = [
  {
    status: "investigating",
    time: "10:12",
    message: "We're seeing elevated response times on the REST API.",
  },
  {
    status: "identified",
    time: "10:31",
    message: "A slow database replica is the cause. Failover is underway.",
  },
  {
    status: "monitoring",
    time: "10:48",
    message: "Latency is back to normal. We're watching it closely.",
  },
  {
    status: "resolved",
    time: "11:05",
    message: "All systems are operational. A postmortem will follow.",
  },
];

const DEFAULT_SERVICES = ["API", "Dashboard", "Webhooks"];
```

## Examples

Give the visual a sized container, then drop it in:

```tsx
import StatusIncident from "@/components/codedvisuals/status/incident";

// default
<StatusIncident />

// hover
<StatusIncident hover />

// resolved
<StatusIncident spotlight={3} />
```
