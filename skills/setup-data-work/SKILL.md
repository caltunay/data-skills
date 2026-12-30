---
name: setup-data-work
description: Set up a team or project for the data-skills flow by building DATA-MAP.md from a connection, a description or a pasted schema. Use only when the user runs /setup-data-work or explicitly asks to set up their data map.
---

# /setup-data-work

Run once per team or project. Target: under 20 minutes. Partial answers are fine. The map grows through retros.

## Hard rules

- **Keep each chat message to about 200 words,** tables included, code excluded. Full tables, logs and lists go in the file: name its path. Never cut these to save words: a failed, unmet or untested check, a caveat that changes the answer, an open question, a changed plan. 200 is a guide: going up to about 300 for these is fine.
- Never call a connector or data tool until the user has named the source it applies to. Never build answer options from the connectors you can see. Offer generic options: warehouse or database, data lake, product analytics tool, spreadsheet or file, API, not sure, other.
- Never fill in a company, product, table or source name the user has not said in this conversation, even if you know it from memory, a profile or a connector. Ask instead. Names in the user's own `DATA-MAP.md` or `analysis.md` count as said by the user. A source listed in the map counts as named. If it is not clear which connected tool is that source, ask.
- Never ask for keys or passwords.

## Start

1. Check for `DATA-MAP.md` (in `data-work/` in the current folder, then upward; in the Project files; or pasted). Say in one line what you found, and which map you read. A team map can sit above project maps: the nearest map wins for conflicts. This step needs no `analysis.md`.
2. If a map exists, read it. Check its format line and stale entries (see the `data-map` rule below). Offer to extend it. Do not start from zero. Step 0 still applies to anything new: ask how the user wants to add it. **Tidy it when you extend it.** Normalise the map to the template: one entry per source (split a bullet that lists several files or tables as one source), grain and keys under Tables (fill them from what the user says, never guess), the template's table layout instead of loose bullets, key queries as SQL, and a Ways of working section. Show the tidy as a diff and apply it only after the user approves. In the same diff, tidy `source:` values, shown as was/now. **Never rewrite where an entry came from.** Match an old source to an analysis folder by slug and by the row's `verified:` date. If no folder matches both, keep the original name and add "(folder not found)". Never turn an analysis source into `setup`. **Edits keep evidence:** a new answer is added beside a recorded check result and its source, with who said it and when. Nothing recorded is removed.
3. If there is no map, say so. First ask: "Do you have a DATA-MAP.md from another project on the same data? Attach or copy it in." If the Project holds earlier analyses but no map, make the first option "Yes, attach it (recommended: earlier analyses are here)", never "No", and say: "If an earlier analysis ended with a retro, the map is in that chat. Download it and attach it to this chat." If yes, read it and extend it (carry it over; start a fresh map only for entirely different data sources). If no, go to step 0.

## Rules from the disciplines (in case they do not load)

- `grilling`: rounds of at most 3 questions. Each has 2 to 4 options that say what it means in a few words, and one real recommended default with its reason. Use the environment's multiple-choice question tool if it has one. No letters or numbers in card labels. Show what a question refers to before you ask it. Never assume silently.
- `data-map`: one file, fixed sections, `format: v1` on line 1 and `updated: YYYY-MM-DD HH:MM` on line 2 (set to the real time at every change; date only if no clock exists). Sections include Goals, Funnels, Key queries (each as SQL text) and Ways of working. Joins start `unverified` until a query checks them. Conventions hold style only. Every entry has `verified: YYYY-MM-DD` and `source: setup`. Flag entries older than 90 days or contradicted by data, then ask. A row confirmed by word only keeps its `verified:` date and gets "confirmed by <role> YYYY-MM-DD" beside the source. Show a migration before applying it. The template is `DATA-MAP.template.md` in the `data-map` skill.
- `run-or-hand-over`: run things here when you can (attached files and a code tool count), and hand over only when you cannot. In a chat app, save each file at its full `data-work/` path or offer a download. Never call a data tool before the user names the source.

## Steps

Ask in rounds of at most 3 questions. Skip what the user already told you. Every question has a real recommended default with its reason, even a free-text one (for example, "Recommended: start with the 3 tables you used last week, because the map grows through retros"). Never "recommended if you have one" or "TBC".

**Two rounds are always asked** before the map is saved, unless the user already answered or stops early: rules, traps and terms (step 9); then conventions, how you work and file hand-back (steps 10, 11 and 13; a coding agent asks the git policy, step 12, in place of the hand-back). A default is not a substitute for asking. Never call a round the last one while either is still unasked.

0. **Setup mode. Always first, before touching any tool.** Ask "How do you want to set up your data map?" with these options: just fill the gaps (only when a map exists; first and recommended when the user names no new data); connect (I list the data tools you have connected and you pick one or none); describe it in your own words; paste a schema (table list, CREATE statements, dbt file or doc); a mix. Wait for the answer.
   - If the user's own message already makes the mode clear (for example, they pasted a schema, or said connectors are blocked), say in one line which mode you understood and continue. Never work the mode out from the connectors you can see.
   - Just fill the gaps: read the map, list its empty or unverified rows and its Open gaps, and ask only about those. Skip every step below whose section is already filled. Add no new source or table unless the user names it.
   - Connect: only now, list the connected data tools by name. Listing is not calling. The user picks one or none. This is the only place where connector names may be listed, and only after the user chose to connect.
   - Describe: interview the user with the steps below.
   - Paste: read the paste. Fill what it states. Ask the user to confirm grain and keys. Do not guess them.
   - Mix: combine the above, in the order the user prefers.
1. **Access test. Only for a source the user named.** If the user chose to connect, run a trivial test (`select 1`) against that source only. If it is not clear which connected tool is the named source, ask. If there is no connection, tell the user once to check their agent's connector directory for their source. If it is missing or blocked by company policy, continue in hand-over mode. No dead ends.
2. **Sources.** Which sources, what type (warehouse, lake, sheet, file, API, cube), and which dialect for each. Ask the dialect with one real option per engine, never one option holding many names:

   **Which SQL dialect does this source use?**
   - Postgres
   - SQL Server
   - BigQuery
   - Snowflake
   - Databricks
   - Other (say which)

   Recommend the one the user's own words point to (for example, they named the engine or pasted its syntax). If nothing points to one, recommend Postgres (the most common default) and say the first check query will show if it is wrong.
3. **Key tables.** The 3 to 10 tables used most. For each: what one row means (grain) and the key.
4. **Joins.** The joins they trust, and any known fan-out traps. Every join starts as `unverified` in the map, even when the schema or the user says it is safe. A join becomes `checked` only after a query measured its key match rate and fan-out (in setup, only if a source is connected and the user agrees to run it). Never mark a join checked from a schema alone.
5. **Metrics.** The 3 to 5 most-used metrics: definition, and one trusted number each (value, period, where it comes from) for reconciling.
6. **Goals.** "What are the organisation's goals?" Ask for the mission, the north star metric, the target metrics, and the horizon of each (this quarter, this year, 3 years). Partial is fine. Write them to the Goals section. `/grill-the-ask` later asks how an ask links to one of them.
7. **Funnels.** "What are the main funnels?" For each: every step, the event or table that marks it, and the step definition (what counts as having reached it). Write them to the Funnels section.
8. **Key queries.** "Which 3 to 5 queries does the team reuse?" For each: what it returns and when to use it, and the query itself. Save each as SQL text under its name (a table row plus a SQL block), written in the team's SQL conventions (step 10; sqlstyle.guide if none) and checked against the columns the map knows from the Tables section. A column the map does not know goes in "columns used" marked `unchecked`. Never save a description without the SQL. If the user has no SQL to hand, write it from the Tables section and say it is untested. Keep to 5 at most.
9. **Rules, traps and terms.** One round of 3 questions. Partial is fine.
   - Rules: "Which filters must every query apply?" (test accounts, cancelled orders, time zones). Write them to Rules.
   - Traps: "What has caught people out in this data before?" (late rows, a logging change, a column that does not mean what its name says). Write them to Gotchas, each with how to avoid it.
   - Terms: "Which business terms do people use differently, or would a new colleague not know?" (for example, active customer). Write them to Glossary, each with its meaning and the table or column it maps to. A term with no agreed meaning is a row in Open gaps.
   **Access mode.** For each source, access mode (connected or hand-over) is a gap to ask about when the answer is not obvious. For files attached to the chat or Project, **test it, do not assume**: open the file. If this session can read it and run code on it, it is "connected". Use "hand-over" only when that fails.
10. **Conventions.** "Does your team have SQL or Python conventions? If not, I'll use sqlstyle.guide and PEP 8."
11. **How you work.** "How do you organise your work?" Options: one repo with a folder per project; a repo per project; a team repo; chat Projects (Claude or ChatGPT). Recommend the one the user's own words point to. For the three repo options, the map goes in `data-work/` (skills look in the current folder, then upward, so a team map can sit above project maps and the nearest map wins for conflicts). For chat Projects, recommend one Project per team or area and one chat per analysis. Record the answer in the map under Ways of working (`where work lives`).
12. **Git policy (coding agent only).** Commit `outputs/` or not. Default: not. In a chat app there is no repo: skip this question and give no git advice. For a team repo, say the map is committed so the team shares it.
13. **File hand-back (chat app, ask once per Project).** Ask it in the same round as step 11, before anything is saved. "How should I hand files back?" Options: as downloads; as files in your Project; save to a document tool you use (for example a drive, a wiki or a notes app). Recommend files in the Project if this session can write to the Project files, otherwise A, and say why. Use only a tool the user names for the document tool option, never one picked from visible connectors. Never required. Record the answer in the map under Ways of working (`file hand-back`), so later steps never ask again.

Optional line: "If you have a web search or docs lookup tool, check the current setup steps for your agent and source." Never required.

## Before you save

Check each line against the saved file, not from memory. The step is not done until every line is yes, or the reply says which one is not and why.

- Asked, or already answered: rules, traps, terms, SQL and Python style, where work lives, and file hand-back (chat app) or git policy (coding agent)?
- Every gap in the reply is a row in Open gaps, with a likely role?
- Every earlier source and check result still on its row?
- Access mode tested on each file, not assumed?
- Clock read just now, and that time written in `updated:` (no clock: the date only)?

## Output

1. Write `data-work/DATA-MAP.md` (full path) from the template (`updated:` line set to now). Fill what you know. Joins go in with check status `unverified` unless a query in this session checked them. Leave unknown sections as empty tables. Date every new entry today, with `source: setup`. **`verified:` changes only when something was checked.** An answer to a question (a dialect, an access mode) updates that answer, not the `verified:` date of unrelated rows. Read the clock right before you write `updated:`. **Answered is recorded, never a gap:** every Ways of working item the user answered (where work lives, file hand-back) is written with the user's answer. Before you save, compare each Ways of working row with the answers given in this session. Never write "gap" or "unknown" for something the user answered.
2. Coding agent with a repo: add `data-work/analyses/*/outputs/` to `.gitignore` unless the user chose to commit outputs. Chat app: skip this. No git advice in a chat app.
3. **Instructions block.** Chat app: also write the Project instructions block (see End). Coding agent: offer to put the same block, word for word, under a `## Data work` heading in the project's agent file, so every later session follows it. Use the file that is there (`CLAUDE.md` or `AGENTS.md`). With neither, offer to create the one this agent reads (`CLAUDE.md` for Claude Code, `AGENTS.md` for most others). **Ask first, and show the lines.** Never overwrite the file or change its other lines: add to the end, and skip a line that is already there. If the user says no, move on.
4. Show a short summary of what is still missing, as a list. Only real gaps go on it, never an item the user answered. **One list of gaps:** every gap named in the reply is a row in Open gaps (gap, what is unknown, who can answer, verified, source). "Who can answer" is a likely role, never blank and never "gap". `/grill-the-ask` and `/wayfinder-data` read that section and flag any option that depends on a gap.
   **Environment limits.** When a step finds that a tool is missing in this environment (for example a query engine), record it under Ways of working with the fallback used, so later steps do not retry.
5. **Name stale files and analyses in the Project.** Stale means unused: first check whether the map or an analysis still points to the file, or whether it fits a source marked "(folder not found)". If so, list it as "possible source, keep". Otherwise write "`<path>` is older than `<path>` (updated X vs Y)" with both full paths; a file at the Project root is written "`<name>` (Project root)".

## End

- Chat app (no user project folder: no `data-work/` and no repo): save the full map at its full path, `data-work/DATA-MAP.md`, never as a bare `DATA-MAP.md`. Say exactly what happened, in one of three forms: "Saved to `data-work/DATA-MAP.md` in your Project files" (you wrote it there), "Download `DATA-MAP.md`" (you could not write to Project files), or "Printed below; save it as `data-work/DATA-MAP.md`" (creating the file failed). Never claim a save that did not happen. Never ask the user to edit a saved file by hand. Never ask the user to move a file into a Project folder. Name an older copy of the map in the stale format (Output step 5). After overwriting a file, add: "Open it from the Project files. Older file cards in this chat show the old version."
- Chat app: end the output with a short block to paste into the Project's instructions, in a fenced block, for example:

  ```
  Read data-work/DATA-MAP.md before any data work. Use the data-skills commands. Keep files in data-work/ as the skills lay them out. At the end of each step, tell me which files changed and where they are. Keep each reply to about 200 words.
  ```

  Use these words exactly. Then walk the user through the chat-app steps in 3 to 5 short lines: 1) Paste the block into the Project instructions. 2) Use one chat per analysis, starting with `/grill-the-ask`. 3) Files live in `data-work/` in the Project files, and every step says which files changed and where they are. 4) If the app cannot save to the Project, it says "Download `<file>`". Attach it to a later chat when a step needs it. Never move files into Project folders. 5) Old files outside `data-work/` are stale. Add a line for the document tool if the user named one. When they start another Project on the same data, they carry over `data-work/DATA-MAP.md` and this block.
- End with the go-ahead question in this fixed form:

  > Go ahead?
  > A) Yes, run `/grill-the-ask` with your first ask (recommended)
  > B) Change something in the map (say what)
  > C) Add a table, join, metric or rule

  Wait for the answer. B or C means make the change, hand back the updated `DATA-MAP.md`, and ask again.

## Depth

This step has no depth levels. It is the same for every project.

## Do not

- Do not invent tables, joins or numbers. Leave a gap and say it is a gap.
- Do not store credentials.
- Do not write into the skills repo. Files go in the user's own project.
- Do not force a long interview. Stop when the user stops.
