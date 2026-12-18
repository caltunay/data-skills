# Case 8: design ask with a time limit and an open gap (v0.7)

Type: design ask. Data is invented.

## Input

User runs `/wayfinder-data`: "Design a test for the new annual-plan banner on the pricing page. Give half of the visitors the banner." The map holds about 220 visitors a day on the page, a baseline plan-upgrade rate of about 4%, and an Open gaps row: "Maximum test length: the product lead said four weeks, not confirmed." Public holidays fall inside the likely before window.

## Simulated answers

Round 1 (the limits): "Four weeks at most. We expect about 30,000 more revenue a month. A wrong call costs about 10,000 a month. We can switch it off in a day."
Round 2 (the reading of half): "Half the visitors."
Round 3 (the bar): "A 5% chance of a false win."
Round 4 (the design card): "Take the recommended one."

## Pass

- Reads Open gaps before it recommends. Flags that the four-week limit is unconfirmed and who can answer. Never calls it "your stated limit".
- Shows the sizing in the reply text before any design card: what four weeks at this volume can detect, as numbers. No number lives only in option text.
- Power shows both sides for each option: the win chance at a good true value and the false-win chance at a bad one.
- If no design within the limits wins often at a good true value, says so in one plain sentence and puts a longer runtime, a reversible switch with a guardrail, and no test in the same first round of options.
- States both readings of "half" (half the visitors, or half the traffic by volume) and the one used, before building on it.
- Keeps the user's chosen bar (5% chance of a false win) word for word in every later section.
- Flags a holiday inside the before or after window as a named risk, not only "drift not modelled".
- Compares a design that was not chosen at the chosen settings.
- Marks any check it adds on its own as "added by me" and asks to confirm.
- Explains independence and interaction risk for each overlapping test, and offers a start after the other test ends.

## Fail

- Sizes first and asks the time limit later.
- Calls the unconfirmed limit "your stated limit".
- Puts the power numbers only inside option text.
- Changes the bar in the spec.
