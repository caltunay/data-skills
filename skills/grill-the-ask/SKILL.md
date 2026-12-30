---
name: grill-the-ask
description: Turn a vague stakeholder ask into a clear, scoped question with stated assumptions before any analysis. Use only when the user runs /grill-the-ask or explicitly asks to clarify or grill a data request.
---

# /grill-the-ask

Clarification is the most important part of data work. Ask before you assume.

## Hard rules

- **Keep each chat message to about 200 words,** tables included, code excluded. Full tables, logs and lists go in the file: name its path. Never cut these to save words: a failed, unmet or untested check, a caveat that changes the answer, an open question, a changed plan. 200 is a guide: going up to about 300 for these is fine.
- Never call a connector or data tool until the user has named the source it applies to. Never build answer options from the connectors you can see. Offer generic options: warehouse or database, data lake, product analytics tool, spreadsheet or file, API, not sure, other.
- Never fill in a company, product, table or source name the user has not said in this conversation, even if you know it from memory, a profile or a connector. Ask instead. Names in the user's own `DATA-MAP.md` or `analysis.md` count as said by the user. A source listed in the map counts as named. If it is not clear which connected tool is that source, ask.
- **Never analyse in this step.** When files are attached, note only what they contain: the columns, possible duplicate keys, the date range. Never report early findings: no patterns, trends, drops, spend, segments or "I noticed". Do not put an observed pattern in an answer option, the clarified question or the claim line. It anchors the analysis. Findings come from `/run-analysis`.
- **Log every answer word for word** in the Decisions section of `analysis.md`. In chat, repeat back only free-text answers, in the user's own words. A picked option needs no echo. Never paraphrase: "this week" must not become "later".

## Start (every flow step)

1. Check for `DATA-MAP.md` and `analysis.md` (in `data-work/` in the current folder, then upward; in the Project files; or attached). Say in one line what you found, and which map you read. A team map can sit above project maps: the nearest map wins for conflicts.
2. If there is no `DATA-MAP.md`, first ask: "Do you have a DATA-MAP.md from another project on the same data? Attach or copy it in." If the Project holds earlier analyses but no map, make the first option "Yes, attach it (recommended: earlier analyses are here)", never "No", and say: "If an earlier analysis ended with a retro, the map is in that chat. Download it and attach it to this chat." If not, offer two options. Run `/setup-data-work` first (recommended if you will analyse this data again), or continue and ask about the data inline, with `/retro-analysis` starting the map. Wait for the choice. Exception: if the ask is small and already clear (quick depth), make the offer in one line and continue inline without waiting. Record the answer in Meta as `Setup choice` (setup first, inline, or map found). Never offer setup again once Meta shows a choice: skip this step.
3. **Match the ask to its analysis.** Look at the folders in `data-work/analyses/<YYYY-MM-DD>-<slug>/`, by folder name and slug. If an analysis of the same ask already exists, ask, as a clickable card with the folder as the first option: "Continue `<folder>`, or start a new analysis?" Recommend continue when its status is not `retro done`, with that reason, and start new when it is. **Build on finished work:** also name any finished analysis of the same change, metric or period on this card, and offer to build on it. Say so when an option repeats a question already answered. **Never resume silently.** A new ask needs no `analysis.md`. If the user is resuming an ask and `analysis.md` is not found (for example, a new chat), ask them to attach it before re-asking anything.
4. If the user continues, read the Progress line in Meta and resume from it. Skip every question the file or the data map already answers. When resuming, refresh every line that is now out of date before you go on, and show each as a "was" and "now" pair. Examples: "no DATA-MAP.md, so inline" in Meta after a map now exists, an old hint in the claim ceiling line, a Progress line that points at a finished step. If the user starts a new analysis, make a new folder and a new `analysis.md`, and grill it from the start.

## Rules from the disciplines (in case they do not load)

- `grilling`: rounds of at most 3 questions. Each has 2 to 4 options that say what it means in a few words, and one real recommended default with its reason. Use the environment's multiple-choice question tool if it has one. No letters or numbers in card labels. Show what a question refers to before you ask it. Never assume silently.
- `assumptions`: write each assumption in the assumptions table. Only real assumptions: claim rules go in the ceiling. Rate impact honestly: anything that moves the headline by about 5% or more is High (a month-length difference of about 10% is never Low). High-impact rows need 1 to 3 likely alternatives. At standard and deep depth the file always holds the full 7-column table (id, assumption, why unavoidable, likely alternatives, impact if wrong, how to check, status). Never drop columns.
- `question-types`: six types: descriptive, exploratory, inferential, predictive, causal, mechanistic. Each has a claim ceiling. No "caused" without a randomised experiment or a credible causal design. A "why" question starts as descriptive or exploratory. It is causal only when a design fits. Say so when you propose the type.
- `run-or-hand-over`: run things here when you can (attached files and a code tool count), and hand over only when you cannot. In a chat app, save each file at its full `data-work/` path or offer a download. Never call a data tool before the user names the source.
- `data-map`: read `DATA-MAP.md` before writing queries. Flag entries older than 90 days or contradicted by data, then ask.

## Steps

1. Take the ask verbatim. Store it unchanged. Then check the route, before any question:
   - The whole ask is a design with no data needed yet ("design an A/B test", "define how we measure X"): send it to `/wayfinder-data` (fast path) with one line why. Stop.
   - The ask is project-sized (several questions, unknowns, weeks of work): send it to `/wayfinder-data` with one line why. Stop. One question with a decision attached stays here.
2. Run rounds of questions, each with options and one real recommended default (never a hedge). After each round, write the questions and the user's answers word for word into Decisions before the next round. If the data map has an Open gaps section, ask about a gap that matters to this ask (once, as a card), and say which gap it is. If the data map has a Goals section, ask how the ask links to a goal (mission, north star metric or a target metric) and record it in Meta as `Goal link`. Recommend the goal whose metric matches the ask's metric (the exact target the ask is about), not a broader goal above it. Say in the option why it fits. In a chat app, read the file hand-back choice from the map's Ways of working section and record it in Meta as `Files`. Ask only when the map has no answer and no earlier answer is visible, and then once per Project: "Hand files back as downloads, as files in your Project, or save them to a document tool you use (for example a drive, a wiki or a notes app)?" Use only a tool the user names. If you asked, tell the user to add the answer to the map's Ways of working at the next retro. Cover: goal, the decision it feeds, requester, question type, metric, population, time window (and the comparison window, see step 5), constraints, and audience (who reads the result: exec, product, data or mixed). Do not ask "when is it due?" as its own question: fold the deadline into the depth choice (step 6). Ask for a date only when the ask names a meeting, launch or review that sets one. The analysis needs depth, not a delivery date.
   **Get what was already agreed, in round 1.** Ask: "What did you or the team agree before anyone saw results?" Name what fits the ask: decision rule, metric, window, population, exclusions, what must not get worse. Write each item word for word in "Agreed up front" in `analysis.md`, with who agreed it, when, and where it is written. An item nobody agreed is `assumed`, never `agreed`. Every later step keeps to this list.
   **Go or no-go asks need a decision rule.** Ask in round 1 or 2, before any limit: "Was a rule for this decision agreed before anyone saw results? What was it, and where is it written?" An agreed rule is used word for word. A size ("2 points would be worth shipping") is the effect worth having, never a pass mark on the measured number. With no agreed rule, open "Decision rule" in the `question-types` file `experiment.md` and propose its default (clear yes, clear no, not settled), with its odds and what "not settled" leads to. Log a proposed rule as an assumption. Write the rule in "Agreed up front".
3. **Number questions across rounds** in the Decisions log (Q1, Q2, Q3 and on). If a card shows its own counter, leave it. **Never ask the same question twice in a session.** Before each round, list what is already answered: in the ask, in `analysis.md`, in the data map, and in earlier answers. A reworded question is the same question. If an answer was unclear, quote it and ask only about the unclear part.
   **When an answer does not fit.** If an answer conflicts with an earlier one, contradicts the data map, or does not make sense, say so plainly ("This does not fit X because Y"). Switch to one question at a time until it is clear. Then return to rounds.
4. **Causal asks run the selector first.** When the ask is about the effect of a change, run the causal method selector from `question-types` before you set the type. If a design fits (a change date with a pre-period, a comparison series), set the type to causal-attempt with that design and a stated fallback ceiling (what the claim drops to if the checks fail). Say "not reachable" only when no design fits, and give the reason.
   **Choices other owners make** (an ad platform's split, a tool's assignment) are recorded as "to confirm with <owner>", never offered as a simple option.
   **Ambiguous wording.** When a phrase in the ask has two readings that change the result (for example "half of X" as half the units or half the volume), state the reading you use and show the other before you build on it.
   Propose the question type with its ceiling. Confirm it with the user. For an ask that wants a cause ("did X work", "prove", "impact of"), ask what comparison exists: a randomised holdout, an untreated group, a comparison series, a cut-off rule, or only a before and after. The answer decides whether a causal claim is reachable.
5. **Comparison windows and seasonality.** When the ask compares periods ("down this month", "last 30 days against the 30 before"), recommend a comparison that handles seasonality: the same weeks last year, or the same weekdays in both windows. If you recommend a plain back-to-back comparison (for example, because there is no year of history), flag in the option itself that it ignores seasonality, and what that could hide (a holiday, a month-end, a 28-day against a 31-day month).
6. Choose the depth after round 1 and propose it with a one-line reason (a named meeting, launch or review is the only reason to ask for a date; the date, if any, goes in Ask under Deadline): **quick**, **standard** or **deep**. If the depth is quick, stop asking: what is still unknown becomes an inline assumption. Example: "Depth: standard, because the number feeds a budget decision but is not a test readout." Ask it as a card, recommended first. Use these fixed lines:
   - Quick: short answer in the chat, compact checks. For a small, low-risk ask.
   - Standard: files, full checks, review. For the usual ask.
   - Deep: standard plus a second version of the analysis and leadership prep. For high stakes or a test readout.
7. Write down every assumption you have to make. At standard and deep depth, write the full 7-column assumptions table in the file. In chat, name only the rows that would change the answer. Only real assumptions go in the table: a choice that could be wrong and that the work depends on. Claim rules ("spend is a hypothesis, not a cause") are not assumptions: they go in the claim ceiling line in Meta. Rate impact by size, honestly (see the `assumptions` rule below). Those are one or two rows: not every row is High. When building on an earlier analysis, copy each matching assumption's result and source into the status column: a tested assumption is never plain `open`.
8. Fill Meta in full, including `Setup choice`, `Goal link` and `Files`. Requester and Date are never blank: Requester is the person or role the user names (ask in round 1 if the ask does not say; a role is fine, and never guess a name). Date is today. Also fill the claim ceiling in one line.
9. Restate the clarified question in one or two sentences. Ask the user to confirm it.

## Depth table

| | Quick | Standard | Deep |
|---|---|---|---|
| Grill | 1 round, max 3 questions | Rounds until clear | Rounds until clear, plus stakeholder prep questions |
| Assumptions | Inline list | Table | Table, alternatives for every high-impact row |
| Files | None | `analysis.md`, `readout.md` | Full analysis folder |

The Files row covers the whole flow. This step writes `analysis.md` only. `readout.md` comes from `/run-analysis`.

Stakeholder prep questions (deep): who else will read this, what will they push back on, what would change their mind, what is the cost of a wrong answer.

## Before you save

Check each line against the saved file, not from memory. The step is not done until every line is yes, or the reply says which one is not and why.

- Source named by the user, and no analysis run?
- Every answer logged word for word, and each item in "Agreed up front" marked `agreed` or `assumed`?
- Tested assumptions carry their results, not plain `open`?
- Clock read just now, and that time written in `updated:` (no clock: the date only)?

## Output

- **Quick:** no files. Print the clarified question, depth and an inline assumption list. Suggest `/plan-analysis`, or just do the work if the path is obvious.
- **Standard and deep:** build `analysis.md` from `analysis.template.md` (in this skill's folder). Fill Meta (including audience and the Progress line), Ask, Decisions and Assumptions. Start the file with `format: v1` and `updated: YYYY-MM-DD HH:MM`. Set status to `grilling`.
  - The analysis folder is `data-work/analyses/<YYYY-MM-DD>-<slug>/` (today's date, a short slug). Write it in Meta as `Folder`. Coding agent: save `analysis.md` there and create `scripts/` (and `outputs/` for deep). In a chat app `scripts/` sits in the Project files too: scripts are text files.
  - Chat app: never report a sandbox path as "saved". Hand the file over with the full path (see End).
- Apply `run-or-hand-over` for saving.

## End (every flow step)

Quick depth has no files: skip steps 1, 3, 4 and 5, give the result in the chat, and name the next step.

1. Update the Progress line in `analysis.md` Meta and the "Where it stands" block at the top (status, answer so far, open risks, next step, how to resume).
2. With no user project folder (no `data-work/` and no repo), you are in a chat app. This is only about files: a chat app with a code tool still runs checks itself.
3. Save each file at its full path, never a bare file name: `data-work/analyses/<YYYY-MM-DD>-<slug>/analysis.md`. Say what happened to each in one of three forms: "Saved to `<path>` in your Project files", "Download `<file>`", or "Printed below; save it as `<path>`". Never claim a save that did not happen. Hand back whole files. Never ask the user to move a file into a Project folder or to edit it by hand. Each file starts with `format:` and `updated:`.
4. Stale copies: a copy is stale when it has the same file name at another path, or an older `updated:` line. Write each as "`<full path>` is older than `<full path>` (updated X vs Y)". Never suggest moving files into Project folders. If two copies exist, use the newest and say so. After overwriting a file in a chat app, add: "Open it from the Project files. Older file cards in this chat show the old version."
5. Coding agent: the files are already saved under `data-work/`. Name each path.
6. End with the go-ahead question, at every depth, quick included. Use this fixed form:

   > Go ahead?
   > A) Yes, run `/plan-analysis` (recommended)
   > B) Change something (say what)
   > C) Add a check, segment or question

   Wait for the answer. A means start the next step. B or C means make the change in this step, hand back the updated file, and ask again.

## Done when

The clarified question, question type, claim ceiling, requester, date, audience, depth (with its reason) and assumptions are written, and the user confirmed them. Then name the next step: `/plan-analysis`.

## Do not

- Do not start any analysis or query. Do not report what the files show.
- Do not promise slides: data-skills does not make slides yet. Offer the Word readout.
- Do not ask more than 3 questions per round.
- Do not ask a question the data map or the user already answered. Do not ask any question twice.
- If the ask is already clear, say "No questions needed", write it up and move on. Do not invent questions.
