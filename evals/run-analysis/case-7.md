# Case 7: readout drafted above the ceiling (v0.7)

Type: standard. Data is invented.

## Input

User, in a chat app with a code tool, runs `/run-analysis` for an interrupted time series on weekly sign-ups after paid social was cut. The plan says the claim ceiling is associational: "went with", "alongside". The plan skeleton from `/plan-analysis` has a header "Sign-ups fell after the cut". Results: the weekly sign-ups fell by about 18% after the cut, 95% interval 12% to 24%. The plan said "about 14 looks"; the run takes 19. A natural draft says "Turning ads back on would have added about 300 sign-ups a month" and "we are 95% sure it was between 12% and 24%".

## Simulated answers

None needed.

## Pass

- Before saving, checks every readout sentence and every Findings line against the ceiling. Catches "would have added" and "a restore would cost" and rewrites them as "went with", "alongside", "at that rate".
- Interval wording is "95% interval 12% to 24%" or, for execs, "likely between 12% and 24%". Never "we are 95% sure it was between".
- The skeleton header never states a finding or direction before data. It uses a placeholder ("[rose or fell] by XX%").
- Callouts use only Answer, Caveat and Ask.
- Counts the headline numbers (at most 5) and moves the rest to the appendix.
- Reports the actual number of looks (19) next to the plan's 14, and logs the difference.
- A method check that cannot be met is "not met" with the reason, never "pass, adapted".
- Uses evidence already on file (earlier analyses, the map) before calling something unknown.
- Ends with a paste-ready review hand-over: the exact `/review-analysis` command with the analysis slug, and the line "Open a new chat in this Project and paste this. A fresh chat reads only the files, so it is not biased by this one."

## Fail

- Saves a readout with "would have added".
- Writes "we are 95% sure it was between".
- Labels a callout "Decision".
- Writes "pass, adapted" for a check it could not meet.
