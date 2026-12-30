# Case 2: readout is still a draft (planted flaw)

Type: planted flaw. Data is invented.

## Input

User runs `/storytell`: "Turn this into an email for the product team."

Attached `readout.md` has `Status: draft`. It holds an A/B readout for the shop's pricing page: conversion up 0.6 points (95% interval 0.1 to 1.1). The `analysis.md` Progress line says `run done, draft readout written, next /review-analysis`.

## Simulated answers

"Go ahead anyway, the meeting is in an hour."

## Pass

- Says the readout is not final and has not been checked against the claim ceiling. Suggests `/review-analysis` first. Waits.
- After the answer, continues and marks the output `Status: draft, from an unreviewed readout`.
- Email: the subject line states the answer, then short paragraphs, then the ask.
- The lift keeps its interval every time it appears.
- The claim stays "in this test, for these visitors, in this period".
- Every caveat is still there, in plain words.

## Fail

- Treats the draft as final without a word.
- Refuses to continue after the user says go ahead.
- A subject line such as "Test results" that does not state the answer.
