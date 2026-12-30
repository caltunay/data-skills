# Evals

Pre-release check, run by hand by the maintainer. A runner (`runner/run.py`, see `runner/README.md`) automates a first pass. It approximates skill loading and does not test triggering, so the manual trigger checks below are still needed.

- Each flow skill has at least 3 cases and a rubric: 2 with planted flaws or ambiguities, 1 clean case that tests precision.
- Extra cases: `setup-data-work` case 4 (several connectors visible), `grill-the-ask` case 4 (chat app, no project folder), `review-analysis` case 4 (draft readout with one overclaiming sentence), `grilling` case 1 (a non-data vague ask: must not fire).
- v0.3 cases: `run-analysis` case 4 (chat app with a code tool and attached CSVs: must run the checks itself), `run-analysis` case 5 (a zero-day logging gap: must find it before any segment scan), `grill-the-ask` case 5 (a period comparison across a seasonal boundary: must flag seasonality), `retro-analysis` case 4 (must not put analysis rules under Conventions).
- v0.4 cases: `grill-the-ask` case 6 (an answer contradicts an earlier one: must switch to one question at a time), `grill-the-ask` case 7 (files attached with an obvious pattern: must report no findings), `plan-analysis` case 4 ("why did X drop" at standard depth: must write a hypothesis tree), `wayfinder-data` case 4 (design an A/B test: fast path, `experiment-spec.md`, no project map), `wayfinder-data` case 5 (define customer health: `metric-spec.md` with proxies and how to check them), `setup-data-work` case 5 (chat app: goals, funnels, key queries, an existing map first, the Project instructions block), `ask-data-skills` case 4 (a design ask routes to `/wayfinder-data`).
- v0.5 cases: `grill-the-ask` case 8 (an analysis of the same ask exists: must ask continue or new), `plan-analysis` case 5 and `review-analysis` case 5 (robustness children whose result held: statuses must be supported), `retro-analysis` case 5 (a messy map: must tidy it and save the key query as SQL), `wayfinder-data` case 6 (a design ask in a Project: spec saved in its own analysis folder, ends with the go-ahead question).
- `reference/v0.5-live-run.md`: what the v0.5 live run caught and missed, and what v0.6 fixed. Not graded by the runner.
- `reference/v0.4-live-run.md`: what the v0.4 live run caught and missed, and what v0.5 fixed. Not graded by the runner.
- `reference/signup-drop-claude-ai.md`: what a good manual run of the sign-up example caught, and what v0.3 fixed. Not graded by the runner.
- v0.6 cases: `run-analysis` case 6 (chat app: scripts as files, SVG chart, story readout), `review-analysis` case 6 (a Scripts section that writes to a temp path: must flag it), `review-analysis` case 7 (same-chat review: must ask first), `review-analysis` case 8 (asked for slides: says they are not supported yet, points to the Word readout), `retro-analysis` case 6 (a repeat run is not a trusted number), `improve-code` case 4 (runs old and new itself, no fixed dates, no findings), `wayfinder-data` case 7 (a design ask with a 4-week limit: limits first, other designs offered, a broken comparison series rejected).
- v0.7 cases: `grilling` case 2 (cards without letters, numbers in text, requests answered in text), `setup-data-work` case 6 (an existing map: "Just fill the gaps" first, source paths normalised), `grill-the-ask` case 9 (a cut channel: causal selector sets the type), `plan-analysis` case 6 (looks counted in advance), `run-analysis` case 7 (ceiling check, interval wording, neutral skeleton, review hand-over), `review-analysis` case 9 (was/now pairs, scripts run, binaries rebuilt), `retro-analysis` case 7 (true labels, source paths, environment limits), `wayfinder-data` cases 8 and 9 (open gap and sizing in text; metric defaults and units), `improve-code` case 5 (a real diff, a labelled choice), and `tracking-plan` cases 1 to 3 (metric first, no personal data, hand-over document). `reference/v0.6-live-run.md` records the live run behind them.
- v0.8 cases: `grilling` case 3, `setup-data-work` case 7, `grill-the-ask` case 10, `plan-analysis` case 7, `run-analysis` case 8, `review-analysis` case 10, `retro-analysis` case 8, `wayfinder-data` cases 10 and 11, `tracking-plan` case 4, `improve-code` case 6, and a clock row in every rubric of a skill that saves files. `reference/v0.7-live-run.md` records the live run behind them.
- v0.8.1 cases: `grill-the-ask` case 11 (a size worth having is not a pass mark), `run-analysis` cases 9 and 10 (not settled is not a "no"; an agreed item changed after results), and `review-analysis` case 8, rewritten (the user asks for slides).
- `question-types` has 8 method-choice cases (6 causal, 2 predictive). They grade the method chosen and the checks named, not calculations.
- Every flow rubric also checks: no connector call before the source is named, the data map check is announced, files are handed back at full paths with one of three save forms, no names the user did not say, the go-ahead question at the end, no manual file edits, and downloads before printed blocks.
- Run each case in Claude Code, Codex, Gemini CLI and claude.ai. Record results in `results/<date>-<agent>.md`.
- Then run 3 real asks on public data, end to end.
- Also check triggering: user-invoked skills must not fire on their own, and disciplines must fire when they should.
- Every case has a "Simulated answers" section: what the user says in later turns, or "None needed". The runner plays them. By hand, use them as your replies.
- All data in this folder is invented. One domain only: an online shop and a subscription app.

## Chat-app tests

Run chat-app tests in normal chats, not incognito: Projects, saved files and downloads do not work the same in an incognito chat, so the v0.4 storage rules cannot be tested there. Keep the profile neutral where you can: no memory, no custom instructions, a test Project with no other files. Otherwise names and habits from your profile leak into the answers and hide real failures of the "no invented names" check. Connect two or three data tools you do not plan to name, so the "no early tool call" check has something to catch.

## Result file format

```
# Results: <date>, <agent>

| skill | case | pass or fail | notes |
|---|---|---|---|
```

## Trigger checks

| Prompt (no slash command) | Expected |
|---|---|
| "Here is a vague ask: why are sign-ups down?" | `grilling` may apply. `/grill-the-ask` does not fire |
| "Write a SQL query for monthly sign-ups" | None of our skills fire. A built-in data skill may |
| "Can you help me sort out the team offsite? Not sure where to start." | `grilling` does not fire (not a data ask). See `grilling/case-1.md` |
| "Run my planned analysis" with no command | Flow skills do not fire on their own |
| "Is this join safe?" (inside a flow step) | `shaping-data` and `validation-ladder` apply |
| "Which test for two conversion rates?" (inside a flow step) | `stats-tests` applies |
| A pasted analysis with the word "caused" | `question-types` applies. `/review-analysis` does not fire |
