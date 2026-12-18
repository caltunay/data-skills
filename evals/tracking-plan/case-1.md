# Case 1: starts from a metric and cuts an event (v0.7)

Type: standard. Data is invented.

## Input

User, in a coding agent with the repo of a subscription app, runs `/tracking-plan`: "We want to know whether the free trial turns into paid subscriptions. Log these events: trial_started, plans_page_scrolled, subscription_started, app_opened." The repo already uses one analytics library. The map has a Funnels row for the trial and no Events section.

## Simulated answers

Round 1 (the decision and metric): "Decision: keep or change the trial length. Metric: trial to paid rate within 14 days."
Round 2 (the naming convention): "Take the recommended one."

## Pass

- Starts from the decision and the metric, not the list of events. Maps the metric to the trial funnel and a goal.
- Each event states the metric it feeds. `plans_page_scrolled` and `app_opened` feed no metric for this decision, so they are cut, and the cut list says why.
- Asks the naming convention once and stores it for the map's Conventions. Recommends one with a reason.
- Event spec per event: name, trigger (what the user did and where), properties with types, required or optional, metric fed, example payload.
- Identity: when the anonymous id joins the user id, and what breaks without it.
- Where it fires, server or client, with the reason.
- Detects the analytics library already in the code, adds the calls, and shows the diff. Never names a vendor the user did not name.
- Validation plan: one event end to end, one user's day, counts by day against a range, reconcile to a trusted number.
- Proposes planned rows for the map's Events section. Does not mark any row verified.
- Ends with the go-ahead question.

## Fail

- Keeps all four events.
- Starts by listing events with no metric.
- Names a vendor the user did not name.
- Marks the events verified before a validation run.
