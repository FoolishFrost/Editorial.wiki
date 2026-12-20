# Editorial User Manual

Editorial is a fiction-focused desktop editor for drafting, revision, and fast style-analysis passes.

## Current Release
- Latest release page: https://github.com/FoolishFrost/Editorial/releases/tag/v1.9.3
- Installer download: https://github.com/FoolishFrost/Editorial/releases/download/v1.9.3/Editorial-Setup-1.9.3.exe
- Portable download: https://github.com/FoolishFrost/Editorial/releases/download/v1.9.3/Editorial-1.9.3-portable.zip
- Release notes: [[Release Notes]]
- Source repository: https://github.com/FoolishFrost/Editorial

## Start Here
- [[Installation and Upgrading]]
- [[Compiling with Python]]
- [[Release Notes]]
- [[Troubleshooting]]

## User Manual Reference
- [[File Menu Reference]]
- [[Edit Menu Reference]]
- [[View Menu Reference]]
- [[Punctuation Menu Reference]]
- [[Tools Menu Reference]]
- [[Help Menu Reference]]

## What Editorial Does
Editorial keeps the writing experience focused on fiction work while letting you run targeted analysis modes against the current draft. The current release includes:

- [Filter Words](Tools-Menu-Reference#1-filter-words)
- [Weak Modifiers](Tools-Menu-Reference#2-weak-modifiers)
- [Punctuation](Tools-Menu-Reference#3-punctuation)
- [Dialogue Tags](Tools-Menu-Reference#4-dialogue-tags)
- [Emotion Catcher](Tools-Menu-Reference#5-emotion-catcher)
- [Proximity Echo Radar](Tools-Menu-Reference#6-proximity-echo-radar)
- [Rhythm and Pacing](Tools-Menu-Reference#7-rhythm-and-pacing)
- [Cliches](Tools-Menu-Reference#8-cliches)
- [Redundancies](Tools-Menu-Reference#9-redundancies)
- [Passive Voice](Tools-Menu-Reference#10-passive-voice)
- [Sentence Architecture](Tools-Menu-Reference#11-sentence-architecture)
- [Spell Checking](Tools-Menu-Reference#12-spell-checking) (with inline suggestions, custom user dictionary, and 68-rule + POS Word Confusion Detection)
- [Consistency Checker](Tools-Menu-Reference#14-consistency-checker) (detects internal spelling, hyphenation/compound, optional capitalization, and optional near-miss proper-noun typos, with dual-color pair focusing)
- [Sticky Sentences](Tools-Menu-Reference#15-sticky-sentences) (flags wordy sentences overloaded with structural glue words, with configurable threshold, min-word length, dialogue filter, and editable glue word list)
- [Crutch Words](Tools-Menu-Reference#16-crutch-words) (tracks your personal watchlist of habitual gestures and filler phrases, with right-click Add/Remove from editor selections and N-gram Scan)
- [N-gram Scan](Tools-Menu-Reference#13-n-gram-scan) (phrase repetition frequencies, occurrence heatmap navigation, and right-click promotion of surface variants to Crutch Words)

Each mode can be selected from the toolbar or the Tools menu. Only one mode is active at a time.

## Typical Workflow
1. Open or paste your draft.
2. Pick an analysis mode from the toolbar or Tools menu, or click N-gram Scan.
3. Review highlights, step through hits with `◀`/`▶` (`F3`/`Shift+F3`), and use the aligned left-gutter density map.
4. Edit the text (or right-click for Quick Fixes).
5. Press `F5` or click **Refresh** when the mode indicates changes are pending.
6. Export the current pass if you need to share or archive the result.

## Export Behavior
- Highlighted RTF exports the current active mode with color formatting.
- Tagged Text exports bracketed markers for modes where plain text output is meaningful.
- Export is disabled when Editor Off is selected.
- Rhythm and Pacing and Sentence Architecture support Highlighted RTF export, but Tagged Text is intentionally disabled because plain text tags do not translate well to their graphical representations.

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

### Punctuation
- Convert to Smart Quotes / Straight Quotes
- Convert Ellipses to Standard / Character
- Clean Whitespace

### Tools
- Editor Off
- Filter Words / Emotion Catcher / Passive Voice / Weak Modifiers
- Rhythm & Pacing / Sentence Architecture / Sticky Sentences / Crutch Words / Proximity Echo Radar / Cliches / Redundancies
- Dialogue Tags / Punctuation / Spelling Checker / Consistency Checker
- Refresh (`F5`)
- Character / POV Names...
- Word Count...

### Help
- Docs
- Check for Updates
- About Editorial

## Version
Current manual version: **1.9.3**.
