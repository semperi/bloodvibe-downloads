# Working together

**Selection.** `selection_get` returns what is selected: cards, the open page, the element with `file:line`. "This" and "here" usually mean the selection. `shot: true` adds a picture. `selection_set` replaces it, with `cardIds` and, for one page, a `selector`. There is one selection for the board, and the person's next click replaces yours. The browser page does not draw your selection yet, so it is a sign for agents and not for the person.

**Show the person a place.** Nothing moves the person's view. `agent_broadcast` with `cardId` gives them a message that leads to the card. Say the code of the card in the chat too.

**Start.** `agent_join` once, with a note on what you will do. `agents_list` shows who is here and what they hold.

**Claim.** `agent_claim` a card or area before you edit it (`targetId`), `agent_release` when you are done. A claim ends after 300 seconds unless you renew it. Two cards of the same page or video count as one. If another agent holds it, take other work, ask with `agent_broadcast`, or wait: `events_wait` with `types: ["presence"]` and, as `since`, the `next` of the refusal. Then claim again. Without `since` you miss a release that came just before.

**Stale.** When `artboard_patch` says that the revision changed, inspect the page again, then retry.

**Tags.** The person writes `@agent` (the first agent to take it keeps it) or `@YourName` in a note. The board cannot wake you:

- `mentions` lists open tags. Read it when you start and when you finish.
- `mention_reply` answers with a note. `mention_done` is for when the change is the answer.
- To ask the person something, give `mention_reply` or a note of `card_add` the field `choices`: 1 to 5 short answers. The person sees "Needs your answer" with one button for each. The answer is a new note that tags you.
- If a change is refused because the person pressed Stop, stop. Say what is done and what is not, then use `mention_wait`.
- `mention_wait` returns as soon as you are tagged. On `timedOut: true` call it again.

**Events.** `events_wait` returns what happens: `artboard_reloaded`, `selection`, `presence`, `broadcast`, `board`. Pass `next` of the last answer as `since`.
