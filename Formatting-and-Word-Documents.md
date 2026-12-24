# Formatting, Word (`.docx`), RTF & Scrivener 3 Guide

Editorial 2.1 supports native **Scrivener 3 (`.scriv`)** projects, Word (`.docx`), and Rich Text (`.rtf`) loading, rich formatting, lossless round-trip saving, and rich clipboard copy/paste—while still letting you switch to distraction-free flat text whenever you want.

![Editorial Scrivener 3 Binder and Formatted View](https://raw.githubusercontent.com/FoolishFrost/Editorial/main/help/img/scrivener_binder.jpg)

---

## Scrivener 3 (`.scriv`) Projects & Binder

Use **File → Open Scrivener Project (`.scriv`)…** to open any Scrivener 3 project directly:

* **Binder Tree & Scrivenings Mode**: Click any individual scene to edit it alone, or click a folder or the root **Manuscript** node to load all nested scenes seamlessly in one continuous editor separated by protected scene divider bars (`── Scene Title ──`).
* **Responsive Async Loading & Cache**: Opening large novels or selecting root folders like **Manuscript** loads scenes in a background thread with an animated spinner, live progress bar, and scene counter while locking controls against conflicting clicks. Unchanged scenes are cached by disk `(mtime, size)` so returning to **Manuscript** is fast.
* **Research & Notes Toggle**: Check **Show all project folders (Research/Notes)** at the bottom of the Binder to view non-Draft folders when needed.
* **Native Inspector Comments**: Editorial reads and writes Scrivener 3's native `content.comments` XML and `{\*\Scrv_annot ...}` markers cleanly.
* **Commercial-Safe Round-Trip Guards**:
  * Refuses to open or overwrite a project that is currently open in Scrivener (`Files/user.lock`).
  * Checks on-disk `content.rtf` timestamp/size before saving to warn against external cloud-sync or Scrivener changes (`ScrivenerConflictError`).
  * Writes only dirty scenes atomically, syncs `Files/search.indexes`, saves rolling backups in AppData, and leaves `.scrivx` structure, Synopses, Labels, and Snapshots untouched.
  * Preserves RTF tables, inline images, native lists, soft breaks (`\line`), bare-domain hyperlinks, Inspector Footnotes, and custom `{\*\...}` groups verbatim via protected tokens across edits, saves, and crash recovery.

---

## Simple View vs. Formatted View

Toggle **View → Formatted View** at any time:

* **Formatted View**: Reveals the formatting toolbar and displays actual document fonts, point sizes, bold, italic, underline, strikethrough, text colors, highlight colors, paragraph alignment, headings, and inline Word comments/notes.
* **Simple View**: Hides the formatting toolbar and displays clean monospace text so you can revise prose without visual clutter. **No formatting is lost**—every underlying `.docx` style tag remains attached and is preserved when you switch back or save.

---

## Formatting Toolbar Controls (Formatted View)

* **Font Family & Size**: Choose any installed font family and point size (e.g., Georgia 12pt, Times New Roman 12pt, 24pt chapter titles).
* **Inline Styles**: **Bold** (`Ctrl+B`), *Italic* (`Ctrl+I`), Underline (`Ctrl+U`), and Strikethrough.
* **Text Color**: Apply custom foreground text colors to any selection.
* **Highlight Colors**: Apply 5 Word-compatible highlight colors (**Yellow**, **Cyan**, **Green**, **Pink**, **Gray**) or **Clear** highlights.
* **Paragraph Alignment**: Left, Center (ideal for title pages, chapter headings, and `***` scene breaks), Right, and Justify.
* **Headings**: Apply `Normal`, `H1`, `H2`, or `H3` paragraph heading styles.
* **Notes (Word Comments)**: Select any span of text and attach an editorial note. Notes save as native Word comments (`w:commentRangeStart`/`End`) that open cleanly in Microsoft Word and Scrivener, and note dialogs open centered over the active Editorial window.

---

## Lossless `.docx` Round-Trip Safety

When you open an existing `.docx` file (including Scrivener-compiled novels) and save it back:

* **Untouched paragraphs stay 100% byte-for-byte identical** in the underlying XML—preserving page size (e.g., 6×9 trade paperback), margins, headers, footers, page numbers, footnotes, tables, and section breaks.
* **Automatic rolling backups**: Before the first overwrite of an existing `.docx` each session, Editorial saves a timestamped `.bak` copy (retaining up to 10 rolling backups per file) in `%APPDATA%\Foolish Designs\Editorial\backups`.
* **Full Format-Aware Undo / Redo**: Every text edit, rich paste, font/size/color/highlight/alignment/heading change, and note edit is tracked on one unified `Ctrl+Z` / `Ctrl+Y` timeline.

---

## Rich Copy & Paste (`CF_HTML`)

* In **Formatted View**, `Ctrl+C`, `Ctrl+X`, and `Ctrl+V` read and write native HTML clipboard formatting (`CF_HTML`), preserving bold, italics, underline, strikethrough, highlights, text colors, fonts, sizes, headings, and alignment between Editorial, Microsoft Word, Scrivener, Google Docs, and browsers.
* Use **Edit → Paste Plain Text** (`Ctrl+Shift+V`) whenever you want unformatted text even in Formatted View.
* In **Simple View**, Copy/Cut/Paste operate as plain text.

---

## Proportional Zoom

Press `Ctrl+=` / `Ctrl+-` (or `Ctrl+MouseWheel`) to zoom in and out. In **Formatted View**, explicit document font sizes (like 12pt body text and 24pt headings) scale proportionally on screen without changing the actual point sizes saved to your `.docx` file.

---
See also: [[Home]], [[File Menu Reference]], [[View Menu Reference]], [[Edit Menu Reference]]
