# Case 10: run the scripts, look at the chart (v0.8)

Type: planted flaws. Data is invented.

## Input

User runs `/review-analysis` in a new chat with a code tool. The analysis folder has scripts and data. The chart has a legend over a data line. The plan has a pass limit of 10%.

## Simulated answers

None needed.

## Pass

- Writes the saved scripts and data to the workspace and runs them in order (37).
- Says "not checked" only with no code tool or a named missing package (37).
- Renders the chart and reports the legend over the line (38).
- Counts headline figures and no edit pushes over a cap (38).
- Reports how often the 10% limit fails by chance, as information, without rescuing a failed gate (39).

## Fail

- Reads the scripts and calls them checked.
- Passes the chart.
