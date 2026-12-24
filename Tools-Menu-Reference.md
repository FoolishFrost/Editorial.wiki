# Tools Menu Reference (Analysis Modes)

Editorial features sixteen analysis tools (15 exclusive modes grouped by editing stage, plus the companion N-gram Scan drawer). To minimize lag, highlight passes do not run on every keystroke; if you edit text, a refresh notice will appear, and you can press **`F5`** or click **Refresh** on the toolbar. Use **`◀` / `▶`** (`F3` / `Shift+F3`) to step directly from hit to hit in any active mode.

---

## 1. Filter Words
* **What it does**: Highlights sensory and narrative filter words (e.g. *saw*, *heard*, *felt*, *thought*, *knew*, *realized*, *noticed*).
* **How it works**: Uses the **POV selection dropdown** in the toolbar. Highlights occurrences in red when the POV subject pronoun is present in the context, and in purple for a legacy scan. The sensory filter verbs are fully customizable under the **Mode Lists** tab in Settings.
* **Best-Use Guidelines**:
  * Filtering places a barrier between the reader and the character's immediate experience.
  * Instead of: *"She heard the floorboard creak"* (filtered), write: *"The floorboard creaked"* (direct).
  * Instead of: *"He realized he was lost"*, write: *"The trees looked unfamiliar. None of the trail markers matched."*
* **Shortcut**: `Ctrl+Shift+F`

![Filter Words Mode](https://raw.githubusercontent.com/FoolishFrost/Editorial/main/help/img/filter_words_mode.jpg)

---

## 2. Weak Modifiers
* **What it does**: Highlights weaker qualifiers and adverbs (e.g., *really*, *very*, *slightly*, *suddenly*, *just*, *somewhat*).
* **How it works**: Highlights target words in orange to prompt a verbs-focused review.
* **Best-Use Guidelines**:
  * Modifiers often weaken the impact of your verbs and nouns.
  * Instead of: *"She walked very slowly"*, write: *"She crept"* or *"She dawdled"*.
  * Instead of: *"He suddenly ran"*, write: *"He bolted"* (the suddenness is built into the verb).
* **Shortcut**: `Ctrl+Shift+W`

---

## 3. Punctuation
* **What it does**: Flags dialogue punctuation issues, spacing errors, missing tags, and loud punctuation.
* **How it works**: Scans quote pairs, spacing around dashes/ellipses, and highlights:
  * Red: Missing closers or dialogue formatting syntax issues.
  * Yellow/Purple: Unbalanced quotes or loud punctuation constructs (e.g., *!!* or *!?*).
* **Best-Use Guidelines**:
  * Run this pass to catch accidental dialogue breaks before submission.
* **Shortcut**: `Ctrl+Shift+P`

---

## 4. Dialogue Tags
* **What it does**: Highlights suspect dialogue tags and adverbs attached to speech tags.
* **How it works**: Flags occurrences of speech adverbs (e.g. *said angrily*) or action verbs used as dialogue tags (e.g. *she smiled, "Yes"*).
* **Best-Use Guidelines**:
  * Dialogue tags should remain invisible (*said* or *asked*). Let the words spoken carry the emotion.
  * Instead of: *"Get out!" she yelled furiously*, write: *"Get out!" She slammed the folder onto the desk.*
* **Shortcut**: `Ctrl+Shift+D`

---

## 5. Emotion Catcher
* **What it does**: Highlights abstract "tells" of emotions (e.g. *angry*, *terrified*, *sorrow*, *elated*).
* **How it works**: Highlights target words in red to locate points where feelings are told rather than shown. The emotional terms are fully customizable under the **Mode Lists** tab in Settings.
* **Best-Use Guidelines**:
  * Show character emotion through physical symptoms, body language, or actions.
  * Instead of: *"He was terrified"*, write: *"His mouth went dry. He reached for the latch, his fingers trembling."*
* **Shortcut**: `Ctrl+Shift+E`

---

## 6. Proximity Echo Radar
* **What it does**: Flags identical words repeated too close to each other.
* **How it works**: Evaluates a moving word window controlled by the **sensitivity slider** in the toolbar (range 1-100, default 20), with lightweight stem grouping (`sword`/`swords`, `door`/`doors`) and an **Ignore POV Names** toggle (enabled by default). Highlights echo repetitions in blue.
* **Best-Use Guidelines**:
  * Repeating the same word within a few sentences (e.g., *door*, *keys*, *door*, *handle*) breaks reader immersion.
  * Vary your vocabulary or restructure the sentences to remove the excess references.
* **Shortcut**: `Ctrl+Shift+R`

---

## 7. Rhythm and Pacing
* **What it does**: Displays a visual heatmap of sentence lengths.
* **How it works**: Sentence counts are mapped to colors:
  * Cool blue tones: Very short or brisk sentences.
  * Warm orange/red tones: Long and complex sentences.
  * Adjust thresholds using the **threshold slider** in the toolbar.
* **Best-Use Guidelines**:
  * Varied sentence length is essential to pleasant prose rhythm.
  * Stacks of warm colors indicate dense, slow exposition that might overwhelm the reader.
  * Stacks of cool colors indicate choppy, rapid lines that read like a primer.
  * Restructure sentences to vary their lengths for a musical flow.
* **Shortcut**: `Ctrl+Shift+M`

![Rhythm and Pacing Mode](https://raw.githubusercontent.com/FoolishFrost/Editorial/main/help/img/rhythm_pacing_mode.jpg)

---

## 8. Cliches
* **What it does**: Highlights cliché phrases to encourage fresh descriptions.
* **How it works**: Highlights matches in green-blue using patterns defined in settings under the **Mode Lists** tab (or via the `cliches.txt` file).
* **Best-Use Guidelines**:
  * Clichés (e.g., *cold as ice*, *white as a sheet*) read as lazy writing.
  * Rewrite them using unique, character-focused descriptions.

---

## 9. Redundancies
* **What it does**: Flags double expressions and wordy combinations.
* **How it works**: Highlights in yellow based on redundancy phrases defined under the **Mode Lists** tab in Settings (or via the `redundancies.txt` file).
* **Best-Use Guidelines**:
  * Remove redundant words to tighten your sentences.
  * Instead of: *"completely empty"*, write: *"empty"*.
  * Instead of: *"joined together"*, write: *"joined"*.

---

## 10. Passive Voice
* **What it does**: Highlights passive verbs.
* **How it works**: Flags combinations of helper verbs and past participles (e.g., *was chosen*, *were killed*).
* **Best-Use Guidelines**:
  * Passive voice distances the reader from the actor.
  * Instead of: *"The key was stolen by Jack"*, write: *"Jack stole the key"*.

---

## 11. Sentence Architecture
* **What it does**: Identifies grammatical sentence openers to catch repetition traps.
* **How it works**: Categorizes and colors the five primary grammatical setups:
  * **Subject-First Opener** (Steel Blue): Subject pronoun/proper noun + verb (e.g., *She grabbed the sword.*).
  * **Participial Launch** (Warm Gold): Beginning with an `-ing` participle (e.g., *Sprinting toward the clearing, she...*).
  * **Contextual Lead** (Soft Amethyst): Prepositional leads (e.g., *Through the fog, Ali crawled.*).
  * **Echoing Hinge** (Terracotta): Balanced compound sentences with conjunctions (e.g., *The blade struck, and pain flared.*).
  * **Simultaneous Setup** (Sage Green): Introductory synchronizers (e.g., *As the beast turned, Ali...*).
  * **Fragment** (Slate Grey): Incomplete grammatical structures (e.g., *Right.*).
* **Best-Use Guidelines**:
  * Repetition of the same sentence shape creates a monotonous, rocking cadence. Sentence Architecture highlights make these structural patterns visible at a glance.
  * Use the gutter heatmap to see the distribution of sentence opener types: if large sections of the heatmap are a single solid color (such as blue), it indicates a lack of structural variety.
  * Check **Ignore Dialogue** to focus exclusively on narrative prose structure.
* **Shortcut**: `Ctrl+Shift+A`

---

## 12. Spell Checking
* **What it does**: Highlights misspelled words in real-time, and detects commonly confused word pairs.
* **How it works**: Highlights spelling errors with red squiggles. Right-clicking a flagged word opens a menu with:
  * Up to five spelling suggestions.
  * **Add to Dictionary**: Saves the word to `custom_dictionary.json` permanently.
  * **Add to POV Names**: Adds the word to the POV character names list, allowing it to be ignored by spell checking and analyzed under the Filter Words mode contextually.
  * **Ignore Word**: Ignores the spelling for the current session.
* **Best-Use Guidelines**:
  * Keep spelling active to catch typos during writing. The dictionary supports smart apostrophe contractions.
  * Character names added to the POV Names list (customizable directly in Settings under the **Mode Lists** tab) are automatically ignored by the spelling checker globally.

### Word Confusion Detection
The Spelling Checker also detects commonly confused words, homophones, and misused idioms (68 curated rules + bidirectional spaCy POS checks, supporting both straight and curly apostrophes). Flagged confusions are underlined in blue and show case-aware suggestions, an explanation, an edit-resilient **Ignore this check** option, and **Ignore all of this rule (session)** on right-click.

**Detected categories:**
* **Contractions & Possessives** — Bidirectional checks for *their / there / they're*, *its / it's*, *your / you're*, and *whose / who's*.
* **Grammar & Usage Pairs** — *to / too*, *then / than*, *loose / lose*, *passed / past*, *breath / breathe*, *affect / effect*, *lay / lie*, *lead / led*, *less / fewer*, *farther / further*, *bring / take*, *imply / infer*, and *advice / advise*.
* **Fiction Homophones & Idioms** — *aloud / allowed*, *altar / alter*, *aisle / isle*, *allusion / illusion*, *bare / bear*, *brake / break*, *coarse / course*, *compliment / complement*, *defuse / diffuse*, *desert / dessert*, *discreet / discrete*, *dual / duel*, *elicit / illicit*, *flair / flare*, *hoard / horde*, *mantel / mantle*, *peak / peek / pique*, *phase / faze*, *plain / plane*, *pore / pour*, *principal / principle*, *reign / rein*, *role / roll*, *sight / site*, *stationary / stationery*, *waist / waste*, *wary / weary*, *weather / whether*, *wreak / wreck*, plus idioms like *could/would/should of*, *free reign*, *baited breath*, *tow the line*, and *nip it in the butt*.

---

## 13. N-gram Scan
* **What it does**: Scans the text to count frequency occurrences of single words, word pairs (2-grams), and word triples (3-grams) to help writers find overused word sets and repetitive phrasing.
* **How it works**: Accessible via the **N-gram Scan** button on the far right of the toolbar. Clicking any entry in the top single, pair, or triple lists highlights all matches in the editor and displays instant horizontal lines on the left density gutter.
* **Best-Use Guidelines**:
  * Clicking gutter lines instantly scrolls to that page position.
  * Highlights render progressively in the background, updating a percentage status on the status bar, preventing GUI freeze on large novels.
  * Opening the N-gram panel does not interrupt your active Editorial Mode. Clicking a phrase closes the active mode and highlights all occurrences (with `F3` / `Shift+F3` navigation); switching to an Editorial Mode clears the phrase selection while keeping the panel ready for future clicks. After edits, the header flags `(stale — rescan)` until you run N-gram Scan again.
  * **Right-click any row** in N-gram Scan to inspect the actual surface phrases matched in your draft (e.g. `shook head` → `shook his head`, `shook her head` with counts) and add one or all variants directly to **Crutch Words**.

---

## 14. Consistency Checker
* **What it does**: Flags places where your manuscript contradicts itself on spelling, hyphenation/compounds, or mid-sentence capitalization — without prescribing a single "right" style.
* **How it works**:
  * **Spelling Variants**: Checks 98 curated US/UK and accepted doublet pairs (196 forms, e.g. *gray/grey*, *toward/towards*, *armor/armour*, *burned/burnt*, *dialogue/dialog*).
  * **Automatic Hyphenation & Compounds**: Compares every hyphenated compound in your draft against closed and open forms (e.g. *door-way/doorway*, *dark-haired/dark haired*, *star-ship/starship*), including custom fantasy and sci-fi terms.
  * **Mid-Sentence Capitalization (optional)**: Detects mid-sentence Title Case vs. lowercase splits (e.g. *Courtyard* vs. *courtyard*) while ignoring sentence and dialogue openings. Toggle via **Check Capitalization** in the toolbar.
  * **Near-Miss Proper-Noun Typos (optional)**: Catches 1-edit-distance character and place name typos (e.g. *Kaelin* vs. *Kaelen*, *Aldermire* vs. *Aldermere*) using both non-dictionary proper nouns and your **POV Names** list (requiring ≥3× majority dominance so distinct similar character names are never false-flagged). Toggle via **Check Near-Miss Names** in the toolbar or Settings.
* **Right-Click Actions**:
  * **Change to alternative form** (single occurrence) or **Standardize all** in **either direction** (`A → B` or `B → A`) in one undoable step.
  * **Highlight & heatmap all** occurrences of a specific pair (green majority vs. amber minority + dual-color left density bar + scoped `F3` navigation). Click **Clear Focus** to return to all conflicts.
  * **Ignore conflict (session)** to dismiss intentional differences.

---

## 15. Sticky Sentences
* **What it does**: Identifies wordy, sluggish sentences overloaded with structural "glue" words (articles, core prepositions, pronouns, conjunctions, and weak auxiliaries) so you can tighten prose into sharper lines.
* **How it works**:
  * **Amber (Sticky)**: Sentences at or above your **Glue ≥** threshold (default `55%`).
  * **Red (Very Sticky)**: Sentences `10%` or more above your threshold (default `65%+`).
  * **Minimum Length**: Skips short sentences under **Min Words** (default `12` words) so crisp punches stay clean.
* **Toolbar & Settings Controls**:
  * **Glue ≥ Slider (`40%–75%`)**, **Min Words (`6–25`)**, and **Ignore Dialogue** (default On) — editable both on the toolbar and in **File → Settings → Mode Settings**.
  * **Sticky Glue Words** list (`glue_words.txt`) — customizable in **File → Settings → Mode Lists**.
* **Right-Click & Navigation**:
  * Right-click any highlighted sentence to inspect its exact glue percentage and word ratio (e.g., `Sticky Sentence: 68% glue (13 of 19 words)`).
  * Step through hits with `F3` / `Shift+F3` and re-scan with `F5`.

---

## 16. Crutch Words
* **What it does**: Tracks your personal watchlist of habitual gestures, filler verbs, and pet phrases (`crutch_words.txt`, 28 curated fiction starter tics such as *nodded*, *shrugged*, *sighed*, *began to*, *a moment later*), highlighting hits in lavender with left-gutter density bars.
* **Customizing Your Watchlist**:
  * **Right-click any selected word or phrase** (1–5 words) anywhere in the editor to add it to **Crutch Words**, **POV Names**, **Custom Dictionary**, or other mode lists (**Filter Words**, **Emotion Catcher**, **Sticky Glue Words**, **Cliches**, **Redundancies**).
  * **Right-click any row in N-gram Scan** to promote its real surface variants directly into **Crutch Words**.
  * **Right-click any highlighted crutch word** to remove it from your watchlist or ignore it for the session.
  * Manage the full list (or reset to defaults) in **File → Settings → Mode Lists → Crutch Words**.
* **Toolbar & Navigation**:
  * **Ignore Dialogue** (checked by default) skips crutch words inside quotation marks.
  * Step through hits with `F3` / `Shift+F3` and re-scan with `F5`.

---

## Additional Tools Utilities
* **Live Paragraph Analysis (Auto)**: Optional toggle under `Tools` that incrementally re-analyzes edited paragraphs after a short typing pause while keeping typing responsive.
* **Character / POV Names…**: Manage your book-specific POV character names list (stored in `<manuscript>.editorial.json`).
* **Word Count…**: Displays total words, characters, paragraphs, and estimated print page count.
* **Diagnostic Summary Report…**: Generates and exports a standalone HTML or Markdown manuscript diagnostic report summarizing mode counts and style metrics.

![N-gram Scan Drawer](https://raw.githubusercontent.com/FoolishFrost/Editorial/main/help/img/ngram_light_theme.jpg)

---
See also: [[Home]], [[File Menu Reference]], [[Edit Menu Reference]], [[Punctuation Menu Reference]]
