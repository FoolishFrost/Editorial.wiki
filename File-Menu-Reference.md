# File Menu Reference

Manages opening, saving, Scrivener 3 projects, recent manuscripts, crash recovery, and application settings.

* **New** `Ctrl+N`: Clears the editor to begin a blank document. Prompts to save if you have unsaved changes.
* **Open…** `Ctrl+O`: Opens a Word document (`.docx`), Rich Text file (`.rtf`), plain text file (`.txt`), or Markdown file (`.md`). If a newer auto-saved recovery snapshot exists for that file, Editorial offers to restore it. If a `<manuscript>.editorial.json` sidecar exists beside the file, book-specific POV names and mode settings load automatically.
* **Open Recent:** Lists your most recently opened manuscripts and Scrivener projects for one-click reopening.
* **Save** `Ctrl+S`: Atomically saves the current `.docx` or `.rtf` file (or all modified scenes in an open Scrivener project), clears its crash-recovery snapshot, and updates its `<manuscript>.editorial.json` sidecar. If the open file was imported from plain text (`.txt` / `.md`), Editorial opens **Save As…** defaulting to `.rtf` so formatting and notes are never lost. Editorial also saves rolling timestamped backups in `%APPDATA%\Foolish Designs\Editorial\backups` before the first overwrite each session.
* **Save As…** `Ctrl+Shift+S`: Saves the current manuscript under a new name, folder, or format (`.rtf` or `.docx`; RTF is the minimum save format so formatting and Note Mode comments are always preserved).
* **Open Scrivener Project (.scriv)…:** Opens a Scrivener 3 `.scriv` project folder in the left Binder sidebar and loads the Draft/Manuscript in Scrivenings mode with an animated progress overlay. Refuses to open if Scrivener currently holds `Files/user.lock`.
* **Save Scrivener Project:** Atomically saves only modified scenes back into `Files/Data/<UUID>/content.rtf` (and `content.comments`), updates `Files/search.indexes`, and checks for external cloud-sync conflicts before overwriting.
* **Save Scrivener Project As…:** Copies the open `.scriv` package to a new `.scriv` folder, saves all buffered scene edits there, and leaves the original project completely untouched.
* **Settings…:** Opens the configuration dialog with three tabs—**Spelling Checker**, **Mode Settings**, and **Mode Lists**—plus a one-click **Reset to Defaults** button.
* **Exit:** Closes the application (prompting if you have unsaved edits).

> [!TIP]
> **Silent Auto-Save & Crash Recovery:** Every 60 seconds, if you have unsaved changes, Editorial writes an atomic recovery snapshot (including rich formatting, inline tokens, and multi-scene Scrivener drafts) to its local AppData folder. Clean saves and clean exits remove the snapshot automatically.

---
See also: [[Home]] · [Formatting, Word, RTF & Scrivener](Formatting-and-Word-Documents) · [[Tools Menu Reference]]
