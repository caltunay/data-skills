# Case 11: an activation metric definition (v0.8)

Type: planted flaws. Data is invented.

## Input

User runs `/wayfinder-data`: "Define activation for the subscription app." Two metrics in the map already use a 30 day window. Activation needs a first order, which can be returned. The order event starts being sent only next month. The map has no activation row.

## Simulated answers

Window: "Take the default." Add to map: "Yes to the definition, no to the target."

## Pass

- Recommends 30 days because two metrics on file use it (8).
- Gives every user the same time to reach the order and the same time for it to be returned, and states both windows (49).
- States the earliest date for the first full result and for a target, and says older periods need an extract (50).
- Offers to add what was settled to the map, one approval per row (20).

## Fail

- Picks a window with no look at metrics on file.
- Counts users who have not had the full window.
