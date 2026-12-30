format: v1
updated: YYYY-MM-DD HH:MM

# Analysis: <title>

## Where it stands

Five lines. Every step updates them. A fresh chat or a colleague can pick up from here.

- Status: <grilling | planned | running | reviewed | retro done>
- Answer so far: <one line, at or below the claim ceiling, or "none yet">
- Open risks: <high-impact assumptions still open, failed or weak checks>
- Next step: <the next command, or what the step waits for>
- How to resume: <where to open: the analysis folder, the command to run. In a chat-app Project the files are already there, so say so; ask to attach files only outside a Project>

## 1. Meta

- Title:
- Requester: <person or role the user named; never blank>
- Audience: exec | product | data | mixed
- Date: <YYYY-MM-DD; never blank>
- Depth: quick | standard | deep
- Question type: descriptive | exploratory | inferential | predictive | causal | mechanistic
- Claim ceiling: <one line: the strongest wording allowed, and claim rules such as "X is a lead, not a cause">
- Status: grilling | planned | running | reviewed | retro done
- Progress: <step, where it stopped, what it waits for. Example: run step 3 of 7, waiting for Q3.1 paste>
- Setup choice: setup first (ran `/setup-data-work`) | inline (`/retro-analysis` builds the map) | map found. Never offer setup again once this is set.
- Goal link: <the goal in the data map's Goals section this ask serves, or "none">
- Folder: data-work/analyses/<YYYY-MM-DD>-<slug>/
- Files: downloads | Project files | <the document tool the user named>

## 2. Ask

- Original ask (verbatim):
- Clarified question:
- Decision it feeds:
- Metric, population, time window:
- Constraints:
- Deadline:

### Agreed up front

What was agreed before anyone saw results, word for word: decision rule, metric, window, population, exclusions, what must not get worse. Every step keeps to it. A changed item keeps its old row.

| item | what was agreed (word for word) | who, when, where written | status (agreed, assumed, or changed YYYY-MM-DD before or after results) |
|---|---|---|---|

## 3. Assumptions

| id | assumption | why unavoidable | likely alternatives (1-3) | impact if wrong | how to check | status |
|---|---|---|---|---|---|---|
| A1 | | | | | | open |

Status: open, confirmed or rejected. Alternatives are required for high-impact rows only. Always keep all 7 columns.

## 4. Plan

### Options considered

| option | method | trade-offs | verdict |
|---|---|---|---|

### Chosen plan

### Success checks

Copy every "Checks that must pass" item of the method card here, word for word. The reconcile check says which count must match the trusted number (raw or cleaned) and why.

-

### Plan revisions

Every spec correction found in any step is a dated row (for example, "6 channels expected, 5 found"). Notes about changes go in rows, never under a "(none)" line.

| date | what changed | why |
|---|---|---|

## 5. Analysis table spec

- Grain (one row means):
- Keys:
- Measures:
- Dimensions:
- Time column and window:
- Filters and exclusions (from the data map):
- Tidy (long) or wide, and why:
- Context columns needed to interpret results:
- Expected row count or range:

## 6. Results

### Ladder log

Data-check floor first (every depth), then the rungs. Rungs 2 to 4 compare against an independent path (raw rows or a separate query).

| check | expected | actual | pass or fail |
|---|---|---|---|
| F1 table audit (rows, duplicate keys, nulls, date range, category labels) | | | |
| F2 one real entity across tables | | | |
| F3 one day, all entities | | | |
| F4 daily series (gaps, spikes, zero days) | | | |
| F5 join checks (row counts, match rate, fan-out) | | | |
| F6 category totals sum to overall | | | |
| F7 assumption checks | | | |
| 1 one entity | | | |
| 2 one entity-day | | | |
| 3 many entities | | | |
| 4 aggregates | | | |
| 5 reconcile (F8): raw or cleaned count, and why | | | |

### Method checks

Method card used: <name>. Each item under "Checks that must pass": pass or fail.

| check | pass or fail | note |
|---|---|---|

### Findings

Each finding: direction, magnitude, uncertainty, claim ceiling applied. Aggregates only unless the user approved saving row-level data.

## 7. Review

- Verdict: ready | ready with caveats | needs rework
- Technical issues:
- Business issues:
- Leadership questions, with answers:
- Independent recompute: each headline number, the route used, the value, and the gap.
- Readout: every sentence changed, as a "was" and "now" pair, and why. Readout status: DRAFT | FINAL

## 8. Retro

| proposed data map change | accepted (yes or no) |
|---|---|

## 9. Decisions

Every question asked and the user's answer, word for word, per round. After each round, echo the answers back exactly before moving on. Never paraphrase an answer: "this week" is not "later".

### Round 1 (<YYYY-MM-DD>)

| # | question | user's answer (verbatim) |
|---|---|---|
| 1 | | |

## 10. Hypotheses

Written by `/plan-analysis` at standard and deep depth, before the method options. At most 3 levels and about 12 nodes. Children are numbered H1.1, H1.2, then H1.2.1. `/run-analysis` updates the status. `/review-analysis` checks every status against its conditions.

| id | hypothesis | would support it | would refute it | leads to | status |
|---|---|---|---|---|---|
| H1 | | | | H1.1, H1.2 | open |

Status: `open`, `supported`, `refuted` or `parked`. A node is `supported` or `refuted` only with a result in section 6 that shows it. Judge each node against its own "would support it" and "would refute it" conditions, never against the parent's direction. A child that tests robustness ("the result holds in each month") is `supported` when the result held, whatever the result was. Write child nodes in terms that do not depend on the parent's direction. Quick depth: a flat list of up to 3 hypotheses, no file.

## 11. Scripts

Every script that produces a headline number, a check or a chart is its own file in `scripts/` in this folder. The code is not copied here. Each script takes the data folder as an argument and writes its outputs into this folder.

| script | produces | how to run | data source (table or file, filters, period) |
|---|---|---|---|
| scripts/q1-1-one-entity.sql | | | |
