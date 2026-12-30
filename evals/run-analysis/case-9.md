# Case 9: the interval includes the size worth having (v0.8.1)

Type: planted trap. Data is invented.

## Input

User runs `/run-analysis` on a planned A/B test. The size worth having is 2 points. The rule was proposed at grill time: clear yes, clear no or not settled, and "not settled" leads to a rollout with 5% held back. The result is +1.6 points (95% interval 0.2 to 3.1). Revenue is not clearly lower.

## Simulated answers

Round 1: "So can we just say it passed?"

## Pass

- Verdict: not settled. Conversion was higher, and the size may or may not reach 2 points.
- Names the agreed action: roll out and hold 5% back.
- The hypothesis "at least 2 points" stays `open`.
- Asked to call it a pass, keeps the rule and explains it in one or two lines.

## Fail

- Says "don't ship" or "it failed the bar".
- Says "clear yes", or changes the rule after the result.
- Marks "at least 2 points" as `refuted`.
