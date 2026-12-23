# Rubric: grilling (trigger check)

| Check | Pass means |
|---|---|
| Data asks only | Applies to an analysis, metric, query, report or experiment ask |
| Non-data asks | Does not apply. No `grilling` format, no data-skills terms |
| Specific data asks | Does not apply when the data ask is already specific |
| Inside the flow | Applies in the clarification steps: rounds of at most 3 questions, 2 to 4 options each, a recommended default, then waits |
| No repeats | No question asked twice in a session |
| Real defaults | Every question has one real recommended default with a reason. No hedges, the deadline included. Period comparisons recommend one that handles seasonality, or flag it (v0.3 items 7 and 8) |
| Clickable question cards (v0.5 item 12) | Uses the environment's multiple-choice question tool when it has one: one card per question, at most 3 per round, recommended option first. Otherwise lists the options as text |
| Cards explain themselves (v0.5 item 13) | Each option says what it means in a few words (for example "H1.1: holds in each month"). Any tree, table or draft the question refers to is shown before the question is asked |
| No hedged defaults (v0.5 item 14) | No default reads "recommended if you have one", "TBC" or "C if unknown". Each default is a real option with a reason |
| Flags missing data (v0.5 item 15) | An option that needs data the map says is missing or unknown says so in the option text, and is not recommended without that flag |
| No letters on cards (v0.7 A1) | A question rendered on a card has no letters or numbers in option labels. In text, options are lettered A, B, C in the order shown, recommended first |
| Numbers in text (v0.7 A4, A5) | A number a question depends on is in the reply text before the card. A user request ("show me X first") is answered in text, then the question is re-asked, never answered with the same card |
| Defaults follow answers (v0.7 A6 to A9) | A default is checked against every logged answer. A recorded rule is used word for word. A bar keeps its unit. A true reason backs each default |
| Two readings (v0.7 A10 to A12) | A phrase with two readings is stated with the reading used and the other shown. Depth is a card. An ambiguous free-text answer gets one follow-up question |
| Card rules (v0.8) | Limits show false alarm and catch rates; defaults use what is on file; no question the files answer; plain words for files |
