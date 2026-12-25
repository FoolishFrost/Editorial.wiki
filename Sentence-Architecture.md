# 11. Sentence Architecture

**Revision Stage:** Rhythm & Repetition  |  **Shortcut:** `Ctrl+Shift+A`

## What It Looks For

Sentence Architecture uses local spaCy grammatical parsing to classify how every narrative sentence opens and flows across six structural archetypes—while skipping chapter headings and scene breaks (`***`, `---`). It detects **3+ consecutive identical openers** ("stacked runs") within 100 words, and optionally spotlights **mid-sentence Simultaneous Clauses** (action-chaining *as/while* clauses and trailing `, -ing` participial tails) that often cause "false simultaneity" in fiction.

## Why It Matters in Fiction

Even when your vocabulary and sentence lengths vary, starting five sentences in a row with *"He walked... He opened... He looked... He sighed..."* creates a rocking, repetitive rhythm. Seeing sentence shapes in color exposes structural ruts instantly.

## Reading the Six Archetypes

* 🔵 **Subject-First Opener (Steel Blue):** Starts directly with subject + verb (*She grabbed the lantern.*).
* 🟡 **Participial Launch (Warm Gold):** Opens with an `-ing` action phrase (*Ducking under the beam, she ran.*).
* 🟣 **Contextual Lead (Soft Amethyst):** Opens with a prepositional time/place setting (*Beyond the iron gate, mist curled.*).
* 🟠 **Echoing Hinge (Terracotta):** Balanced compound sentence joined by a conjunction (*The blade struck, and sparks flew.*).
* 🟢 **Simultaneous Setup (Sage Green):** Opens with *As, When,* or *While* (*As the train slowed, he stood.*).
* ⚪ **Fragment (Slate Grey):** Deliberate or accidental incomplete clause (*Not a sound.*).
* ● **Simul. Clause (Rose Underline):** Mid-sentence *as / while* action clauses (*He smiled <u>as he opened the door</u>.*) and trailing `, -ing` participial tails (*He slammed the door, <u>storming down the hall</u>.*) while automatically ignoring similes (*cold as ice*), roles (*worked as a guard*), and idioms (*as if, as though*).

## How to Use It

* **Simultaneous Clauses Toggle:** Check or uncheck **Simultaneous Clauses** on the toolbar to show or hide mid-sentence *as/while* and trailing `, -ing` action chains (step through them with `F3` / `Shift+F3`).
* **Interactive Status Bar Legend:** Click any archetype badge on the bottom status bar to filter and spotlight just that sentence shape.
* **Ignore Dialogue (On by default):** Keeps spoken dialogue out of structural narration counts.
* **Read the Left Gutter:** Healthy prose looks like a varied barcode of colors; long solid blocks of one color show where to vary your sentence openings.

---
← [10. Passive Voice](Passive-Voice) · [All Analysis Tools](Tools-Menu-Reference) · [[Home]] · [12. Spell Checking](Spell-Checking) →
