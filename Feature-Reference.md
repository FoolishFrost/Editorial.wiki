# Feature Reference

## Core Editing
- New, Open, Save, and Save As
- Undo and Redo
- Cut, Copy, Paste, and Select All
- Find and Replace
- Line Number toggle
- Indent First Line toggle
- Zoom controls

## Analysis Modes
Editorial uses one active editor mode at a time.

### Filter Words
Highlights common filter-style wording and supports POV-aware analysis with the toolbar POV selector and Tools -> POV Names.

Shortcut: Ctrl+Shift+F

### Weak Modifiers
Highlights weaker modifying language for revision passes.

Shortcut: Ctrl+Shift+W

### Punctuation
Flags dialogue punctuation patterns such as quote, dash, ellipsis, and loud punctuation issues. Also includes options under the Edit -> Punctuation menu to normalize ellipses to standard unspaced formatting (`...`), clean extra whitespaces, or convert smart/straight quotes.

Shortcut: Ctrl+Shift+P

### Dialogue Tags
Highlights suspect dialogue tag patterns and related punctuation/tag combinations.

Shortcut: Ctrl+Shift+D

### Emotion Catcher
Marks emotional cue words for a tell-vs-show review pass.

Shortcut: Ctrl+Shift+E

### Proximity Echo Radar
Highlights repeated words that recur too closely together. Includes a sensitivity slider (range 1-100, default 80) in the toolbar to adjust the target word distance checks.

Shortcut: Ctrl+Shift+R

### Rhythm and Pacing
Builds a sentence-length heatmap to help spot abrupt pacing swings and long-run sentence clusters. Includes a sentence-length threshold slider (range 5-50, default 19) in the toolbar. Relies on relative thresholds for short sentences (20%) and average sentences (60%) calculated automatically.

Shortcut: Ctrl+Shift+M

## Export
### Highlighted RTF
Exports the current active analysis pass with color formatting preserved.

### Tagged Text
Exports text with mode markers inserted into the plain text output.

Rules:
- Export is disabled when Editor Off is selected.
- Tagged Text is available only for modes where plain text tags make sense.
- Rhythm and Pacing disables Tagged Text and keeps Highlighted RTF available.

## Update Behavior
- Analysis passes are designed to avoid unnecessary reprocessing while you type.
- If a mode indicates its results are stale after edits, use Update to refresh the current pass.
- Recent releases improved chunked highlight application and cache rebuilding to reduce UI jank on larger drafts.

## Help and About
### Docs
Opens the GitHub Wiki manual.

### Check for Updates
Checks the latest GitHub release and lists release assets.

### About Editorial
Shows app version information and, when available, git commit/tag details.

See also: [[Home]], [[Installation and Upgrading]], and [[Troubleshooting]].