# View Menu Reference

The **View** menu configures layout options, typography sizing, and visual helpers.

## Formatted View
* **What it does**: Switches between **Formatted View** and **Simple View**.
* **Formatted View**: Displays the **Format** menu and formatting toolbar and renders document typography—font family, font size, **Bold** (`Ctrl+B`), *Italic* (`Ctrl+I`), Underline (`Ctrl+U`), Strikethrough, Text Color, 5 Highlight colors (Yellow, Cyan, Green, Pink, Gray), Paragraph Alignment (Left, Center, Right, Justify), Headings (`H1`–`H3`), and inline Word Comments/Notes.
* **Simple View**: Hides the **Format** menu and formatting toolbar and renders flat monospace text for distraction-free prose editing while safely preserving all underlying `.docx` formatting tags until you switch back or save.

## Show Document Highlights
* **What it does**: Toggles visibility of Word-style document highlights (Yellow, Cyan, Green, Pink, Gray) on screen without deleting them from your manuscript.
* **Best Use**: Temporarily hide manuscript highlights when running an Editorial analysis mode so analysis highlights stand out cleanly.

## Line Numbers
* **What it does**: Toggles the visibility of the left-hand line numbering panel.
* **Best Use**: Visible by default. Useful to keep active for referencing locations during collaborative editing or critique sessions.

## Indent First Line
* **What it does**: Toggles automatic first-line indents (standard indent size) for paragraphs.
* **Best Use**: Enabled by default to provide a book-layout reading experience while keeping drafts formatted as standard text.
* **Under the Hood**: Wrapped line continuations stay flush to the left margins (`lmargin1=px`, `lmargin2=0`), ensuring only the start of each paragraph is indented (centered and right-aligned lines stay flush).

## Zoom In / Zoom Out
* **Actions**:
  * Zoom In: `Ctrl+Plus` / `Ctrl+=` (or `Ctrl+MouseWheelUp`)
  * Zoom Out: `Ctrl+Minus` (or `Ctrl+MouseWheelDown`)
* **Best Use**: Adjusts display font sizes dynamically to improve readability. In **Formatted View**, explicit `.docx` font sizes scale proportionally on screen without altering the saved document's point sizes.

---
See also: [[Home]], [[Tools Menu Reference]]
