# Editorial User Manual

Editorial is a fiction-focused desktop editor for drafting, revision, and fast style-analysis passes.

## Current Release
- Latest release page: https://github.com/FoolishFrost/Editorial/releases/tag/v1.1.1
- Installer download: https://github.com/FoolishFrost/Editorial/releases/download/v1.1.1/Editorial-Setup-1.1.1.exe
- Portable download: https://github.com/FoolishFrost/Editorial/releases/download/v1.1.1/Editorial-1.1.1-portable.zip
- Source repository: https://github.com/FoolishFrost/Editorial

## Start Here
- [[Installation and Upgrading]]
- [[Feature Reference]]
- [[Troubleshooting]]

## What Editorial Does
Editorial keeps the writing experience focused on fiction work while letting you run targeted analysis modes against the current draft. The current release includes:

- Filter Words
- Weak Modifiers
- Punctuation
- Dialogue Tags
- Emotion Catcher
- Proximity Echo Radar
- Rhythm and Pacing

Each mode can be selected from the toolbar or the Tools menu. Only one mode is active at a time.

## Typical Workflow
1. Open or paste your draft.
2. Pick an analysis mode from the toolbar or Tools menu.
3. Review highlights and left-gutter markers.
4. Edit the text.
5. Click Update when the mode indicates the analysis needs to be refreshed.
6. Export the current pass if you need to share or archive the result.

## Export Behavior
- Highlighted RTF exports the current active mode with color formatting.
- Tagged Text exports bracketed markers for modes where plain text output is meaningful.
- Export is disabled when Editor Off is selected.
- Rhythm and Pacing supports Highlighted RTF export, but Tagged Text is intentionally disabled because the heatmap-style sentence-length view does not translate well to plain text.

## Menus At A Glance
### File
- New
- Open
- Save
- Save As
- Export -> Highlighted RTF
- Export -> Tagged Text

### Edit
- Undo / Redo
- Cut / Copy / Paste / Select All
- Find / Replace

### View
- Line Numbers
- Indent First Line
- Zoom In / Zoom Out

### Tools
- Editor Off
- Filter Words
- Weak Modifiers
- Punctuation
- Dialogue Tags
- Emotion Catcher
- Proximity Echo Radar
- Rhythm and Pacing

### Help
- Docs
- Check for Updates
- About Editorial

## Notes For 1.1.1
- Highlighting and density-pass work were tuned to reduce jank on large documents.
- Punctuation processing stall issues were repaired.
- Dialogue tag false positives across paragraph boundaries were reduced.
- Sentence pacing now handles ellipsis-at-line-end cases more usefully.
- Release builds now include both the installer and the portable ZIP.

## Version
Current manual version: **1.1.1**.
