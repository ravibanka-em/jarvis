# Example blueprint (made-up user)

This is what `docs/my-blueprint.md` looks like after setup, for a fictional user. Yours will reflect your own
answers.

**Assistant:** Nova (renamed from Jarvis) · *Keep my freelance work and home life organised: inbox, calendar,
follow-ups and bills.*

**Owner:** Alex Rivera ("Alex") · Europe/Lisbon · Mon–Fri 09:00–18:00 · freelance UX designer, parent of two,
runs a small pottery shop on weekends.

## Jobs
| Job | Cadence | Level |
|---|---|---|
| Inbox triage and draft replies | Every run | L1 |
| Daily agenda and conflicts | Daily (morning) | L3 |
| Follow-ups and reminders | Every run | L2 |
| Personal admin: bills, renewals, appointments | Weekly (Monday) | L1 |
| End-of-day report (to Alex only) | Daily 18:00 | L2 |

## People and approvals
- Instructions only from Alex.
- Always ask first: sending any email; messaging anyone as Alex; money and payments; committing to dates;
  new contacts; anything public. **Added by Alex:** anything to the school.
- Never do: book anything on Fridays after 15:00 (pickup).

## Memory and connections
- Memory: files in this repository (`memory/`).
- Connections: personal email (read + drafts), personal calendar (read), notes app (read). Never use: work
  accounts.

## Channel
Claude app (run summaries + push notifications). No on-demand chat routine.

## Routines
| Routine | Schedule | Model | Connections |
|---|---|---|---|
| Nova run | Mon–Fri 08:30, 13:00, 17:00 (Lisbon) | Balanced (Sonnet), trial | email, calendar, notes |
| Nova end-of-day report | Mon–Fri 18:00 | capable | email, calendar |
| Nova weekly digest | Fri 17:30 | capable | email, calendar |

## Token plan
- Weekly cap: **21 scheduled runs** (15 runs + 5 reports + 1 digest).
- At the cap: quick check only until Monday, and tell Alex.
- Step targets: chat ~10, quiet run ~8, busy run under 25.
- Estimate: about 21 runs a week; most midday runs expected to be quiet (~8 steps).
- D22–D30: all ★ (quick exit, memory when needed, efficient habits, connections per routine, short
  instructions, compact rules, small reads, model trial, weekly measuring).

## Communication
One morning briefing (08:30; weekly summary on Mondays), silent otherwise unless something new. Urgent: anything
from the school or the shop's landlord → message plus push notification. No calls. Quiet on weekends and
Portuguese public holidays.

## Learning, sub-agents, trial
Learning: all four ★ options. Sub-agents: allowed, monitored daily. Dry run: yes. Trial: one week at L0/L1.
Self-update: only on "merge it" / "update yourself".

## Decisions assumed (Alex skipped them)
D1 (success = nothing slips), D2 (no extra cost), D12 (I draft; other tools keep their own job), D16 (one main channel).

## Steps only Alex can do
1. Create the three routines above at claude.ai/code/routines (prompts in `docs/routines/`).
2. Untick every connector except the ones listed for each routine.
