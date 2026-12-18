---
name: codedvisuals-charts-milestones
description: An isometric progress chart whose line sweeps across the slab, raising a floating sign at each milestone as it passes. The Milestones visual in the Charts category of CodedVisuals. Use when adding this visual to a marketing or landing page.
---

# Charts / Milestones

An isometric progress chart whose line sweeps across the slab, raising a floating sign at each milestone as it passes.

- **Registry name:** `@codedvisuals/charts-milestones`
- **Import path:** `@/components/codedvisuals/charts/milestones`

## Install if it is not in the project yet

Look for `components/codedvisuals/charts/milestones.tsx` under the project's source root. If it is already there, just import it. If not, add it with the shadcn CLI:

```bash
npx shadcn@latest add @codedvisuals/charts-milestones
```

This uses the private registry (one time setup) and installs Motion, lucide-react, and cn if needed. See `SKILL.md` for the full setup and the copy and paste path, and `manual-setup.md` for projects without shadcn/ui.

## Props

Also supports the shared animation props (`animated`, `trigger`, `hover`) and `className`, all documented in `SKILL.md`. Every prop is optional and falls back to a sensible default.

| Prop | Type | Default |
| --- | --- | --- |
| `data` | `number[]` | see Default content below |
| `milestones` | `Milestone[]` | see Default content below |
| `showArea` | `boolean` | `true` |
| `showTicks` | `boolean` | `true` |
| `showGrid` | `boolean` | `true` |
| `loop` | `boolean` | `false` |

## Types

```ts
interface Milestone {
  text: string;
  at: number;
  lift?: number;
}
```

## Default content

The values used when you do not pass the matching prop:

```ts
const DEFAULT_DATA = [
  8, 12, 11, 18, 22, 21, 30, 36, 34, 45, 52, 58, 64, 72, 80, 88,
];

const DEFAULT_MILESTONES: Milestone[] = [
  { text: "Launch", at: 0.14 },
  { text: "1k users", at: 0.46 },
  { text: "Series A", at: 0.76 },
];
```

## Examples

Give the visual a sized container, then drop it in:

```tsx
import ChartsMilestones from "@/components/codedvisuals/charts/milestones";

// default
<ChartsMilestones />

// hover
<ChartsMilestones hover />

// loop
<ChartsMilestones loop />

// revenue · custom copy
<ChartsMilestones
  data={[5, 9, 14, 18, 26, 31, 40, 47, 55, 66, 78, 92]}
  milestones={[
    { text: "$1k MRR", at: 0.2 },
    { text: "$10k MRR", at: 0.55 },
    { text: "Profitable", at: 0.9 },
  ]}
/>

// 4 milestones
<ChartsMilestones
  milestones={[
    { text: "Beta", at: 0.1 },
    { text: "Launch", at: 0.35 },
    { text: "1k users", at: 0.62 },
    { text: "Series A", at: 0.9 },
  ]}
/>

// no area
<ChartsMilestones showArea={false} />

// no ticks
<ChartsMilestones showTicks={false} />

// no grid
<ChartsMilestones showGrid={false} />
```
