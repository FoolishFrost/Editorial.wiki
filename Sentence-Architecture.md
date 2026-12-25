# 11. Sentence Architecture

**Revision Stage:** Rhythm & Repetition  |  **Shortcut:** `Ctrl+Shift+A`

## What It Looks For

Sentence Architecture uses local spaCy grammatical parsing to classify how every narrative sentence opens and flows across six structural archetypes—while skipping chapter headings and scene breaks (`***`, `---`). It detects **3+ consecutive identical patterns** ("stacked runs") within 100 words, and classifies both front-loaded *As/When/While* setups and mid-sentence simultaneous action clauses (*as/while* and trailing `, -ing` tails) under **Simultaneous**.

## Why It Matters in Fiction

Even when your vocabulary and sentence lengths vary, starting five sentences in a row with *"He walked... He opened... He looked... He sighed..."* creates a rocking, repetitive rhythm. Seeing sentence shapes in color exposes structural ruts instantly.

## Reading the Six Archetypes

* 🔵 **Subject-First Opener (Steel Blue):** Starts directly with subject + verb (*She grabbed the lantern.*).
* 🟡 **Participial Launch (Warm Gold):** Opens with an `-ing` action phrase (*Ducking under the beam, she ran.*).
* 🟣 **Contextual Lead (Soft Amethyst):** Opens with a prepositional time/place setting (*Beyond the iron gate, mist curled.*).
* 🟠 **Echoing Hinge (Terracotta):** Balanced compound sentence joined by a conjunction (*The blade struck, and sparks flew.*).
* 🟢 **Simultaneous (Sage Green):** Front-loaded *As, When,* or *While* setups (*As the train slowed, he stood.*) as well as mid-sentence *as / while* action clauses (*He smiled as he opened the door.*) and trailing `, -ing` participial tails (*He slammed the door, storming down the hall.*)—automatically ignoring similes (*cold as ice*), roles (*worked as a guard*), and idioms (*as if, as though*).
* ⚪ **Fragment (Slate Grey):** Deliberate or accidental incomplete clause (*Not a sound.*).

## How to Use It

* **Interactive Status Bar Legend:** Click any archetype badge on the bottom status bar to filter the text, left-gutter heatmap, and `F3` stepping to just the sentence shapes you care about. Your chosen key filters stay active when refreshing (`F5`) and reset cleanly when you switch to another mode.
* **Ignore Dialogue (On by default):** Keeps spoken dialogue out of structural narration counts.
* **Live Paragraph Analysis (Auto):** When enabled under **Tools → Live Paragraph Analysis (Auto)**, Sentence Architecture re-analyzes your edited paragraph neighborhood automatically and patches both the legend counts and left-gutter heatmap locally without a full-document rescan.
* **Read the Left Gutter:** Healthy prose looks like a varied barcode of colors; long solid blocks of one color show where to vary your sentence openings.

---
← [10. Passive Voice](Passive-Voice) · [All Analysis Tools](Tools-Menu-Reference) · [[Home]] · [12. Spell Checking](Spell-Checking) →
