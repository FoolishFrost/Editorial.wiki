<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/FoolishFrost/Editorial/main/assets/editorial_logo_dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/FoolishFrost/Editorial/main/assets/editorial_logo_light.png" />
    <img alt="Editorial" src="https://raw.githubusercontent.com/FoolishFrost/Editorial/main/assets/editorial_logo_light.png" width="240" />
  </picture>
</p>

# Editorial User Manual

**Editorial** lets you take your draft by the horns and cut the bull out of revision. With distraction-free **Simple View** and native support for **Scrivener, Word, and RTF**, you can focus not just on rewriting, but on spotting flaws and habits in your own manuscript you might never have noticed before. Cut a clear path through the labyrinth between rough draft and finished book.

<img src="https://raw.githubusercontent.com/FoolishFrost/Editorial/main/help/img/welcome_dialog.jpg" alt="Editorial Welcome &amp; Safety Overview" width="600" />

## Current Release
- Latest release page: https://github.com/FoolishFrost/Editorial/releases/tag/v2.1.4
- Installer download: https://github.com/FoolishFrost/Editorial/releases/download/v2.1.4/Editorial-Setup-2.1.4.exe
- Portable download: https://github.com/FoolishFrost/Editorial/releases/download/v2.1.4/Editorial-2.1.4-portable.zip
- SHA-256 checksums: https://github.com/FoolishFrost/Editorial/releases/download/v2.1.4/SHA256SUMS.txt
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
- [Formatting, Word, RTF & Scrivener](Formatting-and-Word-Documents)
- [[File Menu Reference]]
- [[Edit Menu Reference]]
- [[Format Menu Reference]]
- [[View Menu Reference]]
- [[Punctuation Menu Reference]]
- [[Tools Menu Reference]]
- [[Help Menu Reference]]

## What Editorial Does
Editorial keeps the writing experience focused on fiction work—with native **Scrivener 3 (`.scriv`) project support**, **Word (`.docx`) and RTF (`.rtf`) round-trip support**, **Simple View & Formatted View**, **5 color themes**, **rich copy/paste**, and **format-aware Undo/Redo**—while letting you run 15 targeted analysis modes (plus N-gram Scan and Diagnostic Summary Reports) against the current draft:

- [Filter Words](Filter-Words) — catches sensory perception verbs (*saw, heard, felt, noticed*) that create distance between reader and character, with POV-aware highlighting.
- [Weak Modifiers](Weak-Modifiers) — highlights weak qualifiers (*very, really, slightly, suddenly*) and `-ly` adverbs so you can tighten prose with stronger verbs.
- [Punctuation](Punctuation-Mode) — flags unbalanced or unclosed quotes, double hyphens (`--`), spaced dashes, irregular ellipses, and loud punctuation (`!!`, `?!`), with right-click Quick Fixes.
- [Dialogue Tags](Dialogue-Tags) — spots adverbial speech tags (*said angrily*), comma-spliced action beats (*"No," she smiled*), inverted tags, and dialogue capitalization slips.
- [Emotion Catcher](Emotion-Catcher) — highlights abstract "told" emotion words (*angry, terrified, sad*) to spotlight show-don't-tell opportunities.
- [Proximity Echo Radar](Proximity-Echo-Radar) — flags accidental word and stem repetitions (*door/doors, sword/swords*) within an adjustable 1–100 word window, with POV-name and dialogue filters.
- [Rhythm and Pacing](Rhythm-and-Pacing) — paints a sentence-length color heatmap (cool blue short sentences to warm red long sentences) to expose monotonous pacing blocks.
- [Cliches](Cliches) — matches 92 curated fiction clichés and stock idioms (*eyes widened, dead silence, clenched his jaw*) using lemma-aware detection.
- [Redundancies](Redundancies) — highlights doubled wording (*completely empty, final outcome, past history*) with one-click right-click replacements.
- [Passive Voice](Passive-Voice) — flags passive verb constructions (*was thrown, had been stolen*) while filtering out stative adjectives (*was dressed, was gone*).
- [Sentence Architecture](Sentence-Architecture) — classifies narrative sentence openers across 6 grammatical archetypes and flags 3+ consecutive stacked runs to eliminate repetitive sentence shapes.
- [Spell Checking](Spell-Checking) — checks spelling with instant custom-dictionary/POV additions plus 68+ contextual Word Confusion rules (*their/there/they're, its/it's, breath/breathe*).
- [N-gram Scan](N-gram-Scan) — companion drawer ranking your most repeated single words, 2-word pairs, and 3-word triples with gutter ticks and right-click promotion to Crutch Words.
- [Consistency Checker](Consistency-Checker) — detects internal spelling (*gray/grey*), hyphenation (*door-way/doorway*), optional capitalization, and near-miss proper-noun typos (*Kaelen/Kaelin*, *Nita/Nina*) with two-way standardization.
- [Sticky Sentences](Sticky-Sentences) — flags wordy sentences overloaded with structural "glue" words, with configurable glue percentage, min-word threshold, and right-click breakdowns.
- [Crutch Words](Crutch-Words) — tracks your personal watchlist of habitual gestures and pet phrases (*nodded, shrugged, sighed, began to*), editable from any right-click selection or N-gram Scan.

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
- Welcome & Tips…
- Docs (`F1`)
- Menu Reference
- Check for Updates
- About Editorial

## Version
Current manual version: **2.1.4**.
