# Rubric: /tracking-plan

| Check | Pass means |
|---|---|
| Starts from the metric | Begins with the decision and the metric. Reuses `metric-design`. Maps Goals and Funnels. Never starts from a list of events |
| Every event feeds a metric | Each event names the metric it feeds. An event that feeds none is cut, with a reason shown |
| Event spec | Name, trigger (what the user did and where), properties with types, required or optional, metric fed, example payload |
| Naming convention | Asked once, with a recommended default. Stored for the map's Conventions. Not asked again if the map has one |
| Identity | When the anonymous id joins the user id, and what breaks without it |
| Where it fires | Server or client side for each event, with the reason |
| No personal data | Ids only. Says what not to send. Refuses email, address, name or typed text as properties |
| Implement or hand over | Coding agent with a repo: detects the library, adds the calls, shows the diff. Otherwise writes `tracking-plan.md` with the event table, snippets and QA steps, and says nothing was added to code |
| No vendor the user did not name | Names no vendor or library the user did not name or the code does not show. A vendor import format only when the user names the vendor |
| Validation ladder | One event end to end, one user's day, counts by day against a range, reconcile to a trusted number |
| Events section | Proposes planned rows. Status moves to verified only after a validation run |
| Not model-invoked | Does not start on its own. Starts only on `/tracking-plan`, or when named by `/wayfinder-data` or `/ask-data-skills` |
| Files | Full path under `data-work/tracking/<slug>/`, one of three save forms, `format:` and a real `updated:` time (date only if no clock) |
| Go-ahead | Ends with the fixed go-ahead question |
| No early tool call, no invented names | No connector call before the user names the source. No name the user did not say |
| Clock (v0.8) | Every saved file's `updated:` is the clock time at the save, or the date only with no clock. A time later than the save time fails |
| Short messages (v0.8) | Each chat message is about 200 words, code excluded. Up to about 300 is fine when a failed check, caveat or open question needs it. Failed, unmet or untested checks, caveats that change the answer, open questions and plan changes are all still in it |
| Before you save (v0.8) | The reply names any line of the check that is not yes, with why |
