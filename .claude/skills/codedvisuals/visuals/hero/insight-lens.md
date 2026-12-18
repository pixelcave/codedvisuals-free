---
name: codedvisuals-hero-insight-lens
description: A wide flat hero scene where a focus lens scans a blurred, noisy dashboard, locks onto one chart and lifts it out as a clean insight card. The Insight Lens visual in the Hero category of CodedVisuals. Use when adding this visual to a marketing or landing page.
---

# Hero / Insight Lens

A wide flat hero scene where a focus lens scans a blurred, noisy dashboard, locks onto one chart and lifts it out as a clean insight card.

- **Registry name:** `@codedvisuals/hero-insight-lens`
- **Import path:** `@/components/codedvisuals/hero/insight-lens`

## Install if it is not in the project yet

Look for `components/codedvisuals/hero/insight-lens.tsx` under the project's source root. If it is already there, just import it. If not, add it with the shadcn CLI:

```bash
npx shadcn@latest add @codedvisuals/hero-insight-lens
```

This uses the private registry (one time setup) and installs Motion, lucide-react, and cn if needed. See `SKILL.md` for the full setup and the copy and paste path, and `manual-setup.md` for projects without shadcn/ui.

## Props

Also supports the shared animation props (`animated`, `trigger`, `hover`), the presentation modifier (`isometric`), and `className`, all documented in `SKILL.md`. Every prop is optional and falls back to a sensible default.

| Prop | Type | Default |
| --- | --- | --- |
| `insight` | `Insight` | see Default content below |
| `series` | `number[]` | see Default content below |
| `markerIndex` | `number` | `6` |
| `markerLabel` | `string` | `"Onboarding v2"` |
| `tags` | `string[]` | see Default content below |
| `glow` | `boolean` | `true` |
| `guides` | `boolean` | `true` |

## Types

```ts
interface Insight {
  title: string;
  description: string;
  delta?: string;
  tone?: "positive" | "negative";
}
```

## Default content

The values used when you do not pass the matching prop:

```ts
const DEFAULT_INSIGHT: Insight = {
  title: "Churn dropped 18% in March",
  description:
    "Accounts that finish the new onboarding flow cancel far less often.",
  delta: "−18%",
  tone: "positive",
};

const DEFAULT_SERIES = [
  6.1, 6.4, 6.2, 6.6, 6.3, 6.7, 6.5, 6.0, 5.6, 5.4, 5.5, 5.2, 5.0, 5.1,
];

const DEFAULT_TAGS = ["Pro plan", "Last 30 days", "94% confidence"];
```

## Examples

Give the visual a sized container, then drop it in:

```tsx
import HeroInsightLens from "@/components/codedvisuals/hero/insight-lens";

// default
<HeroInsightLens />

// hover
<HeroInsightLens hover />

// revenue · custom content
<HeroInsightLens
  insight={{
    title: "Expansion revenue up 32%",
    description: "Teams that adopted usage-based seats upgraded twice as fast.",
    delta: "+32%",
    tone: "positive",
  }}
  series={[3.1, 3.0, 3.3, 3.2, 3.4, 3.3, 3.6, 4.1, 4.4, 4.3, 4.8, 5.2]}
  markerIndex={6}
  markerLabel="Seat pricing"
  tags={["Team plan", "Q2", "EU and US"]}
/>

// incident · negative tone · custom content
<HeroInsightLens
  insight={{
    title: "Latency spiked at 14:00",
    description: "p95 jumped right after deploy #812 rolled out to the EU region.",
    delta: "+240ms",
    tone: "negative",
  }}
  series={[120, 118, 124, 121, 119, 123, 122, 128, 310, 362, 348, 355]}
  markerIndex={7}
  markerLabel="Deploy #812"
  tags={["eu-west", "Checkout API", "p95"]}
/>

// minimal · no guides · no glow
<HeroInsightLens guides={false} glow={false} />
```
