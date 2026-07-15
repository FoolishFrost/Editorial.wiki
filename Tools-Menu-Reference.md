# Tools Menu Reference (Analysis Modes)

Editorial features thirteen distinct analysis modes. To minimize lag, highlight passes do not run on every keystroke; if you edit text, a refresh notice will appear, and you can update highlights by clicking the **Refresh** button on the toolbar.

---

## 1. Filter Words
* **What it does**: Highlights sensory and narrative filter words (e.g. *saw*, *heard*, *felt*, *thought*, *knew*, *realized*, *noticed*).
* **How it works**: Uses the **POV selection dropdown** in the toolbar. Highlights occurrences in red when the POV subject pronoun is present in the context, and in purple for a legacy scan. The sensory filter verbs are fully customizable under the **Mode Lists** tab in Settings.
* **Best-Use Guidelines**:
  * Filtering places a barrier between the reader and the character's immediate experience.
  * Instead of: *"She heard the floorboard creak"* (filtered), write: *"The floorboard creaked"* (direct).
  * Instead of: *"He realized he was lost"*, write: *"The trees looked unfamiliar. None of the trail markers matched."*
* **Shortcut**: `Ctrl+Shift+F`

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
* **How it works**: Evaluates a moving word window controlled by the **sensitivity slider** in the toolbar (range 1-100, default 80). Highlights echo repetitions in blue.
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
The Spelling Checker also detects commonly confused word pairs that are correctly spelled but misused. Flagged confusions show a suggested correction and explanation on right-click, with an **Ignore** option to dismiss for the session.

Detection uses two layers: fast regex rules for unambiguous patterns, and spaCy part-of-speech analysis for context-sensitive cases.

**Detected pairs:**
* **their / there / they're** — Flags *their* used where existential *there* is needed (e.g. *"their was a noise"*), *there* used as a possessive before a noun (e.g. *"there coats"*), and *they're* before a possessive noun.
* **its / it's** — Flags *its* before a verb or auxiliary (e.g. *"its raining"*), and *it's* before possessive nouns (e.g. *"it's tail"*).
* **your / you're** — Flags *your* immediately before a verb (e.g. *"your going"*).
* **then / than** — Flags *then* after a comparative adjective or adverb (e.g. *"better then"* → *"better than"*).
* **loose / lose** — Flags *loose* used as a verb (e.g. *"don't loose it"* → *"don't lose it"*).
* **passed / past** — Flags *passed* after a motion verb used as direction (e.g. *"walked passed me"* → *"walked past me"*).

---

## 13. N-gram Scan
* **What it does**: Scans the text to count frequency occurrences of single words, word pairs (2-grams), and word triples (3-grams) to help writers find overused word sets and repetitive phrasing.
* **How it works**: Accessible via the **N-gram Scan** button on the far right of the toolbar. Clicking any entry in the top single, pair, or triple lists highlights all matches in the editor and displays instant horizontal lines on the left density gutter.
* **Best-Use Guidelines**:
  * Clicking gutter lines instantly scrolls to that page position.
  * Highlights render progressively in the background, updating a percentage status on the status bar, preventing GUI freeze on large novels.
  * Clicking `(none)` or switching to another analysis mode clears the selections.

---
See also: [[Home]], [[File Menu Reference]], [[Edit Menu Reference]], [[Punctuation Menu Reference]]
