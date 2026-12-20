# File Menu Reference

The **File** menu handles core document operations, custom formatting compilers, and document outputs.

## New
* **What it does**: Creates a blank document.
* **Shortcut**: `Ctrl+N`
* **Best Use**: Clears the editor session. If you have unsaved changes, the app will prompt you to save your draft before discarding.

## Open
* **What it does**: Loads a plain text (`.txt`) or Markdown (`.md`) file from your disk.
* **Shortcut**: `Ctrl+O`
* **Best Use**: Opens your drafting projects. If a newer auto-saved recovery snapshot exists for that file, Editorial prompts to restore it. If a `<manuscript>.editorial.json` sidecar file exists alongside the manuscript, book-specific POV names and mode settings are loaded automatically.

## Save
* **What it does**: Atomically saves the current content back to its disk path, clears its crash-recovery snapshot, and updates its `<manuscript>.editorial.json` sidecar settings.
* **Shortcut**: `Ctrl+S`
* **Best Use**: Frequent saving is recommended. An asterisk `*` in the window title indicates unsaved changes.

## Save As
* **What it does**: Saves the current draft to a new file location and path.
* **Shortcut**: `Ctrl+Shift+S`
* **Best Use**: Useful for creating versioned draft checkpoints (e.g., `Draft_Ch1_v2.txt`).

## Silent Auto-Save & Crash Recovery
* **What it does**: Every 60 seconds, if you have unsaved edits, Editorial writes an atomic local recovery snapshot to its AppData `autosave` folder.
* **Cleanup**: Saving the file or exiting cleanly removes the recovery snapshot automatically. If the app closes unexpectedly, Editorial offers to restore the snapshot on next startup (for untitled drafts) or when reopening that file.

## Settings
* **What it does**: Opens the Settings dialog to configure spelling checker options, editor mode settings, and customizable word lists.
* **Shortcut**: None
* **Best Use**: Customize preferences across three tabs (**Spelling Checker**, **Mode Settings** — including Echo Radar, Rhythm & Pacing, Sticky Sentences, Consistency Checker, Sentence Architecture, Filter Words POV, and Dialogue Ignore toggles — and **Mode Lists** — including `POV Names`, `Filter Words`, `Cliches`, `Redundancies`, `Emotion Catcher`, `Sticky Glue Words`, and `Crutch Words`), or click **Reset to Defaults** to restore default mode settings.

---

## Export Actions
Editorial provides specialized compilers to export your manuscript with the active analysis highlights preserved or with textual markers inserted.

> [!NOTE]
> Export actions are disabled when the editor is set to **Editor Off** mode.

### Export -> Highlighted RTF
* **What it does**: Generates a Rich Text Format (`.rtf`) file of the draft, styling text highlights with the exact color scheme of the active mode.
* **Compatibility**: RTF files can be opened directly in Microsoft Word, Scrivener, or LibreOffice, preserving the color highlight blocks for offline editing or sharing.
* **Best Use**: Export an RTF of your **Rhythm & Pacing** or **Sentence Architecture** passes to review sentence-level cadence or repetition traps on a tablet or e-reader.

### Export -> Tagged Text
* **What it does**: Generates a plain text file with custom bracketed markdown-style tags around highlighted issues (e.g. `[DTAG:said angrily]` or `[CLICHE:cold as ice]`).
* **Availability**: Disabled for **Rhythm and Pacing** and **Sentence Architecture** modes, as graphical heatmaps do not map well to inline brackets.
* **Best Use**: Use Tagged Text to feed highlighting results into other script tools, custom revision sheets, or plain-text compilers.

---
See also: [[Home]], [[Tools Menu Reference]]
