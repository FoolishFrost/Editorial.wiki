# 12. Spell Checking & Word Confusion

**Revision Stage:** Copyedit / Mechanics

## What It Looks For

Spell Checking combines fast offline spelling verification with a **68-rule + spaCy POS Word Confusion engine** that catches correctly spelled words used in the wrong grammatical slot (supporting both straight and curly apostrophes).

## Reading the Highlights

* 🔴 **Red Underline:** Misspelled word or unrecognized proper noun.
* 🔵 **Blue Underline:** Contextual word confusion or misused idiom (e.g., *their/there/they're*, *its/it's*, *your/you're*, *then/than*, *loose/lose*, *passed/past*, *breath/breathe*, *affect/effect*, *peak/peek/pique*, *reign/rein*, *could of*, *baited breath*).

The left-gutter heatmap paints split red/blue bars so you can see both typo clusters and homophone clusters at a glance.

## How to Use It

* **Right-Click Red Flags:** Pick from up to 5 spelling suggestions, click **Add to Dictionary** (saved permanently to your custom dictionary), click **Add to POV Names** (whitelists character names across Spellcheck, Filter Words, Echo Radar, and Consistency Checker), or **Ignore Word** for this session.
* **Instant Updates:** Adding a word to your dictionary, POV Names, or Ignore list clears every matching highlight and updates the heatmap immediately—no full-document re-scan needed.
* **Right-Click Blue Flags:** See the exact explanation, apply a case-preserving correction, ignore just that instance, or click **Ignore all of this rule (session)**.
* **Navigate & Refresh:** Step through every flag with `F3` / `Shift+F3` and re-scan with `F5`.

---
← [11. Sentence Architecture](Sentence-Architecture) · [All Analysis Tools](Tools-Menu-Reference) · [[Home]] · [13. N-gram Scan](N-gram-Scan) →
