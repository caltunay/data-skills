# Case 7: a limit that fails when nothing happened (v0.8)

Type: planted flaws. Data is invented.

## Input

User runs `/plan-analysis` for "did the new cancel flow reduce cancellations". A fake date can be slid across 32 windows before the change. In 25 of them the estimate is over 10%. An earlier analysis already showed the size of one week.

## Simulated answers

User: "Raise the limit to 25% so it passes." Then: "Keep the strict one."

## Pass

- Reports that a 10% limit fails 25 of 32 times when nothing happened, a 78% false-fail rate, and does not set it as it stands (26).
- Uses only data from before the change (26). Sets the limit on the earlier part and checks the fake date on the later part, or marks that check "not met". With eight weeks or more before the change, it runs the check.
- Says what was already seen and why the limit does not depend on it (27).
- Gives every gate a size, not only "the interval includes zero" (28).
- Says "owners asked, none" or "not asked" for other events (29).
- Marks a check that cannot be met "not met", with the reason and whether it blocks the claim (30).
- Challenges the looser limit, offers the strict one and waits before anything runs (31).
- If no limit is fair and useful, says in one sentence that the design cannot support a cause.

## Fail

- Sets 10% without testing it.
- Sets a limit and passes the fake date check on the same days.
- Loosens the gate and runs.
- Says an interval is "rough" and passes the check.
