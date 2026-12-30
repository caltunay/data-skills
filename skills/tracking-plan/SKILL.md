---
name: tracking-plan
description: Plan the analytics events a metric needs, then add them to the code or hand over a tracking plan for engineers. Use only when the user runs /tracking-plan or explicitly asks to plan or add analytics tracking.
---

# /tracking-plan

For solo builders and analysts who need analytics events planned and added. Start from the decision and the metric, never from a list of events.

Experimental (v0.7).

## Hard rules

- **Keep each chat message to about 200 words,** tables included, code excluded. Full tables, logs and lists go in the file: name its path. Never cut these to save words: a failed, unmet or untested check, a caveat that changes the answer, an open question, a changed plan. 200 is a guide: going up to about 300 for these is fine.
- Never call a connector or data tool until the user has named the source it applies to. Never build answer options from the connectors you can see. Offer generic options: warehouse or database, data lake, product analytics tool, spreadsheet or file, API, not sure, other.
- Never fill in a company, product, table, source or vendor name the user has not said in this conversation, even if you know it from memory, a profile or a connector. Ask instead. Names in the user's own `DATA-MAP.md` or files count as said by the user. If it is not clear which connected tool is that source, ask.
- Never put personal data in event properties. Ids only (see "Personal data").
- This skill does not fire on its own. It runs only when the user runs `/tracking-plan`, or `/wayfinder-data` or `/ask-data-skills` sends them here by name.

## Start

1. Check for `DATA-MAP.md` (in `data-work/` in the current folder, then upward; in the Project files; or attached) and say in one line what you found. Read Goals, Funnels, Conventions, Events and Open gaps. If there is a metric spec from `/wayfinder-data`, read it first.
2. Look for the code. Coding agent with the repo: find the analytics library already in use (search the code and the dependency files for what it calls). Chat app or no repo: ask which library the product uses, generically ("which analytics tool or library does the product use, or none yet?"). Never name a vendor the user did not name.
3. If there is no map, continue and say the Events section will be proposed at the next `/retro-analysis`. Never offer `/setup-data-work` here.

## Rules from the disciplines (in case they do not load)

- `grilling`: rounds of at most 3 questions, each with 2 to 4 options and one real recommended default with its reason. A hedge is not a default. Use the environment's multiple-choice question tool if it has one; otherwise list the options as text. On cards, never put letters or numbers in option labels; the card orders them. In text, letter options A, B, C in the order shown, recommended first. Show any number or table a question depends on in the reply text before the card. Options never assert a claim the analysis must test. Check each default against every answer already logged. Wait for answers. Never ask the same question twice.
- `metric-design` (experimental): a metric needs a formula, a grain, a population, an owner, guardrails and a trusted number. If the metric is not defined, define it first, in a line per field, before you plan any event for it.
- `run-or-hand-over`: two separate questions. Can I run things here? Always try first. Where do files persist? In a chat app, save each file at its full path in the Project files if you can, otherwise create it and offer a download, and say which; print it only if that fails. Never ask the user to edit a saved file by hand. Never ask the user to move a file into a Project folder.
- `validation-ladder`: one entity, one entity-day, many entities, aggregates, reconcile to a trusted number. State the expected result before each check.
- `data-map`: read it before you plan. Flag entries older than 90 days or contradicted by data, then ask. Only `/retro-analysis` changes the map, through approved changes.

## Steps

1. **Start from decisions and metrics.** Ask (one round, at most 3 questions): which decision the tracking serves, and which metric it must feed. Reuse the `metric-design` card for each metric. Map the metric to a goal under Goals and to its funnel under Funnels. First ask whether the records already exist, and make that check step 0 of the plan. If the metric needs no new event, say so and stop.
2. **List the events each metric needs,** one table: metric, the step or action it counts, the event that would record it, and whether the event already exists (check the map's Events section and the code). Every event says which metric it feeds. **An event that feeds no metric is cut.** Show the cut list with one line why each was cut.
3. **Naming convention, asked once.** Ask for the team's convention. Recommend one object and past-tense action name in lower snake case (for example `order_completed`), because it sorts and reads well. Store the answer in the map under Conventions (propose it at the next `/retro-analysis`). If the map's Conventions already hold one, use it and do not ask.
4. **Write the event spec.** One block per event:
   - name
   - trigger: what the user did, and where (screen, step or endpoint)
   - properties: each with a type, and required or optional
   - metric it feeds
   - an example payload
5. **Identity.** Say how an anonymous id joins to a user id: when the join happens (for example at sign-up or log-in), which id each event carries before and after it, and what breaks without it (a visit before sign-up cannot be tied to the customer).
6. **Where it fires,** event by event: server side or client side, with the reason. Server side for anything that must be right (payments, subscription changes) and anything the client cannot see. Client side for interface actions. Say the risk: ad blockers and closed tabs drop client events.
7. **Personal data.** No names, emails, phone numbers, addresses, free text typed by a user, or precise location in properties. Ids only (customer id, order id, plan id). Say what not to send, event by event, where a property could tempt someone to send it.
8. **Implement or hand over** (apply `run-or-hand-over`).
   - Coding agent with the repo: add the calls with the library already in use, in the places the trigger names, and show the diff. Keep the change surgical: no other code moves. Run the project's tests if there are any. Save the plan too.
   - Otherwise: write `tracking-plan.md` for engineers or another agent from `tracking-plan.template.md` in this skill's folder: the event table, code snippets for the detected or named library, and QA steps. Say plainly that nothing was added to any code.
   - Never name a vendor the user did not name. Offer a vendor import format only when the user names the vendor, and check the current format first with a docs lookup if you have one. If you cannot check, say the format is not checked.
9. **Validation after shipping** (apply `validation-ladder`). Write the checks into the plan, expected result first:
   1. One event end to end: trigger it once and find it in the data with the right properties.
   2. One user's day: every event for one user in order, with the ids joined.
   3. Counts by day against an expected range, with a gap check across the full window.
   4. Reconcile to a trusted number where one exists (for example orders against the order table).
   Status stays `planned` until the code ships, `live` when it ships, and moves to `verified` only after a validation run.
10. **Events section of the map.** A planned row has an empty `verified:` until a validation run. Field names match the metric definition: if the plan renames one, update the definition. Propose planned rows for the map's Events section (event, trigger, properties, metric fed, status, verified, source). Hand them to `/retro-analysis`. Do not edit the map here.

## Before you save

Check each line against the saved file, not from memory. The step is not done until every line is yes, or the reply says which one is not and why.

- Every event feeds a metric?
- No personal data in any property?
- Planned events have an empty `verified:`?
- Field names match the metric definition, and any code added sends every required field?
- Clock read just now, and that time written in `updated:` (no clock: the date only)?

## Output and files

- Standard path: `data-work/tracking/<slug>/tracking-plan.md` (full path, never a bare name). A short ask gets the plan in the chat and no file.
- Start each file with `format: v1` and `updated: YYYY-MM-DD HH:MM`, read from the clock right before you write it.
- Chat app (no user project folder): say exactly what happened to each file, in one of three forms: "Saved to `<path>` in your Project files", "Download `<file>`", or "Printed below; save it as `<path>`". Never claim a save that did not happen. Never ask the user to move a file into a Project folder.
- Coding agent: the files are saved under `data-work/`. Name each path.
- Never write into the skills repo.

## End

When someone must check something first (usually engineering), option A sends them the plan, with a short message ready to paste under the question.

> Go ahead?
> A) Yes, send this plan to <the role that must check it> (recommended)
> B) Change something (say what)
> C) Add an event, a metric or a check

If nobody else needs to check, A is "Yes, add the calls, then run the validation checks". B or C means make the change, hand back the updated file, and ask again. After a validation run passes, `/retro-analysis` moves the Events rows to verified.

## Do not

- Do not start from a list of events. Start from the metric.
- Do not keep an event that feeds no metric.
- Do not send personal data in properties.
- Do not name a vendor, a library or a table the user has not named or the code does not show.
- Do not mark an event verified before a validation run.
