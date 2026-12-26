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
- Latest release page: https://github.com/FoolishFrost/Editorial/releases/tag/v2.3.0
- Installer download: https://github.com/FoolishFrost/Editorial/releases/download/v2.3.0/Editorial-Setup-2.3.0.exe
- Portable download: https://github.com/FoolishFrost/Editorial/releases/download/v2.3.0/Editorial-2.3.0-portable.zip
- SHA-256 checksums: https://github.com/FoolishFrost/Editorial/releases/download/v2.3.0/SHA256SUMS.txt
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

## Before Your First Pass
1. **Always work on a backup copy:** Before opening any `.docx`, `.rtf`, or Scrivener (`.scriv`) project, keep a safe copy elsewhere (and close the project in Scrivener before opening `.scriv` in Editorial).
2. **Add Character & POV Names first (`Tools → Character / POV Names…`):** Spend 30 seconds entering character and place names. That one list upgrades **four tools at once**—[Spell Checking](Spell-Checking), POV-aware [Filter Words](Filter-Words), [Proximity Echo Radar](Proximity-Echo-Radar) (`Ignore POV Names`), and [Consistency Checker](Consistency-Checker)'s near-miss name typo alerts.
3. **Triage with a Diagnostic Report (`Tools → Diagnostic Summary Report…`):** Run a quick overview report to spot which 2–3 prose habits actually show up heavy in *this* manuscript instead of feeling pressured to run all 15 modes.
4. **Highlights are signals, not errors:** You are not trying to get to zero highlights—you are hunting dense clusters and repeating habits where tightening a line will sharpen the scene.
5. **Why highlights wait while you type:** Editorial avoids keystroke lag on 100,000+ word books. Press `F5` (or click **Refresh**) to rescan after editing, or toggle **Tools → Live Paragraph Analysis (Auto)** if you prefer automatic paragraph updates.

## Which Tool for Which Problem?
| If your draft feels… | Start with these tools |
|---|---|
| Prose feels distant or "told" | [Filter Words](Filter-Words) · [Emotion Catcher](Emotion-Catcher) · [Passive Voice](Passive-Voice) |
| Pacing drags or feels choppy | [Rhythm and Pacing](Rhythm-and-Pacing) · [Sentence Architecture](Sentence-Architecture) · [Sticky Sentences](Sticky-Sentences) |
| Repeating words or pet tics | [N-gram Scan](N-gram-Scan) · [Crutch Words](Crutch-Words) · [Proximity Echo Radar](Proximity-Echo-Radar) |
| Dialogue reads stiff or messy | [Dialogue Tags](Dialogue-Tags) · [Punctuation](Punctuation-Mode) |
| Final proof before beta readers / print | [Spell Checking](Spell-Checking) · [Consistency Checker](Consistency-Checker) · [Punctuation](Punctuation-Mode) |

## Typical Workflow
1. Open or paste your draft.
2. Pick an analysis mode from the toolbar or Tools menu, or click N-gram Scan. (Click the `ⓘ` button beside the dropdown anytime for that tool's guide.)
3. Review highlights, step through hits with `◀`/`▶` (`F3`/`Shift+F3`), scrub the left-gutter density heatmap, or hold middle-click and drag for rapid scroll.
4. Edit the text (or right-click for Quick Fixes).
5. Press `F5` or click **Refresh** when the mode indicates changes are pending.

## Navigating Long Manuscripts (Heatmaps & Rapid Scroll)
Editorial is built for full-length novels of 100,000+ words and gives you two fast visual ways to sweep through a draft without losing your place:

- **Left-Gutter Heatmaps & Density Maps:** Whenever an analysis mode or **N-gram Scan** selection is active, a vertical bird's-eye map of your *entire* manuscript (top = beginning, bottom = end) appears along the left edge of the editor:
  - **Viewport Frame:** A subtle highlighted band marks the exact slice of the manuscript currently visible on screen.
  - **Click or Click-and-Drag Scrubbing:** Left-click any band to jump straight to that cluster of hits, or **hold left-click and drag up or down** along the bar to scrub smoothly across the whole book in real time.
  - **Reading the Colors:** Brighter, denser bands pinpoint chapters with heavy concentrations of hits, while dark stretches are clean. Multi-category modes paint specialized lanes—such as split **red/blue** bars in [Spell Checking](Spell-Checking) (typos vs. word confusions), split **green/amber** bars in [Consistency Checker](Consistency-Checker) Focus mode (majority vs. minority variants), a **cool-to-warm** sentence-length barcode in [Rhythm and Pacing](Rhythm-and-Pacing), a **6-color** opener barcode in [Sentence Architecture](Sentence-Architecture), and an amber warning-dot band in [Punctuation](Punctuation-Mode).
- **Middle-Mouse Rapid Drag-Scroll (Windows & Linux):** Press and hold the **middle mouse button** (click and hold your scroll wheel) anywhere inside the text editor, then drag the mouse up or down. Editorial scrolls at an accelerated rate so you can sweep briskly through long scenes or entire chapters while visually scanning color highlights—release the wheel to stop right where your eye catches a cluster.
- **Hit Stepping & Outline:** Use `◀`/`▶` (`Shift+F3` / `F3`) to jump strictly from hit to hit, or press `Ctrl+Shift+O` to jump by chapter or Scrivener scene in the Outline / Binder sidebar.

## Keyboard & Mouse Shortcuts Cheat Sheet
| Control | Action |
|---|---|
| **Click / Drag Left Heatmap** | Click or hold-drag the left density bar to scrub anywhere in the manuscript |
| **Middle-Click + Drag** | Hold scroll wheel and drag in text for rapid accelerated scroll (Windows & Linux) |
| `F3` / `Shift+F3` | Step forward / backward from hit to hit (`◀` / `▶`) |
| `F5` | Rescan and refresh highlights after making edits |
| `Ctrl+Shift+O` | Toggle Manuscript Outline / Scrivener Binder sidebar |
| `Ctrl+Shift+V` | Paste Plain Text (strips formatting from clipboard) |
| `Ctrl+Alt+M` | Add or edit an inline Note / Word or Scrivener Comment |
| `Ctrl+=` / `Ctrl+-` / `Ctrl+Wheel` | Zoom text proportionally (`F1` opens the Offline Manual) |

## Making Editorial Fit Your Voice
- **Teach Editorial with Right-Click:** You don't have to dig into settings files to customize lists—right-click any flagged word for one-click Quick Fixes, or highlight any 1–5 word phrase in your draft and right-click to add it straight to **Crutch Words**, **POV Names**, your **Custom Dictionary**, or other customizable mode lists.
- **Per-Book Settings (`.editorial.json`):** Editorial automatically saves each manuscript's POV names, ignored consistency pairs, and mode thresholds in a sidecar file (`<manuscript>.editorial.json`) beside your book so different novels never cross-contaminate.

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
- Read Aloud (`Ctrl+Shift+L`)
- Word Count…
- Diagnostic Summary Report…

### Help
- Welcome & Tips…
- Docs (`F1`)
- Menu Reference
- Check for Updates *(also manages the optional Offline Read-Aloud Voice Pack)*
- About Editorial

## Version
Current manual version: **2.3.0**.
