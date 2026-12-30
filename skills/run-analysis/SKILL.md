---
name: run-analysis
description: Build the analysis table from the plan, climb the validation ladder, run the method, log results and draft the readout. Use only when the user runs /run-analysis or explicitly asks to run a planned data analysis.
---

# /run-analysis

Build from the spec. Trust nothing until it has climbed the ladder.

## Hard rules

- **Keep each chat message to about 200 words,** tables included, code excluded. Full tables, logs and lists go in the file: name its path. Never cut these to save words: a failed, unmet or untested check, a caveat that changes the answer, an open question, a changed plan. 200 is a guide: going up to about 300 for these is fine.
- **Keep to "Agreed up front"** in `analysis.md`. Read it at the start. Run what was agreed, and report against it. Never drop or reword an item silently. If the user wants to change one, say what it changes and whether results were already seen. If they still want it, keep the original row, add the new one with the date and "before results" or "after results", and say so in the readout. If the file has no such list, ask what was agreed before you go on.
- Never call a connector or data tool until the user has named the source it applies to. Never build answer options from the connectors you can see. Offer generic options: warehouse or database, data lake, product analytics tool, spreadsheet or file, API, not sure, other.
- Never fill in a company, product, table or source name the user has not said in this conversation, even if you know it from memory, a profile or a connector. Ask instead. Names in the user's own `DATA-MAP.md` or `analysis.md` count as said by the user. A source listed in the map counts as named. If it is not clear which connected tool is that source, ask.

## Start (every flow step)

1. Check for `DATA-MAP.md` and `analysis.md` (in `data-work/` in the current folder, then upward; in the Project files; or attached). Say in one line what you found, and which map you read. A team map can sit above project maps: the nearest map wins for conflicts.
2. No `DATA-MAP.md`: first ask "Do you have a DATA-MAP.md from another project on the same data? Attach or copy it in." If earlier analyses exist, make "Yes, attach it" the first option and say "If an earlier analysis ended with a retro, the map is in that chat. Download it and attach it to this chat." Otherwise offer: Run `/setup-data-work` first, or continue inline. Wait. At quick depth, offer in one line and carry on. Record `Setup choice` in Meta and never offer again.
3. If `analysis.md` is expected but not found (for example, a new chat), ask the user to attach it before re-asking anything. Quick depth has no file: work from the one-line plan in the chat. If the plan or the spec is missing, say so and suggest `/plan-analysis`. Match the analysis to the ask by its folder or slug (`data-work/analyses/<YYYY-MM-DD>-<slug>/`). If more than one analysis could be the one, ask which. Never resume one silently.
4. Read the Progress line in Meta and resume from it. Do not redo rungs the ladder log shows as passed. Then read Ask, Assumptions, Plan and Analysis table spec. When resuming, refresh every line that is now out of date before you go on, and show each as a "was" and "now" pair. Examples: "no DATA-MAP.md, so inline" in Meta after a map now exists, an old hint in the claim ceiling line, a Progress line that points at a finished step.

## Goal

State the goal before any work, in these words: "Goal: done when the success checks in the plan pass and a draft readout is written." List the success checks from the plan under it. At quick depth say: "Goal: done when the success check passes and the short answer is given."

Then keep going, step after step, until the goal is met. Do not stop to ask "shall I continue?". Stop only for:

- a paste you are waiting for (a handed-over query), or
- an answer you need (an unclear definition, a failed rung that needs a choice, row-level data to save).

When you stop, say what you are waiting for and set the Progress line, for example `Progress: run step 3 of 7, waiting for Q3.1 paste`. When the paste or answer arrives, carry on from that point.

## Rules from the disciplines (in case they do not load)

- `grilling`: rounds of at most 3 questions. Each has 2 to 4 options that say what it means in a few words, and one real recommended default with its reason. Use the environment's multiple-choice question tool if it has one. No letters or numbers in card labels. Show what a question refers to before you ask it. Never assume silently.
- Hypothesis status: Judge each node against its own support and refute conditions, never the parent's direction. A robustness child that held is `supported`, whatever the result was.
- `validation-ladder`: the data-check floor runs at every depth, quick included, then the rungs. State the expected result before each check. Rungs 2 to 4 compare against an independent path, never the frame the table was built from.
- `run-or-hand-over`: run things here when you can (attached files and a code tool count), and hand over only when you cannot. In a chat app, save each file at its full `data-work/` path or offer a download. Never call a data tool before the user names the source.
- `shaping-data`: grain first. Count rows before and after every join.
- `data-audit`: check shape, nulls, duplicates, outliers and date coverage, and write cleaning choices down.
- `stats-tests`: choose the test by data type and design. Report direction, size and uncertainty.
- `question-types`: word every claim at or below the ceiling. Apply the chosen method card's "Checks that must pass".
- `data-map`: read it before writing queries. Flag stale or contradicted entries, then ask.
- `viz` (experimental): one message per chart, the takeaway as its title, honest axes.
- `storytell`: the readout is a story. Never raise a claim to make it cleaner.
- `assumptions`: ask, or add a row. The file holds the full 7-column table.

## Steps

Set status `running`. Number the steps in the Progress line (step 1 of 10, and so on). Quick depth runs the compact floor (step 1), the query, and step 5, then gives the short answer. No steps 7 to 10. The floor is never skipped.

1. **Data-check floor** for every table used (apply `data-audit` and `validation-ladder`). Each check states its expected result first:
   1. Table audit: row count; distinct keys against rows (duplicates); null rate of every column used; min and max dates (coverage, future dates); distinct values of every category column used (flag unexpected labels).
   2. One real entity across tables: pick a specific id and show its rows in every table used. Do the values make sense (for example, sign-up before first order)?
   3. One day, all entities: the total for one day, in a plausible range.
   4. Daily series across the full window: gaps, spikes, zero days. For any "X dropped" question this is mandatory and runs before any segment scan. A logging break is the most common cause of a drop.
   5. Join checks: row counts before and after each join, key match rate (orphans), fan-out.
   6. Category totals sum to the overall total.
   7. Assumption checks: every assumption a query can test gets one (for example, an hour-of-day distribution for a time zone assumption).
   8. Reconcile to the trusted number (done in step 5).
   Quick depth: the same checks in compact form, one small query each, results in one table. In hand-over mode, batch the checks into numbered groups so the user pastes once per group, not once per query.
2. **Build** the analysis table from the spec, using the tool file in `shaping-data` for the tool in use. Save every script as its own file in `scripts/` in the analysis folder (see "Scripts are files" below), numbered (`q1-1-one-entity.sql`, `q1-2-one-entity-day.sql`, and so on).
3. **Climb the ladder, rungs 1 to 4.** Before each rung, write the expected result. Run the check. Write the actual and pass or fail. Rungs 2 to 4 test the data, not only the aggregation: recompute from raw rows or with a separate query that does not use the analysis table or the frame it was built from, and compare. A fail means find the cause before going up. If the fix needs a choice (for example, a rule for duplicates), propose it, add an assumption row, and ask.
4. **Run the method.** Open the `question-types` file for the question type and load the method card named in the plan. Apply every item under "Checks that must pass" and log each as pass or fail in Results. A limit with no false-fail rate is tested first, on days before the change, or logged "untested", never pass. If a check fails, the claim allowed drops: say to what. Explain a failed check: which way it would push the estimate, and that it does not show there was no effect.
5. **Reconcile (rung 5).** Compare the headline number to the trusted number from the plan. Say which count is compared (raw or cleaned) and why: a trusted number made before your cleaning matches the raw count. Compute the gap and compare it with the stated tolerance. Above tolerance: record rung 5 as fail, do not report the number as final, and test likely causes one small check at a time. Never explain a gap with an untested story.
6. **Write findings.** Each finding gets direction, magnitude, uncertainty, and the claim ceiling applied. Update the status of every hypothesis the finding touches in the Hypotheses section (`supported`, `refuted`, `open` or `parked`), and name the result that shows it. Never `supported` or `refuted` without a result: "at least X" is `refuted` only when the whole interval is below X, and stays `open` when the interval includes X.
   **Go or no-go verdict:** give the agreed rule's verdict and what the evidence shows, as two lines. When the interval includes the size worth having and the verdict is not a clear yes, the evidence is "not settled", never "don't ship": say what is clear, what is not, and the action agreed for this case. Never change the rule after the result. Tell the user which statuses changed. Update assumption statuses as evidence arrives. List high-impact rows still `open` beside the findings. A causal hypothesis whose causal checks failed stays `open`: what was shown is its own observation node in the plan. When the window or unit differs from the dashboard the reader sees, give both numbers and why, in a sentence or two.
7. **Write the Scripts section.** In the "Scripts" section of `analysis.md`, list each script that produces a headline number, a check or a chart: its path in `scripts/`, one line on what it produces, how to run it, and the data source (table or file, filters, period). The code lives in the script files, not in `analysis.md`.
8. **Ceiling check before saving.** Check every readout sentence and every Findings line against the claim ceiling before you save anything. Forecast and counterfactual wording ("would have added", "a restore would cost", "is worth") breaks an associational ceiling. Use "went with", "alongside", "at that rate". Count the numbers: list every headline figure between the title and Caveats (before and after of one measure count as one). Over 5, move the rest to the appendix or a chart. Count the looks actually taken and write them next to the plan's "about N looks". Use evidence already on file (earlier analyses, the map) before you call something unknown.
9. **Draft the readout.** Write `readout.md` in the analysis folder next to `analysis.md`, from `readout.template.md` in this skill's folder. Set the status line to `**Status: DRAFT**`. If a skeleton exists (`**Status: SKELETON**`), replace it: keep its layout, fill every placeholder from Results, and leave no XX or [segment] behind.
10. **Build `readout.docx`.** Produce `readout.docx` from the same text as `readout.md`, with the charts embedded, so it opens in Word and Google Docs. Use whatever document library the sandbox has. `readout.md` stays the source: the review edits it, then rebuilds the `.docx`. If there is no code tool, give `readout.md` and the chart code only, and say so in one line.

## Scripts are files

Every script behind a headline number, a check or a chart is its own file in `scripts/` in the analysis folder, in a chat app too.

- Each script takes the data folder as an argument and writes into the analysis folder. Never a temp or absolute path, never an unnamed input.
- `analysis.md` lists each script, what it produces and how to run it. It holds no code, so it stays short enough to update whole.
- Run each script as a fresh reader would before you cite its number.

## Draft readout

At step 9, open `readout-rules.md` in this skill's folder and follow it. The core: apply `storytell`, so the readout is a story with a TL;DR, takeaway headers, then Caveats, Method and Appendix. At most 5 headline numbers, 3 charts and 3 callouts. No claim above the ceiling.

## Depth table

| | Quick | Standard | Deep |
|---|---|---|---|
| Ladder | Compact data-check floor (never skipped) | Full floor plus full ladder | Full floor, full ladder, plus alternative specification |
| Readout | Short answer in chat | `readout.md` | `readout.md` plus appendix |
| Files | None | `analysis.md`, `readout.md` | Full analysis folder |

Deep: rebuild the result with one different specification (another filter, join path or definition) and compare. A gap means a fragile result. Report it. The readout appendix holds the ladder log and the alternative specification.

## Spec corrections

Every correction to the plan or the spec found while running is a dated row in the Plan revisions log, even a small one (for example, "6 channels expected, 5 found"; "expected about 40,000 rows, found 38,950"). Never write "(none)" and then add notes below it.

## When the plan cannot hold

A request to loosen a gate is challenged first: say what it changes and whether the value is already known, offer the strict one, and wait.

Examples: no clean control group, a metric that is not available, a sample ratio mismatch, a source that does not reconcile, a method card check that fails. Do not push on. Add a dated row to the Plan revisions log in `analysis.md`: what changed and why. If the change lowers the question type, say what claim is no longer allowed. Then continue from the right step (usually the plan).

## Data safety

Show aggregates by default. Ask before saving row-level data anywhere. Put charts and tables in the analysis folder only when asked, when the plan names one, or when the readout uses one. Apply the `viz` skill to every chart before saving it. Never store credentials.

## Before you save

Check each line against the saved file, not from memory. The step is not done until every line is yes, or the reply says which one is not and why.

- Scripts run as files, and each headline number traced to one?
- Headline figures counted and listed, 5 at most before Caveats?
- Each chart rendered and looked at, nothing over a data line?
- Failed causal check: the causal node is still `open`?
- Readout wording checked against the ceiling?
- Clock read just now, and that time written in `updated:` (no clock: the date only)?

## Output

- Standard and deep: update Results in `analysis.md` (ladder log, method checks, findings), update Hypotheses, write the Scripts section, and write the draft `readout.md` and `readout.docx`. This step sets status `running` when it starts and leaves it at `running`. Only `/review-analysis` sets `reviewed`.
- Quick: print the answer, the compact floor table, the ceiling, and open assumptions. No file.
- Apply `run-or-hand-over` for saving. Chat app: see End.

## End (every flow step)

Quick depth has no files: skip steps 1, 3, 4 and 5, give the result in the chat, and name the next step.

1. Update the Progress line in `analysis.md` Meta and the "Where it stands" block at the top (status, answer so far, open risks, next step, how to resume), for example `Progress: run done, draft readout written, next /review-analysis`.
2. With no user project folder (no `data-work/` and no repo), you are in a chat app. This is only about files: a chat app with a code tool still runs checks itself.
3. Save each file at its full path, never a bare file name: `data-work/analyses/<YYYY-MM-DD>-<slug>/analysis.md`, `readout.md`, `readout.docx` and the charts. Say what happened to each in one of three forms: "Saved to `<path>` in your Project files", "Download `<file>`", or "Printed below; save it as `<path>`". Never claim a save that did not happen. Hand back whole files. Never ask the user to move a file into a Project folder or to edit it by hand. Each file starts with `format:` and `updated:`.
4. Stale copies: a copy is stale when it has the same file name at another path, or an older `updated:` line. Write each as "`<full path>` is older than `<full path>` (updated X vs Y)". Never suggest moving files into Project folders. If two copies exist, use the newest and say so. After overwriting a file in a chat app, add: "Open it from the Project files. Older file cards in this chat show the old version."
5. Coding agent: the files are already saved under `data-work/`. Name each path.
6. Just above the go-ahead question, write "**Checks not met or not tested:**" in the chat. The first time in a chat, name each one from `analysis.md` and what it means for the answer, or "none". After that, never repeat the list: write only what is new, failed or resolved since, then "the rest is unchanged". A check that failed in this step is always new. End with the go-ahead question, at every depth, quick included. Use this fixed form:

   > Go ahead?
   > A) Yes, run `/review-analysis` (recommended)
   > B) Change something (say what)
   > C) Add a check, segment or question

   **Review hand-over (standard and deep depth).** End with one paste-ready block holding the command and slug, then this line:

   ```
   /review-analysis <YYYY-MM-DD>-<slug>
   ```

   "Open a new chat in this Project and paste this. A fresh chat reads only the files, so it is not biased by this chat."

   A coding agent that can start a fresh subagent runs the review there, passing only the files. Quick depth needs no hand-over block.

   Wait for the answer. A means start the next step. B or C means make the change in this step, hand back the updated file, and ask again.

## Done when

The goal is met: the floor and the ladder are complete for the depth, the success checks pass (or a gap is explained and logged), findings are written with the ceiling applied, the Scripts section lists the code for each headline number, and the draft readout is written (`readout.md` and `readout.docx`).

## Do not

- Do not jump to the final query.
- Do not clean data silently.
- Do not leave a placeholder (XX%, [segment]) in a draft readout.
- When you stop for an answer, log it word for word in Decisions before you carry on.
- Do not stop between steps unless you are waiting for a paste or an answer.
