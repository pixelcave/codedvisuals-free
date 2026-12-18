---
name: codedvisuals-activity-lifecycle
description: An event rail where a spotlight card travels from step to step, opening each one to reveal voter avatars, a live count, a result bar, or a comment. The Lifecycle visual in the Activity category of CodedVisuals. Use when adding this visual to a marketing or landing page.
---

# Activity / Lifecycle

An event rail where a spotlight card travels from step to step, opening each one to reveal voter avatars, a live count, a result bar, or a comment.

- **Registry name:** `@codedvisuals/activity-lifecycle`
- **Import path:** `@/components/codedvisuals/activity/lifecycle`

## Install if it is not in the project yet

Look for `components/codedvisuals/activity/lifecycle.tsx` under the project's source root. If it is already there, just import it. If not, add it with the shadcn CLI:

```bash
npx shadcn@latest add @codedvisuals/activity-lifecycle
```

This uses the private registry (one time setup) and installs Motion, lucide-react, and cn if needed. See `SKILL.md` for the full setup and the copy and paste path, and `manual-setup.md` for projects without shadcn/ui.

## Props

Also supports the shared animation props (`animated`, `trigger`, `hover`), presentation modifiers (`fadeOut`, `isometric`), and `className`, all documented in `SKILL.md`. Every prop is optional and falls back to a sensible default.

| Prop | Type | Default |
| --- | --- | --- |
| `events` | `LifecycleEvent[]` | see Default content below |
| `spotlight` | `number` | `1` |

## Types

```ts
interface LifecycleEvent {
  time: string;
  title: string;
  payload?: LifecyclePayload;
}

type LifecyclePayload =
  | {
      type: "avatars";
      avatars: LifecycleAvatar[];
      count: number;
      label: string;
    }
  | {
      type: "metric";
      value: number;
      prefix?: string;
      suffix?: string;
      label: string;
    }
  | { type: "progress"; value: number; label: string }
  | { type: "comment"; initials: string; tint?: string; text: string };

interface LifecycleAvatar {
  initials: string;
  tint?: string;
}
```

## Default content

The values used when you do not pass the matching prop:

```ts
const DEFAULT_EVENTS: LifecycleEvent[] = [
  {
    time: "06 AM",
    title: "Poll created",
    payload: {
      type: "comment",
      initials: "JC",
      text: "Which feature should we build next?",
    },
  },
  {
    time: "12 PM",
    title: "Voting opened",
    payload: {
      type: "avatars",
      avatars: [
        { initials: "AM" },
        { initials: "KL" },
        { initials: "DP" },
        { initials: "SR" },
      ],
      count: 50,
      label: "users voted",
    },
  },
  {
    time: "12:30 PM",
    title: "Poll closed",
    payload: { type: "progress", value: 72, label: "Dark mode wins" },
  },
  {
    time: "01 PM",
    title: "Results shared",
    payload: { type: "metric", value: 1284, label: "people reached" },
  },
];
```

## Examples

Give the visual a sized container, then drop it in:

```tsx
import ActivityLifecycle from "@/components/codedvisuals/activity/lifecycle";

// default
<ActivityLifecycle />

// hover
<ActivityLifecycle hover />

// spotlight last
<ActivityLifecycle spotlight={3} />
```
