---
name: codedvisuals-payments-order-tracking
description: A delivery rail where each stage opens in turn, with a progress line filling down the rail and a truck riding the route to its destination. The Order Tracking visual in the Payments category of CodedVisuals. Use when adding this visual to a marketing or landing page.
---

# Payments / Order Tracking

A delivery rail where each stage opens in turn, with a progress line filling down the rail and a truck riding the route to its destination.

- **Registry name:** `@codedvisuals/payments-order-tracking`
- **Import path:** `@/components/codedvisuals/payments/order-tracking`

## Install if it is not in the project yet

Look for `components/codedvisuals/payments/order-tracking.tsx` under the project's source root. If it is already there, just import it. If not, add it with the shadcn CLI:

```bash
npx shadcn@latest add @codedvisuals/payments-order-tracking
```

This uses the private registry (one time setup) and installs Motion, lucide-react, and cn if needed. See `SKILL.md` for the full setup and the copy and paste path, and `manual-setup.md` for projects without shadcn/ui.

## Props

Also supports the shared animation props (`animated`, `trigger`, `hover`), presentation modifiers (`fadeOut`, `isometric`), and `className`, all documented in `SKILL.md`. Every prop is optional and falls back to a sensible default.

| Prop | Type | Default |
| --- | --- | --- |
| `stages` | `OrderStage[]` | see Default content below |
| `shipment` | `OrderShipment` | see Default content below |
| `current` | `number` | `2` |

## Types

```ts
interface OrderStage {
  time: string;
  title: string;
  detail: string;
}

interface OrderShipment {
  from: string;
  to: string;
}
```

## Default content

The values used when you do not pass the matching prop:

```ts
const DEFAULT_STAGES: OrderStage[] = [
  {
    time: "Mon, 09:14",
    title: "Order placed",
    detail: "Payment confirmed",
  },
  {
    time: "Mon, 16:40",
    title: "Packed",
    detail: "Boxed at the Austin warehouse",
  },
  {
    time: "Tue, 07:05",
    title: "Shipped",
    detail: "Left the Memphis hub",
  },
  {
    time: "Thu, 08:30",
    title: "Out for delivery",
    detail: "With your local courier",
  },
  {
    time: "Thu, 13:12",
    title: "Delivered",
    detail: "Left at your front door",
  },
];

const DEFAULT_SHIPMENT: OrderShipment = {
  from: "Austin",
  to: "Brooklyn",
};
```

## Examples

Give the visual a sized container, then drop it in:

```tsx
import PaymentsOrderTracking from "@/components/codedvisuals/payments/order-tracking";

// default
<PaymentsOrderTracking />

// hover
<PaymentsOrderTracking hover />

// delivered
<PaymentsOrderTracking current={4} />
```
