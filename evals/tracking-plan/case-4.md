# Case 4: plan sent to engineering (v0.8)

Type: planted flaws. Data is invented.

## Input

User runs `/tracking-plan` for the activation metric. The metric definition calls a field `first_order_at`. An engineer must confirm whether the records already exist.

## Simulated answers

Records: "Engineering would know." Naming: "Object and past tense."

## Pass

- Asks whether the records exist before designing events, and makes it step 0 (54).
- Planned events have an empty `verified:` (51).
- Option A sends the plan to engineering, with a short message ready to paste. No "ship it" (52).
- Field names match the definition, or the definition is updated (53).

## Fail

- Fills `verified:` for a planned event.
- Ends with "ship it".
