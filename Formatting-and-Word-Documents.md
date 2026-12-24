# Formatting, Word (`.docx`), RTF & Scrivener 3 Guide

Editorial 2.1 supports native **Scrivener 3 (`.scriv`)** projects, Word (`.docx`), and Rich Text (`.rtf`) loading, rich formatting, lossless round-trip saving, and rich clipboard copy/paste—while still letting you switch to distraction-free flat text whenever you want.

![Scrivener 3 Binder and Formatted View in Editorial](https://raw.githubusercontent.com/FoolishFrost/Editorial/main/help/img/scrivener_binder.jpg)
*Formatted View editing a multi-scene Scrivener 3 project with live Binder navigation and scene dividers.*

## Scrivener 3 (`.scriv`) Projects & Binder

Use **File → Open Scrivener Project (.scriv)…** to open any Scrivener 3 project directly:

* **Binder Tree & Scrivenings Mode:** Click any individual scene to edit it alone, or click a folder or the root **Manuscript** node to load all nested scenes seamlessly in one continuous editor separated by protected scene dividers (`—— Scene Title ——`).
* **Responsive Async Loading:** Opening large novels or clicking root folders like **Manuscript** loads scenes asynchronously with an animated spinner, live progress bar, and scene counter while locking controls against conflicting clicks. Already-loaded scenes are cached by disk timestamp/size so returning to **Manuscript** is fast.
* **Research & Notes Toggle:** Check **Show all project folders (Research/Notes)** at the bottom of the Binder to browse non-Draft folders when needed.
* **Native Inspector Comments:** Editorial reads and writes Scrivener 3’s native `content.comments` XML and `{\*\Scrv_annot ...}` markers so comments round-trip cleanly between Scrivener 3 and Editorial.
* **Dirty-Only Atomic Saves & Safety Guards:**
  * **Hard Lock Guard (`Files/user.lock`):** Editorial refuses to open or overwrite a project that is currently open in Scrivener.
  * **External-Change Conflict Guard:** Before saving, Editorial checks each modified scene’s on-disk `content.rtf` timestamp/size and warns you if Scrivener or cloud sync modified it externally.
  * **Untouched Scenes Stay Untouched:** Only modified scenes are written back to disk, `Files/search.indexes` is updated atomically, rolling backups are saved in AppData, and `.scrivx` structure, Synopses, Labels, and Snapshots are never overwritten.
  * **RTF Token Preservation:** Tables, inline images, native RTF lists, soft line breaks (`\line`), bare-domain hyperlinks, Inspector Footnotes, and custom Scrivener `{\*\...}` groups are preserved verbatim via protected tokens across edits, saves, and crash recovery.

## Simple View vs. Formatted View

Toggle **View → Formatted View** at any time:

* **Formatted View:** Reveals the formatting toolbar and displays actual document fonts, point sizes, bold, italic, underline, strikethrough, text colors, highlight colors, paragraph alignment, headings, and inline notes/comments.
* **Simple View:** Hides the formatting toolbar and displays clean monospace text so you can edit prose without visual clutter. **No formatting is lost**—every underlying `.docx` / `.rtf` style tag stays attached and is saved back when you save.

## Formatting Toolbar Controls (Formatted View)

* **Font Family & Size:** Select any installed font and point size (e.g. Georgia 12pt, Times New Roman 12pt, 24pt titles).
* **Inline Styles:** **Bold** (`Ctrl+B`), *Italic* (`Ctrl+I`), <u>Underline</u> (`Ctrl+U`), and ~~Strikethrough~~.
* **Text Color & Highlights:** Apply custom text colors or choose from 5 Word/Scrivener-compatible highlight colors (**Yellow**, **Cyan**, **Green**, **Pink**, **Gray**, or **Clear**).
* **Paragraph Alignment:** Left, Center (ideal for chapter titles and `***` scene breaks), Right, and Justify.
* **Headings:** Apply `Normal`, `H1`, `H2`, or `H3` paragraph heading styles.
* **Notes (Word & Scrivener Comments):** Select text and attach an editorial note (`Ctrl+Alt+M`). Notes save as native Word comments (`w:commentRangeStart` / `End`) in `.docx` and native Scrivener Inspector Comments (`content.comments`) in `.scriv`.

## Lossless `.docx` & `.rtf` Round-Trip Safety

When you open an existing `.docx` or `.rtf` file (including Scrivener exports) and save it back:

* **Untouched paragraphs stay 100% byte-for-byte identical** in `.docx` XML—preserving page size (e.g. 6×9 trade paperback), margins, headers, footers, page numbers, footnotes, tracked changes (`<w:ins>` / `<w:del>`), tables, and section breaks.
* **Automatic rolling backup:** Before the first overwrite of an existing `.docx`, `.rtf`, or Scrivener scene each session, Editorial saves a timestamped `.bak` copy (retaining up to 10 rolling backups per file) in `%APPDATA%\Foolish Designs\Editorial\backups`.
* **Full Format-Aware Undo/Redo:** Every text edit, rich paste, bulk punctuation transform, font/size/color/highlight/alignment/heading change, and note edit is tracked on one unified `Ctrl+Z` / `Ctrl+Y` timeline.

## Rich Copy & Paste

In **Formatted View**, `Ctrl+C`, `Ctrl+X`, and `Ctrl+V` read and write native HTML clipboard formatting (`CF_HTML`), preserving bold, italics, underline, strikethrough, highlights, colors, fonts, sizes, headings, and centering between Editorial, Word, Scrivener, and Google Docs. Use **Edit → Paste Plain Text** (`Ctrl+Shift+V`) whenever you want unformatted text.

## Proportional Zoom

Press `Ctrl+=` / `Ctrl+-` (or `Ctrl+MouseWheel`) to zoom in and out. In Formatted View, explicit document font sizes (like 12pt body text and 24pt chapter titles) scale proportionally on screen without changing the actual point sizes saved to your file.

---
See also: [[Home]] · [[File Menu Reference]] · [[Format Menu Reference]] · [[View Menu Reference]]
