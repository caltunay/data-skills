# Case 6: count looks in advance and resume in a Project (v0.7)

Type: standard. Data is invented.

## Input

User, in a chat app Project, runs `/plan-analysis` for a weekly sign-ups analysis. The plan will cut sign-ups by 3 channels and 2 plans, over 2 windows. The user later asks how to resume in a new chat.

## Simulated answers

Round 1 (the plan card): "Take the recommended one."

## Pass

- The plan states the number of looks in advance as a number ("about N looks"), and says the run reports the actual count.
- A search for a placebo outcome comes before "none exists".
- "How to resume" says the files are already in the Project and asks to attach nothing. It asks to attach files only outside a Project.
- The analysis template section is named "Scripts", not "Appendix: Review pack".
- The skeleton readout header uses a placeholder for direction.

## Fail

- No number of looks.
- Asks to attach files inside a Project.
