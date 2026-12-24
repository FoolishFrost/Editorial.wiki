# File Menu Reference

The **File** menu handles core document operations, auto-save recovery, and application settings.

## New
* **What it does**: Creates a blank document.
* **Shortcut**: `Ctrl+N`
* **Best Use**: Clears the editor session. If you have unsaved changes, the app will prompt you to save your draft before discarding.

## Open
* **What it does**: Loads a Word document (`.docx`), Rich Text file (`.rtf`), plain text file (`.txt`), or Markdown file (`.md`) from your disk.
* **Shortcut**: `Ctrl+O`
* **Best Use**: Opens your drafting projects, including Microsoft Word and Scrivener-exported `.docx` or `.rtf` manuscripts. If a newer auto-saved recovery snapshot exists for that file, Editorial prompts to restore it. If a `<manuscript>.editorial.json` sidecar file exists alongside the manuscript, book-specific POV names and mode settings are loaded automatically.

## Open Recent
* **What it does**: Lists your most recently opened manuscripts and Scrivener projects for one-click reopening.
* **Best Use**: Jump straight back into active manuscripts without browsing folders.

## Save
* **What it does**: Atomically saves the current file (or all modified scenes in an open Scrivener project), clears its crash-recovery snapshot, and updates its `<manuscript>.editorial.json` sidecar settings.
* **Lossless Round-Trip**: Before the first overwrite each session for `.docx`, `.rtf`, or `.scriv` scenes, Editorial saves a rolling timestamped `.bak` backup (up to 10 copies) in `%APPDATA%\Foolish Designs\Editorial\backups`. Untouched `.docx` paragraphs remain 100% byte-for-byte identical, and untouched Scrivener scenes are never rewritten.
* **Shortcut**: `Ctrl+S`
* **Best Use**: Frequent saving is recommended. An asterisk `*` in the window title indicates unsaved changes.

## Save As
* **What it does**: Saves the current draft to a new file location, path, or format (`.docx`, `.rtf`, `.txt`, or `.md`).
* **Shortcut**: `Ctrl+Shift+S`
* **Best Use**: Useful for creating versioned draft checkpoints (e.g., `Draft_Ch1_v2.docx`).

## Open Scrivener Project (`.scriv`)…
* **What it does**: Opens a Scrivener 3 `.scriv` folder directly in the left **Binder** sidebar and loads the Draft/Manuscript in seamless **Scrivenings** mode with a non-blocking animated loading overlay.
* **Lock Safety**: Refuses to open if Scrivener currently holds `Files/user.lock` (close the project in Scrivener first).

## Save Scrivener Project
* **What it does**: Atomically writes only modified scenes back to `Files/Data/<UUID>/content.rtf` (plus native Inspector Comments in `content.comments`), updates `Files/search.indexes`, and checks each dirty scene's on-disk timestamp/size first so external cloud-sync or Scrivener edits are never silently overwritten.

## Save Scrivener Project As…
* **What it does**: Copies the open `.scriv` project to a new `.scriv` folder and saves all buffered edits there, leaving the original `.scriv` package completely untouched.

## Silent Auto-Save & Crash Recovery
* **What it does**: Every 60 seconds, if you have unsaved edits, Editorial writes an atomic local recovery snapshot (preserving rich formatting, inline tokens, and multi-scene Scrivener drafts) to its AppData `autosave` folder.
* **Cleanup**: Saving the file or exiting cleanly removes the recovery snapshot automatically. If the app closes unexpectedly, Editorial offers to restore the snapshot on next startup (for untitled drafts) or when reopening that file/project.

## Settings
* **What it does**: Opens the Settings dialog to configure spelling checker options, editor mode settings, and customizable word lists.
* **Shortcut**: None
* **Best Use**: Customize preferences across three tabs (**Spelling Checker**, **Mode Settings** — including Echo Radar, Rhythm & Pacing, Sticky Sentences, Consistency Checker, Sentence Architecture, Filter Words POV, and Dialogue Ignore toggles — and **Mode Lists** — including `POV Names`, `Filter Words`, `Cliches`, `Redundancies`, `Emotion Catcher`, `Sticky Glue Words`, and `Crutch Words`), or click **Reset to Defaults** to restore default mode settings.

---
See also: [[Home]], [[Tools Menu Reference]]
