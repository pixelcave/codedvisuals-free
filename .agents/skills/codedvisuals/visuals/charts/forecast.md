---
name: codedvisuals-charts-forecast
description: An isometric chart slab where actual data runs into a dashed forecast with a confidence band and capacity steps, tagged by floating sign labels. The Forecast visual in the Charts category of CodedVisuals. Use when adding this visual to a marketing or landing page.
---

# Charts / Forecast

An isometric chart slab where actual data runs into a dashed forecast with a confidence band and capacity steps, tagged by floating sign labels.

- **Registry name:** `@codedvisuals/charts-forecast`
- **Import path:** `@/components/codedvisuals/charts/forecast`

## Install if it is not in the project yet

Look for `components/codedvisuals/charts/forecast.tsx` under the project's source root. If it is already there, just import it. If not, add it with the shadcn CLI:

```bash
npx shadcn@latest add @codedvisuals/charts-forecast
```

This uses the private registry (one time setup) and installs Motion, lucide-react, and cn if needed. See `SKILL.md` for the full setup and the copy and paste path, and `manual-setup.md` for projects without shadcn/ui.

## Props

Also supports the shared animation props (`animated`, `trigger`, `hover`) and `className`, all documented in `SKILL.md`. Every prop is optional and falls back to a sensible default.

| Prop | Type | Default |
| --- | --- | --- |
| `actual` | `number[]` | see Default content below |
| `forecast` | `number[]` | see Default content below |
| `capacity` | `number[]` | see Default content below |
| `labels` | `ForecastLabel[]` | see Default content below |
| `bandWidth` | `number` | `14` |
| `showBand` | `boolean` | `true` |
| `showCapacity` | `boolean` | `true` |
| `showGrid` | `boolean` | `true` |

## Types

```ts
interface ForecastLabel {
  text: string;
  at: number;
  series?: ForecastSeries;
  lift?: number;
}

type ForecastSeries = "actual" | "forecast" | "capacity";
```

## Default content

The values used when you do not pass the matching prop:

```ts
const DEFAULT_ACTUAL = [22, 28, 25, 34, 31, 38, 35, 44, 41, 48];

const DEFAULT_FORECAST = [55, 52, 63, 60, 72, 68, 80, 86];

const DEFAULT_CAPACITY = [42, 62, 92];

const DEFAULT_LABELS: ForecastLabel[] = [
  { text: "Scale", series: "capacity", at: 0.6, lift: 34 },
  { text: "Predicted Traffic", series: "forecast", at: 0.84, lift: 64 },
];
```

## Examples

Give the visual a sized container, then drop it in:

```tsx
import ChartsForecast from "@/components/codedvisuals/charts/forecast";

// default
<ChartsForecast />

// hover
<ChartsForecast hover />

// revenue · custom copy
<ChartsForecast
  actual={[30, 34, 32, 40, 45, 43, 52]}
  forecast={[58, 61, 66, 70, 76]}
  capacity={[]}
  labels={[
    { text: "Today", series: "actual", at: 0.5, lift: 30 },
    {
      text: "Q4 Revenue",
      series: "forecast",
      at: 0.9,
      lift: 58,
    },
  ]}
/>

// 3 labels
<ChartsForecast
  labels={[
    { text: "Actual", series: "actual", at: 0.2, lift: 30 },
    { text: "Scale", series: "capacity", at: 0.6, lift: 34 },
    {
      text: "Predicted Traffic",
      series: "forecast",
      at: 0.84,
      lift: 64,
    },
  ]}
/>

// no band
<ChartsForecast showBand={false} />

// no capacity
<ChartsForecast showCapacity={false} />

// wide band
<ChartsForecast bandWidth={26} />

// no grid
<ChartsForecast showGrid={false} />

// no labels
<ChartsForecast labels={[]} />
```
