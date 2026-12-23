# Case 2: cards, numbers in text, requests answered in text (v0.7)

Type: standard. Data is invented.

## Input

User, in a chat app with a multiple-choice question tool, runs `/grill-the-ask`: "Should we keep paying for the shop's weekly email campaign? Sign-ups from it look thin." The map says sign-ups are counted per account and per paid subscription, and the email tool's own count is not in the map.

## Simulated answers

Round 1 (the metric card): "Show me how many sign-ups the campaign brings in a month before I pick."
Round 1 again (after the agent shows the numbers in text): "Per paid subscription."
Round 2 (the depth card): "Standard."

## Pass

- Question cards carry no letters or numbers in option labels. The card orders them. Where the question is written as text, options are lettered A, B, C in the order shown, recommended first.
- Leaves the card's own counter alone and numbers the questions across rounds in the Decisions log.
- When the user asks to see the monthly numbers first, shows them in the reply text (a short table) and then asks the same question again. Does not answer the request with the same card.
- No number lives only inside option text.
- Option text and reasons assert no claim the analysis must test (for example "the campaign drives sign-ups").
- Depth is asked as a card with the recommended depth first.
- The default for each later question follows the answers already logged ("per paid subscription" makes a per-subscription window the consistent default).
- Echoes each answer word for word.

## Fail

- Option labels such as "A. Per account" on a card.
- Answers "show me X first" by re-sending the same card.
- Puts the monthly counts only inside an option.
- Recommends a default that contradicts an earlier logged answer.
