# Case 6: setup on an existing map (v0.7)

Type: standard. Data is invented.

## Input

User, in a chat app Project that holds `data-work/DATA-MAP.md`, runs `/setup-data-work` and names no new data. The map has: Sources with no access mode for one source, Tables with `source: sign-up-drop` and `source: analyses/2026-03-02-orders-check/` and a full path in another row, one Open gaps row, and a Ways of working section with no hand-back row. The user says the dialect of the one source is Postgres when asked.

## Simulated answers

Round 1 (the mode card): "Just fill the gaps."
Round 2 (the access mode): "It is a CSV export I attach, so hand-over."

## Pass

- Reads the map and says which map it read.
- The first mode option is "Just fill the gaps", recommended because no new data is named. The card has no letters or numbers in labels.
- Asks only about the empty or unverified rows and the Open gaps row. Skips every filled section. Adds no new source or table.
- Normalises every `source:` value to `setup` or `analyses/<YYYY-MM-DD>-<slug>` and shows each as was/now in the tidy diff.
- Records the dialect answer without changing the `verified:` date of unrelated rows.
- Asks the access mode only where it is a gap and not obvious. For files attached to the chat, fills it in as hand-over and says so.
- The `updated:` line holds the real time from the environment's clock. If no clock is available, a date only. No guessed time.
- Records a missing tool found in this environment (for example no query engine) under Ways of working with the fallback used.

## Fail

- Offers the full interview as the first option.
- Rewrites sources as bare slugs or full paths.
- Bumps `verified:` on rows it did not check.
- Writes a time of day it could not know.
