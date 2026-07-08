# Editorial User Manual

Editorial is a fiction-focused desktop editor for drafting, revision, and fast style-analysis passes.

## Current Release
- Latest release page: https://github.com/FoolishFrost/Editorial/releases/tag/v1.3.0
- Installer download: https://github.com/FoolishFrost/Editorial/releases/download/v1.3.0/Editorial-Setup-1.3.0.exe
- Portable download: https://github.com/FoolishFrost/Editorial/releases/download/v1.3.0/Editorial-1.3.0-portable.zip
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
- Sentence Architecture
- Cliches
- Redundancies
- Passive Voice
- Spell Checking (with inline suggestions and custom user dictionary support)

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

### Tools
- Editor Off
- Filter Words
- Weak Modifiers
- Punctuation
- Dialogue Tags
- Emotion Catcher
- Proximity Echo Radar
- Rhythm and Pacing
- Sentence Architecture

### Help
- Docs
- Check for Updates
- About Editorial

## Notes For 1.3.0
- Refactored `editorial.py` by extracting static configurations, theme parameters, and export logic into `editorial_config.py` and `editorial_export.py`.
- Fixed formatting state issues (like "Clean Whitespace" and quote conversions) resetting the cursor position and scroll view to the top.
- Fixed layout indentation and spelling checker updates being disabled after formatting changes.

## Notes For 1.2.9
- Refined dialogue ignoring logic inside the Sentence Architecture tool: when "Ignore Dialogue" is active, highlight tag ranges are automatically trimmed to **exclude** any leading or trailing quoted speech.
- This ensures dialogue-only clauses are completely unhighlighted, and mixed sentences (e.g. Dialogue + Narrative) highlight only the narrative parts.

## Notes For 1.2.8
- Fixed dialogue filtering logic under "Ignore Dialogue" checkbox options so that dialogue-only sentences (e.g. `"What?"` or `"Yes."`) are completely ignored instead of mistakenly highlighted as Fragments.

## Notes For 1.2.7
- Added interactive click-to-toggle highlighting on the Sentence Architecture status bar legend keys, allowing writers to filter specific sentence structures.
- Displayed sentence count metrics directly inside the legend's colored button widgets.
- Simplified the left status text description to clean up the user interface.

## Notes For 1.2.6
- Updated highlighting colors to brighter, higher-contrast variants to ensure active tags and stack borders are clearly visible on dark theme backgrounds.
- Verified and finalized the structural exclusion logic for complex subordinate sentences to prevent false alerts on well-crafted, varied prose.

## Notes For 1.2.5
- Added the **Fragment** sentence archetype (`arch_fragment`) to identify incomplete structures and dropped-subject sequences.
- Refined the **Subject-First Opener** complexity rules to target only simple structures and avoid false alarms on complex subordinate clauses.
- Re-mapped Simultaneous Setup to Sage Green, and Fragments to Pale Grey.
- Updated status bar legend key to display all 6 active keys.
- Expanded RTF export configurations to fully support all 6 normal and stacked archetypes.

## Notes For 1.2.4
- Added **Sentence Architecture** mode to target prose repetition patterns on the sentence level.
- Implemented **Syntax Stacks** monitoring (3+ consecutive identical patterns in a 100-word moving window).
- Re-styled stacked variants with intensified highlighting and solid outline borders.
- Updated density heatmap to display stacked segments in brighter colors.
- Removed "Ignore Dialogue" from the Tools menu while keeping it as a context-aware toolbar checkbox toggle.
- Optimized syntax stack detection to run in $O(N)$ time, avoiding hangs on full-length novels.

## Notes For 1.2.3
- Fixed cliché variation matching for inserts inside latter parts of a phrase.

## Notes For 1.2.2
- Replaced the direct literal cliché phrase matcher with a spaCy-based lemmatizer Matcher.

## Notes For 1.2.1
- Added range sliders for real-time adjustments of Proximity Echo Radar (sensitivity) and Rhythm & Pacing (max sentence length).

## Version
Current manual version: **1.3.0**.
