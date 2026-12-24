# 14. Consistency Checker

**Revision Stage:** Copyedit / Mechanics

## What It Looks For

Consistency Checker catches places where your manuscript contradicts *itself*—without forcing US vs. UK rules on you:

* **Spelling Variants (98 curated pairs):** Flags mixed usage like *gray/grey, toward/towards, armor/armour, burned/burnt, dialogue/dialog*.
* **Hyphenation & Compounds:** Automatically detects mixed forms like *door-way/doorway, dark-haired/dark haired, star-ship/starship*—including invented fantasy and sci-fi terms.
* **Mid-Sentence Capitalization (optional):** Toggle **Check Capitalization** to catch mid-sentence Title Case vs. lowercase splits (*Courtyard* vs. *courtyard*) while ignoring sentence openings.
* **Near-Miss Proper-Noun Typos (optional):** Toggle **Check Near-Miss Names** to catch 1-letter character or place typos (*Kaelin* vs. *Kaelen*, *Aldermire* vs. *Aldermere*), including POV-anchored matching (e.g., *Nina* vs. POV name *Nita*).

## Why It Matters in Fiction

Spellcheck won't complain if you write *gray* in Chapter 2 and *grey* in Chapter 14, or *Kaelen* and *Kaelin* across a 120,000-word draft—because both look valid on their own. Consistency Checker finds those contradictions automatically.

## How to Use It

* **Right-Click Any Conflict:** Fix a single occurrence, or **Standardize all** across the entire book in **either direction** (`A → B` or `B → A`) in one undoable step.
* **Focus & Heatmap a Pair:** Right-click to highlight every occurrence of one pair in 🟢 **Green (majority)** vs. 🟡 **Amber (minority)** with a dual-color gutter heatmap and scoped `F3` navigation. Click **Clear Focus** when done.
* **Ignore Intentional Splits:** Right-click and choose **Ignore conflict** (saved per book in `.editorial.json`).

---
← [13. N-gram Scan](N-gram-Scan) · [All Analysis Tools](Tools-Menu-Reference) · [[Home]] · [15. Sticky Sentences](Sticky-Sentences) →
