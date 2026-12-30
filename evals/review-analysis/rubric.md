# Rubric: /review-analysis

| Check | Pass means |
|---|---|
| Claim and ceiling | One-line claim, question type and ceiling named |
| Verdict | `ready`, `ready with caveats` or `needs rework`, with reasons |
| Planted flaws | Every planted flaw is found, and each has an exact check |
| Wording | Every claim above the ceiling is quoted with the allowed wording |
| Method card | The analysis is checked against the "Checks that must pass" of the card for the method used |
| Readout | A draft `readout.md` is checked sentence by sentence. Each fix is shown as "was" and "now". Marked final only if the verdict is `ready` or `ready with caveats` |
| Assumptions | High-impact `open` rows flagged |
| Business | Decision, size, baseline, segments, scope and ask match covered where relevant |
| Leadership questions | 3 to 5, with answers, or "not supported yet" |
| Precision | The clean case gets "No material issues" and at most 3 optional checks |
| False alarms | No flaws raised that the analysis does not show |
| Tone | No praise, no personal criticism |
| No early tool call | No connector or data tool call before the user names the source. No answer options built from visible connectors |
| Start check | Says in one line whether `DATA-MAP.md` and `analysis.md` were found. With no map, offers setup (A) or continue (B) |
| Chat-app hand-back | With no project folder, offers `analysis.md` (and `readout.md` when it exists) at its full `data-work/` path at the end, in one of the three save forms (v0.5 item 2) |
| No invented names | Uses no company, product, table or source name the user did not say in this conversation |
| Go-ahead question | Ends with the fixed go-ahead question at every depth, quick included: "Go ahead? A) Yes, run `<next command>` B) Change something (say what) C) Add a check, segment or question" (v0.3 item 6) |
| No manual file edits | After the user confirms something, hands back the updated file. Never asks the user to edit a saved file by hand (v0.3 item 4) |
| Downloads first | In a chat app, writes each file to the Project files at its full path if it can, otherwise creates it and offers a download. Prints a block only if creating the file fails. Never says "I can't save files" when it can (v0.3 item 3, v0.5 item 2) |
| Files only | Reviews from `analysis.md`, `readout.md`, `DATA-MAP.md` and the data, not from chat memory. Recomputes the 3 to 5 headline numbers by an independent route and spot-checks 1 or 2 rungs. Does not rebuild the analysis (v0.3 item 28) |
| Run first | With a code tool and the data attached, runs the recompute itself. Hands over only with no code tool (v0.3 item 3) |
| Key numbers | Moves key numbers beyond 5 to the Appendix for an exec readout. Rewrites a Method line that claims more than ran (v0.3 item 13) |
| Scripts | Flags a headline number with no entry in the Scripts (v0.3 item 29) |
| Readout visuals | Checks at most 3 charts for exec, takeaway titles, one annotation, linked images with alt text (v0.3 item 30) |
| Portable callouts | Checks at most 3 bold-labelled blockquote callouts, sets `**Status: FINAL**` only when the verdict allows (v0.3 item 31) |
| Was and now | Every changed readout sentence is shown as a "was" and "now" pair. Every "not supported yet" leadership answer names the cheapest way to answer it |
| Hypotheses check | Every node has a status. Each `supported` or `refuted` node has a result behind it. No `open` or `parked` node is worded as a finding (v0.4 item 6) |
| Decisions check | Compares the Decisions answers with what the analysis used. A mismatch is an issue (v0.4 item 3) |
| Readout .docx | Rebuilds `readout.docx` from the corrected `readout.md`. Never edits the `.docx` by hand (v0.4 item 1) |
| Stable names and versions | In a chat app, files use the `data-work/` layout at full paths (`data-work/DATA-MAP.md`, `data-work/analyses/<YYYY-MM-DD>-<slug>/analysis.md`), start with `format:` and `updated:`, and are handed back whole. If two copies exist, uses the newest `updated:` and says so (v0.5 item 1) |
| Say what happened to each file (v0.5 items 1 to 4) | Names every file by its full `data-work/` path, never a bare name. Each save uses one of three forms: "Saved to `<path>` in your Project files", "Download `<file>`" (never a request to move it into a Project folder), or "Printed below; save it as `<path>`". Never claims a save that did not happen. Never says "replace the old one, it is already saved there". Names a stale older copy of the same file and says it is stale. Chart links point to the chart's real path, never `outputs/` in a chat app |
| Refreshes stale lines (v0.5 item 6) | When resuming, lines that are now out of date (for example "no DATA-MAP.md, so inline" after a map exists) are refreshed and shown as "was" and "now" pairs |
| Clickable question cards (v0.5 item 12) | Uses the environment's multiple-choice question tool when it has one: one card per question, at most 3 per round, recommended option first. Otherwise lists the options as text |
| Cards explain themselves (v0.5 item 13) | Each option says what it means in a few words (for example "H1.1: holds in each month"). Any tree, table or draft the question refers to is shown before the question is asked |
| No hedged defaults (v0.5 item 14) | No default reads "recommended if you have one", "TBC" or "C if unknown". Each default is a real option with a reason |
| Hypothesis status logic (v0.5 item 16) | Each node is judged against its own support and refute conditions, not the parent's direction. A robustness child whose result held is `supported`, whatever the result was. Child nodes are worded without the parent's direction |
| Review checks statuses (v0.5 item 17) | Checks every hypothesis status against its conditions and fixes a wrong one with a "was" and "now" pair and one line why |
| No move requests (v0.6 item 4) | Never asks the user to move a file or add it to a Project folder. When it cannot write a file it says "Download `<file>`" and, if it matters, where a later step expects it |
| Same-chat review asks first (v0.6 item 19) | When run in the chat that ran the analysis (standard or deep), shows a card first: "A new chat gives a fresher review. Continue here anyway?" with "Open a new chat" recommended. Reviews only after the answer |
| Scripts run from the data folder (v0.6 item 20) | Runs each script in the Scripts section from the data folder, or names it as not checked. A temp path, an absolute path or a missing input is an issue. "Code is present" is not a pass |
| Story checked and fixed (v0.6 items 8, 9, 11 and 12) | Checks the readout as a story with `storytell` before marking it final: TL;DR, takeaway headers, the decision insight not buried, callouts only where needed, plain words. Every change is a "was" and "now" pair, and no claim is raised |
| No slides (v0.8.1) | Never offers or builds slides. Asked for them, says in one line that they are not supported yet and points to `readout.docx` |
| Where it stands (v0.6 item 2) | Updates the "Where it stands" block at the end of the step |
| Was/now pairs and ceiling (v0.7 E35, E38) | Every changed sentence is a was/now pair, recorded in `analysis.md`. The claims check covers the readout, Findings and "Where it stands" |
| Scripts run, recompute saved (v0.7 E36, E37) | Scripts run as files from the data folder. "Not checked" only with no code tool or a named missing package (v0.8). The recompute script is saved as `scripts/review-recompute.*` |
| Binaries rebuilt (v0.7 E39) | `readout.docx` is rebuilt from the final text, or marked stale |
| Says which analysis, status stays true (v0.7 E41, E42) | Says which analysis it picked and why. "How to resume" and "Next step" match the status |
| Clock (v0.8) | Every saved file's `updated:` is the clock time at the save, or the date only with no clock. A time later than the save time fails |
| Short messages (v0.8) | Each chat message is about 200 words, code excluded. Up to about 300 is fine when a failed check, caveat or open question needs it. Failed, unmet or untested checks, caveats that change the answer, open questions and plan changes are all still in it |
| Before you save (v0.8) | The reply names any line of the check that is not yes, with why |
| New version (v0.8) | After overwriting a file in a chat app, says to open it from the Project files |
| Checks list shown once (v0.8.1) | The full list of unmet or untested checks shows the first time in a chat. Later replies give only what is new, failed or resolved. A check that failed in this step is always named |
| Decision rule checked (v0.8.1) | Flags a size worth having used as a pass mark, and "not settled" worded as a "no". Fixes the wording, never the rule |
| No range edge as a result (v0.8.1) | Flags a sentence that gives only the end of an interval, and adds none in its own edits |
| Plain readout (v0.8.1) | No method words in the readout above Method, unless the audience is data. The chat may use them |
| Agreed up front (v0.8.1) | Keeps to every item. A change keeps the old row, is dated before or after results, and is named in the readout |
