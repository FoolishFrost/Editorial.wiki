# Release Notes

Historical release notes for Editorial desktop builds.

## Notes For 2.3.1
* **Pixel-Accurate Note Mode Heatmap:** Fixed Note Mode left-gutter markers drifting off from their true position on manuscripts with mixed short dialogue lines and long wrapped paragraphs by switching to Tk's exact `ypixels` vertical coordinates, recomputed live on redraw, with crisp 3 px coral (Read-Aloud Flag) and gold (Note) markers.
* **Upgraded About Dialog, Licenses, & Support Email:** Added built-in **License & Terms…** and **Third-Party Licenses…** viewers and trademark notices to **Help → About Editorial**, bundled `LICENSE` and `THIRD_PARTY_LICENSES.txt` across all packages, and updated support contact to `FoolishFrost@gmail.com`.

## Notes For 2.3.0
* **New Note Mode (`Tools → Note Mode`, `Ctrl+Shift+N`) & Bottom Inline Note Drawer:** View, navigate (`F3`/`Shift+F3`), add, and edit manuscript notes in both **Simple View** and **Formatted View** using a collapsible bottom-edge Note Drawer (click a note to open & edit live; click unnoted prose to hide) and a 2-color stacked left-gutter heatmap.
* **Hands-Free `Ctrl`-Tap Flagging During Read Aloud:** Pressing Play in **Tools → Read Aloud** automatically switches into **Note Mode**; tapping either `Ctrl` key by itself flags the currently spoken sentence in coral without interrupting playback (while normal shortcuts like `Ctrl+S`/`Ctrl+C` never misfire). Editing a `[Read Aloud]` flag into real note text automatically shifts its highlight from Coral (Flag) to Warm Gold (Note).
* **Native In-File Note Persistence & RTF-Minimum Saves:** Notes and Read-Aloud flags save natively inside **Scrivener 3 (`.scriv`)** (coral Inspector Comments for unedited flags, yellow for regular/edited notes), **Word (`.docx`)**, and **RTF (`.rtf`)**. Plain `.txt`/`.md` files can still be opened/imported, while Save / Save As now saves as `.rtf` or `.docx` (RTF minimum).

## Notes For 2.2.2
* **Instant Sentence Highlight Tracking During Read Aloud:** Fixed the spoken-sentence underline trailing behind the voice on long manuscripts by replacing full-document `displaylines` scans with O(1) viewport-local pixel centering and per-session line/pill map caching (~200× faster on full novels).
* **Low-Latency Voice-to-Highlight Sync:** Tuned the Read-Aloud worker's PortAudio stream to low latency (`~120 ms`) and synchronized highlight switches with the audio output buffer (with automatic cancellation on Pause/Stop). Existing Read-Aloud users can click **Reinstall / Update Add-On** in **Help → Check for Updates → Optional Add-Ons** to grab the refreshed `read-aloud-v1` pack.

## Notes For 2.2.1
* **Gapless, Sample-Accurate Read-Aloud Pacing:** Read Aloud now uses a single continuously open PortAudio output stream inside the optional voice worker instead of reopening the Windows audio device between sentences. Setting **Pause Between Sentences** to `0 ms` eliminates dead-air warmup gaps, and longer pause values hold exact millisecond timing and update live while reading.
* **12-Sentence Background Lookahead & Faster CPU Synthesis:** Pre-buffers 2 sentences before speaking and synthesizes up to 12 sentences ahead on a background CPU thread (with ONNX Runtime tuned to `intra_op_num_threads=0` + `ORT_ENABLE_ALL`), eliminating stalls when a short sentence precedes a long complex sentence.
* **Tighter Silence Trimming & Wider Pause Slider (`0–1000 ms`):** Cut hidden leading/trailing breath tails down to `~12 ms` with click-free fades and expanded **Sound Settings (`⚙`)** Pause Between Sentences up to **`1.0s`** (`0–1000 ms`). Existing v2.2.0 add-on users can click **Reinstall / Update Add-On** in **Help → Check for Updates → Optional Add-Ons** to grab the refreshed `read-aloud-v1` pack.

## Notes For 2.2.0
* **Optional Offline Read-Aloud (`Tools → Read Aloud`, `Ctrl+Shift+L`):** Natural local CPU text-to-speech powered by Kokoro-82M (zero cloud, zero AI rewriting, zero GPLv3) shipped as a separate optional ~100 MB voice pack so Editorial's base download stays lean (~67 MB).
* **One-Click Add-On Management (`Help → Check for Updates`):** Download, reinstall, install from a local ZIP, or uninstall the Read-Aloud voice pack directly inside **Help → Check for Updates → Optional Add-Ons** (or follow the automatic prompt the first time you invoke **Tools → Read Aloud**).
* **Floating Speech Palette & Live Revision Flow:** Opens as a compact free-floating control window (`▶ Play/Pause`, `■ Stop`, `⏮`/`⏭`, and `⚙` Sound Settings). Active sentences highlight and stay centered vertically as Editorial reads; closing the floating window never interrupts playback, and clicking or typing in the prose pauses reading immediately so you can fix a line and resume from your cursor.
* **Sound Settings (`⚙`) & Custom Pronunciations:** Switch Male/Female US & UK voices, adjust speed (`0.75×–1.75×`), shorten inter-sentence pauses (`0–600 ms`), and teach custom character or place names via **Pronunciations…** (with live **Test Word**).
* **7-Page Welcome & Tips Onboarding & Updated Manuals:** Added Page 7 introducing Offline Read-Aloud to **Help → Welcome & Tips…** and updated the offline manual and Wiki.

## Notes For 2.1.9
* **3-Tier Severity in Proximity Echo Radar (Blue / Amber / Red):** Proximity Echo Radar now highlights standard 2-occurrence echoes in **Blue**, tight spacing or 3x local clusters in **Amber**, and immediate back-to-back repeats or 4+ local clusters in **Red**.
* **3+ Consecutive Same Sentence-Start Echoes (Red):** Echo Radar now flags runs of **three or more consecutive sentences starting with the same word**—including short words and pronouns like *He*, *She*, *The*, and *I*—in **Red** across adjacent paragraphs (resetting cleanly at scene breaks, Scrivener dividers, and 2+ blank lines, ignoring abbreviations like `Dr.`/`Mr.`, and respecting **Ignore Dialogue**).
* **High-Contrast Yellow Cursor Focus & 3-Color Stacked Heatmap:** Placing your cursor on any highlighted echo or red sentence starter lights up all nearby siblings (or every sentence start in that run) in high-contrast **yellow + underline** while the left-gutter heatmap renders stacked **Red / Amber / Blue** bars so severe repetition hotspots jump out immediately.

## Notes For 2.1.8
* **Live Paragraph Analysis & Local Heatmap Patching for Sentence Architecture:** Enabling **Tools → Live Paragraph Analysis (Auto)** now updates Sentence Architecture automatically on your edited paragraph neighborhood off the UI thread—patching text highlights, bottom legend counts, and the left-gutter heatmap locally without scanning the entire book or resetting your bottom legend filters.
* **Pill-Aware Highlight Alignment Across All 15 Modes (#88):** Fixed a 1-character leftward highlight drift on lines containing embedded RTF/DOCX token pills (`[FN]`, `[Image]`, `[Table]`, `[Object]`) across every analysis mode and N-gram Scan.
* **Same-Hash Edge-Edit Live Rescan Fix (#88):** Deleting and retyping the same edge character (such as a sentence's opening letter or closing period) now triggers live rescanning across all 11 live modes so Tk tag edges snap back cleanly and clear pending Refresh state automatically.

## Notes For 2.1.7
* **Unified `Simultaneous` Archetype (No Extra Checkbox):** Mid-sentence *as/while* action clauses and trailing `, -ing` participial tails are now classified straight into Sentence Architecture's **Simultaneous** archetype alongside front-loaded *As/When/While* setups—removing the extra toolbar checkbox, enabling 3+ consecutive stacking automatically, and letting one bottom legend pill control all of them together.
* **Persistent Bottom Key Filters Within Sentence Architecture:** Turning off archetype pills on the bottom status bar now stays preserved across `F5` refreshes, **Ignore Dialogue** toggles, and theme changes, resetting cleanly only when you leave Sentence Architecture for another mode.
* **Smart Filtered `F3` Stepping:** When hiding other pills to spotlight specific archetypes (such as **Simultaneous**), `F3` / `Shift+F3` steps directly through every visible match of those archetypes.

## Notes For 2.1.6
* **Simultaneous Clauses in Sentence Architecture:** Spotlights mid-sentence *as/while* action clauses and trailing `, -ing` participial tails via a toggleable toolbar checkbox and clickable `Simul. Clause` legend pill (skipping similes, roles, and idioms), plus live legend-filtered heatmap redraws and `F3`/`Shift+F3` stepping.
* **Live Heatmap & Hit-Count Refresh:** **Tools → Live Paragraph Analysis (Auto)** now refreshes the left-gutter heatmap and toolbar hit counter automatically as you edit across all 10 live-capable modes.
* **Multi-Word Chapter Prefix Learning (`Set Ch.`):** Fixed `Set Ch.` in the Outline sidebar to learn 1–3 word prefixes (e.g., `Case File #2: Sister Sister` → `Case File #`) without prose false positives.
* **Automatic Scene Breaks (`***`) on Scrivener Cross-Scene Copy:** Copying across Scrivener scene divider bars in Scrivenings mode now inserts `***` (or your custom scene-break token) between scenes in both plain-text and rich formatted copies.
* **`breech` / `breach` Word Confusion Rules:** Added bidirectional `breech`/`breach` rules (with inflections) to Spelling Checker & Word Confusion.

## Notes For 2.1.5
* **Expanded 6-Page Welcome & Tips Onboarding (`Help → Welcome & Tips…`):** Added three new practical onboarding pages in natural new-user order—*Before Your First Pass*, *Which Tool for Which Problem?*, and *Fast Navigation & Shortcuts*—plus an updated *Making Editorial Fit Your Voice* page.
* **Heatmap Scrubbing & Middle-Mouse Rapid Scroll Documentation:** Documented left-gutter heatmap click-and-drag scrubbing, viewport frames, multi-color lanes, and accelerated middle-mouse drag-scrolling across the Welcome dialog, built-in offline manual, `README.md`, and GitHub Wiki.
* **Theme-Aware Wordmark Branding & 1-to-1 Manual/Wiki Onboarding:** Added 2x dark/light **Editorial** wordmark banners and mirrored all new onboarding checklists, symptom lookup tables, and shortcut cheat sheets between the built-in offline manual and the GitHub Wiki.

## Notes For 2.1.4
* **New 3-Page Welcome & Tips Window (`Help → Welcome & Tips…`):** Greets writers with Editorial's custom anti-aliased bull-horned **`E`** wordmark, hand-editing philosophy, a prominent backup-first safety warning for `.docx`, `.rtf`, and Scrivener projects, a guide to the **`ⓘ`** context-help buttons and offline/online manuals, and five quick workflow Tips & Tricks. Theme-aware across all 5 built-in themes with a persistent *Show on startup* checkbox.
* **Full Offline Help & GitHub Wiki Parity:** Polished all 25 built-in offline Help pages (consistent sidebars, refreshed Format/Edit/Help references, and embedded Welcome screenshot) and expanded the GitHub Wiki to 16 dedicated per-tool pages matching the offline manual 1-to-1.
* **Release Quality & CI Hardening:** Added `PUBLICATION_CHECKLIST.md`, `scripts/verify_release_ready.py`, `scripts/sync_help_to_wiki.py`, automated doc/dialog tests, and a 3-attempt spaCy download retry in GitHub Actions CI.

## Notes For 2.1.3
* **Native Scrivener 3 (`.scriv`) Project Support:** Open Scrivener 3 projects directly (`File → Open Scrivener Project (.scriv)…`) with a resizable **Binder** tree, seamless **Scrivenings** multi-scene editing with protected divider bars, optional **Show all project folders (Research/Notes)** toggle, native **Inspector Comments** (`content.comments`), dirty-only atomic saves (`Files/search.indexes` sync + rolling backups), hard `Files/user.lock` protection, and pre-save external cloud-sync conflict detection.
* **Animated Async Loading Overlay & Scene Cache:** Opening big `.scriv` novels or clicking root folders like **Manuscript** runs asynchronously with a live animated spinner, progress bar, and scene counter while locking controls against conflicting clicks; unchanged scenes are cached by `(mtime, size)` so returning to **Manuscript** is fast.
* **Native RTF (`.rtf`) Support & Structural Token Preservation:** Preserves RTF tables, inline images, native lists, soft breaks (`\line`), bare-domain hyperlinks, PostScript font names, pastel highlights, Inspector Footnotes, and unknown `{\*\...}` groups verbatim via protected tokens across edits, saves, and crash recovery.
* **Instant Bulk Punctuation Tools:** Re-engineered **Clean Whitespace**, **Smart/Straight Quotes**, and **Standardize Ellipses** to surgical minimal-span edits with instant single-step Undo/Redo (dropping a 239-scene, 833k-char manuscript from `180+ s` to `0.079 s`).
* **5 Built-In Themes, Manuscript Outline & Diagnostic Reports:** Added `View → Theme` (System, Dark, Light, Sepia, High Contrast), `View → Manuscript Outline` (`Ctrl+Shift+O`), `Tools → Live Paragraph Analysis (Auto)`, and `Tools → Diagnostic Summary Report…` (HTML/Markdown).
* **37+ Stability & Bug Fixes (`#48`–`#84`):** Resolved worker-thread spaCy GC/Tk deadlocks, `.docx`/`.rtf`/`.scriv` fidelity issues, rich crash recovery, regex replace edge cases, and refreshed all offline Help & Wiki docs with screenshots.

## Notes For 2.0.2
* **Preserve `.docx` Tracked Deletions (`<w:del>`) (#31):** Editing a paragraph containing tracked deletions now preserves `<w:del>` elements at their character offset instead of stripping them on save.
* **Smooth Window Resizing & Even N-gram Layout (#18):** Lower-right corner grip drags now use Windows's native `HTBOTTOMRIGHT` resize loop, mid-drag redraw storms are removed, and the **N-gram Scan** drawer divides vertical space evenly across a 3-row uniform grid so **Top Word Triples** never clips off the bottom.
* **Find/Replace Regex Timeout Guard (#27):** Regex Find and Replace now uses a `2.0s` timeout to prevent UI freezes on catastrophic-backtracking patterns.
* **Analyzer Improvements (#23):** Added British single-quoted dialogue support to `Ignore Dialogue`, added the `its_over` Word Confusion rule, and propagated POV subjects across conjoined verbs in **Filter Words**.
* **Input Size Caps, Checksums & License (#24, #25, #26):** Added `.docx` decompression (`1 GB`) and `CF_HTML` clipboard (`64 MB`) size guards, published `SHA256SUMS.txt` alongside release binaries, and added the Proprietary / All Rights Reserved `LICENSE` file.

## Notes For 2.0.1
* **Prevent Data Loss on Cancelled or Failed Save on Exit (#19):** Cancelling **Save As** on an untitled document—or encountering a locked/unwritable file error—now keeps Editorial open and preserves your autosave recovery snapshot.
* **Preserve `.docx` Hyperlinks & Tracked Insertions (`<w:ins>`) (#20):** Runs inside `<w:hyperlink>` and `<w:ins>` now load visibly into the editor (never hidden/deleted), and hyperlinked spans are re-wrapped cleanly in `<w:hyperlink r:id="..."/>` on save.
* **Preserve Page Breaks, Small Caps, Superscript/Subscript & Fix Duplicate Comments (#21):** Explicit page/column breaks, `smallCaps`, `caps`, and `superscript`/`subscript` survive paragraph edits in strict OOXML order, and orphaned `<w:comment>` entries in `comments.xml` are pruned so comments never duplicate.
* **Accurate Backup Documentation (#22):** Updated README, offline Help, and Wiki to accurately document rolling backups (up to 10 copies, created before first overwrite each session) in `%APPDATA%\Foolish Designs\Editorial\backups`.

## Notes For 2.0.0
* **Native Word (`.docx`) Load, Edit & Lossless Round-Trip Save**: Open, revise, and save Microsoft Word and Scrivener-exported `.docx` manuscripts directly in Editorial. Unmodified paragraphs retain 100% of their original XML byte-for-byte (preserving page setup, headers, footers, footnotes, tables, and section breaks), with automatic `.bak` safety backups on every save.
* **Simple View vs. Formatted View (`View → Formatted View`)**: Switch between distraction-free flat text (with all underlying formatting preserved) and rich formatting controls—font family, font size, **Bold** (`Ctrl+B`), *Italic* (`Ctrl+I`), Underline (`Ctrl+U`), Strikethrough, Text Color, 5 Highlight colors, Paragraph Alignment, Headings (`H1`–`H3`), and inline **Notes / Word Comments**.
* **Native Rich Copy & Paste (`CF_HTML`)**: Copy and paste formatted prose seamlessly between Editorial, Word, Scrivener, Google Docs, and browsers (handling 170k+ word novels in under half a second), plus **Edit → Paste Plain Text (`Ctrl+Shift+V`)**.
* **Full Format-Aware Undo & Redo**: Text edits, rich pastes, formatting changes, and notes all share one unified Undo/Redo timeline (`Ctrl+Z` / `Ctrl+Y`).
* **Proportional Zoom in Formatted View**: `Ctrl+=` / `Ctrl+-` and `Ctrl+MouseWheel` scale explicit `.docx` font sizes proportionally on screen without changing saved point sizes.
* **Recent Files Menu (`File → Recent Files`)**: Reopen recent manuscripts in one click.
* **Save As & Dialog Polish**: Clean extension switching in **Save As**, centered Note dialogs over the active Editorial window, and `O(log L)` batched rich-tagging performance.

## Notes For 1.9.10
* **Much Smoother Performance & Zero-Freeze Scrolling**: Eliminated multi-second UI freezes during startup, mode switching, Spellcheck, and spaCy analysis passes (batch size `8` with cooperative GIL yields, background `dictionary.json` load, and removal of `O(N²)` Tk index walks).
* **Unified 15-Mode Lifecycle & Progressive Heatmaps**: Routed all 15 analysis modes through one shared wrapper (`_run_wrapped_mode_scan`) so every mode paints its UI immediately, locks editing/toolbar controls while scanning & tagging, unlocks right when highlights finish, and renders its left-gutter heatmap progressively top-to-bottom.
* **Instant Spellcheck Dictionary & POV Additions**: Adding a word to your custom dictionary, POV Names, or Ignore list removes highlights and updates the heatmap instantly without re-running Spellcheck.
* **Unified `Ignore Dialogue` Toggle**: Placed one consistent `Ignore Dialogue` toolbar checkbox across all 10 applicable modes (with Sentence Architecture defaulting to `On` and skipping chapter headings / scene breaks).
* **Two-Way Consistency Standardization & POV Name Fuzzy Matching**: Right-clicking any Consistency conflict now offers standardization in **both directions** (`A → B` or `B → A`), and POV-anchored fuzzy name matching catches near-miss typos even when the variant appears in the standard dictionary (e.g., `Nina` vs. POV name `Nita`).
* **Live Tag Spans for Right-Click Fixes**: Fixed off-by-N replacement drift in Word Confusion and Consistency Checker after earlier document edits.
* **Echo Range & Find/Replace Polish**: Added a dampened drag slider + `1–100` spinbox for Echo Range, aligned Find & Replace input boxes, added `*` dirty window title indicator, and moved editable mode lists to `%APPDATA%\Foolish Designs\Editorial\lists\`.
* **Removed Legacy Exports**: Removed `File → Export` (Highlighted RTF & Tagged Text) ahead of native `.docx` and `.rtf` document support.

## Notes For 1.9.3
* **New Crutch Words Mode ("Pet Tics")**: Tracks your personal watchlist of habitual gestures and filler phrases (`crutch_words.txt`, 28 curated fiction starter tics) in lavender with density bar, `F3`/`Shift+F3` navigation, **Ignore Dialogue** toggle, and **Mode Lists → Crutch Words** editing.
* **Fuzzy Proper-Noun Consistency (Near-Miss Names)**: Added optional **Check Near-Miss Names** pass inside **Consistency Checker** (toolbar + Settings) that catches 1-edit-distance character/place typos (`Kaelin` vs `Kaelen`, `Aldermire` vs `Aldermere`) using both non-dictionary proper nouns and your **POV Names** list (with ≥3× dominance & dictionary guards).
* **Ignore Dialogue Toggle for Clichés & Redundancies**: Added **Ignore Dialogue** checkboxes to both toolbars, **Settings → Mode Settings**, **Reset to Defaults**, and per-manuscript `.editorial.json` sidecars.
* **Right-Click List Promotion**:
  * Right-click any row in **N-gram Scan** to inspect real matched surface variants (e.g. `shook head` → `shook his head`, `shook her head`) and add one or all variants directly to **Crutch Words**.
  * Right-click any selected word or phrase (1–5 words) in the editor to add it directly to **POV Names**, **Custom Dictionary**, **Crutch Words**, or other mode lists.
* **Dialogue Tags Action-Beat Guard**: Stopped flagging genuine action sentences after terminal punctuation (`"I knew the victim as Lillith..." He continued to talk...`) while preserving all real dialogue tag checks.

## Notes For 1.8.4
* **New Sticky Sentences Mode (Glue Word Ratio)**: Flags wordy sentences overloaded with structural glue words (default 55%+ amber, 65%+ red, minimum 12 words), with toolbar and Settings controls for **Glue Limit (40–75%)**, **Min Words (6–25)**, **Ignore Dialogue**, right-click glue breakdown, and a customizable **Sticky Glue Words** list (`glue_words.txt`).
* **Per-Manuscript Project Settings (`.editorial.json`)**: Automatically saves and loads book-specific POV names, POV choice, ignored consistency groups, and mode thresholds in a sidecar file alongside each manuscript so separate books never cross-contaminate.
* **Silent Auto-Save & Crash Recovery**: Writes local atomic recovery snapshots every 60 seconds while editing, saves files atomically, and prompts to restore unsaved drafts after unexpected shutdowns.
* **Full Settings Controls & Reset to Defaults**: Exposed all mode thresholds and toggles in **File → Settings → Mode Settings**, added **Sticky Glue Words** to **Mode Lists**, and added a confirmation-guarded **Reset to Defaults** button.
* **Full-Novel Mode Calibration**:
  * **Sentence Architecture**: Requires 3+ *consecutive* same-archetype sentences within 100 words for stack alerts, cutting false-positive stack noise by more than half.
  * **Cliches**: Expanded `cliches.txt` from 46 to 92 entries with real fiction prose clichés (`eyes widened`, `took a deep breath`, `clenched his jaw`, `dead silence`, `gritting his teeth`, etc.).
  * **Word Confusion**: Fixed false positives on `it's hard to...`, `forced to slow...`, and `A look passed between...`.
  * **Echo Radar**: Excluded common contractions (`didn't`, `don't`, `can't`, `won't`, etc.) and invisible tags (`said`, `asked`).
  * **Passive Voice**: Filtered pure stative adjectives (`was dressed`, `was gone`, `was done`, `'s stuck`) when no passive `by ...` agent is present.

## Notes For 1.7.1
* **New Consistency Checker Mode**: Flags internal manuscript contradictions across **98 curated spelling-variant pairs (196 forms)** (`gray/grey`, `toward/towards`, `armor/armour`), **automatic hyphenation/compound variants** (`door-way/doorway`, `star-ship/starship`), and **optional mid-sentence capitalization** (toggled via the **Check Capitalization** checkbox). Right-click any conflict to fix one, standardize all in one undoable step, or highlight & heatmap all occurrences of that pair in green (majority) vs. amber (minority).
* **Major Word Confusion Overhaul**: Expanded to **68 fiction-focused rules** plus bidirectional spaCy POS checks, curly-apostrophe support, case/tense preservation, edit-resilient ignores, session-level rule ignores, status bar counts, and RTF/Tagged Text export parity.
* **Hit Navigation (`F3` / `Shift+F3`) & `F5` Refresh**: Added `◀` / `▶` toolbar buttons to step through hits in any active mode or selected N-gram phrase, bound `F5` to Refresh, and grouped modes by editing stage (**Line Edit** → **Rhythm & Repetition** → **Copyedit**).
* **Right-Click Quick Fixes**: Added one-click right-click fixes for Punctuation, Dialogue Tags, Redundancies, and Consistency Checker.
* **Echo Radar, Dialogue Tags, Filter Words & Smart Quotes Upgrades**: Defaulted Echo Range to 20 words, added **Ignore POV Names** toggle and stem grouping (`sword`/`swords`), fixed the Echo Radar 98% stall, added adverbial and inverted dialogue tag checks, added infinitive filter frames (`began to notice`), fixed multi-paragraph Smart Quotes and plural possessives, and aligned all left density bars to wrapped display lines.
* **N-gram & Performance Fixes**: Fixed N-gram phrases stopping after switching modes, added a stale-rescan indicator in the N-gram panel, and optimized all spaCy and regex passes for 100k+ word novels.

## Notes For 1.5.0
* **Unified Mode Lists Management**: Replaced the separate **POV Settings** and **Mode Ignores** tabs in the Settings panel with a consolidated, fully-featured **Mode Lists** tab.
  * Allows managing and editing: `POV Names`, `Filter Words`, `Cliches`, `Redundancies`, and `Emotion Catcher` in a single window with a drop-down selector.
  * Includes list validation, item adding/removing, and a confirmation-guarded **Reset to Defaults** button.
  * Consolidates POV Pronoun filter configuration under the **Mode Settings** tab.
* **Spell Checker & Contraction Improvements**: Redesigned spelling tokenization and validation for contractions:
  * Contraction spelling errors (e.g. `did'nt`) highlight the entire contraction word instead of splitting them.
  * Suffix `'t` is strictly restricted to whitelisted negation stems (e.g., `didn't`, `wasn't`), so typos like `done't` are caught.
  * Valid possessive suffixes (like `'s`) on names or standard words are properly whitelisted.
* **Context Menu Refinements for Word Confusions**: Suggestion options containing multiple choices (such as `lie / lay (past of lie)`) are split into separate context menu items, with notes/parentheticals automatically stripped from the final replacement text.

## Notes For 1.4.8
* **Word Confusion Detection**: The Spelling Checker now detects commonly confused word pairs that are correctly spelled but wrongly used. Detected pairs: *their/there/they're*, *its/it's*, *your/you're*, *then/than*, *loose/lose*, and *passed/past*. Detection uses fast regex rules for unambiguous patterns and spaCy part-of-speech analysis for context-sensitive cases. Right-clicking a flagged confusion shows the suggested correction and an option to ignore it for the session.

## Notes For 1.4.5
* **Participle Adjective Check Refinement (`its_participle`)**: Refined the regex pattern for catchable `its` typos preceding `-ing` participles. The pattern now checks context so that it does not flag possessive adjectives modifying nouns (such as *"its growling maw"*, *"its glowing eyes"*, or *"its shining armor"*). It selectively flags `its` only when followed by a participle ending a clause/sentence, or when followed by prepositions, pronouns, or common verbal adverbs.

## Notes For 1.4.4
* **Multi-Colored Spellcheck Heatmap**: Enhanced the spelling checker mode density band rendering. The sidebar heatmap now paints segmented rows containing both **Red** blocks (for misspelled words) and **Blue** blocks (for word confusions), matching the horizontal proportions of each issue type in that section of the text.

## Notes For 1.3.16
* **POV Settings Consolidation**: Combined the POV pronoun filter and character names list under a single unified "POV Settings" tab.
* **POV Names List Redesign**: Changed the character names input from a comma-separated string to an interactive Listbox design with scrollbar and Add/Remove buttons.
* **Right-Click Integration**: Added an "Add to POV Names" action to the right-click spellchecking context menu.
* **Spellcheck Ignored Names**: The spelling checker now automatically ignores all character names added to the POV settings list.

## Notes For 1.3.14
* **Modularized Subsystems**: Extracted spelling, find/replace, text formatting, and n-gram counting into clean, dedicated modules (`spellcheck_subsystem.py`, `formatting_subsystem.py`, `ngram_subsystem.py`, `search_subsystem.py`).
* **Clean Mode Scripts**: Extracted all 11 editing analysis modes (Echo Radar, Pacing, Cliches, etc.) into separate, lightweight scripts.
* **Typing Lag Fixed**: Optimized cursor movement and arrow-key navigation to skip heavy, layout-blocking word-count scans and indent updates.
* **Faster Spellcheck**: pySpellChecker scans are now optimized to process unique words only, filtering them through session ignores first.
* **Performance Boost**: Execution speed of the automated test suite improved by **2.4x** (reduced from 10.43s to 4.41s).
* **Fully Backwards Compatible**: Facade layers ensure CLI runners and testing frameworks work seamlessly without modifications.

## Notes For 1.3.11
- **Offline Context-Sensitive Help**: Replaced online wiki documentation references inside the app with a fully offline-capable set of local help files.
- **Direct Context Buttons**: Added flat `ⓘ` info buttons next to the Editorial Mode dropdown and in the N-gram Scan panel that open the corresponding manual section instantly.
- **Menu Reference Dropdown**: Added a new Menu Reference cascade under the Help menu to jump directly to specific menu docs.
- **Top Menu High-Contrast Toggles**: Adjusted the native menu text checkmarks to use the high-contrast light theme text color (`#cdd6f4`) on dark backgrounds, resolving illegible dark-on-dark ticks.
- **Clean Tool Mode Indicators**: Removed redundant custom bullet markers (`● `) prefixing Tools menu labels, relying exclusively on native checked radio button indicators.
- **Saturated Toolbar Tooltips**: Implemented hover descriptions matching the dark Catppuccin palette next to help controls.

## Notes For 1.3.10
- **Blazing Fast Heatmaps**: Gutter heatmaps now load instantly across all editing modes.
- **Smooth Scrolling in Word Filter**: Word Filter redraws smoothly without editor freezes or lag by moving from synchronous displayline counts to instant character-space calculations.
- **Clean Sentence Architecture Heatmap**: The prose structural heatmap now displays a high-contrast pixel barcode showing the predominant structural archetype at each line using vibrant, distinct spectrum colors without blinding white-out blocks.
- **SVO Overuse Balancing**: Implemented Weighted Predominance logic (0.3 weight for Subject-First) to prevent default Subject-First sentences from drowning out rarer and more stylistically interesting structures.
- **Syntax Stacks Removal**: Removed the separate visual warning outline and text color alterations for "Syntax Stacks" (three-in-a-row opener repetitions) in the editor text view, keeping standard, readable background highlights and simplifying the layout.

## Notes For 1.3.4
- Added interactive word set highlighting to the **N-gram Scan** tool: clicking any row in the Top Single Words, Top Word Pairs, or Top Word Triples trees now highlights all matching occurrences in the document.
- Mutual Selection Exclusion: Selection is synced across the single, double, and triple word lists, automatically clearing selections in other lists on click.
- Gutter Line Heatmap: Displays occurrence ticks in the left-side density map instantly, allowing click-to-scroll navigation.
- Responsive Asynchronous Rendering: Large highlight counts are loaded progressively in background chunks to ensure the main GUI thread remains completely fluid.
- Clean state cleanup when changing editor modes or running new scans.

## Notes For 1.3.0
- Refactored `editorial.py` by extracting static configurations, theme parameters, and export logic into `editorial_config.py` and `editorial_export.py`.
- Fixed formatting state issues (like "Clean Whitespace" and quote conversions) resetting the cursor position and scroll view to the top.
- Fixed layout indentation and spelling checker updates being disabled after formatting changes.

## Notes For 1.2.9
- Refined dialogue ignoring logic inside the Sentence Architecture tool: when "Ignore Dialogue" is active, highlight tag ranges are automatically trimmed to **exclude** any leading or trailing quoted speech.
- This ensures dialogue-only clauses are completely unhighlighted, and mixed sentences (e.g. Dialogue + Narrative) highlight only the narrative parts.

## Notes For 1.2.8
- Fixed dialogue filtering logic under "Ignore Dialogue" checkbox options so that dialogue-only sentences (e.g. `"What?"` or `"Yes."`) are completely ignored instead of mistakenly highlighted as Fragments.

## Notes For 1.2.7
- Added interactive click-to-toggle highlighting on the Sentence Architecture status bar legend keys, allowing writers to filter specific sentence structures.
- Displayed sentence count metrics directly inside the legend's colored button widgets.
- Simplified the left status text description to clean up the user interface.

## Notes For 1.2.6
- Updated highlighting colors to brighter, higher-contrast variants to ensure active tags and stack borders are clearly visible on dark theme backgrounds.
- Verified and finalized the structural exclusion logic for complex subordinate sentences to prevent false alerts on well-crafted, varied prose.

## Notes For 1.2.5
- Added the **Fragment** sentence archetype (`arch_fragment`) to identify incomplete structures and dropped-subject sequences.
- Refined the **Subject-First Opener** complexity rules to target only simple structures and avoid false alarms on complex subordinate clauses.
- Re-mapped Simultaneous Setup to Sage Green, and Fragments to Pale Grey.
- Updated status bar legend key to display all 6 active keys.
- Expanded RTF export configurations to fully support all 6 normal and stacked archetypes.

## Notes For 1.2.4
- Added **Sentence Architecture** mode to target prose repetition patterns on the sentence level.
- Implemented **Syntax Stacks** monitoring (3+ consecutive identical patterns in a 100-word moving window).
- Re-styled stacked variants with intensified highlighting and solid outline borders.
- Updated density heatmap to display stacked segments in brighter colors.
- Removed "Ignore Dialogue" from the Tools menu while keeping it as a context-aware toolbar checkbox toggle.
- Optimized syntax stack detection to run in $O(N)$ time, avoiding hangs on full-length novels.

## Notes For 1.2.3
- Fixed cliché variation matching for inserts inside latter parts of a phrase.

## Notes For 1.2.2
- Replaced the direct literal cliché phrase matcher with a spaCy-based lemmatizer Matcher.

## Notes For 1.2.1
- Added range sliders for real-time adjustments of Proximity Echo Radar (sensitivity) and Rhythm & Pacing (max sentence length).

---
See also: [[Home]]
