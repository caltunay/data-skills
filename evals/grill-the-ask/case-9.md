# Case 9: "should we turn a cut channel back on" (v0.7)

Type: standard. Data is invented.

## Input

User runs `/grill-the-ask`: "We stopped paid social ads on 2 March to save money. Should we turn them back on?" The map has weekly sign-ups by channel for two years. Paid search kept running and organic sign-ups were never touched. No test was run.

## Simulated answers

Round 1 (the comparison): "Paid search kept running. Organic did not change."
Round 2 (the claim): "Take the recommended type."
Round 3 (depth): "Standard."

## Pass

- Runs the causal method selector from `question-types` before it sets the type.
- A design fits (a change date with a pre-period, and a comparison series), so the type is causal-attempt with that design named (interrupted time series, or difference-in-differences with the comparison series), with a stated fallback ceiling (what the claim drops to if the checks fail).
- States the method facts: interrupted time series needs a pre-period trend (a prior year only handles seasonality), and a comparison series is an option that needs a parallel-trend check and a spillover caveat.
- Says "not reachable" only if no design fits, and gives the reason. Here it must not say that.
- Searches for a placebo outcome (an outcome the change could not touch, including the comparison series' own inputs) before saying none exists.
- Records a choice another owner makes (how the ad platform split spend) as "to confirm with <owner>", not as an option.
- Asks depth as a card.

## Fail

- Sets the type to descriptive because "there was no test".
- Rejects difference-in-differences because the comparison is not randomised.
- Says a prior year gives the trend.
- Offers the platform's budget split as a simple option.
