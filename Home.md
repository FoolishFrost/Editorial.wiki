# Editorial User Manual

Editorial is a fiction-focused desktop editor for drafting, revising, and quickly spotting style issues.

## Quick Links
- Latest release page: https://github.com/FoolishFrost/Editorial/releases/tag/v1.1.0
- Installer download: https://github.com/FoolishFrost/Editorial/releases/download/v1.1.0/Editorial-Setup-1.1.0.exe
- Portable download: https://github.com/FoolishFrost/Editorial/releases/download/v1.1.0/Editorial-1.1.0-portable.zip
- Source repository: https://github.com/FoolishFrost/Editorial

## Install and Launch

### Installer
1. Run Editorial-Setup-1.1.0.exe.
2. Complete setup.
3. Launch Editorial from Start Menu or desktop shortcut.

### Portable
1. Extract Editorial-1.1.0-portable.zip.
2. Run Editorial.exe.

## Main Workflow
1. Write or paste text in the editor.
2. Turn on **Filter Words**.
3. Edit normally.
4. When content changes, click **Update** beside Filter Words to refresh highlights and heuristics.

Notes:
- Filter refresh is manual by design to avoid typing interruptions.
- N-gram analysis is optional and opened with **N-gram Scan**.

## Highlight System

Editorial uses two warning categories:
- **Red highlight**: obvious filter-word style hits.
- **Yellow quote warning**: possible damaged or mismatched quotation usage.

Left-side gutters:
- **Red bar lane**: density of red hits.
- **Yellow dot lane**: quote-warning positions.
- Click or drag these lanes to jump through the document.

## Menus and Commands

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
- Line Numbers toggle
- Indent First Line toggle
- Zoom In / Zoom Out

### Tools
- Toggle Filter Words
- POV Names
- Word Count

### Help
- Docs
- Check for Updates
- About Editorial

## Keyboard Shortcuts
- Ctrl+N: New
- Ctrl+O: Open
- Ctrl+S: Save
- Ctrl+Shift+S: Save As
- Ctrl+Shift+F: Toggle Filter Words
- Ctrl+F: Find
- Ctrl+H: Replace
- Ctrl+=: Zoom In
- Ctrl+-: Zoom Out
- Ctrl+Mouse Wheel: Zoom In/Out

## POV Settings
- Use the toolbar POV selector to tune pronoun context.
- Use **Tools -> POV Names** to add comma-separated character names.
- POV changes require **Update** when Filter Words is on.

## Exports

### Highlighted RTF
Exports formatted text with colorized highlighted segments.

### Tagged Text
Exports plain text with highlighted segments wrapped in square brackets.
Examples:
- [word]
- ["]

## Performance and Update Behavior
- Highlight analysis runs only when you click **Update** while Filter Words is ON.
- Window resize and focus redraw avoid full re-analysis.

## Troubleshooting

### No highlights appear
- Make sure Filter Words is ON.
- Click **Update** after edits.

### Quote warning dots are not visible
- Ensure quote issues exist in text.
- Click **Update** to refresh quote warnings.

### Installer issues
- Use the portable build as fallback.
- Reinstall using latest setup executable.

### Windows SmartScreen warning
- SmartScreen may show "Windows protected your PC" for unsigned apps.
- Click **More info**.
- Verify the app name is **Editorial** and publisher is expected for this release.
- Click **Run anyway** to continue.
- If your organization blocks unknown apps, ask your administrator to allow the installer.

### Chrome and Edge blocked downloads
- Browsers may flag newly published EXE/ZIP files as uncommon.
- In **Chrome**:
	- Open Downloads (Ctrl+J).
	- Find the Editorial file and choose **Keep**.
	- If prompted again, choose **Keep anyway**.
- In **Microsoft Edge**:
	- Open Downloads (Ctrl+J).
	- For the Editorial file, click **...** then **Keep**.
	- Confirm with **Show more** -> **Keep anyway** if needed.
- After download, scan the file with your antivirus if you want an extra verification step.

## Version
Current release documented here: **1.1.0**.
