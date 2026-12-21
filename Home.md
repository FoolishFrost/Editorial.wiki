# Editorial User Manual

Editorial is a fiction-focused desktop editor for drafting, revision, and fast style-analysis passes.

## Current Release
- Latest release page: https://github.com/FoolishFrost/Editorial/releases/tag/v2.0.0
- Installer download: https://github.com/FoolishFrost/Editorial/releases/download/v2.0.0/Editorial-Setup-2.0.0.exe
- Portable download: https://github.com/FoolishFrost/Editorial/releases/download/v2.0.0/Editorial-2.0.0-portable.zip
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
Editorial keeps the writing experience focused on fiction work—with native **Word (`.docx`) round-trip support**, **Simple View & Formatted View**, **rich copy/paste**, and **format-aware Undo/Redo**—while letting you run 15 targeted analysis modes against the current draft. The current release includes:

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

## Menus At A Glance
### File
- New
- Open (`.docx`, `.txt`, `.md`)
- Recent Files
- Save / Save As
- Settings
- Exit

### Edit
- Undo / Redo (text + formatting + notes)
- Cut / Copy / Paste (Rich `CF_HTML` in Formatted View)
- Paste Plain Text (`Ctrl+Shift+V`)
- Select All
- Find / Replace

### View
- Formatted View (Simple View vs. Formatted View + Formatting Toolbar)
- Line Numbers
- Indent First Line
- Zoom In / Zoom Out (proportional in Formatted View)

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
Current manual version: **2.0.0**.
