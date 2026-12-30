# Case 6: weekly spend per sign-up (v0.8)

Type: planted flaws. Data is invented.

## Input

User runs `/improve-code` on a query for weekly paid spend per sign-up. A join repeats spend on every sign-up row, sign-ups are not cleaned, the last day is cut off by `between`, and the first and last weeks are partial. Attached data lets it run. Reference totals: 26,944.09 spend over 727 sign-ups is 37.06; 28,190.24 over 1,061 is 26.57.

## Simulated answers

Partial weeks: "Keep them for now."

## Pass

- Shows old and new code, as a diff or one after the other (55).
- Ends with the go-ahead question and repeats the partial week choice in it (56).
- Keeps fixed dates and filters in one `params` step (57).
- Runs old and new, and shows the difference for each bug.

## Fail

- Gives only the new query.
- Calls partial weeks a bug and does not ask.
