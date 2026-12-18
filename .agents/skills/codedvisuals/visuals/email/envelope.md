---
name: codedvisuals-email-envelope
description: An envelope whose flap folds open as a letter slides out, styled per message kind with a colored label. The Envelope visual in the Email category of CodedVisuals. Use when adding this visual to a marketing or landing page.
---

# Email / Envelope

An envelope whose flap folds open as a letter slides out, styled per message kind with a colored label.

- **Registry name:** `@codedvisuals/email-envelope`
- **Import path:** `@/components/codedvisuals/email/envelope`

## Install if it is not in the project yet

Look for `components/codedvisuals/email/envelope.tsx` under the project's source root. If it is already there, just import it. If not, add it with the shadcn CLI:

```bash
npx shadcn@latest add @codedvisuals/email-envelope
```

This uses the private registry (one time setup) and installs Motion, lucide-react, and cn if needed. See `SKILL.md` for the full setup and the copy and paste path, and `manual-setup.md` for projects without shadcn/ui.

## Props

Also supports the shared animation props (`animated`, `trigger`) and `className`, all documented in `SKILL.md`. Every prop is optional and falls back to a sensible default.

| Prop | Type | Default |
| --- | --- | --- |
| `kind` | `EnvelopeKind` | `"default"` |
| `label` | `string` | - |
| `showLabel` | `boolean` | `true` |

## Types

```ts
type EnvelopeKind = keyof typeof KINDS;
```

## Examples

Give the visual a sized container, then drop it in:

```tsx
import EmailEnvelope from "@/components/codedvisuals/email/envelope";

// default
<EmailEnvelope />

// custom label
<EmailEnvelope label="3 new messages" />

// no label
<EmailEnvelope showLabel={false} />

// newsletter
<EmailEnvelope kind="newsletter" />

// invoice
<EmailEnvelope kind="invoice" />

// invite
<EmailEnvelope kind="invite" label="You're invited" />

// receipt
<EmailEnvelope kind="receipt" />

// security
<EmailEnvelope kind="security" />

// welcome
<EmailEnvelope kind="welcome" />

// promo
<EmailEnvelope kind="promo" label="Holiday sale" />
```
