# Edit Menu Reference

The **Edit** menu covers history actions, clipboard operations, search utilities, and character conversions.

## Undo / Redo
* **Actions**:
  * Undo: `Ctrl+Z`
  * Redo: `Ctrl+Y`
* **Best Use**: Editorial features an unlimited, **format-aware** undo/redo history. Text edits, rich pastes, formatting changes (font, size, bold, italic, underline, strikethrough, color, highlight, alignment, headings), note edits, and bulk actions (like "Clean Whitespace") are all tracked on one unified undo timeline.

## Cut / Copy / Paste / Paste Plain Text / Select All
* **Standard Shortcuts**:
  * Cut: `Ctrl+X`
  * Copy: `Ctrl+C`
  * Paste: `Ctrl+V` (preserves rich `CF_HTML` formatting in **Formatted View** when copying between Editorial, Word, Scrivener, Google Docs, and browsers; plain text in **Simple View**)
  * Paste Plain Text: `Ctrl+Shift+V` (pastes unformatted text even in Formatted View)
  * Select All: `Ctrl+A`

---

## Find / Replace Panel
* **Actions**: Opens a collapsible panel at the bottom of the editor window.
* **Shortcut**: `Ctrl+F`
* **Features**:
  * **Find Next**: Search for matching substrings (case-insensitive).
  * **Replace Next**: Replaces the currently highlighted match and advances.
  * **Replace All**: Replaces all matching instances in the document.
* **Best Use**: Useful for project-wide character name swaps, cleaning up persistent typos, or removing overused words. Re-applies first-line indents and schedules spelling updates automatically on completions.

---

## Punctuation Conversions (Submenu)
Editorial provides automated punctuation utilities to tidy draft styling. These operate on selected text or the entire document if nothing is selected.

> [!TIP]
> In v1.3.0, running these conversions preserves your vertical scroll position and cursor location, preventing jumps when modifying large drafts.

### Convert to Smart Quotes
* **What it does**: Replaces straight quotes (`"` and `'`) with directional curly quotes (`“`, `”`, `‘`, `’`), dynamically detecting speech openings, closings, and internal contraction apostrophes.
* **Best Use**: Convert drafts before final publishing to ensure correct typographic styling.

### Convert to Straight Quotes
* **What it does**: Replaces all smart quotes with plain straight quotes.
* **Best Use**: Prepares drafts for import into tools or compilers that do not support unicode smart quotation characters.

### Convert Ellipses Spaced
* **What it does**: Normalizes all triple-dot formats (spaced `. . .`, unicode `…`, or quadruple dots `....`) to standard unspaced three-dots (`...`).
* **Best Use**: Standardizes dialogue pacing marks for publishers who prefer unspaced dots.

### Convert Ellipses Char
* **What it does**: Converts all three-dot strings into the single unicode ellipsis character (`…`).
* **Best Use**: Tightens word counts and aligns character spacing.

### Clean Whitespace
* **What it does**: Strips trailing spaces/tabs from the end of all lines and collapses any contiguous sequences of multiple spaces or tabs into a single space.
* **Best Use**: Run this pass to clean up messy formatting from imports or rapid drafting sessions.

---
See also: [[Home]], [[Tools Menu Reference]]
