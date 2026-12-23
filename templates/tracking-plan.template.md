format: v1
updated: YYYY-MM-DD HH:MM

# Tracking plan: <title>

Status: planned | live | verified

## Decision and metrics

| decision | metric | metric definition (one line) | goal or funnel it serves |
|---|---|---|---|
| Keep or change the free trial length | trial_to_paid_rate | Trials that became paid within 14 days, over trials started | Funnel: trial |

## Naming convention

Object and past-tense action, lower snake case (for example `order_completed`). Stored in the data map under Conventions.

## Events

| event | trigger (what the user did, where) | where it fires | metric fed | status |
|---|---|---|---|---|
| trial_started | The customer starts a free trial on the plans page | server | trial_to_paid_rate | planned |
| subscription_started | The first paid charge succeeds | server | trial_to_paid_rate | planned |

Cut (feeds no metric): `plans_page_scrolled`, because no metric uses it.

## Event specs

### trial_started

- Trigger: the customer confirms the trial on the plans page.
- Fires: server side. Reason: the trial record is created there, and a client event can be blocked or lost.
- Properties:

  | property | type | required | note |
  |---|---|---|---|
  | customer_id | string | required | Id only |
  | plan_id | string | required | Id only |
  | trial_days | integer | optional | Length of the trial |

- Example payload:

  ```json
  {"event": "trial_started", "customer_id": "c_1042", "plan_id": "plan_monthly", "trial_days": 14}
  ```

## Identity

An anonymous id is set on the first visit. At sign-up the anonymous id is joined to the customer id, and every later event carries the customer id. Without the join, a visit before sign-up cannot be tied to the customer, so the funnel loses its first step.

## Personal data

Ids only. Do not send names, emails, phone numbers, addresses, free text or precise location in any property.

## Code snippets

<One snippet per event, for the library the code uses or the user named. Say "no library named yet" if none.>

## QA steps

0. Check whether these records already exist before anything is built.
1. One event end to end: trigger `trial_started` once, find it in the data with the right properties.
2. One user's day: every event for one customer, in order, ids joined.
3. Counts by day against an expected range, across the full window, with no gaps.
4. Reconcile to a trusted number where one exists (for example trials started against the trial table).

## Map rows to propose (Events section)

| event | trigger | properties | metric fed | status | verified | source |
|---|---|---|---|---|---|---|
| trial_started | Customer confirms the trial on the plans page | customer_id, plan_id, trial_days | trial_to_paid_rate | planned | | analyses/<YYYY-MM-DD>-<slug> |

## Open items

- <what is still to confirm, with the likely owner by role>
