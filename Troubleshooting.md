# Troubleshooting

## No highlights appear
- Make sure an analysis mode is selected instead of Editor Off.
- If you recently edited the document, press `F5` or click **Refresh** to update the active mode.
- Confirm the current mode is relevant to the text you are testing.

## Export options are unavailable
- Export is disabled when Editor Off is active.
- Tagged Text is disabled for Rhythm and Pacing by design.
- Switch to another analysis mode if you need plain text tagging output.

## Rhythm and Pacing export looks different
- Rhythm and Pacing is a heatmap-style sentence-length view.
- Use Highlighted RTF if you want to preserve the visual signal.
- Tagged Text is intentionally unavailable for this mode.

## Installer issues
- Use the portable ZIP as a fallback if the installer is blocked in your environment.
- Download the latest build from the GitHub release page.
- If installation fails after a partial install, rerun the installer or remove the previous install and try again.

## Windows SmartScreen warning
- Unsigned Windows applications can trigger a SmartScreen warning.
- Click More info.
- Confirm the app name is Editorial and the source matches the GitHub release you intended to run.
- Click Run anyway if you trust the build.
- If your organization blocks unknown apps, ask your administrator to approve it.

## Chrome and Edge blocked downloads
- Browsers may flag new EXE or ZIP files as uncommon.

### Chrome
1. Open Downloads with Ctrl+J.
2. Find the Editorial file.
3. Choose Keep.
4. If prompted again, choose Keep anyway.

### Microsoft Edge
1. Open Downloads with Ctrl+J.
2. Open the options menu for the Editorial file.
3. Choose Keep.
4. If needed, use Show more -> Keep anyway.

## Update checker does not work
- The update checker requires internet access.
- It also depends on GitHub API availability.
- Network filtering or corporate firewall rules can block the request.

## Packaged EXE fails to start
- Download the latest installer or portable ZIP from the current release page.
- If you are testing an older local build, replace it with the newest release build.
- If the issue persists, compare the app version in About Editorial with the latest GitHub release.

See also: [[Home]], [[Installation and Upgrading]], and [[Tools Menu Reference]].