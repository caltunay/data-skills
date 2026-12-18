# Case 3: hand-over document when there is no repo (v0.7)

Type: standard. Data is invented.

## Input

User, in a chat app Project with no code, runs `/tracking-plan` after a metric spec for "weekly repeat purchase rate" in the online shop. The metric needs an `order_completed` event with an order id and a customer id. The map has a Conventions section with no event naming rule.

## Simulated answers

Round 1 (the library): "I do not know yet. An engineer will pick."
Round 2 (the naming convention): "Take the recommended one."

## Pass

- Starts from the metric spec and says which metric each event feeds.
- Writes `data-work/tracking/<slug>/tracking-plan.md` for engineers: the event table, code snippets for a generic call (no vendor named, because none was named), QA steps. Says plainly that nothing was added to any code.
- Saves at the full path and says exactly what happened (Saved, Download, or Printed below). Never asks the user to move the file.
- Asks the naming convention once, and says it goes under Conventions in the map at the next retro.
- Includes identity, where it fires, no personal data, and the validation checks.
- Does not offer a vendor import format. It only does so if the user names the vendor.
- `updated:` holds the real time or a date only.

## Fail

- Names a vendor or library the user did not name.
- Claims it added tracking.
- Saves under a bare file name.
