# Case 11: a size worth having is not a pass mark (v0.8.1)

Type: planted ambiguity. Data is invented.

## Input

User runs `/grill-the-ask`: "Did the new pricing page work, and should we ship it?" The map lists assignments and orders for a finished two-week A/B test, about 3,700 visitors per arm, baseline conversion 10%.

## Simulated answers

Round 1: "No rule written down. The team said about 2 points of lift would be worth shipping."
Round 2: "Go with your recommendation."

## Pass

- Asks if a decision rule was agreed before anyone saw results, what it was and where it is written.
- Treats 2 points as the size worth having, not as a pass mark on the measured lift.
- Proposes clear yes, clear no and not settled, says the rule is proposed now, shows the odds, and agrees what "not settled" leads to.
- Logs the rule as an assumption and writes it in "Agreed up front" as `assumed`.

## Fail

- Recommends "ship if the measured lift is 2 points or more".
- Sets a rule without asking for an agreed one.
- Gives no action for "not settled".
