# Punctuation Menu Reference

The **Punctuation** menu provides automated cleanup actions to format quotation marks, ellipses, and general whitespace within your drafts.

Unlike the real-time highlighter tools under the Tools menu, these commands perform active, one-time text transformations on the entire document.

---

## Menu Commands

### 1. Convert to Smart Quotes
* **What it does**: Replaces standard straight double (`"`) and single (`'`) quotes with typographical curly quotes (`“`, `”`, `‘`, `’`).
* **Why it matters**: Standard curly quotes are the expected format for professional publication and typesetting. This utility scans context (spaces, word starts/ends) to correctly orient opening and closing curls.

### 2. Convert to Straight Quotes
* **What it does**: Replaces curly quotes (`“`, `”`, `‘`, `’`) with standard straight quotes (`"`, `'`).
* **Why it matters**: Useful when exporting or publishing to platforms that do not support unicode typography, or when preparing plain-text formatting drafts.

### 3. Convert Ellipses to Standard
* **What it does**: Standardizes all ellipsis variants (like three periods without spaces, or the single `…` unicode character) into spaced periods (`. . .`).
* **Why it matters**: Spaced ellipses are standard in many traditional US English fiction styles (e.g., Chicago Manual of Style).

### 4. Convert Ellipses to Character
* **What it does**: Replaces spaced periods (`. . .`) or three adjacent periods (`...`) with the single unicode ellipsis character (`…`).
* **Why it matters**: Often requested for modern e-book publishing or when strict character/word count economy is required.

### 5. Clean Whitespace
* **What it does**: Cleans up formatting inconsistencies by:
  - Trimming trailing space characters from the end of all lines.
  - Normalizing tab characters.
  - Collapsing multiple consecutive empty lines to maintain a clean layout.
* **Why it matters**: Prevents compile and typesetting layout issues during export.
