# 6. Proximity Echo Radar

**Revision Stage:** Rhythm & Repetition  |  **Shortcut:** `Ctrl+Shift+R`

## What It Looks For

Proximity Echo Radar scans two kinds of repetition at once:

* **Word & Stem Proximity Echoes:** Scans a sliding word window across your prose and flags words (and simple word stems like *door/doors* or *sword/swords*) repeated too close together. Common invisible words, contractions (*didn't, won't*), and basic tags (*said, asked*) are filtered out automatically so only noticeable echoes light up.
* **Consecutive Sentence-Start Echoes (3+ in a row):** Flags runs of **three or more consecutive sentences** that open with the exact same word—including short words and pronouns like *He*, *She*, *The*, or *I*—across paragraphs (resetting at scene breaks or blank-line gaps).

## Why It Matters in Fiction

Accidental word repetition within a paragraph or two creates a subtle verbal stutter that jars readers out of the story—especially with distinctive nouns, verbs, or adjectives. Opening three or more sentences in a row with the same word produces a mechanical cadence unless used intentionally for dramatic effect.

> **Word Echo:** She shoved the heavy oak **door** open, stepped through the **door**, and checked behind the **door**.
> **Clean:** She shoved the heavy oak **door** open, stepped across the threshold, and checked the shadows behind it.
> **Sentence-Start Echo (Red):** **He** opened the latch. **He** peered into the dark. **He** took one slow step forward.
> **Clean:** **He** opened the latch and peered into the dark before taking one slow step forward.

## Reading the Highlights

* 🔵 **Blue (Mild):** Standard two-occurrence echo within your chosen Echo Range.
* 🟠 **Amber / Orange (Tight):** Tightly spaced echoes (within a few content words) or three occurrences of the same word/stem in a local cluster.
* 🔴 **Red (Severe):** Four or more occurrences in a local cluster, immediate back-to-back repeats, or **three or more consecutive sentences starting with the same word**.
* 🟡 **Yellow + Underline (Cursor Focus):** Place your cursor on any highlighted echo to light up all of its nearby siblings—or every sentence opener in that consecutive run—in high-contrast yellow while showing the exact severity and spacing in the status bar.

## How to Use It

* **Echo Range (1–100 words, default 20):** Adjust with the dampened toolbar slider or type an exact distance in the numeric spinbox. Try `20–30` for paragraph-level echoes, or `50–70` for page-level echoes.
* **Stacked Heatmap:** The left-gutter density heatmap mirrors all three tiers in stacked **Red / Amber / Blue** bars so you can click directly to severe repetition and sentence-start hotspots anywhere in a long manuscript.
* **Ignore POV Names:** Enabled by default so your protagonist's name isn't flagged as a mid-sentence word echo.
* **Ignore Dialogue:** Toggle on the toolbar if characters intentionally repeat each other's words or sentence starts in conversation.
* **Navigate & Refresh:** Step through all echo tiers with `F3` / `Shift+F3` and re-scan with `F5`.

> [!TIP]
> **When to Keep an Echo:** Intentional repetition for rhetorical punch or poetic cadence (anaphora) should stay—Echo Radar simply ensures every repetition is a deliberate choice.

---
← [5. Emotion Catcher](Emotion-Catcher) · [All Analysis Tools](Tools-Menu-Reference) · [[Home]] · [7. Rhythm and Pacing](Rhythm-and-Pacing) →
