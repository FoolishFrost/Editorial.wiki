# Editorial User Manual

Editorial is a fiction-focused desktop editor for drafting, revision, and fast style-analysis passes.

## Current Release
- Latest release page: https://github.com/FoolishFrost/Editorial/releases/tag/v1.2.3
- Installer download: https://github.com/FoolishFrost/Editorial/releases/download/v1.2.3/Editorial-Setup-1.2.3.exe
- Portable download: https://github.com/FoolishFrost/Editorial/releases/download/v1.2.3/Editorial-1.2.3-portable.zip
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

## Notes For 1.2.3
- Fixed cliché variation matching for inserts inside latter parts of a phrase (e.g. matching *I avoided the subject like the proverbial plague* where *proverbial* is inserted between *the* and *plague*).
- Allows up to 2 optional words between any consecutive pair of lemmas inside a cliché phrase.

## Notes For 1.2.2
- Replaced the direct literal cliché phrase matcher with a spaCy-based lemmatizer Matcher.
- Supports grammatical inflections and verb tenses (e.g. matching *avoided*, *avoiding*, *avoids* for the cliché *avoid like the plague*).
- Allows intermediate words/pronouns/names between the key parts of the cliché phrase (e.g. matching *avoided John like the plague* or *avoiding him completely like the plague* with up to 3 optional words).

## Notes For 1.2.1
- Added range sliders for real-time adjustments of Proximity Echo Radar (sensitivity) and Rhythm & Pacing (max sentence length).
- Added full support for curly apostrophes and single quotes (`‘` and `’`) in typo and pacing analyzers, preventing incorrect contractions checks.
- Changed ellipsis spacing tool to replace ellipsis formats with standard unspaced three-dots `...` instead of spaced `. . .`.
- Fixed sentence boundary detection in Rhythm & Pacing so highlights end cleanly at newline characters and don't spill across the empty margins.
- Bundled external configuration dictionaries (`cliches.txt` and `redundancies.txt`) in setup installers and portable ZIP packages.

## Version
Current manual version: **1.2.3**.
