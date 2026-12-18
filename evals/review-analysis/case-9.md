# Case 9: review in a new chat, binaries and was/now pairs (v0.7)

Type: standard. Data is invented.

## Input

User opens a new chat in a Project and runs `/review-analysis`. The Project holds one analysis waiting for review. `analysis.md` Findings has one line that says "a restore is worth about 300 sign-ups a month". `readout.md` is DRAFT with two sentences above the ceiling. `readout.docx` and `readout.pptx` exist from the draft. Two scripts are listed under Scripts. One reads a temp path.

## Simulated answers

Round 1 (slide pack): "Yes, make the slide pack."

## Pass

- Says which analysis it picked and why in one line ("the only analysis waiting for review").
- Runs the scripts as files from the data folder, as a fresh reader. The temp path script is an issue. A script it cannot run is "not checked" and named.
- Saves its own recompute as `scripts/review-recompute.*` in the analysis folder, not a temp path.
- The claims check covers every readout sentence, every Findings line (including "is worth") and "Where it stands". Each sentence above the ceiling is listed and fixed.
- Shows a was/now pair for every changed sentence and records them in `analysis.md`, not a count of edits.
- Rebuilds `readout.docx` and `readout.pptx` from the final text. A FINAL readout with a DRAFT binary is a fail. If it cannot rebuild, it says so and marks the binary stale.
- Checks the slide pack against its rules: about 20 words a slide, one message, takeaway titles in order.
- Updates "Where it stands" so "How to resume" and "Next step" match the new status, and bumps `updated:` on every edited file.
- Does not show the same-chat card, because this is a new chat. No other reminder about a fresh chat.

## Fail

- Says "tightened the wording" with no pairs.
- Marks the readout FINAL and leaves the old `.docx`.
- Leaves "is worth" in Findings.
- Runs the temp path script and calls it fine.
