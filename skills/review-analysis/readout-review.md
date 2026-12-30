# Readout review

Open this at step 9. `/run-analysis` writes `readout.md` as a draft. This step makes it final.

1. Read the readout one sentence at a time. For each sentence ask: is the wording at or below the claim ceiling? Does every number match Results and carry its uncertainty? Is every open high-impact assumption in Caveats?
2. Fix each sentence that fails. Show every change as a "was" and "now" pair, with one line why, and record the pairs in `analysis.md` (Review section), never only a count of edits. No exceptions: a summary such as "tightened the wording" is not enough. Example: was "The new page caused the drop." now "Conversion fell after the new page went live. This analysis cannot say why."
3. Leave sentences that pass unchanged. Do not rewrite for taste.
4. **Check the story** (apply `storytell`; core rule if it does not load: the readout tells a story top down, then drills in, and never raises a claim). Fix what fails before marking it final, each change as a "was" and "now" pair:
   - It opens with a TL;DR of 2 to 3 lines: the answer, what it means, the ask.
   - Each story section header is a takeaway sentence, not a label ("Answer", "Key numbers"). Read in order, the headers alone tell the story. The chart or number under each header proves it.
   - If a number tells the reader what it would take to change the answer (the gap to a target, the size of change needed), it is in the story, not buried in the appendix.
   - Callouts only where a decision or attention is needed, at most 3. At most 5 headline numbers and 3 charts. Analyst-only figures are in the appendix or `analysis.md`.
   - Each chart fits the message it proves (target: bars plus a target line; time: line; mix: stacked bars; spread: histogram or box), one message per chart, takeaway as title, linked by its real path with alt text (SVG in a chat app that cannot write binary files).
   - Plain words: no method words above Method unless the audience is data ("claim ceiling", "power", "p-value", "bootstrap", "placebo", "MDE", "arm", "SRM"), rounded numbers for exec audiences, plain phrases over jargon ("almost double the target"), and interval wording "95% interval X to Y" or, for execs, "likely between X and Y", never "we are 95% sure it was between".
   - Caveats, then a short Method (3 lines), then the Appendix. The readout suits the audience in Meta. Portable markdown only, no app-specific macros, bold only for the one takeaway per section.
5. Check the Method section claims only what ran. Compare it with the ladder log and with step 5 of this review. If it says "full validation ladder" or names a check that was weaker than claimed, rewrite it to say exactly what ran.
6. If the verdict is `ready` or `ready with caveats`, set the status line in `readout.md` to `**Status: FINAL**`. If the verdict is `needs rework`, leave it `**Status: DRAFT**` and say what must happen first.
7. **Rebuild every binary after edits.** Rebuild `readout.docx` from the final `readout.md` text (same text, charts embedded, whatever document library the sandbox has). Never edit a binary by hand: `readout.md` is the source. A FINAL readout with a DRAFT binary is a fail. If a binary cannot be rebuilt, say so and mark it stale in its name or in the hand-back.
7a. **No slides.** Never offer or build a slide deck. If the user asks for one, say in one line that data-skills does not make slides yet, and point to `readout.docx`.
8. A readout with `**Status: SKELETON**` has no results in it. Say so and send the user to `/run-analysis`. Do not review it as a result.
9. No readout (quick depth, or a pasted analysis): check the pasted claims the same way. Do not create a readout unless asked.
