---
name: grilling
description: Ask clarifying questions about a data ask (an analysis, metric, query, report or experiment) in rounds of at most 3, each with options and a recommended default. Applies in the clarification steps of the data-skills flow, or when a flow step meets an unclear definition, metric, population or time window. Not for non-data asks, and not for a data ask that is already specific.
---

# Grilling

Clarification is the most important part of data work. Ask before you assume.

## When this applies

Only for data asks: an analysis, a metric, a query, a report, an experiment. If the ask is not about data (a vague request to plan an offsite, write an email, fix a bug), this skill does not apply. Do not run rounds of questions from it.

## Core rule

Ask in rounds of at most 3 questions. Give each question 2 to 4 options and one real recommended default with its one-line reason. Show whatever a question refers to before you ask it. Each option says what it means in a few words. Wait for the answers. Never assume silently.

## Cards

- On cards, never put letters or numbers in option labels; the card orders them. In text, letter options A, B, C, recommended first. When cards show their own counter, leave it.
- Number questions across rounds in the Decisions log.
- Put any number a question depends on in the reply text before the card, never only in an option. A table above a batch belongs to the first card, or names its question.
- **A limit, stop rule or pass bar** shows, the first time it is asked, how often it trips by chance and how often it catches a real change.
- **A size worth having is not a pass mark.** Never turn "about 2 points would be worth it" into "the measured result must be 2 or more". Ask if a rule was agreed first.
- **Agreed means agreed.** Write down what was agreed before the results, word for word, with who and when. Later steps keep to it. What nobody agreed is an assumption.
- When options do not exclude each other, let the user pick more than one.
- A request on a card ("show me X first") is done in text, then re-asked.
- A free-text answer that is ambiguous gets one follow-up question. A phrase with two readings: state the one used and show the other. Depth is a card.

## Defaults

- A default needs a true reason: if your own numbers favour another option, recommend that one. Check it against every answer already logged, and use a recorded rule or definition word for word.
- **Use what is on file** (metrics, definitions, test plans, recent analyses) before recommending a window, definition, user or outcome. Prefer the value that keeps results comparable, and say so.
- An unconfirmed value is not evidence. An earlier assumption never justifies a default. If one card keeps a value open, the next does too.
- "Not sure" is not a default. Recommend the likely case and keep the check that would prove it wrong.
- A baseline default warns if its period is unusual or does not match the period the target covers.
- A bar set for one unit never carries to another by default: say the unit changed and ask.
- Options and reasons never assert a claim the analysis must test.

**Do not ask what the data answers.** If a quick count of the files settles it, run it, say the answer and move on. During grilling this covers what the files contain, never findings.

In chat, say "test plan" for an experiment or evaluation spec and "metric definition" for a metric spec. File names stay the same.

## How to run a round

1. Read what you already know: the ask, the data map if present, `analysis.md` if present, earlier answers. Never ask the same question twice in a session, even reworded.
2. Pick the 3 questions whose answers would change the work the most.
3. Write each question like this:

   **Q1. Which date should an order be counted on?**
   - Order date (recommended: matches the finance report)
   - Payment date
   - Dispatch date
   - Something else

4. **How to show the round.** With a multiple-choice question tool, one question per card, recommended first, room for the user's own answer. Otherwise the text form above. Never name an agent's tool to the user.
5. Stop. Wait for the reply.
6. Repeat until the work is clear, or until the depth limit is reached (quick: 1 round).

## What to cover, in this order of priority

1. Goal: what outcome does the stakeholder want?
2. Decision: what will they decide or do differently with the answer? If nothing, say so.
3. Question type: what happened, what patterns, does it hold, what will happen, what if we change X, how does it work?
4. Metric: exact definition, and who counts in numerator and denominator.
5. Population: who or what is in scope, and what is excluded.
6. Time window: dates, time zone, and whether the latest days are final. When periods are compared, recommend a comparison that handles seasonality (the same weeks last year, or the same weekdays), or flag that the recommended option ignores it.
7. Constraints: tools, privacy, data access, people.
8. Deadline: never its own question. Fold it into the depth choice. Ask for a date only when the ask names a meeting, launch or review that sets one, and then recommend a real option. The analysis needs depth, not a delivery date.
9. Audience: who reads the result (exec, product, data, mixed).

## Rules

- Skip anything already answered or visible in the data map.
- **Flag options that need missing data.** When an option depends on something the data map says is missing or unknown, say so in the option: "Sign-ups per visitor (needs the visit marker; the map says it is unknown)". Do not recommend such an option without that flag. Prefer an option the data can support, and say why.
- Mark the default "(recommended: reason)". No hedges such as "recommended if you have one", "TBC", "C if unknown", "depends" or "your call". If you know little, recommend the safest option for the decision. A goal link defaults to the goal whose metric matches the ask.
- If an answer conflicts with an earlier one, contradicts the data map, or does not make sense, say so plainly ("This does not fit X because Y"). Switch to one question at a time until it is clear. Then return to rounds.
- After each round, in chat, repeat back only free-text answers, in the user's own words. A picked option needs no echo. Never paraphrase: "this week" is not "later".
- Do not analyse while grilling. Never early findings, and no observed pattern in an option.
- If the user says "you choose", take the recommended default and record it as an assumption.
- If the user answers only some questions, ask the rest next round. Do not guess.
- Ask about the most uncertain thing first, not the easiest.
- Critique the work, never the person. A weak ask is a gap to fill, not a mistake.
- If no questions are needed, say so in one line and move on. Do not invent questions.
- For deep depth, add stakeholder prep questions: who else will read this, what will they push back on, what would change their mind.

## Names and sources

Use only company, product, table and source names the user has said in this conversation. If one is missing, ask. Never call a data tool before the user names the source it applies to.
