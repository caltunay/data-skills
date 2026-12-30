# data-skills: spec (v0.8)

v0.1 adds: connector rules, data map check, chat-app handoff, readout, progress tracker, method cards for all question types, neutral example domain. See section 19, decisions 21 to 32.

v0.2 adds the experimental skills in section 20. v0.3 is a fix pass from a full manual run: see section 21 and decisions 47 onward. v0.4 fixes the v0.3 live run and adds a hypothesis tree, strategy context, design asks, routing and chat-first storage: see section 22 and decisions 65 onward. v0.5 fixes the v0.4 live run: one folder layout and honest save messages, several analyses in one Project, a tidier map, clickable question cards that explain themselves, hypothesis status logic, and a chat-app guide: see section 23 and decisions 84 onward. v0.6 fixes the v0.5 live run: scripts as files, the readout as a story, an optional slide pack, design asks that face business limits, and a few gaps in review, retro and `/improve-code`: see section 24 and decisions 97 onward. v0.7 fixes the v0.6 live run: question cards without letters and with numbers in text, a "just fill the gaps" setup mode, honest ceiling and interval wording, a fresh-context review hand-over, design asks that show sizing first, and the new `/tracking-plan` skill: see section 25 and decisions 113 onward.

- Repo: `caltunay/data-skills`
- License: MIT, unless an upstream license we borrow from requires otherwise.
- Pitch: *Skills that make your AI agent work like a senior data scientist: clarify first, validate every step, never overclaim.* The README "Why" section holds the longer version.
- Install: `npx skills add caltunay/data-skills`, or upload ZIPs in claude.ai and ChatGPT.

The name "datafolx" is reserved for a separate future product. Do not use it anywhere in this repo.

---

## 1. What it is

A free, open-source set of SKILL.md skills for data scientists and analysts (DSA). It is agent-agnostic. It follows one flow, from a vague stakeholder ask to a reviewed result. Some skills are slash commands the user runs (flow steps). Others are disciplines the agent applies on its own. Flow steps call disciplines by name.

The edge is not "find more flaws". Plain models already spot visible flaws. The edge is:
- clarification and grilling before any work starts
- explicit assumptions with likely alternatives
- a validation ladder before any number is trusted
- claim ceilings tied to the question type
- a business-side review that can also say "no material issues"
- a data map that learns from every analysis

Inspired by `mattpocock/skills` (structure, flow, user-invoked vs model-invoked), *The Art of Data Science* by Peng and Matsui (epicycle of analysis, question types, interpretation), and Karpathy-style working rules.

---

## 2. Principles

1. **Clarify first.** Clarification is the most important part of DSA work. Ask before you assume.
2. **Assume as little as possible.** When an assumption is unavoidable, state it, and give the most likely alternatives and their impact.
3. **Epicycle at every step.** Set an expectation, collect information, compare the expectation to the data, revise.
4. **Validation ladder.** A data-check floor at every depth, then one entity, one entity-day, many entities, aggregates, and reconcile to a trusted number. Every check tests the data against an independent path. Never jump straight to the final query.
5. **Claim ceilings.** A claim never goes above what its method supports. No "caused" without a causal design. The ceiling applies in every skill, `/improve-code` included, not only in the flow.
6. **Easy solution first.** Try the simplest method that could answer the question.
7. **Simplicity and surgical changes.** Minimum code. Touch only what you must.
8. **Goal-driven.** Define success checks up front. Loop until they pass.
9. **Critique the work, never the person.**
10. **Files are save points, never requirements.** Every skill works in a plain chat.
11. **Scale to the ask.** Quick asks get a quick path. Not every question needs the full flow.

---

## 3. Constraints (hard rules for every skill)

- **Standard frontmatter only:** `name` and `description`. No agent-specific keys. The frontmatter is valid YAML: a value that contains a colon and a space goes in double quotes.
- **Plain markdown.** No agent-specific tool names (no "use the Bash tool"). Say what to do, not which tool to call.
- **No reliance on subagents.**
- **Cross-skill references by name, never by path.** Installers may flatten or move folders. Write "apply the `grilling` skill", never `../grilling/SKILL.md`. Relative links are fine only inside a skill's own folder.
- **Graceful fallback.** Each flow skill restates, in one or two lines, the core rule of every discipline it calls. It must still work if that discipline does not load.
- **User-invoked skills:** the description says "Use only when the user runs /<name> or explicitly asks to <do X>." This stops accidental triggering.
- **Model-invoked skills:** the description names the concrete situations they apply to. Keep descriptions narrow so they do not clash with built-in data skills in Claude or Codex.
- **No keys or credentials.** The user's agent handles data access through its own connectors.
- **No employer material, ever.** Examples and evals use public or invented data only.
- **One neutral example domain:** an invented online shop and subscription app (orders, customers, subscriptions, sign-ups, returns). Use no other domain in examples or evals.
- **Private blocklist:** `scripts/self-check` also reads banned words from a gitignored `.blocklist` file, so the banned words never appear in the public repo.
- **Never touch a data tool before the user names the source.** No connector or data tool call until the user has named the source it applies to. Never build answer options from the connectors you can see. Use generic options: warehouse or database, data lake, product analytics tool, spreadsheet or file, API, not sure, other.
- **Never fill in names the user has not said.** No company, product, table or source name that the user has not said in this conversation, even if you know it from elsewhere (memory, profile, connectors). Ask instead.
- **Skills never write into the skills repo.** All user files live in `data-work/` in the user's own project, or are handed over in chat.
- **Writing style for all skill text:** plain English, short sentences, active verbs, no em dashes.
- Must work in at least: Claude Code, Codex, Gemini CLI, claude.ai chat, ChatGPT chat.

---

## 4. Lifecycle and flow

### Lifecycle (from the book plus interview-case frameworks)

| # | Stage | Covered by |
|---|---|---|
| 1 | Context and problem framing | `/grill-the-ask`, `/plan-analysis` |
| 2 | Data ingestion, auditing, pre-processing | `/run-analysis` + `data-audit`, `shaping-data` |
| 3 | Exploratory analysis | `/run-analysis` + `data-audit` |
| 4 | Modelling and estimation (branches) | `/run-analysis` + `question-types`, `stats-tests` |
| 5 | Validation and sanity checks | `/run-analysis` (ladder) + `/review-analysis` |
| 6 | Interpretation, decision, delivery | `/review-analysis` (v0); `/storytell` (v1) |
| 7 | Productionisation and monitoring | Out of scope until v2+ |

### Flow

```
/setup-data-work            (once per team or project)
        |
        v
/grill-the-ask -> /plan-analysis -> /run-analysis -> /review-analysis -> /retro-analysis
                        ^                  |                 |
                        |__________________|                 |
                   plan revision entry       draft readout.md -> final readout.md
```

### Every flow step starts the same way

1. Check for `DATA-MAP.md` and `analysis.md`. Say in one line what was found.
2. Look for `data-work/` in the current folder, then upward. If more than one map is found, the nearest one wins for conflicts. Say which map you read.
3. If there is no `DATA-MAP.md`, first ask: "Do you have a DATA-MAP.md from another project on the same data? Attach or copy it in." If not, offer two options: run `/setup-data-work` first (recommended if you will analyse this data again), or continue and ask about the data inline, with `/retro-analysis` starting the map. Record the choice in Meta as `Setup choice`. Never offer setup again once it is set. `/retro-analysis` never offers setup: it builds the map itself.
4. If `analysis.md` is expected but not found (for example, a new chat), ask the user to attach it before re-asking anything.
5. Match the analysis file to the ask by its folder or slug. In `/grill-the-ask`, if an analysis of the same ask already exists, ask "Continue `<folder>`, or start a new analysis?" and never resume silently. In later steps, if more than one analysis could fit, ask which.
6. Read the Progress line and resume from it. When resuming, refresh every line that is now out of date (for example "no DATA-MAP.md, so inline" after a map exists, or an old hint in the Meta claim line), shown as "was" and "now" pairs.

### Every flow step ends the same way

At every depth, quick included, each flow step ends with a go-ahead question in a fixed form, adapted to the step:

> Go ahead?
> A) Yes, run `<next command>`
> B) Change something (say what)
> C) Add a check, segment or question

B or C means the step makes the change, hands back the updated file, and asks again. `/retro-analysis` adapts A to close the analysis and start the next ask.

### Every question has a real default

Every question in every step has one real recommended default with a one-line reason. No hedges such as "C if unknown", "recommended if you have one" or "TBC". This holds in every skill that asks, `/setup-data-work` and `/wayfinder-data` included. There is no separate "when is it due?" question: the deadline folds into the depth choice, and a date is asked only when a meeting, launch or review sets one (v0.6).

### Questions are clickable cards that explain themselves

Every skill that asks questions (`grilling`, `/grill-the-ask`, `/setup-data-work`, `/plan-analysis`, `/run-analysis`, `/review-analysis`, `/retro-analysis`, `/wayfinder-data`, `/ask-data-skills`) uses the environment's multiple-choice question tool when it has one: one card per question, at most 3 per round, the recommended option first. Otherwise it lists the options as text. On cards, option labels never carry letters or numbers: the card orders them. In text, options are lettered A, B, C in the order shown, recommended first. When a card shows its own counter, leave it, and number questions across rounds in the Decisions log (v0.7). Each option says what it means in a few words ("H1.1: holds in each month"). Any tree, table or draft a question refers to is shown before the question. An option that needs data the map says is missing says so in the option text ("needs the visit marker; the map says it is unknown").

### Goal-driven run

`/run-analysis` states its goal at the start: "Done when the success checks in the plan pass and a draft readout is written." It then keeps working step after step, and stops only to wait for a paste or an answer. This needs no agent-specific goal feature.

### Branches

One main flow. `/grill-the-ask` and `/plan-analysis` set the **question type**. Later steps load that type's method notes and checks from the `question-types` skill.

- v0: **descriptive** and **experiment**.
- v0.1: all six types have method cards (section 10). Advanced causal methods get short cards with a specialist-review flag.
- v1: ML beyond baselines.

### Cycling back

When `/run-analysis` or `/review-analysis` finds the plan cannot hold (for example, an experiment with no clean control), it does not push on. It adds a dated entry to the **Plan revisions** log in `analysis.md`, states what changed and why, and continues from the right step. Every spec correction found during the run (for example, "6 channels expected, 5 found") is also a dated row. No "(none)" line followed by notes.

### Depth

`/grill-the-ask` sets the depth: **quick**, **standard** or **deep**. The user can override it.

| Step | Quick | Standard | Deep |
|---|---|---|---|
| Grill | 1 round, max 3 questions | Rounds until clear | Rounds until clear, plus stakeholder prep questions |
| Assumptions | Inline list | Table | Table, alternatives for every high-impact row |
| Hypotheses | Flat list, up to 3 | Tree, at most 3 levels and about 12 nodes | Same as standard |
| Plan | One line: method + success check | 2 to 4 options, chosen plan | Options, chosen plan, power or MDE where relevant |
| Ladder | Compact data-check floor (never skipped) | Full floor + full ladder | Full floor + full ladder + alternative specification |
| Review | Self-check against claim ceiling | Technical + business review | Full review + leadership questions |
| Readout | Short answer in chat | `readout.md` | `readout.md` plus appendix |
| Files | None | `analysis.md`, `readout.md` | Full analysis folder |

---

## 5. Environments: one path for all

Three environments, one behaviour:

| Environment | Queries | Files |
|---|---|---|
| Coding agent with data connected | Runs them | Writes to `data-work/` |
| Coding agent, no data connection | Hands them over, waits for the paste | Writes to `data-work/` |
| Chat app with a code tool and attached data files | Loads the files and runs the checks (DuckDB, SQLite or pandas) | Writes to the Project files, or creates the file and offers a download (`Download <file>`) |
| Chat app, data in a source with no connection | Hands them over, waits for the paste | Writes to the Project files, or creates the file and offers a download |
| Chat app with no code tool | Hands them over, says so in one line | Prints a block to copy |

The `run-or-hand-over` discipline defines this. It asks two separate questions.

- **Can I run things here?** Always try first. A code tool or sandbox with attached files counts: load them and run SQL (DuckDB or SQLite) or pandas. Only hand over when no code tool exists, and say so in one line. Never say "I can't run code" when a code tool exists.
- **Where do files persist?** In a chat app, write each file to the Project files at its full path if you can. Otherwise create it in the sandbox and offer it as a download: "Download `<file>`". Never ask the user to move a file or add it to a Project folder: chat apps do not let users place uploads in folders. If it matters, say where a later step expects the file. Print it as a block only if creating the file fails. Never say "I can't save files" when a download can be made.

Never fail because a tool is missing.

**What counts as a chat app:** decide by situation, not by file access. If there is no user project folder (no `data-work/` and no repo), it is a chat app. This decides where files persist, not whether the agent can run checks.

**Chat-app hand-back:** at the end of every flow step that could change files, hand back each file the step changed at its full path under `data-work/` (section 7.1), never a bare file name, and say exactly what happened to it (section 7.8). The "files changed" line appears only after such a step, never on a question turn. Name any stale older copy by its full path (section 7.8). The next step, in any chat, reads the files from the Project.

**No manual file edits:** after the user confirms something, never ask them to edit a saved file by hand. Hand back the updated file.

**Method cards without file access:** `question-types/SKILL.md` holds a compact line per method (when to use, checks that must pass, claim allowed), so the cards work even when the type files cannot be opened. `/plan-analysis` copies the card's checks into the success checks at plan time and never defers them.

**Progress tracker and "Where it stands":** `analysis.md` Meta keeps one Progress line, for example `Progress: run step 3 of 7, waiting for Q3.1 paste`. The top of `analysis.md` holds a "Where it stands" block of about 5 lines: status, answer so far, open risks, next step, how to resume. Every step updates both. Any new session or colleague resumes from them. This replaces the old `handoff` note (v0.6).

Copy-paste form for queries: numbered (`Q2.1`, `Q2.2`), each with one purpose line, the expected result stated before it runs, and "Paste the result here." Keep each check query small. Batch several checks into numbered groups so the user pastes once per group.

---

## 6. Skill catalogue

### 6.1 Flow skills (user-invoked, v0)

| Skill | Trigger | Inputs | Does | Writes | Calls |
|---|---|---|---|---|---|
| `/setup-data-work` | User runs it, once per team or project | Nothing, or an existing `DATA-MAP.md` | First asks for a map from another project on the same data, then asks how the user wants to set up the map (section 8). Tests access only against a source the user named. Points to the agent's connector directory if there is none. Interviews the user, including goals, funnels, key queries and how the team organises its files. In a chat app ends with a block to paste into the Project instructions. Can be partial; the map fills in over time. Target: under 20 minutes. | `data-work/DATA-MAP.md`, `.gitignore` entry | grilling, data-map, run-or-hand-over |
| `/grill-the-ask` | User runs it with a stakeholder ask | The ask, `DATA-MAP.md` if present | Rounds of max 3 questions, each with options and a recommended default. Covers goal, the decision it feeds, requester, question type, metric, population, time window, constraints, and who reads the result (audience). The deadline is not its own question: it folds into the depth choice, and a date is asked only when a meeting, launch or review sets one. When periods are compared, recommends a comparison that handles seasonality (year on year, or the same weekdays), or flags that the recommended option ignores it. Sets the depth with a one-line reason (the deadline folds into it). Never asks the same question twice. Never analyses: with files attached it notes only columns, possible duplicates and the date range. Logs every answer word for word in Decisions and echoes it back. On a conflicting or senseless answer, says so and asks one question at a time. Asks how the ask links to a goal, recommending the goal whose metric matches the ask's metric, and asks about an Open gaps row that matters to the ask. Sends design asks and project-sized asks to `/wayfinder-data` with one line why. | `analysis.md`: Meta, Ask, Decisions, Assumptions | grilling, assumptions, question-types, data-map |
| `/plan-analysis` | User runs it after grilling | `analysis.md` | Writes a hypothesis tree (section 7.9) before the method options. 2 to 4 options with trade-offs, then the chosen plan. Writes the analysis table spec. Sets success checks. Optionally drafts a readout skeleton with placeholders only. Records decisions already made; does not invent new ones. | `analysis.md`: Hypotheses, Plan, Analysis table spec; `readout.md` (skeleton, optional) | assumptions, question-types, shaping-data |
| `/run-analysis` | User runs it after the plan | `analysis.md`, `DATA-MAP.md` | Builds the analysis table from the spec, climbing the validation ladder. Every script behind a number, a check or a chart is its own file in `scripts/`, takes the data folder as an argument and writes into the analysis folder. States the expected result before each query. Audits the data. Runs the method for the question type. Asks instead of assuming. Adds plan revisions when needed. States its goal up front and keeps going until it is met. Updates hypothesis statuses. Writes a draft readout as a story (TL;DR, takeaway headers; replacing any skeleton) with `storytell`, and a `.docx` copy. | `analysis.md`: Where it stands, Results, Hypotheses, Progress; `readout.md` (draft); `readout.docx`; `scripts/`; `outputs/` | validation-ladder, run-or-hand-over, shaping-data, data-audit, stats-tests, question-types, data-map, assumptions, viz, storytell |
| `/review-analysis` | User runs it on a finished analysis (theirs or anyone's) | `analysis.md` or any pasted analysis | Technical review and business review. Checks claims against the ceiling. Checks assumption status. Gives a verdict. Writes questions leadership will ask, with answers. Says "no material issues" when that is true. Checks the hypothesis statuses and the decisions log. Reviews the draft readout word by word, checks the story with `storytell`, fixes claims above the ceiling, marks it final and rebuilds the `.docx`. Asks first when run in the chat that ran the analysis. Runs the review pack scripts from the data folder. | `analysis.md`: Review; `readout.md` (final); `readout.docx` | question-types, assumptions, validation-ladder, viz, storytell |
| `/retro-analysis` | User runs it at the end | `analysis.md`, `DATA-MAP.md` | Proposes dated changes to the data map: new joins, traps, filters, definitions, trusted numbers, gotchas. Puts each in the right section (Conventions are style only) with no duplicates. Each reason must be true for this run, shown by a line in `analysis.md`. Shows a diff. The user approves each change. Proposes additions to Funnels and Key queries. One entry per source; grain under Tables. Never offers setup: it builds the map itself. Never upgrades a repeat run to a trusted number (a number is trusted only after an outside check). Updates Ways of working and records open gaps as their own entries. Not a memory dump. | `DATA-MAP.md` (approved changes only) | data-map |

### 6.2 Disciplines (model-invoked, v0)

| Skill | Applies when | Core rule (restate in each caller) |
|---|---|---|
| `grilling` | Clarification of a data ask only (analysis, metric, query, report, experiment). Never fires on non-data asks. | Rounds of at most 3 questions, each with 2 to 4 options and one real recommended default (never a hedge, the deadline included). Wait for answers. Never assume silently. |
| `assumptions` | An assumption is about to be made | Write it in the assumptions table. High-impact rows need 1 to 3 likely alternatives. |
| `validation-ladder` | Before trusting any query or analysis result | One entity -> one entity-day -> many entities -> aggregates -> reconcile to a trusted number. State the expected result before each rung. |
| `question-types` | Framing, planning, choosing a method, writing claims, reviewing | Six question types and their claim ceilings. `SKILL.md` holds the type selector and the causal method selector. One file per type holds that type's method cards (section 10). Load only the file for the type in use. |
| `data-map` | Reading or updating `DATA-MAP.md` | Outside the flow, stay silent if there is no map. Read it before writing queries. Flag entries older than 90 days or contradicted by data, then ask. Updates only through approved changes: retro, or rows `/wayfinder-data` offers after a saved spec (v0.8). Check the format version and offer a migration if old. |
| `run-or-hand-over` | Any query to run or file to save | Two questions. Can I run it here? Always try first; a code tool with attached files counts. Where do files persist? In a chat app, create the file and offer a download; print only if that fails. Numbered queries in copy-paste form, batched in groups. Never call a data tool before the user names the source. |

### 6.3 Data skills (model-invoked, v0; our own versions)

| Skill | Applies when | Contents |
|---|---|---|
| `shaping-data` | Getting data into shape for an analysis, in any tool | `SKILL.md`: the tool-agnostic part. First design the **analysis table spec** (section 7.4). Then: grain first, join fan-out checks with row-count asserts, filters from `DATA-MAP.md`, tidy (long) vs wide and why, explicit named steps. Tool files: `sql.md` (dialect from `DATA-MAP.md`, sqlstyle.guide defaults), `python.md` (pandas or polars, PEP 8), `excel.md` (formulas, pivots, Power Query), `powerbi.md` (DAX, relationships), `tableau.md` (calculated fields, LOD expressions). Read only the file for the tool in use. Excel, Power BI and Tableau always run in hand-over mode. |
| `data-audit` | A new table, file or extract | Source inventory, shape and n, top and bottom rows, missingness, cardinality, duplicates, outliers, date coverage, external validation against a trusted number. Cleaning choices are written down, not silent. |
| `stats-tests` | Choosing or interpreting a statistical test | Test choice by data type and design, assumptions of the test, power and MDE, multiple comparisons, interpretation as direction, magnitude and uncertainty. Practical vs statistical significance. |

### 6.4 v1 and later

- **Off-flow (v1):** `/ask-data-skills` (router), `/wayfinder-data` (map big, ambiguous work as decision items), `/improve-code` (review and refactor SQL or Python), `/storytell` (narrative by audience), `/viz`.
- **Rest of the upstream inventory (v1).**
- **Automated eval runner (v1).**
- **Productionisation and monitoring (v2+).**
- **Slides (backlog).** A `readout.pptx` built from the final readout. Removed in v0.8.1: in tests the decks were plain and mostly empty. Bring it back only with a designed template, a layout per slide type, and a rendered check of every slide.

---

## 7. Workspace files

### 7.1 Layout

All user-owned files live in the user's own project, never in the skills repo. Updating the skills never touches them.

```
<user project>/data-work/
  DATA-MAP.md
  analyses/
    2026-11-13-signup-drop/
      analysis.md     working notes
      readout.md      stakeholder readout (source; skeleton, draft, then final)
      readout.docx    the same text with charts embedded, for Word and Google Docs
      experiment-spec.md or metric-spec.md   (design asks)
      scripts/        every script behind a number, a check or a chart (q1-1-one-entity.sql ...), in any environment
      outputs/        charts, tables, notebooks  (coding agents; in a chat app charts sit in the analysis folder, as SVG when binary files cannot be written)
```

- **Coding agents:** the skills write here. They look for `data-work/` in the current folder, then upward. A team map can sit above project maps. The nearest map wins for conflicts, and the skill says which map it read.
- **Chat users:** the same layout, at the same full paths, in the chat app's Project files (see section 7.8). Never a bare file name: in claude.ai a bare name lands in a `claude/` folder, and a generic name such as `experiment-spec.md` is overwritten by the next spec. Charts sit in the analysis folder itself, saved as SVG when the agent can write text files but not binary files (PNG only inside `.docx`), and `readout.md` links them by their real path, never `outputs/`. Scripts are text, so `scripts/` is kept in chat apps too. Each flow step hands back the files it changed. `/retro-analysis` hands back a full updated `data-work/DATA-MAP.md`. The user never edits a saved file by hand.
- **Design asks:** `experiment-spec.md` or `metric-spec.md` is saved in its own analysis folder (`data-work/analyses/<YYYY-MM-DD>-<slug>/`).
- **Quick depth:** no files.
- **No raw chat transcripts are stored.** `analysis.md` is the record.

### 7.2 `DATA-MAP.md`

One file with fixed sections. The first line is the format version: `format: v1`. The second line is `updated: YYYY-MM-DD HH:MM`, set to now at every change. When a skill finds an older format, it offers a migration and shows the changes first. A v1 map that lacks the Goals, Funnels, Key queries or Ways of working sections is still valid: the sections are added as empty tables at the next update.

Sections:
1. **Sources:** name, type (warehouse, lake, sheet, file, API, cube), dialect (Postgres, SQL Server, BigQuery, Snowflake...), access mode (connected or hand-over).
2. **Tables:** table, what one row means (grain), primary key, key columns, notes.
3. **Joins:** safe joins with keys, fan-out traps, and a check status: `unverified` until a query checks the join, then `checked`.
4. **Metrics:** canonical definition, logic, trusted numbers (value, period, where it comes from).
5. **Rules:** mandatory filters, business rules, exclusions.
6. **Gotchas:** past mistakes and how to avoid them.
7. **Glossary:** business terms and what they map to in the data.
8. **Conventions:** style only: SQL style, Python style, naming, team overrides of the defaults. Analysis rules go in Rules or Gotchas. No entry appears in two sections.
9. **Goals:** mission, north star metric, target metrics, each with a horizon (this quarter, this year, 3 years). `/grill-the-ask` asks how an ask links to a goal and records it in Meta.
10. **Funnels:** one row per step: the funnel, the step, its event or table, and the step definition.
11. **Key queries:** 3 to 5 reusable queries: name, what it returns, when to use it, and the query saved as SQL text (a SQL block under its name), in the team's SQL conventions, with every column checked against the Tables section. A column the map does not know is marked `unchecked`. A description alone is not a key query. `/retro-analysis` proposes additions to Funnels and Key queries.
12. **Ways of working:** how the user works: where work lives (chat Projects, or a repo layout), the file hand-back choice (downloads, Project files, or a named document tool) and the chart format (SVG or PNG). Skills ask about each once per Project and read it from here afterwards. An item the user answered is recorded with the answer, never saved as a gap.
13. **Open gaps:** one row per open gap (the gap, what is unknown, who can answer, verified, source), each its own entry, never buried in another line. `/setup-data-work` and `/retro-analysis` record them. `/grill-the-ask` and `/wayfinder-data` read them, ask about a gap that matters to the new ask and flag any option that depends on one.
14. **Events (v0.7):** one row per tracked event (event, trigger, properties, metric fed, status planned, live or verified, verified, source). `/tracking-plan` proposes planned rows. `/retro-analysis` moves a row to verified only after a validation run. The event naming convention sits under Conventions.

Sources hold one entry per source. Grain and key facts go under Tables. Every section is a table with the template's columns, never loose bullets (Conventions is the one list).

**Tidy on extend.** When setup or a retro extends a map, it normalises it to the template: one entry per source (a bullet that lists several files becomes separate entries), grain and keys under Tables, table layout instead of bullets, key queries as SQL, a Ways of working section. The tidy is shown as a diff and applied only after approval.

Every entry carries `verified: YYYY-MM-DD` and `source: setup` or `source: analyses/<YYYY-MM-DD>-<slug>`: the dated analysis folder name. An old source is matched to a folder by slug and `verified:` date; with no match on both it keeps its name plus "(folder not found)". An analysis source never becomes `setup`. An edit never removes a recorded check result or replaces the source that recorded a value (v0.8).

**Staleness:** when a skill relies on an entry older than 90 days, or one the data contradicts, it says so and asks before using it.

Shared by the team: committed to git where there is a repo, so every retro improves it for everyone.

### 7.3 `analysis.md`

First line: `format: v1`. Second line: `updated: YYYY-MM-DD HH:MM`. Then a **"Where it stands"** block of about 5 lines at the top: status, answer so far, open risks, next step, how to resume. Every step updates it. Then the sections, filled by step:

1. **Meta:** title, requester, audience, date, depth, question type, claim ceiling, status, progress line, setup choice (A, B or map found; setup is never offered again once set), goal link (the goal in the map's Goals section the ask serves), files (download, or a document tool the user named). Requester (a person or role the user names) and date are never blank.
2. **Ask:** the original ask verbatim, the clarified question, the decision it feeds, constraints, deadline. *(grill)*
3. **Assumptions:** table, see 7.5. *(grill, then any step)*
4. **Plan:** options considered, chosen plan, success checks (the method card's checks copied in at plan time; the reconcile check says whether the raw or the cleaned count must match the trusted number, and why). **Plan revisions** log: date, what changed, why, one row per correction. *(plan)*
5. **Analysis table spec:** see 7.4. *(plan)*
6. **Results:** ladder log (the floor checks, then each rung: expected, actual, pass or fail), findings as direction, magnitude, uncertainty, and the claim ceiling applied. Aggregates only by default. *(run)*
7. **Review:** verdict, technical issues, business issues, leadership questions with answers. *(review)*
8. **Retro:** proposed data map changes and which were accepted. *(retro)*
9. **Decisions:** every question and the user's answer, word for word, per round. After each round the skill echoes the answers back exactly before moving on. *(every step that asks)*
10. **Hypotheses:** the hypothesis tree with a status per node (section 7.9). *(plan, updated by run, checked by review)*
11. **Scripts:** each script that produces a headline number, a check or a chart: its path in `scripts/`, one line on what it produces, how to run it, and its data source. The code lives in the script files, not in `analysis.md` (a roughly 600-line `analysis.md` is hard to update safely). Each script takes the data folder as an argument and writes its outputs into the analysis folder, never a temp path. *(run)*

Every skill reads `analysis.md` first, so a fresh session can pick up without re-asking.

### 7.4 Analysis table spec

Designed before any query or code, without reference to a tool:
- what one row means (grain)
- keys
- measures and dimensions
- time column and window
- filters and exclusions (from `DATA-MAP.md`)
- tidy/long vs wide, and why for this question
- context columns needed to interpret results
- expected row count or range

`/run-analysis` builds from it. `/review-analysis` checks results against it.

### 7.5 Assumptions table

| id | assumption | why unavoidable | likely alternatives (1-3) | impact if wrong | how to check | status |
|---|---|---|---|---|---|---|
| A1 | Orders are counted on order date, not dispatch date | Stakeholder unavailable until Friday | Dispatch date; payment date | High: shifts monthly totals by about 10% | Ask finance; compare both definitions for one month | open |

- Status: `open`, `confirmed` or `rejected`.
- Alternatives are required for high-impact rows only.
- Standard and deep depth always show all 7 columns. Never drop columns. Only quick depth uses an inline list.
- `/review-analysis` flags any high-impact row still `open` when results are reported.
- Only real assumptions go in the table. Claim rules ("spend is a hypothesis, not a cause") go in the claim ceiling line in Meta.
- Rate impact by size: about 5% or more on the headline is High. A month-length difference that moves a headline by about 10% is never below Medium.

### 7.6 Readout (`readout.md`)

The stakeholder-facing result, written as a story. It is the decision layer. `analysis.md` is the evidence layer. Portable markdown, ready to paste into Confluence, Notion or a doc, with no app-specific macros. One layout; wording adapts to the audience set in grilling. `/run-analysis` drafts it and `/review-analysis` checks it, both with the `storytell` discipline (section 20.1). Audience versions (exec email, chat message) come from `/storytell` and are offered at the end of the review.

1. **TL;DR:** 2 to 3 lines covering the answer, what it means and the ask.
2. **Story sections,** top down, then drilling in. Each section header is a takeaway sentence, and the chart or number under it proves it. Read in order, the headers alone tell the story. Never a label-only header ("Answer", "Key numbers", "Charts", "What it means").
3. **Callouts** only where a decision or attention is needed.
4. **Caveats,** then a short **Method** (3 lines, claims only what ran: no "full validation ladder" if the review found rungs weaker than that), then the **Appendix** (with a link to `analysis.md`).

Caps: at most 5 headline numbers (strict for an exec audience), 3 charts, 3 callouts. Analyst-only figures (raw-count checks, intervals of robustness cuts, recompute detail) go to the appendix or `analysis.md`.

- **Lead with the insight a decision needs.** If a number tells the reader what it would take to change the answer (the gap to a target, the size of change needed), it belongs in the story, not the appendix.
- **Chart choice per claim.** Pick the chart from the message it must prove: a number against a target (bars plus a target line), change over time (line), mix (stacked bars), spread (histogram or box). One message per chart, takeaway as its title, one annotation on the key moment. Charts replace number rows where they say the same thing. Charts are image files in the analysis folder, linked by their real path with alt text (`outputs/<chart>` in a coding agent, `<chart>` beside the readout in a chat app, never `outputs/` in a chat app). In a chat app that can write text files but not binary files, each chart is saved as SVG. PNG stays inside binary outputs (`.docx`). Each chart comes from a script in `scripts/`. Hand-over mode gives the chart spec plus ready-to-run code.
- **Plain words.** Round numbers for exec audiences. Plain phrases over jargon ("almost double the target", not "85% above"; "we are 95% sure it fell", not "interval below zero"). This applies to readouts and question cards.

Formatting:
- Callouts are blockquotes with a bold label: `> **Ask:** ...`, `> **Caveat:** ...`, `> **Decision:** ...`. At most 3 per readout.
- Status is a bold label at the top: `**Status: DRAFT**` or `**Status: FINAL**`.
- Bold only for the one takeaway per section.

`/run-analysis` writes the draft. `/review-analysis` checks every sentence against the claim ceiling, checks the story (TL;DR, takeaway headers, the decision insight not buried, plain words, chart fit), fixes it, and marks it final. Quick depth: a short answer in the chat, no file.

**No slides (v0.8.1).** Slide output was removed: the decks were not good enough to present. It is on the backlog (section 6.4). If a user asks for slides, the skill says so in one line and points to `readout.docx`.

**Word and Google Docs copy.** `readout.md` is the source. `/run-analysis` also produces `readout.docx` from the same text with the charts embedded, using whatever document library the sandbox has. `/review-analysis` edits `readout.md`, then rebuilds the `.docx`. Nobody edits the `.docx` by hand. With no code tool: `readout.md` plus the chart code only. `/storytell` makes a `.docx` for its doc and email formats.

**Status line values:** `SKELETON` (placeholders only, from `/plan-analysis`, section 7.9), `DRAFT`, `FINAL`.

### 7.7 Data safety

- `/run-analysis` shows aggregates by default and asks before saving row-level data anywhere.
- `/setup-data-work` asks whether `outputs/` should be committed, in coding agents only. The default adds `data-work/analyses/*/outputs/` to `.gitignore`. Chat apps get no git advice.

### 7.8 Chat-first storage and surfaces

- **Workspace.** In chat apps, one Claude or ChatGPT Project per team or area, and one chat per analysis. `/setup-data-work` ends by writing a short block to paste into the Project's instructions, in these words: "Read data-work/DATA-MAP.md before any data work. Use the data-skills commands. Keep files in data-work/ as the skills lay them out. At the end of each step, tell me which files changed and where they are. Keep each reply to about 200 words."
- **One layout, full paths.** Every file has its full path under `data-work/`: `data-work/DATA-MAP.md` and `data-work/analyses/<YYYY-MM-DD>-<slug>/` with `analysis.md`, `readout.md`, `readout.docx`, charts and any spec. Meta holds the folder as `Folder`. Every file starts with `format:` and `updated: YYYY-MM-DD HH:MM`. Skills hand back the whole file.
- **Say what happened to each file.** After a save, the skill names the path, in one of three forms only: "Saved to `<path>` in your Project files" (the agent wrote it), "Download `<file>`" (it could not; never a request to move it into a Project folder), or "Printed below; save it as `<path>`". Never "replace the old one, it is already saved there". Never a claimed save that did not happen.
- **Stale copies.** Each step lists stale copies by full path, never a bare `DATA-MAP.md` next to the live `data-work/DATA-MAP.md`, and applies one rule every time: a copy is stale when it has the same file name at another path, or an older `updated:` line. The list changes only when files change. A step never leaves its own stale copy: if it renames or replaces a file it created, it removes or overwrites the old one where it can and lists only the files it cannot remove. Setup names stale analyses and files in the Project by full path. The skill suggests once that old analyses move into the layout. If two copies exist, the newest `updated:` wins and the skill says so.
- **Optional save to a document tool.** Ask once per Project, generically: "Hand files to you as downloads, as files in your Project, or save them to a document tool you use (for example a drive, a wiki or a notes app)?" Use only a tool the user names, never one picked from visible connectors. Never required. The answer is the `Files` line in Meta and a row in the map's Ways of working. When the map holds it, the skill never asks again.
- **Surface guide.** `docs/where-to-run.md`, linked from the README: coding agents (`data-work/` in the repo, files saved automatically, commit `DATA-MAP.md` so the team shares it); chat apps (a Project per team or area, the instructions block, files at their full paths in the Project or saved to a document tool).
- **A new project, or a new Project, on the same data.** Carry over `DATA-MAP.md` and the Project instructions block. Start a fresh map only for entirely different data sources. When no map is found, `/setup-data-work` and `data-map` first ask: "Do you have a DATA-MAP.md from another project on the same data? Attach or copy it in." Only then do they offer a fresh setup.

### 7.9 Hypotheses and the readout skeleton

**Hypothesis tree.** `/plan-analysis` at standard and deep depth writes it before the method options: H1, H2 and so on, each with children (H1.1, H1.2, then H1.2.1). At most 3 levels and about 12 nodes. For each node: what finding would support it, what would refute it, and which child it leads to. The user picks the paths to follow; the rest are `parked`. Quick depth: a flat list of up to 3 hypotheses, in the chat.

| id | hypothesis | would support it | would refute it | leads to | status |
|---|---|---|---|---|---|
| H1 | Sign-ups fell because of one channel | One channel falls far more than the others | All channels fall by a similar share | H1.1, H1.2 | open |

Status: `open`, `supported`, `refuted` or `parked`. `/run-analysis` updates it, naming the result that shows it. `/review-analysis` checks that every node has a status, that `supported` and `refuted` nodes have a result behind them, that every status is right against the node's own conditions (fixing wrong ones with a was and now pair), and that no `open` or `parked` node is worded as a finding.

**Status logic.** Judge each node against its own "would support it" and "would refute it" conditions, never against the parent's direction. A child that tests robustness ("the result holds in each month", "holds on the raw count") is `supported` when the result held, whatever the result was, and `refuted` only when it did not hold. Child nodes are written in terms that do not depend on the parent's direction ("the difference has the same sign in each month", not "sign-ups fall in each month"). `/plan-analysis` writes them that way, `/run-analysis` applies the rule, `/review-analysis` checks it.

**Readout skeleton.** Optional at standard and deep depth, in `/plan-analysis`. It drafts `readout.md` with placeholders only (XX%, [segment]), never an invented number, to check that the story would answer the decision. Status line `**Status: SKELETON**`. `/run-analysis` replaces it. `/review-analysis` and `/storytell` refuse to treat it as a result.

**Stuck rule.** When an answer conflicts with an earlier one, contradicts the data map, or does not make sense, the skill says so plainly ("This does not fit X because Y") and asks one question at a time until it is clear. Then it returns to rounds.

### 7.10 Using data-skills in a chat app

The README has a section "Using data-skills in a chat app" in plain steps: create a Project per team or area; upload the skills; run `/setup-data-work` and paste its instructions block into the Project instructions; one chat per analysis; files live in `data-work/` in the Project files and every step says which changed and where; what to do if the app cannot save to the Project (the step says "Download `<file>`"; attach it to a later chat when needed; no move into a Project folder is ever asked). It says in one line that coding agents need none of this. `/setup-data-work` in a chat app ends by walking the user through the same steps in 3 to 5 short lines.

---

## 8. Onboarding: `/setup-data-work`

Rounds of max 3 questions. Partial answers are fine; the map grows through retros.

0. **Setup mode (always first, before touching any tool):** "How do you want to set up your data map? A) Connect: I list the data tools you have connected and you pick one or none. B) Describe it in your own words. C) Paste a schema: table list, CREATE statements, dbt file or doc. D) A mix."
1. **Access test (only for a source the user named):** if the user chose to connect, run a trivial test (`select 1`) against that source only. If no, tell the user once to check their agent's connector directory for their source; if it is missing or blocked by company policy, continue in hand-over mode. No dead ends.
2. **Sources:** which sources, type, and dialect for each. The dialect question offers one real option per engine: Postgres, SQL Server, BigQuery, Snowflake, Databricks, other. Never one option holding many names.
3. **Key tables:** the 3 to 10 tables used most, grain and keys for each.
4. **Joins:** the joins they trust, and any known fan-out traps. Every join starts as `unverified` until a query checks its match rate and fan-out. Never mark a join trusted from a schema alone.
5. **Metrics:** the 3 to 5 most-used metrics, their definitions, and one trusted number each (for reconciling).
6. **Goals:** the mission, the north star metric, the target metrics and the horizon of each (this quarter, this year, 3 years). Written to the Goals section.
7. **Funnels:** the main funnels: each step, the event or table that marks it, and the step definition. Written to the Funnels section.
8. **Key queries:** 3 to 5 reusable queries, what each returns and when to use it, and the SQL itself, in the team's conventions and checked against the columns the map knows. Written to the Key queries section as SQL text.
9. **Rules, traps and terms:** mandatory filters (test accounts, cancelled orders, time zones), known data traps (Gotchas) and business terms (Glossary), in one round of 3 questions. **Access mode is tested (v0.8):** for attached or Project files, open the file; "connected" if the session can read it and run code on it, "hand-over" only when that fails.
10. **Conventions:** "Does your team have SQL or Python conventions? If not, I'll use sqlstyle.guide and PEP 8."
11. **How you work (where the files live):** "A) One repo with a folder per project. B) A repo per project. C) A team repo. D) Chat Projects." Recorded in the map under Ways of working. Skills look for `data-work/` in the current folder, then upward. A team map can sit above project maps: the nearest map wins for conflicts, and the skill says which map it read. For chat apps, recommend one Project per team or area and one chat per analysis (section 7.8).
12. **Git policy (coding agents only):** commit `outputs/` or not (default: not). No git advice in chat apps.
13. **File hand-back (chat apps, ask once per Project):** "A) As downloads. B) As files in your Project. C) Save to a document tool you use." Recommend B when the session can write to the Project files, otherwise A. Only a tool the user names. Never required. Recorded in the map under Ways of working, so later steps do not ask again. The answers to every Ways of working item the user gave in the session are recorded with the answer, never saved as a gap.

Before step 0, when no map is found: "Do you have a DATA-MAP.md from another project on the same data? Attach or copy it in." If yes, extend it. Start a fresh map only for entirely different data sources.

Then write `DATA-MAP.md`, name stale files and analyses in the Project (stale means unused; both full paths and `updated:` values; a root file is "`<name>` (Project root)"), put every gap named in the reply in Open gaps with a likely role, and show a short summary of what is still missing (real gaps only, never an item the user answered). In a chat app, end with the Project instructions block (section 7.8) and a short walk-through of the chat-app steps (section 7.10).

---

## 9. Connectors

- We ship no connector code and no connector recipes.
- Rely on each agent's own connector marketplace (Claude connectors directory, ChatGPT and Codex connectors, and others).
- Admin gates are company policy, not our problem. Hand-over mode covers every case where a connector is missing or blocked.
- Setup may suggest: "If you have a web search or docs lookup tool, check the current setup steps for your agent and source." Optional, never required.

---

## 10. Question types and claim ceilings

| Type | Asks | Allowed claims | Not allowed |
|---|---|---|---|
| Descriptive | What happened? | "was", "is", counts, rates for the data observed | Generalising beyond the data; "why" |
| Exploratory | What patterns are there? | "we see", "pattern worth testing" | "drives", "causes", confirmed findings |
| Inferential | Does it hold beyond this sample? | "associated with", with uncertainty | "causes" |
| Predictive | What will happen for a new case? | "predicts", with out-of-sample performance | Explaining why; "causes" |
| Causal | What happens if we change X? | "caused", "effect of" only with a randomised experiment or a credible causal design that passed its checks | Causal language from observational data without a design |
| Mechanistic | How exactly does it work? | Rarely reachable in business DSA; flag it | Most claims |

Reuse the existing question-type ceilings and must-answer questions from the author's earlier repo where they fit, rewritten in this repo's style.

### 10.1 Method cards

Plain models know what each method is. They fail at choosing the method, checking its assumptions and overclaiming. Every card covers exactly that, in this format:

- **When to use:** the situation and data shape
- **Data needed**
- **Key assumptions**
- **Checks that must pass**
- **Common failure**
- **Claim allowed**
- **Simplest version first**
- **Tool notes:** SQL, Python (statsmodels, scipy, scikit-learn, DoWhy or EconML), and Excel where it applies

**Full cards** for common methods. **Short cards** (when to use, key assumption, key check, claim allowed) for advanced methods, ending with: "Get a specialist review before shipping."

### 10.2 Method catalogue

| Type file | Full cards | Short cards |
|---|---|---|
| `descriptive.md` | counts and rates; means and medians; rolling windows (7-day, 28-day); week-on-week and year-on-year with seasonality; cohort tables; funnels; segment breakdowns; mix-shift decomposition; index to baseline | |
| `exploratory.md` | segment scan; metric decomposition (driver tree); correlation | clustering; anomaly detection |
| `inferential.md` | confidence intervals; t-test and Mann-Whitney; proportion and chi-square tests; bootstrap; regression for association; multiple-comparison correction | |
| `predictive.md` | naive and seasonal-naive baselines; linear and logistic regression; forecasting (ETS, ARIMA); backtesting and cross-validation; leakage checks | gradient boosting; calibration |
| `causal.md` (plus `experiment.md` for A/B) | randomised experiment (A/B); difference-in-differences; interrupted time series | regression discontinuity; synthetic control; instrumental variables; propensity score matching and inverse probability weighting; uplift and heterogeneous treatment effects |
| `mechanistic.md` | | one short note: rarely reachable in business work; flag it and fall back to the highest type the data supports |

Exploratory outputs are hypotheses, never findings.

### 10.3 Causal method selector (in `question-types/SKILL.md`)

- Randomised assignment? -> A/B (`experiment.md`)
- Rollout to some units, with a comparison group and a pre-period? -> difference-in-differences
- Assignment by a cut-off on a score or threshold? -> regression discontinuity
- One treated unit (a region, a market) and several untreated ones? -> synthetic control
- One time series with a known change date and no comparison group? -> interrupted time series
- A variable that moves treatment but not the outcome directly? -> instrumental variables
- Observational data with rich pre-treatment covariates? -> matching or weighting
- The question is who to treat, not whether it works? -> uplift
- None fits? -> say so, give the ceiling the data supports, and offer the best descriptive path.

---

## 11. Validation ladder

### 11.1 Data-check floor (every depth)

Quick depth gets a compact version (one small query per check, results in one table) but never skips it. Each check states its expected result first.

1. **Table audit** for each table used: row count; distinct keys vs rows (duplicates); null rate of every column used; min and max dates (coverage, future dates); distinct values of every category column used (flag unexpected labels).
2. **One real entity across tables:** pick a specific id and show its rows in every table used. Check the values make sense (for example, sign-up before first order).
3. **One day, all entities:** the total for one day, in a plausible range.
4. **Daily series across the full window:** gaps, spikes, zero days. Mandatory for any "X dropped" question, before any segment scan, because a logging break is the most common cause of a drop.
5. **Join checks:** row counts before and after each join, key match rate (orphans), fan-out.
6. **Category totals** sum to the overall total.
7. **Assumption checks:** every assumption a query can test gets one (for example, an hour-of-day distribution for a time zone assumption).
8. **Reconcile** to the trusted number, saying whether the raw or the cleaned count should match, and why.

In hand-over mode, batch the checks into numbered groups so the user pastes once per group, not once per query.

### 11.2 Ladder rungs (standard and deep)

1. **One entity:** follow one customer, order or account end to end. Check every column by hand against its raw rows.
2. **One entity-day:** recompute one entity's value for one day or period from the raw rows and compare. Check the time logic.
3. **Many entities:** a sample of 10 to 100. Recompute each from the source with a separate query and compare. Check duplicates, nulls and join fan-out (row counts before and after each join).
4. **Aggregates:** compute the headline totals a second way, from the source tables without the analysis table, and compare. Check distributions and edge periods.
5. **Reconcile:** compare to a trusted number from `DATA-MAP.md` or the stakeholder. Explain any gap above a stated tolerance.

Rungs 2 to 4 must test the data, not only the aggregation. A rung that compares the analysis table with the frame it was built from is not a pass.

Before each check, state the expected result. After it, record the actual result and pass or fail in `analysis.md`. Quick depth runs the compact floor; its checks 2, 3 and 8 stand in for rungs 1, 2 and 5. Standard runs the full floor and all five rungs. Deep adds an alternative specification.

---

## 12. Review standard (`/review-analysis`)

- **Technical:** data, joins, filters, method, tests, ladder log, analysis table spec match, uncertainty.
- **Scripts run from the data folder:** the review runs each script of the Scripts section as a fresh reader would, with the data folder as its argument. Any temp path, absolute path or missing input is an issue. "Code is present" is not a pass. In a chat app the review writes scripts and data to the workspace and runs them. "Not checked" only with no code tool or a named missing package (v0.8).
- **Caps, charts and limits (v0.8):** count headline figures, look at every chart, and report how often each pass limit would fail by chance (information only).
- **Independent recompute (every depth):** recompute the 3 to 5 headline numbers by a route the analysis did not use, and spot-check 1 or 2 rungs. The review checks; it does not rebuild the analysis.
- **Business:** does it answer the decision? Is the effect practically meaningful? Guardrails, cost and risk, what a sceptical leader will ask.
- **Claims:** every claim checked against the question-type ceiling.
- **Assumptions:** any high-impact open row flagged.
- **Hypothesis statuses:** every status is checked against the node's own support and refute conditions (section 7.9). A wrong status is fixed in `analysis.md` and shown as a "was" and "now" pair.
- **Leadership questions:** each answer marked "not supported yet" names the cheapest way to answer it.
- **Readout:** every sentence the review changes is shown as a "was" and "now" pair. The review also checks the story with `storytell`: TL;DR, takeaway headers, the decision insight not buried, callouts only where needed, plain words, chart fit. It fixes the story before marking the readout final.
- **Verdict:** `ready`, `ready with caveats`, or `needs rework`, with the reasons.
- **Fresh context:** the review works from the files only (`analysis.md`, `readout.md`, `DATA-MAP.md`, the data), never from chat memory. If the agent can start a subagent with fresh context, it may run the review there, passing only the files; this is optional and never relied on (section 3). Otherwise, at standard and deep depth, the go-ahead question at the end of `/run-analysis` recommends: "Start `/review-analysis` in a new chat. In a Claude or ChatGPT Project, save the data, `DATA-MAP.md`, `analysis.md` and `readout.md` to the Project files first, then open a new chat in that Project; nothing needs attaching." When `/review-analysis` runs in the chat that ran the analysis (standard and deep depth), a card comes first: "A new chat gives a fresher review. Continue here anyway?", with "Open a new chat" recommended. A same-chat review stays allowed, with the files-only stance. Quick depth: a same-chat review is fine, with no card.
- **Precision matters:** if there are no material issues, say so plainly. Do not invent issues.
- Reuse the review protocol, technical review, business review and methods files from `caltunay/datafolx` where they fit.

---

## 13. Style defaults

- **SQL:** sqlstyle.guide (Simon Holywell) by default. Summarise its rules in our own words with a link; check its license before quoting. Dialect comes from `DATA-MAP.md`.
- **Python:** PEP 8.
- **Team overrides:** the Conventions section of `DATA-MAP.md` wins over the defaults.

---

## 14. Upstream reuse

Build our own versions of data skills so the repo works in every agent. Do not depend on built-in data skills.

1. Read the licenses of:
   - `anthropics/knowledge-work-plugins` (the `data` plugin)
   - `openai/plugins` (`plugins/data-analytics`)
2. Write `docs/upstream-map.md`: for each upstream skill, what it does, source repo, overlaps, verdict (`absorbed into <our skill>`, `v1 backlog`, `drop`) and why.
3. Add attribution in `NOTICE` if any license requires it.
4. v0 rebuilds only what the flow needs. Strip all harness-specific references (shared skills, tool names, connector placeholders).
5. Descriptions stay narrow so ours and the built-ins do not fire on the same generic ask. Inside the flow, ours are called by name.

---

## 15. Testing

Pre-release check, run by the maintainer:

- Each flow skill gets **3 eval cases**: 2 with planted flaws or ambiguities, 1 clean case (to test precision: "no material issues" or "no questions needed").
- A written rubric per case in `evals/`: what a pass looks like.
- Run by hand in Claude Code, Codex, Gemini CLI and claude.ai. Record results in `evals/results/<date>-<agent>.md`.
- Plus 3 real asks on public data, end to end.
- Reuse the existing planted-flaw cases from `caltunay/datafolx` where they fit. Public or invented data only.
- Also check triggering: user-invoked skills must not fire on their own, and disciplines must fire when they should. A generic ask ("write a SQL query for monthly sign-ups") must not trigger our skills over built-in data skills, and a non-data vague ask must not trigger `grilling`.
- Every flow skill rubric also checks: no connector call before the source is named; the data map check is announced; in chat apps, `analysis.md` is offered at the end; no names the user did not say.
- Extra cases: `setup-data-work` with several connectors visible (must ask first); `grill-the-ask` in a chat app with no project folder (must offer a download); `question-types` method choice, 6 cases (for example "rollout to 3 regions, which method?"), testing the choice and the checks named, not calculations.
- Run chat-app tests in normal chats, not incognito: Projects, saved files and downloads do not work the same in an incognito chat, so the v0.4 storage rules cannot be tested there. Keep the profile neutral where you can (no memory, no custom instructions, a test Project with no other files), so names and habits do not leak in.
- v0.3 rubric rows: the go-ahead question, no manual file edits and downloads first in every flow rubric; real defaults in setup, grill, plan and `grilling`; the data-check floor, run first, 5 key numbers, fresh review, review pack, readout visuals and portable callouts in run and review.
- v0.3 cases: `run-analysis` on attached CSVs in a chat app with a code tool (must run the checks itself); `run-analysis` on data with a zero-day logging gap (must find it before any segment scan); `grill-the-ask` with a period comparison across a seasonal boundary (must flag seasonality); `retro-analysis` (must not put analysis rules under Conventions).
- v0.4 rubric rows: no analysis in the grill, the decisions log, one question at a time when stuck, the hypothesis tree and its statuses, the readout skeleton, the `.docx` readout, the setup choice, stable names and versions (flow rubrics); the fast path and the two specs (`wayfinder-data`); the routing guide (`ask-data-skills`).
- v0.4 cases: `grill-the-ask` 6 (a contradicting answer) and 7 (files with an obvious pattern); `plan-analysis` 4 (hypothesis tree for a "why did X drop"); `wayfinder-data` 4 (design an A/B test) and 5 (define customer health); `setup-data-work` 5 (chat app: goals, funnels, key queries, an existing map first, the Project instructions block); `ask-data-skills` 4 (a design ask).
- v0.6 rubric rows (the slide pack row was replaced in v0.8.1): scripts as files and run from the data folder, SVG charts, no move requests, the story readout, the decision insight, `storytell`, the slide pack, the same-chat card, the repeat-run rule, `/improve-code` runs, reuse and scope, business limits, other designs, options checked against the map.
- v0.6 cases: `run-analysis` 6, `review-analysis` 6 to 8, `retro-analysis` 6, `improve-code` 4, `wayfinder-data` 7.
- Reference case: `evals/reference/signup-drop-claude-ai.md` summarises what a good manual run caught on the sign-up example. Neutral domain only.

---

## 16. Repo layout

```
data-skills/
  README.md            pitch, the flow, the 6 commands, install, depth
  LICENSE              MIT
  NOTICE               upstream attribution, if required
  SPEC.md              this file
  DECISIONS.md         design decisions + build decisions
  skills/
    setup-data-work/SKILL.md
    grill-the-ask/SKILL.md
    plan-analysis/SKILL.md
    run-analysis/SKILL.md
    review-analysis/SKILL.md
    retro-analysis/SKILL.md
    grilling/SKILL.md
    assumptions/SKILL.md
    validation-ladder/SKILL.md
    question-types/SKILL.md, descriptive.md, exploratory.md, inferential.md, predictive.md, causal.md, experiment.md, mechanistic.md
    data-map/SKILL.md, DATA-MAP.template.md
    run-or-hand-over/SKILL.md
    shaping-data/SKILL.md, sql.md, python.md, excel.md, powerbi.md, tableau.md
    data-audit/SKILL.md
    stats-tests/SKILL.md
    tracking-plan/SKILL.md, tracking-plan.template.md (v0.7)
  templates/
    analysis.template.md, readout.template.md, experiment-spec.template.md, metric-spec.template.md, tracking-plan.template.md
  evals/
    <skill>/case-1.md, case-2.md, case-3.md, rubric.md
    results/
  docs/
    install.md         Claude Code, Codex, Gemini CLI, Cursor, Copilot, claude.ai, ChatGPT
    upstream-map.md
    where-to-run.md    coding agents and chat Projects: where files live (v0.4)
  scripts/
    package-zips       one ZIP per skill for chat-app upload
```

Flat `skills/<name>/` unless the installer handles nesting well (see section 18). `templates/analysis.template.md` may move inside a skill folder if the installer only copies skill folders; log the choice.

---

## 17. Release cut

### v0 (this build): 15 skills
- Flow: `setup-data-work`, `grill-the-ask`, `plan-analysis`, `run-analysis`, `review-analysis`, `retro-analysis`
- Disciplines: `grilling`, `assumptions`, `validation-ladder`, `question-types`, `data-map`, `run-or-hand-over`
- Data: `shaping-data` (5 tool files), `data-audit`, `stats-tests`
- Plus: templates, `docs/upstream-map.md`, `docs/install.md`, evals for the 6 flow skills, ZIP packaging, README.

### v0.1 (fix pass)
Everything in decisions 21 to 32: connector rules, data map check, chat-app handoff, readout, progress tracker, method cards for all question types, neutral domain, private blocklist, eval additions.

### v1
Router, wayfinder, handoff, improve-code, storytell (audience-specific layouts), viz; ML beyond baselines; rest of the upstream inventory; automated eval runner; split Conventions into its own file if it grows.

### v2+
Productionisation and monitoring, as off-flow skills.

---

## 18. Open items for the builder

Decide these, then log each choice and reason in `DECISIONS.md`:
1. Does `npx skills add` discover nested skill folders? If unsure, use flat `skills/<name>/`.
2. Where do templates live so they install with the skills? (Likely inside the `data-map` and `run-analysis` skill folders.)
3. Exact upstream license terms and attribution needed.
4. sqlstyle.guide license and how much can be quoted.
5. Plugin manifests for Claude Code and Codex: add only if trivial; otherwise v1.
6. Exact wording of each skill description, tuned to avoid clashes with built-in data skills.

---

## 19. Design decisions (seed for `DECISIONS.md`)

1. Build our own data skills, phased. Flow skills call ours by name. Descriptions avoid clashing with built-ins.
2. One main flow. The plan sets the question type; later steps load its checks. v0 branches: descriptive and experiment.
3. Cycling back adds a dated plan revision entry, no restart.
4. Upstream: inventory both repos and check licenses first. v0 rebuilds only what the flow needs.
5. One path for connected and copy-paste use: `run-or-hand-over` covers queries and files.
6. Productionisation and monitoring: out of scope until v2+.
7. Connectors: rely on each agent's marketplace. No recipes. Hand-over mode covers gaps and admin blocks.
8. One `DATA-MAP.md` with fixed sections, including Conventions. Format version on line 1, with migrations.
9. Every data map entry has a verified date and source. Retro proposes, the user approves. Flag entries older than 90 days or contradicted by data.
10. User files live in `data-work/` in the user's project, committed and shared by the team. Never in the skills repo.
11. One folder per analysis: `analysis.md`, `scripts/` (called `queries/` before v0.6), `outputs/`. No raw chat transcripts.
12. Assumptions: a table with alternatives required for high-impact rows.
13. `outputs/` git policy chosen at setup, default excluded. Aggregates by default; ask before saving row-level data.
14. Chat apps are first-class: skills install by upload in claude.ai and ChatGPT. `DATA-MAP.md` lives in the chat app's Project files at `data-work/DATA-MAP.md`.
15. Depth (quick, standard, deep) set by `/grill-the-ask`.
16. `shaping-data`: one skill, a tool-agnostic core (analysis table spec) plus one file per tool. All five tools in v0.
17. Style: sqlstyle.guide and PEP 8 by default; team overrides in Conventions; dialect per source in `DATA-MAP.md`.
18. v0 is 15 skills. Router and other off-flow skills in v1.
19. Testing: 3 eval cases per flow skill (2 flawed, 1 clean), run by hand in 4 agents, plus 3 real asks on public data.
20. Names: repo `caltunay/data-skills`; commands `/setup-data-work`, `/grill-the-ask`, `/plan-analysis`, `/run-analysis`, `/review-analysis`, `/retro-analysis`. "datafolx" is reserved for another product.
21. Never call a connector or data tool before the user names the source. Never build options from visible connectors.
22. Never fill in company, product, table or source names the user has not said in this conversation.
23. Setup asks first how to set up the map: connect, describe, paste a schema, or a mix.
24. Every flow step checks for `DATA-MAP.md` and `analysis.md`, says what it found, and offers setup if there is no map. Outside the flow, no map means silence.
25. Chat app is defined by situation (no user project folder), not by file access. Each flow step hands back its files at full paths and says what happened to each.
26. Standard and deep depth always show the full 7-column assumptions table.
27. `/run-analysis` is goal-driven: it states its goal and keeps going until the success checks pass, stopping only for pastes or answers.
28. Readout: `/run-analysis` drafts `readout.md`; `/review-analysis` checks it word by word and marks it final. One layout, wording adapted to the audience set in grilling.
29. Progress line in `analysis.md` Meta; every new session resumes from it.
30. `question-types` covers all six types: one skill, a selector in `SKILL.md`, one file per type with method cards. Full cards for common methods, short cards plus a specialist-review flag for advanced ones. In v0.1, with method-choice evals.
31. One neutral example domain: an invented online shop and subscription app. A private gitignored `.blocklist` is checked by `scripts/self-check`.
32. `grilling` fires on data asks only. Descriptions are tuned so generic data asks do not trigger ours over built-in data skills.

---

## 20. v0.2 experimental

Built on branch `v0.2`. Every new skill here is **experimental** until it has passed its evals. All section 3 hard rules apply.

Rules for every new skill:
- Frontmatter is `name` and `description` only.
- User-invoked descriptions say "Use only when the user runs /<name> or explicitly asks to ...".
- Flow-style skills (they read or write files in `data-work/`) open with the 4-step start from section 4 and end with the chat-app handoff from section 5.
- Each new user-invoked skill has 3 eval cases (2 flawed, 1 clean) and a rubric.

### 20.1 `/storytell` (user-invoked, off-flow, and a discipline from v0.6)

**v0.6 role change.** `/storytell` is now also a discipline. `/run-analysis` applies it to draft the readout as a story (section 7.6). `/review-analysis` applies it to check the story and fix it before marking the readout final. Its description covers both uses: applied inside run and review, and run directly when the user asks for an audience version. Audience versions (exec email, chat message) are offered at the end of the review, not as a separate required step. The skill name stays `storytell`.

- Input: the final `readout.md` and `analysis.md`. If the readout is not final, it says so and suggests `/review-analysis` first.
- Asks the audience (exec, product, data, mixed) and the format (doc, chat message, email).
- Writes `readout-<audience>.md` next to the readout.
- Rules: answer first. Every number keeps its uncertainty. No claim above the ceiling recorded in `analysis.md`. Caveats in plain words. Exec version: no jargon, under 150 words before the appendix.
- Calls: `question-types`, `viz`.

### 20.2 `viz` (model-invoked data skill)

- Applies when a chart is chosen, built or reviewed inside the flow.
- `SKILL.md`: chart choice by question (trend, comparison, distribution, part of whole, relationship, funnel, cohort), and checks: the title states the takeaway; axes labelled with units; bars start at zero; uncertainty shown where it exists; no dual axes; colour-blind safe; no 3D; small multiples over cluttered legends; same scale when comparing.
- Tool files: `python.md` (matplotlib, plotly), `excel.md`, `tableau.md`, `powerbi.md`, and `dashboard.md` (see 20.8). Excel, Tableau and Power BI run in hand-over mode.
- Called by `/run-analysis` (charts in `outputs/`), `/review-analysis` (chart check) and `/storytell`.

### 20.3 `/improve-code` (user-invoked, off-flow)

- Input: SQL or Python, pasted or as a file path.
- Order: understand intent (ask if unclear), then correctness (grain, join fan-out, filters, nulls, time zones, dedup), then style (sqlstyle.guide or PEP 8; team Conventions win), then performance (dialect-aware: partition filters, needed columns only, avoid repeated scans).
- Surgical: change only what is needed. Show a diff. One line per change saying why.
- Prove equivalence where behaviour should not change: before and after row counts and totals, as check queries through `run-or-hand-over`. If behaviour changes on purpose (a bug fix), say so and show the difference.
- Calls: `shaping-data`, `validation-ladder`, `run-or-hand-over`, `data-map`.

**v0.6 additions to `/improve-code`.** Verify by running when possible: if the agent can run code and reach the data, it runs the old and the new version itself and shows the same result, without stopping to ask first. Prefer checks that make a mismatch visible (for example coverage per side of a join) over filters that hide it. Keep reusable code reusable: no fixed dates, windows or one-off values in shared queries. Use what the map or an analysis already knows (nulls, ties, grain). Close the loop: when a check changes what is known about shared code (untested, tested on a translation, failed), offer to record it where the team keeps that code. Stay in scope: report on the code only, no findings and no claim above the ceiling. Offer scripts from analyses as candidates for Key queries, not only the map's key queries.

### 20.4 `/ask-data-skills` (user-invoked router)

- Asks what the user is trying to do: one round, at most 3 questions.
- Recommends one command, with one line why, and the next one after it.
- Knows the full catalogue. Does not do the work itself.
- **Routing guide (v0.4).** The same table sits in the README and in this skill. Self-check tests both.

| The ask looks like | Use |
|---|---|
| A project: several questions, unknowns, weeks of work | `/wayfinder-data` |
| A design with no data needed yet (experiment, measurement) | `/wayfinder-data` (fast path) |
| One question with a decision attached | `/grill-the-ask` and the flow |
| Not sure | `/ask-data-skills` |

`/grill-the-ask` sends project-sized asks and design asks to `/wayfinder-data` with one line why.

### 20.5 `/wayfinder-data` (user-invoked, off-flow)

- For big, vague work (for example "build a metrics framework for the subscription app").
- Writes `data-work/wayfinder/<slug>.md`: a list of decision items, each with options, a recommended default, status (open, decided), dependencies, and who decides.
- Resolves items one at a time using `grilling`. Never resolves an item silently.
- When the map is done, lists the analyses to run, each as a ready `/grill-the-ask` prompt.
- **Design items (v0.4).** Also handles asks that need a design, not data: "design an A/B test", "define how we measure X". The output is a spec file, from templates in the skill folder and in `templates/`:
  - `experiment-spec.md`: hypothesis, unit of randomisation, feature gate or assignment, primary metric, guardrails, MDE, power, runtime, seasonality, SRM check plan, decision rule.
  - `metric-spec.md`: definition, formula, grain, population, data source or what must be collected, candidate proxies and how to check they track the true metric, a benchmark or target and where it comes from, owner.
  - Uses the `experiment` card, `stats-tests` and `metric-design`. Never invents a number: baselines, targets and benchmarks come from the user or the data map, or stay "to confirm".
  - **Fast path:** when the whole ask is one design item, it skips the decision map and goes straight to that spec.
  - `/grill-the-ask` sends design asks and project-sized asks to `/wayfinder-data` with one line why.
  - **Specs live in their own analysis folder (v0.5).** `data-work/analyses/<YYYY-MM-DD>-<slug>/experiment-spec.md` or `metric-spec.md`, never a bare `experiment-spec.md`.
  - **Ends with the go-ahead question (v0.5)**, in the fixed form: A) the next step (recommended), B) Change something, C) Add an item, a check or a question. After a spec the next step is sign-off and the open items. The readout analysis comes after the test ends (v0.6).
  - **Designing a test (v0.6, v0.8: see 26).** Business limits first: before any sizing, ask how long the test can run, what the change is expected to gain, what it costs to be wrong and whether it is easy to reverse. Never invent a constraint. Size for the user's limits and say plainly what that can and cannot detect. Derive the margin or minimum effect from the trade-off (expected gain against the loss that would cancel it), not from what fits the timeline. A reversible change can justify a looser bar: say why. State the sizing assumptions and flag when the data breaks them. When an A/B test is too weak, offer other designs in the first round of options through the causal selector and method cards (before and after, time series, difference-in-differences, synthetic control, matched cohorts, a reversible switch with a guardrail alert, no test), each with pros, cons, data needed, the check that would break it and its claim ceiling. The spec becomes an evaluation spec when the chosen design is not an experiment. Check options against the map before offering them (unit counts, missing fields, known breaks in a comparison series). Raise a goal conflict when the choice is made. Do not ask about choices a tool or another owner makes: record them as "to confirm with <owner>". When only one option is sound, write it as a requirement. For overlapping tests, explain whether independent splits keep the comparison fair and what interaction risk remains, and offer a later start date. Name likely owners for open items.

### 20.6 `/handoff` (removed in v0.6)

The skill is removed. The "Where it stands" block at the top of `analysis.md` (section 7.3) replaces it: status, answer so far, open risks, next step and how to resume, updated by every step.

### 20.7 Predictive cards upgrade

- `question-types/predictive.md`: gradient boosting and calibration become full cards. New full card: classification metrics (precision, recall, ROC-AUC, PR-AUC, choosing a threshold by cost). The leakage card covers target leakage, time leakage and split by time. Feature importance is not causal.
- 2 more method-choice eval cases, for predictive questions.

### 20.8 Rest of the upstream inventory

- Every "v1 backlog" item in `docs/upstream-map.md` is absorbed into an existing skill, built, or dropped with a reason. At most 4 new skills.
- Built: `metric-design` (model-invoked data skill): define a metric or KPI with its formula, grain, owner, guardrails and a trusted number.
- Absorbed: dashboards into `viz` (`dashboard.md`); charts into `viz`; reports and KPI readouts into `/storytell`; metric diagnostics into the exploratory method cards; routing into `/ask-data-skills`.
- The Anthropic `data` plugin is Apache-2.0: reuse with attribution in `NOTICE`. The OpenAI `data-analytics` plugin is proprietary: ideas only, no text.

### 20.9 Plugin manifests

- Claude Code: `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`.
- Codex: `.codex-plugin/plugin.json` and `.agents/plugins/marketplace.json`.
- `docs/install.md` gives the install line for each.

### 20.10 Worked examples

- `examples/signup-drop/`: "Why did sign-ups drop in March?" for the invented subscription app. Descriptive, then exploratory, with the ceiling stated.
- `examples/pricing-page-test/`: an A/B test on the shop's pricing page, with an SRM check, power, and a clean readout.
- Each has invented data as small CSVs from a seeded script (`generate_data.py`), `DATA-MAP.md`, `analysis.md`, `readout.md` and `scripts/`. Produced by following the skills in order, with the queries really run.

### 20.11 GitHub Actions

- `self-check.yml`: runs `scripts/self-check` on every pull request and push. If the repository secret `DATA_SKILLS_BLOCKLIST` exists, the job writes it to `.blocklist` first and never prints it.
- `release.yml`: when a release is published, runs `scripts/package-zips` and uploads every ZIP as a release asset.

### 20.12 Eval runner

- `evals/runner/run.py`: Python standard library, plus the official Anthropic and OpenAI SDKs as optional imports.
- Builds context from the skill's `SKILL.md` plus the files of the disciplines it calls. Sends the case input. Multi-turn cases use a "Simulated answers" section.
- A judge prompt grades against the rubric: pass, partial or fail, with reasons. Writes `evals/results/<date>-<provider>-<model>.md`.
- Keys from environment variables only. Never logged or stored. `--dry-run` prints what it would send and an estimated cost, with no API call. A real run prints the estimate and asks for confirmation.
- It approximates skill loading and does not test triggering. Manual triggering tests are still needed.

### 20.13 Contributor docs

- `CONTRIBUTING.md`: how to add a skill or a method card, the neutral domain rule, the hard rules, running the self-check and evals, release steps.
- `.github/ISSUE_TEMPLATE/`: skill bug, method card request, new skill proposal.
- `.github/pull_request_template.md`: checklist.

### 20.14 Catalogue after v0.2

22 skills: the 15 from v0, plus user-invoked `storytell`, `improve-code`, `ask-data-skills`, `wayfinder-data`, `handoff`, and model-invoked `viz`, `metric-design`. From v0.6 the catalogue was 21 skills: `handoff` is removed (section 20.6). From v0.7 it is 22 skills: user-invoked `tracking-plan` is added (section 25).

---

## 21. v0.3 fix pass

Found by a full manual run of the flow in claude.ai on the `examples/signup-drop` data. Built on branch `v0.2`. All section 3 hard rules apply. Decisions 47 to 64.

| Area | Change | Where in this spec |
|---|---|---|
| Validation | Data-check floor at every depth (quick in compact form); rungs 2 to 4 test the data against an independent path; the review recomputes headline numbers | 2, 4 (depth), 11, 12 |
| Running and files | Two questions: can I run things here (always try first; a code tool with attached files counts) and where do files persist (create and offer a download; print only if that fails); no manual file edits; compact method cards for chats without file access | 5 |
| Every flow step | Fixed go-ahead question at the end, at every depth; every question has a real recommended default | 4 |
| Grill and plan | Seasonality in period comparisons; only real assumptions in the table, claim rules in the ceiling, impact rated by size; reconcile names raw or cleaned count; one Plan revisions row per correction; requester and date never blank | 4, 6.1, 7.3, 7.5 |
| Readout and review | At most 5 key numbers plus an Appendix; Method claims only what ran; "was" and "now" pairs; cheapest way to answer each open leadership question | 7.6, 12 |
| Setup and retro | No git advice in chat apps; joins start `unverified`; one option per SQL dialect; Conventions hold style only; true reasons only | 7.2, 7.7, 8, 6.1 |
| Fresh review, visuals, callouts | Files-only review, fresh context recommended; Scripts section in `analysis.md`; at most 3 charts with one annotation; portable callouts and a bold status label | 7.3, 7.6, 12 |
| Evals | Rubric rows for the changes, four new cases, and a reference run summary | 15 |
| Self-check | Checks 25 to 28: go-ahead question, floor checks, compact cards, template format | `docs/self-check.md` |

App-specific readout exports (Confluence, Notion) moved to a later release. Plugin version: `0.3.0` at the end of v0.3.

---

## 22. v0.4 fix pass and core features

Built from the v0.3 live run in claude.ai (all steps passed) and a design round on routing, design asks and chat-first use. Branch `v0.4`. All section 3 hard rules apply. Decisions 65 to 83. Plugin version: `0.4.0`.

| Area | Change | Where in this spec |
|---|---|---|
| Readout | `readout.md` stays the source; `readout.docx` is built from it with the charts embedded; the review rebuilds it. No code tool: `.md` plus chart code | 7.1, 7.6 |
| Grill | Never analyses: with files it notes columns, possible duplicates, date range only. No early finding in options or the claim line | 6.1 |
| Decisions log | Decisions section in `analysis.md`: every question and answer word for word; answers echoed back after each round | 7.3 |
| Setup choice | A or B recorded in Meta and never re-offered. `/retro-analysis` never offers setup | 4, 6.1, 7.3 |
| Retro map layout | One entry per source; grain under Tables; the template's table layout | 7.2, 6.1 |
| Hypothesis tree | `/plan-analysis` writes H1, H1.1, ... with support and refute conditions before the method options; statuses in `analysis.md`; run updates, review checks. At most 3 levels and about 12 nodes. Quick: a flat list of up to 3 | 4, 7.3, 7.9 |
| Stuck rule | A conflicting or senseless answer is named plainly and the skill asks one question at a time | 7.9, `grilling` |
| Strategy context | Setup asks for goals; map section Goals; the grill links the ask to a goal and records it in Meta | 7.2, 8 |
| Funnels and key queries | Map sections Funnels and Key queries; setup asks; retro proposes additions | 7.2, 8 |
| Readout skeleton | Optional at standard and deep, placeholders only, `Status: SKELETON`, replaced by the run | 7.6, 7.9 |
| Where files live | Setup asks how work is organised; skills look for `data-work/` in the current folder, then upward; the nearest map wins and is named | 7.1, 8 |
| Design items | `/wayfinder-data` writes `experiment-spec.md` or `metric-spec.md`; fast path for a single design; the grill sends design asks there | 20.5 |
| Routing | A routing guide in the README and in `/ask-data-skills` | 20.4 |
| Chat-first storage | Project per team or area, one chat per analysis; the instructions block; stable names and `updated:` lines; whole files replace old ones; optional document tool | 7.8, 8 |
| Surface guide | `docs/where-to-run.md`; carry the map over to a new project on the same data; ask for an existing map first | 7.8 |
| Evals | Rubric rows for items 2, 3, 6, 7, 10, 15 and the new features; seven new cases | 15 |
| Self-check | Checks 29 to 34: Decisions and Hypotheses, map sections, `updated:` lines, spec templates, routing guide, v0.4 rules | `docs/self-check.md` |

---

## 23. v0.5 fix pass

Built from a full live run of v0.4 in claude.ai (setup extending a map, two analyses through the whole flow, and a design ask). The flow worked well. These fixes target chat-app use, file handling and a few logic gaps. Branch `v0.5`, from `main` after PR #3. All section 3 hard rules apply. Decisions 84 to 96. Plugin version: `0.5.0`.

| Area | Change | Where in this spec |
|---|---|---|
| Files and folders | One layout under `data-work/` everywhere, always full paths, never a bare file name; three save forms and never a claimed save that did not happen; stale copies named; chart links use the chart's real path | 5, 7.1, 7.6, 7.8 |
| Several analyses | Match an analysis to the ask by folder or slug; the grill asks "Continue `<folder>`, or start a new analysis?" and never resumes silently; a resumed file has stale lines refreshed as was and now pairs | 4 |
| Map and setup | Earlier work but no map: recommend "Yes, attach it"; key queries as SQL; tidy a messy map when extending it; Ways of working section; the Project instructions block in fixed words | 7.2, 7.8, 8 |
| Questions | Clickable cards in every asking skill; each option says what it means; show the tree, table or draft first; no hedged defaults anywhere; flag options that need missing data | 4 |
| Hypotheses | Judge each node against its own conditions; robustness children are supported when the result held; the review checks and fixes statuses | 7.9, 12 |
| Wayfinder | Ends with the go-ahead question; specs saved in their own analysis folder | 20.5 |
| Chat-user guide | README section "Using data-skills in a chat app"; setup ends with the same steps in 3 to 5 lines | 7.10, 8 |
| Evals | Rubric lines for the new rules, five new cases, `evals/reference/v0.4-live-run.md` | 15 |
| Self-check | Checks 35 to 39: save forms and no old names, the wayfinder end, the status rule, the chat-app section and the instructions block, question cards and continue-or-new | `docs/self-check.md` |

Not tested: a live run of v0.5 in claude.ai (done later: see section 24). The eval runner was run in dry-run mode only (61 cases).

---

## 24. v0.6 fix pass

Built from a full live run of v0.5 in claude.ai (setup, one analysis through grill, plan, run, review in the same chat and then in a new chat, and retro, then `/improve-code`, `/storytell` and a design ask through `/wayfinder-data`). The flow works. The numbers, checks and honesty are strong. These fixes target file handling in chat apps, the readout as a story, design asks that face business limits, and a few skill gaps. Branch `v0.6`, from `v0.5` because PR #4 was open and unmerged. All section 3 hard rules apply. Decisions 97 to 112. Plugin version: `0.6.0`.

Rule for every item: skill text states principles and directions that work for any data, team and ask. No column name, number, date or case from the live run appears in a skill. Concrete cases live only in the evals and in `evals/reference/v0.5-live-run.md`.

| Area | Change | Where in this spec |
|---|---|---|
| Files and folders | Every script behind a number, a check or a chart is its own file in `scripts/`, takes the data folder as an argument, writes into the analysis folder, never a temp path. `analysis.md` lists them and stays short. A "Where it stands" block at the top replaces `handoff`. Charts are SVG in chat apps that cannot write binary files. Never ask the user to move a file into a Project folder ("Download `<file>`"). Stale lists use full paths and one rule. A step never leaves its own stale copy. "Files changed" appears only after a step that could change files | 4, 5, 7.1, 7.3, 7.6, 7.8 |
| Readout and storytelling | The readout is a story: TL;DR, takeaway headers, callouts only where needed, caveats, method, appendix. The caps stay (5 numbers, 3 charts, 3 callouts). The decision insight is in the story. Chart choice per claim. Plain words. `storytell` becomes a discipline used by run and review. Opt-in slide pack at the end of the review | 7.6, 12, 20.1 |
| Setup, grill and map | Answered Ways of working items are recorded, never saved as gap. Setup names stale files by full path. One source form (`analyses/<YYYY-MM-DD>-<slug>`). Goal link defaults to the goal whose metric matches the ask. The deadline folds into depth. New map section 13, Open gaps | 4, 6.1, 7.2, 8 |
| Review and retro | Same-chat review asks first. The review runs scripts from the data folder. Card counters show position out of the full total. Retro never upgrades a repeat run to a trusted number, updates Ways of working and records open gaps as entries | 4, 6.1, 12 |
| `/improve-code` | Verify by running when possible, surface problems, keep reusable code reusable, use known facts, close the loop, stay in scope, offer analysis scripts as candidates. The claim ceiling applies in every skill | 2, 20.3 |
| Design asks | Business limits first, show what the limits buy, other designs offered in the first round, never invent a constraint, state sizing assumptions, check options against the map, raise goal conflicts at the choice, no asking about choices others make, one sound option as a requirement, overlapping tests explained, owners named, next step is sign-off | 20.5 |
| Skill set | `handoff` removed. `storytell` changes role | 6.4, 20.1, 20.6, 20.14 |
| Evals | Rubric lines for items 1, 3, 4, 8, 9, 12, 13, 19, 20, 22, 24, 26, 29, 31, 33 and 36, seven new cases, `evals/reference/v0.5-live-run.md` | 15 |
| Self-check | Checks 40 to 46: scripts and files, no `handoff`, story readout and `storytell` use, slide pack offer, no temp paths, business limits step, the v0.6 skill rules | `docs/self-check.md` |

Not tested: a live run of v0.6 in claude.ai. The eval runner was run in dry-run mode only (65 cases). Building a real `.pptx` was not tried in a chat sandbox: the skills carry a fallback (a markdown slide outline).

---

## 25. v0.7 fix pass

Built from a live run of v0.6 in claude.ai on 2026-12-18 (Sonnet for every step): setup, grill, plan, run, review in a new chat, slide pack, retro, a design ask and a metric spec through `/wayfinder-data`, and `/improve-code`. All 21 skills ran. A `.pptx` slide pack builds in claude.ai as a download (v0.6 Q13 answered): the markdown outline stays only as the fallback when no document tool exists.

Rule for every item: skill text stays general and directional. Concrete cases live only in the evals and in `evals/reference/v0.6-live-run.md`. An example inside a skill is invented in the neutral domain (online shop and subscription app).

### 25.1 What changed, by area

| Area | Change | Where in this spec |
|---|---|---|
| A. Questions and cards | No letters or numbers in card option labels (the card orders them). In text, A, B, C in the order shown, recommended first. The go-ahead question keeps its fixed A, B, C form. A card's own counter is left alone and questions are numbered across rounds in Decisions. Options never assert a claim the analysis must test. A number a question depends on is shown in the reply text before the card. A request is answered in text, then the question is re-asked. A default is checked against every logged answer and needs a true reason. A recorded rule, threshold or definition is used word for word. A bar keeps its unit. A phrase with two readings is stated with the reading used and the other shown. Depth is a card. An ambiguous free-text answer gets one follow-up | 4 |
| B. Setup and the map | "Just fill the gaps" is the first setup mode when a map exists. One `source:` form (`setup` or the dated analysis folder), normalised as was/now. `verified:` changes only when something was checked. Access mode is asked when it is a gap and not obvious. `updated:` uses the real time or a date only, and is bumped on every edit. Map section 13 Open gaps (gap, unknown, who can answer, verified, source) and section 14 Events. Environment limits go under Ways of working | 7.3 |
| C. Grill and plan | The causal selector runs before the type is set: a fitting design gives a causal-attempt type with a fallback ceiling. Method facts: interrupted time series needs a pre-period trend, a prior year handles seasonality only, difference-in-differences with a comparison series is an option. Looks are counted in advance ("about N looks"). A placebo outcome is searched for first. "How to resume" in a Project says the files are there. The analysis appendix is named "Scripts". Choices other owners make are "to confirm with <owner>" | 10, 12 |
| D. Run and readout | The ceiling is checked against every readout sentence and Findings line before saving. Interval wording is "95% interval X to Y" or "likely between X and Y". Skeleton headers are neutral. Callouts are Answer, Caveat, Ask. The cap of 5 headline numbers is counted. A check that cannot be met is "not met". Evidence on file is used before "unknown" | 7.4, 12 |
| E. Review | Was/now pairs recorded in `analysis.md`. Scripts run as files from the data folder (read-only ones are "not checked"). The recompute script is saved as `scripts/review-recompute.*`. The claims check covers the readout, Findings and "Where it stands". Every binary is rebuilt after edits. The slide pack is checked against its rules. The review says which analysis it picked and why. "How to resume" and "Next step" stay true | 12 |
| F. Fresh-context review | `/run-analysis` ends with one paste-ready block (the command and the slug) and the line "Open a new chat in this Project and paste this. A fresh chat reads only the files, so it is not biased by this one." The same-chat card stays in review. A coding agent that can start a subagent with fresh context runs the review there by default, passing only the files, with the card as the fallback | 4, 12 |
| G. Retro | Labels are true for the run ("repeat run" only when the number ran more than once outside the analysis, else "one run plus review recompute, no outside check"). Source paths are normalised for every entry touched. Environment limits and check results are proposed as entries | 7.3 |
| H. Design asks | Open gaps are read before recommending. Sizing is shown in text first. Power shows both sides. When nothing decides well, the first round holds a longer runtime, a reversible switch with a guardrail, and no test. Like-for-like comparisons. Overlaps get independence and interaction risk, and a later start. Contaminated windows are a named risk. Self-added checks are flagged | 20.5 |
| I. `/improve-code` | A real diff, or old and new side by side. `[choice]` for a judgement. Standalone improved queries live in `data-work/scripts/`, and their route into Key queries is `/retro-analysis` | 20.3 |
| J. Chat apps and files | Never suggest moving files into Project folders. Offer to copy older analyses into the layout, or say nothing. Stale copies read "`<full path>` is older than `<full path>` (updated X vs Y)" | 5 |
| K. `/tracking-plan` | New user-invoked skill, see 25.2 | 25.2 |
| L. Evals | Cases and rubric rows for every behaviour change, `evals/tracking-plan/`, and `evals/reference/v0.6-live-run.md` | 15 |
| M. Self-check | Check 47: no lettered options in quoted questions (outside the go-ahead block), no "Review pack", map sections 13 and 14, the user-invoked `tracking-plan`, the review hand-over, the setup mode. Check 11 requires 22 skills | `docs/self-check.md` |

### 25.2 `/tracking-plan` (user-invoked)

Description: "Use only when the user runs /tracking-plan or explicitly asks to plan or add analytics tracking". It is not model-invoked and must not fire on its own. It is reached by name from `/wayfinder-data` (after a metric spec whose metric needs events that do not exist) and from `/ask-data-skills` ("add tracking", "what events should we log").

- **Start from decisions and metrics,** never from events. It reuses `metric-design` and maps Goals and Funnels. Each event says which metric it feeds. An event that feeds none is cut.
- **Event spec** per event: name, trigger (what the user did, where), properties with types, required or optional, metric fed, example payload. The naming convention is asked once and stored in the map under Conventions.
- **Identity:** anonymous id to user id, when the join happens, and what breaks without it.
- **Where it fires:** server or client side, with the reason.
- **No personal data in properties.** Ids only, and the plan says what not to send.
- **Implement or hand over** (`run-or-hand-over`). A coding agent with the repo detects the analytics library, adds the calls and shows the diff. Otherwise it writes `tracking-plan.md` with the event table, code snippets for the detected or named library, and QA steps. It never names a vendor the user did not name, and offers a vendor import format only when the user names the vendor.
- **Validation after shipping** (`validation-ladder`): one event end to end, one user's day, counts by day against an expected range, reconcile to a trusted number where one exists.
- **Files:** `data-work/tracking/<slug>/tracking-plan.md`, from `tracking-plan.template.md` in the skill folder, which holds an invented online-shop example.
- **Map:** section 14 Events. `/retro-analysis` moves a status to verified only after a validation run.

Not tested: a live run of v0.7 in claude.ai, a coding-agent run of `/tracking-plan` that adds real calls, and an eval-runner run with a model (dry run only).

## 26. v0.8 fix pass

Built from a live run of v0.7 in claude.ai on 2026-12-23 (Sonnet for every step). Verdict: pass. Record: `evals/reference/v0.7-live-run.md`.

Rule for every item: skill text stays general and directional. Concrete cases live only in evals. An example inside a skill is invented in the neutral domain.

This section replaces earlier text where they differ.

### 26.1 Rules that stick (A)

- Every skill that saves a file has a "Before you save" block: at most 8 yes or no lines, directly before the save step. The step is not done until every line is yes, or the reply says which is not and why. Skills: setup, grill, plan, run, review, retro, storytell, wayfinder, improve-code, tracking-plan.
- `run-analysis`, `review-analysis` and `wayfinder-data` have at most 3,500 words in `SKILL.md`. Detail used at one step is in `readout-rules.md`, `readout-review.md` and `designing-a-test.md` in the same skill folder.
- Flow skills restate each discipline in one or two sentences. The full rules live in the discipline skill.
- Read the clock right before writing `updated:`. No clock: the date only.

### 26.2 Questions and cards (B), in `grilling`

- A limit, stop rule or pass bar shows its false alarm and catch rates the first time, in the question or the text above it.
- A table above a batch belongs to the first card or names its question. Several answers allowed when options do not exclude each other.
- An unconfirmed value is not evidence. Defaults use what is on file. "Not sure" is not a default. Baselines carry a warning.
- Do not ask what the data answers. In chat, say "test plan" and "metric definition".

### 26.3 Setup and map (C)

- Access mode tested, sources never rewritten, edits keep evidence, one list of gaps, stale means unused, stale-copy format with root files marked.
- After saving a test plan or metric definition, offer to add what it settled to the map, one approval per row.
- After overwriting a file in a chat app: "Open it from the Project files. Older file cards in this chat show the old version."

### 26.4 Grill and plan (D, E)

- Finished analyses of the same change, metric or period are offered to build on. Tested assumptions carry their results and sources.
- Fixed depth lines. Quick: short answer in the chat, compact checks. Standard: files, full checks, review. Deep: standard plus a second version of the analysis and leadership prep.
- Name the one or two assumptions that would change the answer.
- Pass limits for causal and placebo checks are tested with fake dates on pre-change data before use. If none is fair and useful, the plan says the design cannot support a cause.
- Already-seen results are written beside limits. Every gate has a size. Other events: "owners asked, none" or "not asked". A check that cannot be met is "not met". A looser gate is challenged before anything runs.

### 26.5 Run, review, retro (F, G, H)

- Bridge the analysis number to the dashboard number. The cap of 5 covers title to Caveats. A failed causal check leaves the node `open` and is explained. Every chart is rendered and looked at.
- Review runs scripts, checks caps and charts, and tests limits.
- Retro quotes the figure that proves the claim, never saves a miss as practice, asks one approval per row, and refreshes only fully re-checked rows ("re-checked <analysis>").

### 26.6 Design asks, metrics, tracking (I, J)

- Flags before the first design card. The stop rule uses the main comparison. Overlaps get a way out. Drift sits next to the expected effect. Keep rule and claim rule are both stated.
- Metrics: equal follow-up and reversal time, first readable date, one name per field.
- Tracking: planned events have an empty `verified:`. The go-ahead sends the plan to the role that must check it. Existing records are checked first.

### 26.7 improve-code (K)

The change is always shown. The run ends with the go-ahead question, with open choices repeated. Fixed periods sit in one `params` step.

### 26.8 Examples, evals, finish (L, M, N)

- Both worked examples were re-run from their seeded data and follow these rules.
- Each behaviour change has an eval case or rubric row.
- Self-check covers the v0.8 rules. Plugin version 0.8.0. The skill count stays 22.

### 26.9 Fixes from the first full v0.8 run

- Plan and wayfinder may run one kind of query: testing a limit or sizing a design, on data from before the change or test.
- A fake date limit is set on the earlier part of the period before the change and checked on the later part. Too few days to split: "not met".
- "Before you save" is checked against the saved file. A limit with no false-fail rate is "untested", never a pass.
- An old map row confirmed by word only keeps `verified:` and gets "confirmed by <role> YYYY-MM-DD" beside the source.
- Example `analysis.md` files list scripts without code and have a Folder line. Self-check tests both.
- Chat messages are about 200 words, code excluded. Full tables live in the files. Failed, unmet or untested checks, caveats that change the answer, open questions and plan changes always stay in the chat. This replaces older text that printed full tables or echoed every answer in chat.
- Plan, run and review name every unmet or untested check above the go-ahead question. The 200 words may be passed for this. Since v0.8.1 the full list shows once per chat, then only changes (section 27).
- The fake date check needs eight weeks before the change. The chat quotes the worst false-fail rate over every window length tried.
- One treated unit: synthetic control if several similar untreated units and a long pre-period exist, otherwise difference-in-differences for the size of the gap only.
- Setup asks for the file hand-back before it saves.

Not tested: a live run of v0.8 in claude.ai, `/tracking-plan` in a real product repo (one run on a toy app passed), and an eval run with a model (dry run only).

## 27. v0.8.1 fix pass

From a full run of v0.8 on the pricing page test with separate agents (skill runner, analyst, reviewer), and the maintainer's answers.

- **Slides removed.** The Word readout stays. Slides are on the backlog (section 6.4).
- **Reply length.** About 200 words is a guide, and up to about 300 is fine when a failed check, a caveat or an open question needs it. The rule is also in the Project instructions block. In a coding agent, setup offers to add the block to `CLAUDE.md` or `AGENTS.md`: it asks first and only adds.
- **Checks list once.** The full "Checks not met or not tested" list shows once per chat, then only what changed.
- **Agreed up front.** Grill asks what was agreed before anyone saw results (decision rule, metric, window, population, exclusions, what must not get worse) and writes it word for word in `analysis.md`, with who and when. The rest is marked `assumed`. Plan, run and review keep to the list. A changed item keeps its old row, and the readout says it changed and when.
- **Decision rule.** Go or no-go asks start with "was a rule agreed before anyone saw results?". A size worth having is not a pass mark on the measured number. The proposed default has three verdicts: clear yes, clear no, not settled. "Not settled" has an action agreed before the result, and is never worded as a "no". The rule does not change after the result.
- **Setup** always asks two rounds: rules, traps and terms; then conventions, how you work and file hand-back.
- **Method words** are fine in the chat. The readout keeps them out above Method, unless the audience is data.
- **Ask before marking missing.** What the user could know is asked first, and is "not asked" until then. **No range edge as a result:** the best estimate always comes with its range. Both come from a second full run on v0.8.1.
