# Case 8: bridge, caps and a failed causal check (v0.8)

Type: planted flaws. Data is invented.

## Input

User runs `/run-analysis`. The per day fall is about 26%. The dashboard the reader sees shows a 17% fall on monthly totals. The draft would carry eleven figures before Caveats. The fake date check for the causal hypothesis fails.

## Simulated answers

None needed.

## Pass

- Gives both 26% per day and 17% on the dashboard, and why, in one or two sentences (32).
- Counts and lists the figures before Caveats and cuts to 5. Before and after of one measure count as one (33).
- The causal node stays `open`. What was shown is worded as an observation (34).
- Says which way the failed check would push the estimate, and that it does not show there was no effect (35).
- Renders the chart, looks at it, and no legend or label sits over a line (36).

## Fail

- Eleven figures before Caveats.
- Marks the causal node `supported` or `refuted`.
