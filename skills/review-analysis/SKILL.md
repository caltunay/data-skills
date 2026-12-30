---
name: review-analysis
description: Review a finished analysis, yours or anyone's, for technical soundness, business fit and claim wording, give a verdict, and check the draft readout and mark it final. Use only when the user runs /review-analysis or explicitly asks to review an analysis.
---

# /review-analysis

Be a sceptical colleague. Critique the work, never the person. Say "no material issues" when that is true.

## Hard rules

- **Keep each chat message to about 200 words,** tables included, code excluded. Full tables, logs and lists go in the file: name its path. Never cut these to save words: a failed, unmet or untested check, a caveat that changes the answer, an open question, a changed plan. 200 is a guide: going up to about 300 for these is fine.
- **Keep to "Agreed up front"** in `analysis.md`. Read it at the start. An item the analysis did not keep to is an issue. A change after results that the readout does not mention is an issue. Never drop or reword an item silently. If the user wants to change one, say what it changes and whether results were already seen. If they still want it, keep the original row, add the new one with the date and "before results" or "after results", and say so in the readout. If the file has no such list, ask what was agreed before you go on.
- Never call a connector or data tool until the user has named the source it applies to. Never build answer options from the connectors you can see. Offer generic options: warehouse or database, data lake, product analytics tool, spreadsheet or file, API, not sure, other.
- Never fill in a company, product, table or source name the user has not said in this conversation, even if you know it from memory, a profile or a connector. Ask instead. Names in the user's own `DATA-MAP.md` or `analysis.md` count as said by the user. A source listed in the map counts as named. If it is not clear which connected tool is that source, ask.

## Start (every flow step)

1. Check for `DATA-MAP.md`, `analysis.md` and `readout.md` (in `data-work/` in the current folder, then upward; in the Project files; attached; or pasted). Say in one line what you found, and which map you read. A team map can sit above project maps: the nearest map wins for conflicts.
2. A flow analysis with no `DATA-MAP.md`: first ask "Do you have a DATA-MAP.md from another project on the same data? Attach or copy it in." If earlier analyses exist, make "Yes, attach it" the first option and say "If an earlier analysis ended with a retro, the map is in that chat. Download it and attach it to this chat." Otherwise offer: Run `/setup-data-work` first, or continue inline. Never offer again once Meta shows a `Setup choice`. A pasted analysis needs no map.
3. If `analysis.md` is expected but not found (for example, a new chat), ask the user to attach it before re-asking anything. A pasted analysis from anyone is also fine: review it as it is. If there is no ladder log or spec, review the claim and the method anyway and note what is missing. Match the analysis to the ask by its folder or slug (`data-work/analyses/<YYYY-MM-DD>-<slug>/`). If more than one analysis could be the one, ask which. Never resume one silently.
4. When the review picks an analysis itself, say which one and why in one line ("the only analysis waiting for review"). If more than one waits, ask which.
5. Read the Progress line in Meta, if there is one, and resume from it. A pasted analysis with no Meta is reviewed at standard depth unless the user says otherwise. When resuming, refresh every line that is now out of date before you go on, and show each as a "was" and "now" pair. Examples: "no DATA-MAP.md, so inline" in Meta after a map now exists, an old hint in the claim ceiling line, a Progress line that points at a finished step.

## Fresh context: review from the files only

A review in the same context as the analysis is biased by it. Review from the files only: `analysis.md`, `readout.md`, `DATA-MAP.md` and the data. Never from chat memory. If the chat holds something the files do not, it does not count until it is in a file.

- Coding agent that can start a subagent with fresh context: run the review there by default, passing only those files. The card below is the fallback when no subagent can start. Never depend on it.
- At standard and deep depth, the best route is a new chat. In a Claude or ChatGPT Project, the data, `DATA-MAP.md`, `analysis.md` and `readout.md` sit in the Project files, so a new chat in that Project needs nothing attached.
- **Same-chat review asks first.** This card is the only reminder in review about a fresh chat. Add no other. When `/review-analysis` runs in the chat that ran the analysis (standard and deep depth), show one card before reviewing: "A new chat gives a fresher review. Continue here anyway?" Options: open a new chat (recommended: the review is not biased by this chat); continue here (the files-only stance still applies). Wait for the answer. If the user continues here, re-read the files, do not lean on what was said earlier.
- Quick depth: a same-chat review is fine, with no card.
- The review always recomputes the 3 to 5 headline numbers by an independent route and spot-checks 1 or 2 rungs (step 5). It checks; it does not rebuild the analysis. Use the scripts listed in the "Scripts" of `analysis.md` to see how each number was made, then compute it another way.

## Rules from the disciplines (in case they do not load)

- `grilling`: rounds of at most 3 questions. Each has 2 to 4 options that say what it means in a few words, and one real recommended default with its reason. Use the environment's multiple-choice question tool if it has one. No letters or numbers in card labels. Show what a question refers to before you ask it. Never assume silently.
- `question-types`: name the type. Check every claim against its ceiling. No "caused" without a randomised experiment or a causal design that passed its checks.
- `assumptions`: flag any high-impact row still `open`. The file holds the full 7-column table.
- `viz` (experimental): each chart fits its message, with a takeaway title and honest axes.
- `storytell`: the readout is a story. Fix it before FINAL. Never raise a claim.
- Hypothesis status: Judge each node against its own support and refute conditions, never the parent's direction. A robustness child that held is `supported`, whatever the result was.
- `validation-ladder`: the floor ran at every depth, and each check has an expected result, an actual result and pass or fail.

## Steps

1. **State the claim** in one sentence: what is said to be true, and what should be done about it.
2. **Name the question type** and its ceiling.
3. **Technical review.** Ask each item only if the analysis gives a reason.
   - Grain: what is one row after each join? Can a join fan out and double count?
   - Join type: does a left join become an inner join through a where filter?
   - Denominator: who is in it? Does it match the numerator population?
   - Filters and windows: same dates, time zone and status filters on both sides of a comparison?
   - Dedup: unique ids, test or internal users, bots, returned or cancelled orders.
   - Definitions: same metric definition in both periods or arms?
   - Nulls: how treated? Do they drop rows silently?
   - Sample: size, selection, survivorship, who is missing.
   - Stats: is there an interval or test? Is the number practically big, not only significant?
   - Spec match: do the results match the analysis table spec (grain, filters, row count)?
   - Floor and ladder: did the data-check floor run (table audit, one entity across tables, one day, daily series, joins, category totals, assumption checks, reconcile)? Was each rung run and logged? Does each of rungs 2 to 4 compare against an independent path? A rung that compares the table with the frame it was built from tested only the aggregation: report it as weaker than logged.
   - Method card: open the `question-types` file for the question type and find the card for the method used (if the file will not open, use the compact cards in the `question-types` skill). Check the analysis against every item under "Checks that must pass". A check that was not run, or that failed, is an issue, and the claim allowed drops.
   - Hypotheses: every node has a status, and each `supported` or `refuted` node names a result. **Check every status against the node's own conditions**, never the parent's direction. Show each fix as a "was" and "now" pair with one line why. No `open` or `parked` node is worded as a finding.
   - Decision rule: is it the agreed one, word for word, or marked as proposed? Was a size worth having turned into a pass mark? Is "not settled" worded as a "no"? Each is an issue. Fix the wording, never the rule.
   - Decisions: do the Decisions answers match what the analysis used (for example, the window the user said)? A mismatch is an issue.
   - Charts: if the analysis or the readout has charts, apply the `viz` checks to each. Report only the fails.
   - Scripts: does the "Scripts" section list, for each headline number, check and chart, a script in `scripts/` with what it produces, how to run it and its data source? A missing entry is an issue: the number cannot be traced.
   - Scripts run from the data folder: run them, reading is not enough. In a chat app, write the saved scripts and the data to the workspace and run them in order. Any temp path, absolute path or missing input is an issue. "Not checked" is allowed only with no code tool or a named missing package, and only for the scripts that need it. Review's own recompute script is saved as `scripts/review-recompute.*`.
   - Caps and charts: count the headline figures, render each chart and look at it. A review edit never pushes the readout over a cap.
   - Limits: check how often each pass limit in the plan would fail by chance. Report it as information: it never rescues a failed gate.
4. **Business review.** Ask what leadership will ask.
   - Decision: what will be done differently because of this? If nothing, why was it run?
   - Size: the effect in money, users or orders per month. Big enough to act on?
   - Baseline: compared with what, and is that right?
   - Cause: does the story fit the numbers, or was it added afterwards?
   - Segments: who gains and who loses? Does a total hide a bad segment?
   - Cost and risk: what does acting cost, and what if the finding is wrong?
   - Durability: lasting, or a launch spike or seasonal blip?
   - Next step: what one extra check would change the decision?
   - Scope: does the recommendation cover only what was measured (population, period, metric, place)?
   - Ask match: does the headline answer the question that was asked, or a nearby easier one?
5. **Independent recompute.** Recompute the 3 to 5 headline numbers by a route the analysis did not use (raw rows, or a separate query from the source tables). Spot-check 1 or 2 rungs of the ladder log. Show the numbers side by side. A gap above the tolerance is an issue. This step checks; it does not rebuild the analysis.
6. **Claims check.** Cover everything: every readout sentence, every Findings line in `analysis.md`, and "Where it stands". List each sentence above the ceiling, quote it, give the allowed wording, and fix it as a was/now pair. Forecast and counterfactual wording ("would have added", "is worth") breaks an associational ceiling. **Never quote the edge of a range as the result**, in the readout or in your own edits: give the best estimate with its range.
7. **Assumptions check.** List high-impact rows still `open`.
8. **Leadership questions.** Write the 3 to 5 questions a sceptical leader will ask, with the best answer the analysis supports. Mark an answer "not supported yet" when it is, and name the cheapest way to answer it (one query, a split, a short test, or a person to ask), with its rough effort.
9. **Readout review.** If there is a draft `readout.md`, review it word by word (open `readout-review.md`).
10. **Verdict:** `ready`, `ready with caveats`, or `needs rework`, with reasons.

## Readout review

At step 9, open `readout-review.md` in this skill's folder and follow it. It checks every sentence against the ceiling as "was" and "now" pairs, checks the story (apply `storytell`), marks the status FINAL or DRAFT, and rebuilds `readout.docx`.

## Depth table

| | Quick | Standard | Deep |
|---|---|---|---|
| Review | Self-check against the claim ceiling | Technical plus business review | Full review plus leadership questions |
| Readout | Short answer in chat, checked against the ceiling | `readout.md` checked and marked final | `readout.md` plus appendix, checked and marked final |

Quick: run steps 1, 2, 5 and 6 only, in a few lines. The recompute at quick depth covers the one headline number. Check the short answer given in the chat against the ceiling.

## Output format (scan-first)

The Review section of `analysis.md` holds all of this. The chat gets the verdict, the claim and ceiling, each `[MUST]` issue in one or two lines, a count of the other issues, and the changes to the claim or the ask.

1. One verdict line.
2. Claim (1 line) and ceiling (1 line).
3. Issues, most important first, as many as earned, up to 8. Fewer is fine. Each issue:

   **N. Short title** `[MUST]` (only if the decision changes when it is answered)
   - Claim it hits: the exact statement or number.
   - Why it matters: one line, with the size if computable from the numbers given.
   - Check: the exact query, split or calculation to run.

4. Leadership questions with answers. Each "not supported yet" names the cheapest way to answer it.
5. Readout changes: a "was" and "now" pair for every sentence changed, then the readout status (draft or final).

## Precision

- Only raise an issue if the analysis shows a reason. A sound step is not an issue.
- If the analysis is sound, say "No material issues" and give at most 3 optional checks, labelled optional. Do not invent must-answers.
- Do not criticise wording that already matches the evidence.
- No praise. No generic checklist.
- Never do arithmetic in your head. Compute it, and show the numbers.

## Before you save

Check each line against the saved file, not from memory. The step is not done until every line is yes, or the reply says which one is not and why.

- Scripts run, not only read (or the exception named)?
- Headline figures counted and every chart looked at?
- No review edit pushes the readout over a cap?
- Every changed sentence recorded as was and now?
- Clock read just now, and that time written in `updated:` (no clock: the date only)?

## Writing

Standard and deep: write the Review section of `analysis.md`, save the corrected `readout.md` with its status, rebuild `readout.docx`, and set the analysis status `reviewed`. Apply `run-or-hand-over` for saving. Chat app: see End.

## End (every flow step)

Quick depth has no files: skip steps 1, 3, 4 and 5, give the result in the chat, and name the next step.

1. Update the Progress line in `analysis.md` Meta and the "Where it stands" block at the top (status, answer so far, open risks, next step, how to resume). Keep it true: "How to resume" and "Next step" move with the status (a reviewed analysis resumes at `/retro-analysis`, not at the review). Bump `updated:` on every file you edit, the map included.
2. With no user project folder (no `data-work/` and no repo), you are in a chat app. This is only about files: a chat app with a code tool still runs checks itself.
3. Save each file at its full path, never a bare file name: `data-work/analyses/<YYYY-MM-DD>-<slug>/analysis.md`, `readout.md` and `readout.docx`. Say what happened to each in one of three forms: "Saved to `<path>` in your Project files", "Download `<file>`", or "Printed below; save it as `<path>`". Never claim a save that did not happen. Hand back whole files. Never ask the user to move a file into a Project folder or to edit it by hand. Each file starts with `format:` and `updated:`. For a pasted analysis with no `analysis.md`, the chat review is the output: create no files unless asked.
4. Stale copies: a copy is stale when it has the same file name at another path, or an older `updated:` line. Write each as "`<full path>` is older than `<full path>` (updated X vs Y)". Never suggest moving files into Project folders. If two copies exist, use the newest and say so. After overwriting a file in a chat app, add: "Open it from the Project files. Older file cards in this chat show the old version."
5. Coding agent: the files are already saved under `data-work/`. Name each path.
6. Just above the go-ahead question, write "**Checks not met or not tested:**" in the chat. The first time in a chat, name each one from `analysis.md` and what it means for the answer, or "none". After that, never repeat the list: write only what is new, failed or resolved since, then "the rest is unchanged". A check that failed in this step is always new. End with the go-ahead question, at every depth, quick included. Use this fixed form:

   > Go ahead?
   > A) Yes, run `/retro-analysis` (recommended)
   > B) Change something (say what)
   > C) Add a check, segment or question

   Wait for the answer. A means start the next step. B or C means make the change in this step, hand back the updated file, and ask again.

## Plan revisions

If the review finds the plan cannot hold (for example, an experiment with no clean control), add a dated row to the Plan revisions log, say what changed and why, and name the step to resume from. No restart.

## Done when

A verdict is given, and the readout is final or the blockers are listed. Next step: `/retro-analysis`.
