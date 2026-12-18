---
name: codedvisuals-charts-area-layers
description: Stacked isometric slabs that separate on entrance, one data series per layer, joined by dashed connectors that carry data upward. The Area Layers visual in the Charts category of CodedVisuals. Use when adding this visual to a marketing or landing page.
---

# Charts / Area Layers

Stacked isometric slabs that separate on entrance, one data series per layer, joined by dashed connectors that carry data upward.

- **Registry name:** `@codedvisuals/charts-area-layers`
- **Import path:** `@/components/codedvisuals/charts/area-layers`

## Install if it is not in the project yet

Look for `components/codedvisuals/charts/area-layers.tsx` under the project's source root. If it is already there, just import it. If not, add it with the shadcn CLI:

```bash
npx shadcn@latest add @codedvisuals/charts-area-layers
```

This uses the private registry (one time setup) and installs Motion, lucide-react, and cn if needed. See `SKILL.md` for the full setup and the copy and paste path, and `manual-setup.md` for projects without shadcn/ui.

## Props

Also supports the shared animation props (`animated`, `trigger`, `hover`) and `className`, all documented in `SKILL.md`. Every prop is optional and falls back to a sensible default.

| Prop | Type | Default |
| --- | --- | --- |
| `layers` | `Layer[]` | see Default content below |
| `showLabels` | `boolean` | `true` |
| `showConnectors` | `boolean` | `true` |
| `showGrid` | `boolean` | `true` |
| `loop` | `boolean` | `false` |

## Types

```ts
interface Layer {
  label: string;
  data: number[];
}
```

## Default content

The values used when you do not pass the matching prop:

```ts
const DEFAULT_LAYERS: Layer[] = [
  { label: "Raw", data: [40, 62, 35, 70, 48, 58, 30, 66, 52, 74, 44, 60] },
  { label: "Cleaned", data: [42, 50, 46, 56, 52, 58, 50, 62, 58, 66, 60, 68] },
  { label: "Model", data: [38, 42, 47, 51, 54, 58, 61, 63, 67, 70, 72, 76] },
];
```

## Examples

Give the visual a sized container, then drop it in:

```tsx
import ChartsAreaLayers from "@/components/codedvisuals/charts/area-layers";

// default
<ChartsAreaLayers />

// hover
<ChartsAreaLayers hover />

// loop
<ChartsAreaLayers loop />

// funnel stages · custom copy
<ChartsAreaLayers
  layers={[
    { label: "Visits", data: [70, 82, 64, 88, 76, 92, 80, 95] },
    { label: "Signups", data: [30, 38, 34, 44, 40, 50, 46, 56] },
    { label: "Paid", data: [10, 12, 14, 16, 18, 22, 24, 28] },
  ]}
/>

// 2 layers
<ChartsAreaLayers
  layers={[
    { label: "Before", data: [30, 52, 28, 60, 34, 58, 40, 64] },
    { label: "After", data: [42, 46, 50, 54, 58, 62, 66, 70] },
  ]}
/>

// 4 layers
<ChartsAreaLayers
  layers={[
    { label: "Ingest", data: [40, 62, 35, 70, 48, 58, 30, 66] },
    { label: "Clean", data: [42, 50, 46, 56, 52, 58, 50, 62] },
    { label: "Enrich", data: [44, 48, 52, 55, 58, 60, 63, 66] },
    { label: "Serve", data: [46, 50, 54, 58, 62, 66, 70, 74] },
  ]}
/>

// no connectors
<ChartsAreaLayers showConnectors={false} />

// no labels
<ChartsAreaLayers showLabels={false} />

// no grid
<ChartsAreaLayers showGrid={false} />
```
