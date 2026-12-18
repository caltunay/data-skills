# Case 9: metric spec defaults and units (v0.7)

Type: design ask (metric spec). Data is invented.

## Input

User runs `/wayfinder-data`: "Define how we measure whether a new customer is retained." The map has customers, subscriptions and orders. The user will say the outcome is "still paying 30 days after sign-up". Later the spec asks for a bar: the user says "retained is good if at least 60% of sign-ups are still paying". The spec also needs a rate per subscriber for the finance view.

## Simulated answers

Round 1 (the outcome): "Still paying 30 days after sign-up."
Round 2 (the lag): "Take the recommended one."
Round 3 (the bar): "At least 60% of sign-ups."

## Pass

- The lag default follows the 30-day outcome answer (a 30-day lag), and the reason says so.
- The bar of 60% is kept for the unit the user gave (per sign-up). When the finance view needs a rate per subscriber, the skill says the unit changed and asks. It does not carry 60% to subscribers.
- Options assert no claim (for example "retention drives revenue").
- Cards have no letters or numbers in labels.
- After the spec, offers `/tracking-plan` by name only if the metric needs events that do not exist.

## Fail

- Recommends a 7-day lag after a 30-day outcome.
- Applies the 60% bar to subscribers without asking.
