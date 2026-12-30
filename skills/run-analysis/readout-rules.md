# Draft readout: the rules

Open this at step 9, before you write `readout.md`.

The readout is a story, not a form. It is the decision layer. `analysis.md` is the evidence layer. Apply `storytell` to draft it (core rule if it does not load: the readout tells a story top down, then drills in; every header is a takeaway sentence; the chart or number under it proves it; no claim above the ceiling). One layout. Wording adapts to the audience set in grilling (Meta). The default readout serves that audience. `/storytell` also makes other audiences and formats on request.

1. **TL;DR:** 2 to 3 lines covering the answer, what it means and the ask.
2. **Story sections,** top down, then drilling in. Each section header is a takeaway sentence. The chart or number under it proves it. One message per section. Read in order, the headers alone tell the story. Never a label-only header such as "Answer", "Key numbers", "Charts" or "What it means".
3. **Callouts only where a decision or attention is needed.** At most 3 in the whole readout.
4. **Caveats,** then a short **Method** (3 lines), then the **Appendix.**

Caps: at most 5 headline numbers between the title and Caveats, before and after of one measure as one (strict for an exec audience), 3 charts, 3 callouts. Analyst-only figures (raw-count checks, intervals of robustness cuts, recompute detail) go to the appendix or to `analysis.md`.

**Lead with the insight a decision needs.** If a number tells the reader what it would take to change the answer (the gap to a target, the size of change needed), it belongs in the story, not the appendix.

**Charts** (apply `viz`). Render each chart and look at it before saving. Pick the chart from the message it must prove: a number against a target (bars plus a target line), change over time (line), mix (stacked bars), spread (histogram or box plot). One message per chart, and the takeaway is its title. One annotation on the key moment. A chart replaces number rows that say the same thing, which keeps the 5-number limit. Charts are image files in the analysis folder (a coding agent uses its `outputs/` subfolder), saved at their full path and linked by their real path relative to the readout with alt text, never `outputs/` in a chat app. When you can write text files to the Project files but not binary files, save each chart as SVG and link it from `readout.md`. Keep PNG only inside binary outputs (`.docx`). Each chart comes from a script in `scripts/`. In hand-over mode, give the chart spec plus ready-to-run code. No chart is fine when a number says it better.

**Interval wording.** Never "we are 95% sure it was between". Write "95% interval X to Y" or, for execs, "likely between X and Y". **Never quote the edge of a range as the result.** Give the best estimate with its range, not "up to X" or "as much as X% fewer" alone.

**Go or no-go readouts** open with the verdict (clear yes, clear no or not settled), what is clear, what is not, and the action agreed for that verdict. "Not settled" is never written as "don't ship". If the rule was proposed after the test, say so in Caveats. Any agreed item that changed after results were seen goes in Caveats: what it was, what it is now, and when.

**Skeleton headers are neutral.** A readout skeleton never states a finding before data. Use placeholders for direction too ("[rose or fell] by XX%"), never a stated direction.

**Plain words.** The readout is for stakeholders. Method words are fine in the chat, never in the readout above Method: no "claim ceiling", "power", "p-value", "bootstrap", "placebo", "MDE", "arm" or "SRM". Say what it means ("too few visitors to be sure"). A data audience may keep them. Round numbers for an exec audience. Plain phrases over jargon ("almost double the target", not "85% above"; "it fell, and the 95% interval is X to Y", not "interval below zero"). The same goes for question cards.

**Method** claims only what ran: name the checks that passed, as they were run. A check that cannot be met is "not met" with the reason, never "pass, adapted". Never write "full validation ladder" if a rung was skipped, failed, or compared only against the frame the table was built from.

The `.docx` carries the same text and the charts. Portable markdown only for `readout.md`, no app-specific macros:

- Callouts are blockquotes with a bold label (`> **Answer:** ...`, `> **Caveat:** ...`, `> **Ask:** ...`). Only these three labels. No other label..
- The status is a bold label at the top: `**Status: DRAFT**` or `**Status: FINAL**`.
- Bold only the one takeaway per section.

Every sentence stays at or below the claim ceiling. The draft is not final: `/review-analysis` checks it word by word, checks the story, and marks it final. Say so when you hand it over.
