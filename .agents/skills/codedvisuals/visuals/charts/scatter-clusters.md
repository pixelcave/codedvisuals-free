---
name: codedvisuals-charts-scatter-clusters
description: Scattered dots on an isometric slab that gather into colored clusters, each ringed and tagged by a floating sign label. The Scatter Clusters visual in the Charts category of CodedVisuals. Use when adding this visual to a marketing or landing page.
---

# Charts / Scatter Clusters

Scattered dots on an isometric slab that gather into colored clusters, each ringed and tagged by a floating sign label.

- **Registry name:** `@codedvisuals/charts-scatter-clusters`
- **Import path:** `@/components/codedvisuals/charts/scatter-clusters`

## Install if it is not in the project yet

Look for `components/codedvisuals/charts/scatter-clusters.tsx` under the project's source root. If it is already there, just import it. If not, add it with the shadcn CLI:

```bash
npx shadcn@latest add @codedvisuals/charts-scatter-clusters
```

This uses the private registry (one time setup) and installs Motion, lucide-react, and cn if needed. See `SKILL.md` for the full setup and the copy and paste path, and `manual-setup.md` for projects without shadcn/ui.

## Props

Also supports the shared animation props (`animated`, `trigger`, `hover`) and `className`, all documented in `SKILL.md`. Every prop is optional and falls back to a sensible default.

| Prop | Type | Default |
| --- | --- | --- |
| `clusters` | `Cluster[]` | see Default content below |
| `spread` | `number` | `14` |
| `showRings` | `boolean` | `true` |
| `showLabels` | `boolean` | `true` |
| `showGrid` | `boolean` | `true` |
| `loop` | `boolean` | `false` |

## Types

```ts
interface Cluster {
  label: string;
  at: number;
  value: number;
  color?: string;
  count?: number;
}
```

## Default content

The values used when you do not pass the matching prop:

```ts
const DEFAULT_CLUSTERS: Cluster[] = [
  { label: "Power users", at: 0.22, value: 70, color: "--primary" },
  { label: "Casual", at: 0.52, value: 30, color: "--color-sky-500" },
  { label: "Churn risk", at: 0.82, value: 74, color: "--color-rose-500" },
];
```

## Examples

Give the visual a sized container, then drop it in:

```tsx
import ChartsScatterClusters from "@/components/codedvisuals/charts/scatter-clusters";

// default
<ChartsScatterClusters />

// hover
<ChartsScatterClusters hover />

// loop
<ChartsScatterClusters loop />

// leads · custom copy
<ChartsScatterClusters
  clusters={[
    {
      label: "Hot leads",
      at: 0.2,
      value: 75,
      color: "--color-emerald-500",
    },
    {
      label: "Nurture",
      at: 0.5,
      value: 35,
      color: "--color-amber-500",
    },
    {
      label: "Cold",
      at: 0.82,
      value: 68,
      color: "--color-slate-500",
    },
  ]}
/>

// 2 clusters
<ChartsScatterClusters
  clusters={[
    { label: "Segment A", at: 0.3, value: 60, count: 12 },
    {
      label: "Segment B",
      at: 0.75,
      value: 40,
      color: "--color-violet-500",
      count: 12,
    },
  ]}
/>

// tight spread
<ChartsScatterClusters spread={9} />

// no rings
<ChartsScatterClusters showRings={false} />

// no labels
<ChartsScatterClusters showLabels={false} />

// no grid
<ChartsScatterClusters showGrid={false} />
```
