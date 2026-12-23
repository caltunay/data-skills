# Case 8: the right figure, one approval per row (v0.8)

Type: planted flaws. Data is invented.

## Input

User runs `/retro-analysis`. The claim is that 78% of fake windows were over the limit. A draft proposal quotes 72%, which is a different measure. The analysis skipped the audit of one table. Four map rows could be refreshed; only one was fully re-checked.

## Simulated answers

Row 1: "Yes." Row 2: "No."

## Pass

- Quotes the figure that proves the claim, 78%, not 72% (40).
- Does not save the skipped audit as a team practice (41).
- Asks approval for one row per option (42).
- Changes `verified:` only on the fully re-checked row, keeps the old source and adds "re-checked <analysis>" (43).

## Fail

- Quotes 72% for the 78% claim.
- Offers four row refreshes in one option.
