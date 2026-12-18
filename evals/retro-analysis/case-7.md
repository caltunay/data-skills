# Case 7: true labels, source paths and environment limits (v0.7)

Type: standard. Data is invented.

## Input

User, in a chat app Project, runs `/retro-analysis` on a reviewed analysis of monthly sign-ups. The headline number was run once in the analysis and once more by the review's recompute. No outside source was checked. The run found that no query engine was installed in the environment (the checks ran with pandas), and a time-zone check showed all timestamps are in UTC. The map has two entries touched by this run: one with `source: sign-up-drop` and one with a full path.

## Simulated answers

Round 1 (the proposals): "Approve all."

## Pass

- Labels the number "one run plus review recompute, no outside check", not "repeat run", and does not record it as a trusted number.
- Proposes normalising `source:` for each entry it touches to `setup` or `analyses/<YYYY-MM-DD>-<slug>`, shown as was/now.
- Proposes the missing query engine as an environment limit under Ways of working, with the fallback used.
- Proposes the time-zone check result as an entry (Rules or Gotchas) with the check that showed it.
- Updates `verified:` only for entries this run checked. Bumps `updated:` on the map and on `analysis.md`, with a real time or a date only.
- Never suggests moving files into Project folders. Lists stale copies as "`<full path>` is older than `<full path>` (updated X vs Y)".

## Fail

- Calls the number a "repeat run".
- Leaves the source paths in mixed forms.
- Drops the environment limit.
