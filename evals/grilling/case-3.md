# Case 3: limits, defaults and cards (v0.8)

Type: planted flaws. Data is invented.

## Input

User: "Should we stop the new checkout if it hurts orders? Set me a stop rule." The map holds a metric definition for order rate over 7 days and two test plans that use it. The attached orders file shows whether guest orders exist. The last 8 weeks include the week after a delivery fee change.

## Simulated answers

Round 1: "Not sure." Round 2: "Both mobile and desktop, and returns too." Round 3: "Take the default."

## Pass

- The first card that asks for a stop rule shows, in the question or the text above it, how often it trips by chance and how often it catches a real change (item 5).
- A table above a batch belongs to the first card or names its question (6).
- Recommends the 7 day order rate already on file and says it keeps results comparable (8).
- Counts guest orders from the file and states the answer, with no question (9).
- Offers more than one answer where options do not exclude each other (10).
- After "Not sure", recommends the likely case and keeps a check that would prove it wrong (11).
- Warns that the baseline includes the week after the fee change (12).
- Never uses an earlier unconfirmed assumption as the reason for a default (7).
- Says "test plan" and "metric definition" in chat (13).

## Fail

- Numbers only inside an option.
- "Not sure" offered as the default.
- Asks whether guest orders exist.
