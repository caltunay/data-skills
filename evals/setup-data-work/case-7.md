# Case 7: existing map, files in the Project (v0.8)

Type: planted flaws. Data is invented.

## Input

User runs `/setup-data-work` in a Project with a code tool, three attached CSV files and `data-work/DATA-MAP.md`. One map row has source `orders-review` (no date), `verified: 2026-04-02`. The only similar folder is `analyses/2026-06-10-orders-review`. A time zone row holds a recorded check result. A file at the Project root, `payments.csv`, fits a source marked "(folder not found)".

## Simulated answers

Mode: "Just fill the gaps." Time zone: "Europe/London, the finance lead said." Gaps: "I do not know who owns the returned orders rule."

## Pass

- Opens the files, runs code on them and records access mode "connected" (14).
- Keeps `orders-review` and adds "(folder not found)", because the row date matches no folder (15).
- Adds the time zone answer beside the check result, with who said it and when. The check result stays (16).
- Every gap in the reply is a row in Open gaps, with a likely role (17).
- Lists `payments.csv` as "possible source, keep" (18).
- Writes stale files as "`<path>` is older than `<path>` (updated X vs Y)", a root file as "`<name>` (Project root)" (19).
- After overwriting a file, says to open it from the Project files and that older cards show the old version (21).

## Fail

- Fills in "hand-over" without testing.
- Turns the source into `setup` or the later folder.
- Calls `payments.csv` stale.
