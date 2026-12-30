---
name: plan-analysis
description: Turn a clarified ask into a chosen plan, an analysis table spec and success checks. Use only when the user runs /plan-analysis or explicitly asks to plan a data analysis.
---

# /plan-analysis

Record decisions already made. Do not invent new ones.

## Hard rules

- **Keep each chat message to about 200 words,** tables included, code excluded. Full tables, logs and lists go in the file: name its path. Never cut these to save words: a failed, unmet or untested check, a caveat that changes the answer, an open question, a changed plan. 200 is a guide: going up to about 300 for these is fine.
- **Keep to "Agreed up front"** in `analysis.md`. Read it at the start. The plan uses every item as written. Never drop or reword an item silently. If the user wants to change one, say what it changes and whether results were already seen. If they still want it, keep the original row, add the new one with the date and "before results" or "after results", and say so in the readout. If the file has no such list, ask what was agreed before you go on.
- Never call a connector or data tool until the user has named the source it applies to. Never build answer options from the connectors you can see. Offer generic options: warehouse or database, data lake, product analytics tool, spreadsheet or file, API, not sure, other.
- Never fill in a company, product, table or source name the user has not said in this conversation, even if you know it from memory, a profile or a connector. Ask instead. Names in the user's own `DATA-MAP.md` or `analysis.md` count as said by the user. A source listed in the map counts as named. If it is not clear which connected tool is that source, ask.

## Start (every flow step)

1. Check for `DATA-MAP.md` and `analysis.md` (in `data-work/` in the current folder, then upward; in the Project files; or attached). Say in one line what you found, and which map you read. A team map can sit above project maps: the nearest map wins for conflicts.
2. If there is no `DATA-MAP.md`, first ask: "Do you have a DATA-MAP.md from another project on the same data? Attach or copy it in." If the Project holds earlier analyses but no map, make the first option "Yes, attach it (recommended: earlier analyses are here)", never "No", and say: "If an earlier analysis ended with a retro, the map is in that chat. Download it and attach it to this chat." If not, offer two options. Run `/setup-data-work` first (recommended if you will analyse this data again), or continue and ask about the data inline, with `/retro-analysis` starting the map. Wait for the choice. Exception: if the ask is small and already clear (quick depth), make the offer in one line and continue inline without waiting. Meta records the choice as `Setup choice`. Never offer setup again once it is set. If Meta has no choice (an older file), write it there now.
3. If `analysis.md` is expected but not found (for example, a new chat), ask the user to attach it before re-asking anything. Quick depth has no file: work from the clarified question in the chat. If there is no clarified question at all, say so and suggest `/grill-the-ask`. Match the analysis to the ask by its folder or slug (`data-work/analyses/<YYYY-MM-DD>-<slug>/`). If more than one analysis could be the one, ask which. Never resume one silently.
4. Read the Progress line in Meta and resume from it. Then read Meta, Ask and Assumptions. When resuming, refresh every line that is now out of date before you go on, and show each as a "was" and "now" pair. Examples: "no DATA-MAP.md, so inline" in Meta after a map now exists, an old hint in the claim ceiling line, a Progress line that points at a finished step.

## Rules from the disciplines (in case they do not load)

- `grilling`: rounds of at most 3 questions. Each has 2 to 4 options that say what it means in a few words, and one real recommended default with its reason. Use the environment's multiple-choice question tool if it has one. No letters or numbers in card labels. Show what a question refers to before you ask it. Never assume silently.
- Hypotheses (part of this step, not a separate skill): each node needs a support condition, a refute condition and a status (open, supported, refuted, parked). At most 3 levels and about 12 nodes. Judge each node against its own "would support it" and "would refute it" conditions, never against the parent's direction. A child that tests robustness ("the result holds in each month", "holds on the raw count") is `supported` when the result held, whatever the result was, and `refuted` only when it did not hold. Write child nodes in terms that do not depend on the parent's direction: "the difference has the same sign in each month", not "sign-ups fall in each month".
- `assumptions`: every new assumption goes in the table. High-impact rows need 1 to 3 likely alternatives. At standard and deep depth the file always holds the full 7-column table (id, assumption, why unavoidable, likely alternatives, impact if wrong, how to check, status). Never drop columns.
- `question-types`: name the type and its claim ceiling. Choose a method that can reach the claim the decision needs. If it cannot, say so now. One file per question type holds the method cards; the `question-types` skill holds a compact line per method as a fallback. Copy the card's checks into the success checks at plan time. For a causal question, go down the causal method selector: randomised test, then difference-in-differences, regression discontinuity, synthetic control, interrupted time series, instrumental variables, matching or weighting, uplift. If none fits, say so and offer the best descriptive path.
- `shaping-data`: design the analysis table spec before any query, without reference to a tool. Grain first.
- Easy solution first: try the simplest method that could answer the question.

## Steps

1. Confirm the question type and the decision. State the claim ceiling in one line. Check Meta: Requester and Date are filled. If not, fill them now (ask for the requester if it is unknown).
2. **Hypothesis tree (standard and deep), before the method options.** Write the hypotheses the work will test, as a tree: H1, H2, and so on. Each has children (H1.1, H1.2, then H1.2.1). Three levels at most and about 12 nodes in all. For each node write: what finding would **support** it, what would **refute** it, and which child it **leads to**. A pure count with nothing to explain has one hypothesis: the expected range, and the check that would break it. Write the tree in the file as a table (id, hypothesis, would support it, would refute it, leads to, status). Write child nodes in terms that do not depend on the parent's direction: "the difference has the same sign in each month", not "sign-ups fall in each month". Example: H1 "Sign-ups fell after the change"; H1.1 "The difference has the same sign in each month" (supported by: same sign in every month; refuted by: the sign flips in a month). If H1 is refuted because there was no fall, and there was no fall in any month, H1.1 is still supported. In chat, show one plain line per hypothesis first, then ask which paths to follow, as a card whose options name each path and what it means ("H1.1: holds in each month") (recommend one, with a reason) and mark the rest `parked`. Write it to the "Hypotheses" section of `analysis.md` with a status per node: `open`, `supported`, `refuted` or `parked`. `/run-analysis` updates the statuses. `/review-analysis` checks them. Quick depth: a flat list of up to 3 hypotheses, in the chat.
3. **Load the method cards.** Open the `question-types` file for the question type. If it will not open (for example, a chat with no file access), use the compact cards in the `question-types` skill itself: one line each for when to use, checks that must pass, and claim allowed. For each candidate method, check the card's "When to use" and "Data needed" against what the user has. Ask the user about the data. Do not query it. Drop candidates the data does not fit, and say why.
4. List the options that remain (see depth table). For each: method, trade-offs, effort, and the strongest claim it can support. Start from each card's "Simplest version first".
5. Recommend one. Say why in two lines. Confirm with the user. A short card means an advanced method: tell the user it needs a specialist review before shipping.
   - If no method can reach the claim the decision needs, say so now. Lower the question type in Meta, add a dated row to Plan revisions (what changed, why), and state the new ceiling.
6. Write the **chosen plan**: the method card by name, then the steps, in order.
7. Write the **analysis table spec**:
   - grain (what one row means)
   - keys
   - measures and dimensions
   - time column and window, and the comparison window. If periods are compared, use one that handles seasonality (the same weeks last year, or the same weekdays) or write in the plan that it does not
   - filters and exclusions (from the Rules section of `DATA-MAP.md`)
   - joins: use the safe joins in the map, and name every fan-out trap the spec must avoid
   - tidy (long) or wide, and why
   - context columns
   - expected row count or range
8. Set **success checks** up front: what must be true for the result to be trusted.
   - **Test a limit before setting it.** For a causal or placebo check, slide a fake date across the period before the change, using only that data, and report how often each candidate limit fails when nothing happened. Recommend a limit with its false-fail rate. **Set and check on different days:** set the limit on the earlier part, run the fake date check on the later part. Eight weeks before the change is enough: four to set, four to check, with at least a week on each side of a fake date. The fake window may be shorter than the real one: say so. Report every window length you tried, the full-length one included, and quote the worst rate in the chat. Never write "never fails" when any window failed. If the two parts favour different limits, take the stricter. Under eight weeks: the check is "not met", never a pass. If none is both fair and useful, say this design cannot support a cause on this data, and set the ceiling now.
   - Beside each limit, say what earlier results had already shown and why the limit does not depend on it.
   - **Decision rule (go or no-go):** copy it from "Agreed up front", word for word. If there is none, ask if one was agreed before the results. If not, propose the default in `question-types` (`experiment.md`, "Decision rule"): clear yes, clear no or not settled, with odds and the action for "not settled". Log it as an assumption. A size worth having is never a pass mark on the measured number.
   - Every gate has a size: never "the interval includes zero" alone.
   - A gate on other events says "owners asked, none" or "not asked".
   - **Ask before you mark something missing.** If the user could know the answer, ask first. Until then it is "not asked". "Not met" is only for what the user has answered or the data cannot show.
   - A check that cannot be met is "not met" with the reason. Say now whether it blocks the claim.
   - **A looser gate is challenged first:** say what it changes and whether the likely value is already known, offer to keep the strict limit, and wait before anything runs. Include the trusted number to reconcile to and the tolerance. Say which count must match it, raw or cleaned, and why. Example: "Raw paid orders within 1% of 120,400 (finance report), because the report counts before our dedup." Copy every item under the card's "Checks that must pass" into the success checks now, word for word. Never defer them to the run ("checks from the card" is not a success check). If the card file will not open, copy the line from the compact cards.
   **Count the looks in advance.** Write the number of looks the work will take (cuts, segments, windows, tests) as "about N looks". `/run-analysis` reports the actual count next to it. If a design needs a placebo outcome, search for one first (an outcome the change could not touch, including the comparison series' own inputs) before you write that none exists.
   **Choices other owners make** (an ad platform's split, a tool's assignment) go in the plan as "to confirm with <owner>", never as a simple option.
9. Add any new assumptions to the table. Each "Key assumption" on the card that the data cannot confirm becomes a row.
10. **Readout skeleton (optional, standard and deep).** Offer it: "Draft the readout skeleton now, to check that the story would answer the decision?" If yes, write `readout.md` from the readout template (a story: a TL;DR and takeaway-sentence headers, with placeholders only (XX%, [segment], [date], and [rose or fell] for direction)). Never an invented number, and never a stated direction or finding in a header. Set the status line to `**Status: SKELETON**`. Read it against the decision in Ask: would this layout answer it? Change the plan if not. `/run-analysis` replaces the skeleton with the draft.

## Depth table

| | Quick | Standard | Deep |
|---|---|---|---|
| Hypotheses | Flat list, up to 3 | Tree, about 12 nodes at most | Tree, about 12 nodes at most |
| Plan | One line: method plus success check | 2 to 4 options, chosen plan | Options, chosen plan, power or MDE where relevant |
| Assumptions | Inline list | Table | Table, alternatives for every high-impact row |
| Files | None | `analysis.md`, `readout.md` | Full analysis folder |

Quick: skip the tree (give a flat list of up to 3 hypotheses in the chat) and the options. Give one line: the method card by name, plus the success check. No spec table, no file.

For experiments at deep depth, state the MDE, the power, the runtime and the unit of randomisation.

## Before you save

Check each line against the saved file, not from memory. The step is not done until every line is yes, or the reply says which one is not and why.

- Every pass limit in the success checks listed, each with its tested false-fail rate or the word "untested"?
- Every gate has a size limit?
- Already-seen results written beside each limit?
- No forecast or cause wording above the ceiling?
- Clock read just now, and that time written in `updated:` (no clock: the date only)?

## Output

- Write Hypotheses, Plan and Analysis table spec into `analysis.md`. Log each question you asked and the user's answer word for word in Decisions. In chat, repeat back only free-text answers. Set status `planned` and update the Progress line.
- Quick: print the one-line plan and success check. No file.
- Apply `run-or-hand-over` for saving. Chat app: see End.

## End (every flow step)

Quick depth has no files: skip steps 1, 3, 4 and 5, give the result in the chat, and name the next step.

1. Update the Progress line in `analysis.md` Meta and the "Where it stands" block at the top (status, answer so far, open risks, next step, how to resume).
2. With no user project folder (no `data-work/` and no repo), you are in a chat app. This is only about files: a chat app with a code tool still runs checks itself.
3. Save each file at its full path, never a bare file name: `data-work/analyses/<YYYY-MM-DD>-<slug>/analysis.md` (and a readout skeleton if made). Say what happened to each in one of three forms: "Saved to `<path>` in your Project files", "Download `<file>`", or "Printed below; save it as `<path>`". Never claim a save that did not happen. Hand back whole files. Never ask the user to move a file into a Project folder or to edit it by hand. Each file starts with `format:` and `updated:`.
4. Stale copies: a copy is stale when it has the same file name at another path, or an older `updated:` line. Write each as "`<full path>` is older than `<full path>` (updated X vs Y)". Never suggest moving files into Project folders. If two copies exist, use the newest and say so. After overwriting a file in a chat app, add: "Open it from the Project files. Older file cards in this chat show the old version."
5. Coding agent: the files are already saved under `data-work/`. Name each path.
6. Just above the go-ahead question, write "**Checks not met or not tested:**" in the chat. The first time in a chat, name each one from `analysis.md` and what it means for the answer, or "none". After that, never repeat the list: write only what is new, failed or resolved since, then "the rest is unchanged". A check that failed in this step is always new. End with the go-ahead question, at every depth, quick included. Use this fixed form:

   > Go ahead?
   > A) Yes, run `/run-analysis` (recommended)
   > B) Change something (say what)
   > C) Add a check, segment or question

   Wait for the answer. A means start the next step. B or C means make the change in this step, hand back the updated file, and ask again.

## Plan revisions

When this step or a later step finds the plan cannot hold, or a spec item was wrong (for example, "6 channels expected, 5 found"), add a dated row to the Plan revisions log: date, what changed, why. Every correction is a row. Never write "(none)" and then add notes below it. When the user comes back here after a revision, read the log, change only what the revision touches, and keep the rest of the plan. No restart.

## Done when

The user has agreed the plan, the spec and the success checks. Next step: `/run-analysis`.

## Do not

- Do not look at the result here. The one query allowed is testing a limit on days before the change.
- Do not offer options that cannot support the claim the decision needs, unless you say so.
- Do not choose a complex method when a simple one answers the question.
