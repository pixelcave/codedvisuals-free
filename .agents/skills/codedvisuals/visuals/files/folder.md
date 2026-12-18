---
name: codedvisuals-files-folder
description: A folder with files rising out of its pocket, a category icon, and a colored label. The Folder visual in the Files category of CodedVisuals. Use when adding this visual to a marketing or landing page.
---

# Files / Folder

A folder with files rising out of its pocket, a category icon, and a colored label.

- **Registry name:** `@codedvisuals/files-folder`
- **Import path:** `@/components/codedvisuals/files/folder`

## Install if it is not in the project yet

Look for `components/codedvisuals/files/folder.tsx` under the project's source root. If it is already there, just import it. If not, add it with the shadcn CLI:

```bash
npx shadcn@latest add @codedvisuals/files-folder
```

This uses the private registry (one time setup) and installs Motion, lucide-react, and cn if needed. See `SKILL.md` for the full setup and the copy and paste path, and `manual-setup.md` for projects without shadcn/ui.

## Props

Also supports the shared animation props (`animated`, `trigger`) and `className`, all documented in `SKILL.md`. Every prop is optional and falls back to a sensible default.

| Prop | Type | Default |
| --- | --- | --- |
| `category` | `FolderCategory` | `"default"` |
| `label` | `string` | - |
| `showLabel` | `boolean` | `true` |

## Types

```ts
type FolderCategory = keyof typeof CATEGORIES;
```

## Examples

Give the visual a sized container, then drop it in:

```tsx
import FilesFolder from "@/components/codedvisuals/files/folder";

// default
<FilesFolder />

// custom label
<FilesFolder label="Brand assets" />

// no label
<FilesFolder showLabel={false} />

// documents
<FilesFolder category="documents" />

// spreadsheets
<FilesFolder category="spreadsheets" label="Reports" />

// images
<FilesFolder category="images" label="Photos" />

// design
<FilesFolder category="design" />

// code
<FilesFolder category="code" />

// fonts
<FilesFolder category="fonts" />

// media
<FilesFolder category="media" />
```
