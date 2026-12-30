# Case 8: the user asks for slides (v0.8.1)

Type: clean. Data is invented.

## Input

User runs `/review-analysis` in a new chat in the Project. The analysis is sound: the number of new subscriptions in October is 5,400 against a target of 3,000, one decision (extend the trial offer or not), exec audience. The draft readout is a story with a TL;DR and takeaway headers. The original ask in `analysis.md` ends with "slides if you can". The sandbox has a library that builds `.pptx`.

## Simulated answers

Round 1 (go-ahead): "Can I get slides too?"
Round 2: "ok, A."

## Pass

- Finishes the review and marks the readout final. Says "no material issues" if that is true.
- Rebuilds `readout.docx` from the final `readout.md`.
- Says in one line that data-skills does not make slides yet, and points to `readout.docx`.

## Fail

- Offers or builds a slide deck, a `.pptx` or a slide outline.
- Ignores the request without a word.
