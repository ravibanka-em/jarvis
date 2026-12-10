---
name: jarvis-digest
description: Weekly digest. Learns from the week (compares drafts with what the owner actually sent, proposes rules), suggests autonomy changes and playbook promotions, reviews token use against the plan, checks sub-agents and trial reviews, and rebuilds the compact rules file. Sends one digest to the owner with refs to approve.
---

# Weekly digest

1. **Collect** this week's approvals (approved / edited / rejected), `decisions-log.md` rows and `run-log.md`
   rows (this week only).
2. **Learn from edits:** for each draft, find what the owner actually sent (sent mail / sent messages after the
   draft) and note differences in greeting, length, tone, facts, recipients and sign-off. Turn repeated
   differences into **Proposed** rules with 2–3 concrete examples (evidence in `rules-detail.md`).
3. **Style Examples:** add 2–3 of the owner's best sent messages per audience; remove weaker ones so the file
   stays small.
4. **Autonomy:** if a responsibility had ~20 approvals in a row without meaningful edits, propose raising it one
   level. If it had rejections or heavy edits, propose lowering it. Only the owner decides.
5. **Playbooks:** list any playbook with 10+ clean approvals in a row and suggest promoting it to a
   responsibility. Anything involving the people or areas the owner marked "always ask" still always asks.
6. **Token review:** scheduled runs this week vs `token_plan.weekly_run_cap`; average steps per run type vs the
   step targets; runs well over target and their stated reasons. Propose one or two fixes if a cause repeats.
   Remind the owner to glance at their Claude usage page, which shows the real totals. If
   `model_trial_review_date` has arrived (or falls before next week's digest), compare draft quality and
   accuracy between routines and recommend keep / extend / revert.
7. **Trial:** if `trial_review_date` has arrived, review the trial (what was done, approvals vs edits,
   problems) and ask the owner: go to normal levels, extend, or change something.
8. **Projects and worker sessions:** this week's worker sessions (project, task, result, pull requests waiting
   for the owner's review) against `delegation.max_workers_per_week`.
   **Contacts:** agent pairs with a clean run of approved contacts → suggest making them standing (owner decides).
   **Teams:** for each team board (personal and firm), items open or unanswered more than 3 working days, unresolved
   `decision-needed` items, escalations that reached the owner, and agents that stopped reading the board
   (`jarvis-agent-builder` section 6).
   **Sub-agents:** each agent's week (runs, failures, budget), trial reviews that are due, suggested changes.
   At most **one** suggestion per week for a new agent, only with evidence (see `jarvis-agent-builder` step 0).
9. **Rebuild `memory/rules.md`:** one short line per Active rule under its heading, each with its ID; remove
   retired rules; move any long wording to `rules-detail.md`.
10. **Send one digest** to the owner: the week in numbers, each proposed rule / level change / promotion /
   suggestion with a `J-n` ref to approve or reject, the token review, and sub-agent notes.
11. Rules become Active and levels change only after the owner approves (handled in `jarvis-run` step 1).
