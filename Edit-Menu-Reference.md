# Edit Menu Reference

Provides unified format-aware undo/redo, rich clipboard operations, and document search/replace.

* **Undo** `Ctrl+Z`: Reverts the last text edit, rich paste, bulk punctuation transform, formatting change (font, size, bold, italic, underline, strikethrough, color, highlight, alignment, heading), or note change in a single step.
* **Redo** `Ctrl+Y`: Re-applies the last undone text, bulk transform, or formatting change.
* **Cut / Copy / Paste** (`Ctrl+X` / `Ctrl+C` / `Ctrl+V`): In **Formatted View**, preserves rich formatting (`CF_HTML`) when copying between Editorial, Microsoft Word, Scrivener, Google Docs, and browsers. In **Simple View**, operates as plain text. In Scrivener Scrivenings mode, Cut and Paste are automatically guarded against crossing scene divider bars so scenes can never merge accidentally.
* **Paste Plain Text** `Ctrl+Shift+V`: Pastes clipboard contents without any formatting tags, even while in Formatted View.
* **Select All** `Ctrl+A`: Selects the entire manuscript.
* **Find…** `Ctrl+F`: Opens the bottom search bar (supporting plain-text, case-sensitive, whole-word, and Regex search with a built-in 2-second timeout guard against runaway patterns). Matches highlight across the draft so you can step through them quickly.
* **Replace…** `Ctrl+H`: Opens search-and-replace controls for single-step or global replacements in a single undoable action (automatically preserving Scrivenings scene dividers).

---
See also: [[Home]] · [[File Menu Reference]] · [[Format Menu Reference]]
