---
name: codedvisuals-charts-threshold
description: An isometric usage chart that turns red past a dashed limit line, with a floating alert sign where it crosses. The Threshold visual in the Charts category of CodedVisuals. Use when adding this visual to a marketing or landing page.
---

# Charts / Threshold

An isometric usage chart that turns red past a dashed limit line, with a floating alert sign where it crosses.

- **Registry name:** `@codedvisuals/charts-threshold`
- **Import path:** `@/components/codedvisuals/charts/threshold`

## Install if it is not in the project yet

Look for `components/codedvisuals/charts/threshold.tsx` under the project's source root. If it is already there, just import it. If not, add it with the shadcn CLI:

```bash
npx shadcn@latest add @codedvisuals/charts-threshold
```

This uses the private registry (one time setup) and installs Motion, lucide-react, and cn if needed. See `SKILL.md` for the full setup and the copy and paste path, and `manual-setup.md` for projects without shadcn/ui.

## Props

Also supports the shared animation props (`animated`, `trigger`, `hover`) and `className`, all documented in `SKILL.md`. Every prop is optional and falls back to a sensible default.

| Prop | Type | Default |
| --- | --- | --- |
| `data` | `number[]` | see Default content below |
| `limit` | `number` | `70` |
| `limitLabel` | `string` | `"Limit"` |
| `alertLabel` | `string` | `"Alert"` |
| `showLabels` | `boolean` | `true` |
| `showZone` | `boolean` | `true` |
| `showGrid` | `boolean` | `true` |
| `loop` | `boolean` | `false` |

## Default content

The values used when you do not pass the matching prop:

```ts
const DEFAULT_DATA = [
  30, 34, 31, 40, 38, 47, 52, 49, 61, 66, 78, 84, 72, 64, 58, 55,
];
```

## Examples

Give the visual a sized container, then drop it in:

```tsx
import ChartsThreshold from "@/components/codedvisuals/charts/threshold";

// default
<ChartsThreshold />

// hover
<ChartsThreshold hover />

// loop
<ChartsThreshold loop />

// latency · custom copy
<ChartsThreshold
  data={[24, 28, 26, 30, 34, 31, 38, 52, 68, 74, 70, 56, 42, 36]}
  limit={60}
  limitLabel="SLO 300ms"
  alertLabel="Latency spike"
/>

// budget · custom copy
<ChartsThreshold
  data={[10, 18, 24, 31, 38, 44, 52, 58, 66, 74, 82, 90]}
  limit={80}
  limitLabel="Budget"
  alertLabel="Over budget"
/>

// within limit
<ChartsThreshold data={[30, 36, 33, 41, 38, 46, 44, 50, 47, 52, 49, 55]} />

// no zone
<ChartsThreshold showZone={false} />

// no labels
<ChartsThreshold showLabels={false} />

// no grid
<ChartsThreshold showGrid={false} />
```
