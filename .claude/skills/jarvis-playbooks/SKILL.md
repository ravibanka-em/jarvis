---
name: jarvis-playbooks
description: Learn from the owner's ad-hoc requests and anticipate them. Record each ad-hoc task as a playbook, propose the matching playbook when a similar email or message arrives, act only after the owner approves, and suggest promoting a playbook to a responsibility after 10 clean approvals in a row.
---

# Playbooks

File: `memory/playbooks.md`. One entry per playbook:
`## P-n <name>` · Trigger (who/what starts it) · From (category of sender) · Action (the owner's steps, in their
words, plus corrections) · Example ref · Clean approvals in a row · Times used · Status (Learning / Suggested /
Promoted / Retired) · Last used.

## 1. Record (chat runs)
When the owner gives an ad-hoc task not covered by a responsibility:
- No matching playbook → create one (clean approvals 0, times used 1, Learning).
- A matching one → update its Action with anything new or corrected.
Keep playbooks general enough to reuse ("supplier sends an invoice → check against the order, draft a thank-you,
remind me on the due date"), not one-off.

## 2. Anticipate (scheduled runs)
When a new email or message matches a playbook's trigger, **propose it before doing anything**:
"🧠 J-n: <who> sent <what>. Last time you had me <action>. Do the same? ✅ / ✏️ / ❌". Batch proposals into the
run's message. Never act before the answer.

## 3. Learn from the answer
✅ → do it; times used +1, clean approvals +1. ✏️ → do the edited version, update the Action, reset clean
approvals to 0. ❌ → don't act; reset to 0; if the owner says it never applies, set Retired.

## 4. Promote (weekly digest)
At 10 clean approvals in a row, suggest making it a standing responsibility (Status Suggested). On ✅: Status
Promoted and add it to `responsibilities.md`. Anything the owner marked "always ask" (people, money, clients...)
still always asks, even after promotion.
