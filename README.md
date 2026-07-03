# Colorful Focus Template

An Obsidian theme: warm parchment in light mode, neutral charcoal-black in
dark mode, with **per-folder color highlights** in the file explorer.

## Features

- **Light mode** — warm parchment cream (`#F6EED8` family) with high-contrast
  warm text and amber accents.
- **Dark mode** — neutral charcoal-black (`#1B1B1B` family, no brown tint);
  the warmth lives in the cream text and accent colors. Follows Obsidian's
  appearance toggle, including **Adapt to system**.
- **Folder color cycle** — sibling folders in the file explorer take
  successive palette colors (terracotta, sage, slate, lavender, amber, teal);
  subfolders run the cycle shifted so a child rarely matches its parent.
  Border and row tint always derive from the same color.
- High-contrast code blocks, unresolved-link markers, and status glow for
  KNOBE Lens integrity states.

## Install

**Via BRAT** (recommended for keeping machines in sync):
1. Install the *BRAT* community plugin.
2. BRAT settings → *Add a beta theme* → `jdhori/colorful-focus-template`.

**Manually:**
1. Copy `theme.css` and `manifest.json` into
   `<vault>/.obsidian/themes/Colorful Focus Template/`.
2. Settings → Appearance → Themes → select **Colorful Focus Template**.

## Customize

- **Cycle palette:** edit the labeled `--folder-c1` … `--folder-c6` variables
  in `theme.css` (one block for light mode in `:root`, one for dark mode in
  `body.theme-dark`). `--folder-bg-alpha` controls row-tint strength.
- **Pin one folder to one color:** see the commented `data-path` pattern in
  `theme.css` — or use the companion **Folder Palette** plugin for a
  right-click color picker, auto-coloring of new folders, and a
  "Color all folders now" command.
