<img src="https://raw.githubusercontent.com/FoolishFrost/Editorial/main/assets/editorial_icon.png" alt="Editorial" width="72" />

# Editorial User Manual

Editorial is a fiction-focused desktop editor for drafting, revision, and fast style-analysis passes.

## Current Release
- Latest release page: https://github.com/FoolishFrost/Editorial/releases/tag/v2.1.3
- Installer download: https://github.com/FoolishFrost/Editorial/releases/download/v2.1.3/Editorial-Setup-2.1.3.exe
- Portable download: https://github.com/FoolishFrost/Editorial/releases/download/v2.1.3/Editorial-2.1.3-portable.zip
- SHA-256 checksums: https://github.com/FoolishFrost/Editorial/releases/download/v2.1.3/SHA256SUMS.txt
- Release notes: [[Release Notes]]
- Source repository: https://github.com/FoolishFrost/Editorial

![Editorial Scrivener 3 Binder and Formatted View](https://raw.githubusercontent.com/FoolishFrost/Editorial/main/help/img/scrivener_binder.jpg)
*Editorial editing a multi-scene Scrivener 3 project in Formatted View (public-domain example: Mary Shelley's Frankenstein).*

## Start Here
- [[Installation and Upgrading]]
- [[Compiling with Python]]
- [[Release Notes]]
- [[Troubleshooting]]

## User Manual Reference
- [[Formatting and Word Documents]]
- [[File Menu Reference]]
- [[Edit Menu Reference]]
- [[Format Menu Reference]]
- [[View Menu Reference]]
- [[Punctuation Menu Reference]]
- [[Tools Menu Reference]]
- [[Help Menu Reference]]

## What Editorial Does
Editorial keeps the writing experience focused on fiction work—with native **Scrivener 3 (`.scriv`) project support**, **Word (`.docx`) and RTF (`.rtf`) round-trip support**, **Simple View & Formatted View**, **5 color themes**, **rich copy/paste**, and **format-aware Undo/Redo**—while letting you run 15 targeted analysis modes (plus N-gram Scan and Diagnostic Summary Reports) against the current draft:

- [Filter Words](Tools-Menu-Reference#1-filter-words) — catches sensory perception verbs (*saw, heard, felt, noticed*) that create distance between reader and character, with POV-aware highlighting.
- [Weak Modifiers](Tools-Menu-Reference#2-weak-modifiers) — highlights weak qualifiers (*very, really, slightly, suddenly*) and `-ly` adverbs so you can tighten prose with stronger verbs.
- [Punctuation](Tools-Menu-Reference#3-punctuation) — flags unbalanced or unclosed quotes, double hyphens (`--`), spaced dashes, irregular ellipses, and loud punctuation (`!!`, `?!`), with right-click Quick Fixes.
- [Dialogue Tags](Tools-Menu-Reference#4-dialogue-tags) — spots adverbial speech tags (*said angrily*), comma-spliced action beats (*"No," she smiled*), inverted tags, and dialogue capitalization slips.
- [Emotion Catcher](Tools-Menu-Reference#5-emotion-catcher) — highlights abstract "told" emotion words (*angry, terrified, sad*) to spotlight show-don't-tell opportunities.
- [Proximity Echo Radar](Tools-Menu-Reference#6-proximity-echo-radar) — flags accidental word and stem repetitions (*door/doors, sword/swords*) within an adjustable 1–100 word window, with POV-name and dialogue filters.
- [Rhythm and Pacing](Tools-Menu-Reference#7-rhythm-and-pacing) — paints a sentence-length color heatmap (cool blue short sentences to warm red long sentences) to expose monotonous pacing blocks.
- [Cliches](Tools-Menu-Reference#8-cliches) — matches 92 curated fiction clichés and stock idioms (*eyes widened, dead silence, clenched his jaw*) using lemma-aware detection.
- [Redundancies](Tools-Menu-Reference#9-redundancies) — highlights doubled wording (*completely empty, final outcome, past history*) with one-click right-click replacements.
- [Passive Voice](Tools-Menu-Reference#10-passive-voice) — flags passive verb constructions (*was thrown, had been stolen*) while filtering out stative adjectives (*was dressed, was gone*).
- [Sentence Architecture](Tools-Menu-Reference#11-sentence-architecture) — classifies narrative sentence openers across 6 grammatical archetypes and flags 3+ consecutive stacked runs to eliminate repetitive sentence shapes.
- [Spell Checking](Tools-Menu-Reference#12-spell-checking) — checks spelling with instant custom-dictionary/POV additions plus 68+ contextual Word Confusion rules (*their/there/they're, its/it's, breath/breathe*).
- [N-gram Scan](Tools-Menu-Reference#13-n-gram-scan) — companion drawer ranking your most repeated single words, 2-word pairs, and 3-word triples with gutter ticks and right-click promotion to Crutch Words.
- [Consistency Checker](Tools-Menu-Reference#14-consistency-checker) — detects internal spelling (*gray/grey*), hyphenation (*door-way/doorway*), optional capitalization, and near-miss proper-noun typos (*Kaelen/Kaelin*, *Nita/Nina*) with two-way standardization.
- [Sticky Sentences](Tools-Menu-Reference#15-sticky-sentences) — flags wordy sentences overloaded with structural "glue" words, with configurable glue percentage, min-word threshold, and right-click breakdowns.
- [Crutch Words](Tools-Menu-Reference#16-crutch-words) — tracks your personal watchlist of habitual gestures and pet phrases (*nodded, shrugged, sighed, began to*), editable from any right-click selection or N-gram Scan.

Each mode can be selected from the toolbar or the Tools menu. Only one mode is active at a time.

## Typical Workflow
1. Open or paste your draft.
2. Pick an analysis mode from the toolbar or Tools menu, or click N-gram Scan.
3. Review highlights, step through hits with `◀`/`▶` (`F3`/`Shift+F3`), and use the aligned left-gutter density map.
4. Edit the text (or right-click for Quick Fixes).
5. Press `F5` or click **Refresh** when the mode indicates changes are pending.

## Menus At A Glance
### File
- New (`Ctrl+N`)
- Open (`.docx`, `.rtf`, `.txt`, `.md`) (`Ctrl+O`)
- Open Recent
- Save (`Ctrl+S`) / Save As (`Ctrl+Shift+S`)
- Open Scrivener Project (`.scriv`)…
- Save Scrivener Project / Save Scrivener Project As…
- Settings…
- Exit

### Edit
- Undo / Redo (text + formatting + notes + single-step bulk transforms)
- Cut / Copy / Paste (Rich `CF_HTML` in Formatted View)
- Paste Plain Text (`Ctrl+Shift+V`)
- Select All
- Find / Replace

### Format (visible in Formatted View)
- Bold (`Ctrl+B`) / Italic (`Ctrl+I`) / Underline (`Ctrl+U`) / Strikethrough
- Align Left / Align Center / Align Right
- Highlight Color (Yellow, Cyan, Green, Pink, Gray, Clear)
- Text Color (Default, Red, Blue, Green, Purple, Orange, Gray)
- Add / Edit Note (`Ctrl+Alt+M`) / Remove Note

### View
- Line Numbers
- Indent First Line
- Formatted View (Simple View vs. Formatted View + Format Menu & Toolbar)
- Show Document Highlights
- Theme (System, Dark, Light, Sepia, High Contrast)
- Manuscript Outline / Scrivener Binder (`Ctrl+Shift+O`)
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
- Live Paragraph Analysis (Auto)
- Character / POV Names…
- Word Count…
- Diagnostic Summary Report…

### Help
- Docs (`F1`)
- Menu Reference
- Check for Updates
- About Editorial

## Version
Current manual version: **2.1.3**.
