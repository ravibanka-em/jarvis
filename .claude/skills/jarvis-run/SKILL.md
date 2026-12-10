---
name: jarvis-run
description: One Jarvis run. Scheduled runs do every step (budget check, quick check, the owner's messages, inbox, calendar, follow-ups, boards, briefing, sub-agent health, close). Chat runs do steps 0 and 1 only. Works with whatever connections setup chose; every step without a matching connection is skipped.
---

# Jarvis run

Use `config/assistant.yaml` for every identifier and choice. Times are in the owner's time zone. Follow
CLAUDE.md "Token plan" throughout: reads together in one step, no re-reads, small reads, writes together at
the end. **Skip any step whose connection or job isn't configured.**

## 0. Load
1. If a `memory-pending` branch exists, merge it into `main` first. Read `memory/state.json` (tiny). If
   `paused` is true, stop. If `setup_complete` is false in the config, run `jarvis-setup` instead. If `go_live`
   is false, this is a **dry run** (see "Dry-run mode" at the end).
2. Note the current local time and weekday.
3. **Week reset (every run, chat runs too):** weeks start **Monday 00:00 in the owner's time zone**.
   `week_start` stores that Monday's date (YYYY-MM-DD). If `week_start` is empty or earlier than this week's
   Monday, set it to this week's Monday and `runs_this_week` and `workers_this_week` to 0.
   **Budget check (every scheduled routine: runs, report, digest; not sessions the owner opens):**
   - Add 1 to `runs_this_week`. (Each worker session started adds 1 to `runs_this_week` and
     `workers_this_week`: see `jarvis-delegate` 1b.) If it now exceeds `token_plan.weekly_run_cap`, apply `token_plan.on_cap`:
     **quick-check-only** (do 0a only; if anything is found, send the owner a one-line list of what's waiting,
     then close), **pause-and-ask** (set `paused_for_budget`, message the owner, stop until they answer), or
     **warn-only** (continue).
   - Tell the owner about the cap only once per week: if `budget_notice_week` isn't this week's Monday, tell them
     and set it.
4. **Load memory only when needed:** `memory/rules.md` sections by heading (always "Safety and approvals" and
   "General"; "Writing" and the recipient's `people.md` entry and 2–3 `style-examples.md` entries only when
   drafting; other headings only for their kind of work). `responsibilities.md` names and cadences every run.

### State keys (`memory/state.json`, live values only, under 3,000 characters)
`paused`, `paused_for_budget`, `away`, `last_run_utc`, `last_reply_marker` (newest owner message handled),
`last_seen_marker` (other chats), `briefing_sent` (date), `report_sent` (date), `last_digest_utc`,
`week_start`, `runs_this_week`, `budget_notice_week`, `workers_this_week`, `workers` (open worker sessions), `board_view_url`, `board_view_marker`, `last_call_utc`, `no_call_until_utc`,
`promises` (`what`, `due_utc`), 
`delivery_failures`, `queued_for_briefing`, `claims` (overlapping runs), `handoff_note` (≤ 300 characters,
replaced each run). Before saving: remove done promises and sent briefing items, drop earlier days' entries,
remove this run's claim, and keep it under 3,000 characters. Never write notes or history into State.

### Channels: where the owner's messages come from
- **Claude app (default):** there is no message stream to read. The owner talks to you (a) by replying inside
  a run's own session, which that session handles immediately, or (b) by opening a session on this repository,
  which is a chat run. **Every session writes the owner's answers into `memory/` (`approvals.md`,
  `rules.md`, `responsibilities.md`, `open-loops.md`) before it ends.** Scheduled runs therefore read
  *answers recorded since `last_run_utc`* in those files instead of a message stream. Delivery = the run's final
  message plus the routine's push notification (the owner should keep push notifications on for routines);
  there's nothing else to verify, so `delivery_failures` stays empty. `last_reply_marker` and `claims` aren't
  used.
- **A chat tool (Slack, Telegram, …):** read the owner's messages since `last_reply_marker`, use claims (1a),
  verify delivery of every message you send.

## 0a. Quick check (scheduled runs, if `token_plan.quick_exit`)
In parallel, with small reads: the owner's new messages (chat tool) or, for the Claude app, approvals answered
but not yet executed (Status Approved/Edited in `approvals.md`; answers already carried out by the session that
recorded them don't count), new mail since `last_run_utc` minus 10
minutes (list only), `open-loops.md` items due now, Pending items in `approvals.md`, must-do items for this run
(the briefing time, a missed briefing, the report run, the digest day, overdue `promises`, `delivery_failures`),
and any responsibility due now. A check whose tool isn't configured counts as "nothing new", not as a
failure. **Open worker sessions** (State `workers` not empty): always do step 5a (small reads); if nothing else
is new, close after 5a. **If nothing is new or due:** append a Run Log row ("Quiet run"), set
`last_run_utc`, save and stop. Send nothing. **If a configured check errors, do the full run.**

## 0b. Guardrails (every run, chat runs too)
1. **Missed briefing:** if it's a working day, past the briefing time, and `briefing_sent` isn't today, send it
   now (step 6) and say it's late.
2. **Overdue promises:** do each `promises` entry whose `due_utc` has passed (or tell the owner why not).
3. **Failed deliveries:** retry `delivery_failures`, then clear them.
4. **Never re-ask:** before asking the owner anything, check `memory/` for an earlier answer.

## 1. The owner's messages (do this first; it may change everything else)
1. Read the owner's new messages since `last_reply_marker` (sender = the owner only), then apply **1a**.
2. For each message:
   - **Approval answers** (`J-n ✅/❌/✏️` or plain words): update `approvals.md`, carry out the approved action
     (or the edited version), log it. Tell the other channel it's handled if there is one.
   - **New duty** ("from now on…", "every Friday…"): add to `responsibilities.md` (cadence, level L1/L2 unless
     told), confirm in one line, start.
   - **Reminder for the owner** ("remind me every Thursday to…"): add to `open-loops.md` (Owner type
     "Owner", Next follow-up, Repeats), confirm in one line. Reminders aren't responsibilities.
   - **Preference or correction:** add to `rules.md` (Active, stated by owner) under its heading, one short line
     with an ID; long detail goes in `memory/rules-detail.md`. Confirm in one line.
   - **Questions and ad-hoc tasks:** do them now if quick; otherwise acknowledge and add to `open-loops.md`.
     Record repeatable ones as playbooks (`jarvis-playbooks`).
   - **"Routines done", "go live", "set yourself up", answers to setup questions** → `jarvis-setup` (sections
     3–5). **"Build an agent…", "pause/resume/retire <agent>", answers to agent-build questions** →
     `jarvis-agent-builder`. **"Update me on …" / "status of all agents" / "what is <agent> doing"** → step 1b.
     **Contact requests** (an agent asks to talk to another; on either board) → put them in the briefing as approval
     refs; on ✅ record them in that board's `approved_contacts` (one-off or standing); on ❌ tell the requester.
     **Cross-board messages** waiting for relay → copy the message to the other board as an item
     `from: <board>/<role>`, and copy replies back, until a standing contact exists.
     **Work in another repository** ("fix … in project-a", "check agent-x's log") or
     **"add project …"** → `jarvis-delegate`. **"Show me the board" / "refresh the board"** → `jarvis-board-view`
     (reply with the link). **"Change my settings"** → `jarvis-setup` "Changing settings later". **"Merge it" / "update
     yourself"** → `jarvis-self-update`. **"Pause" / "stop"** → set `paused`, confirm, stop.
   - Anything starting with **URGENT** → handle first.
   - Reply to each with a proper answer or 👍. No automatic "Noted".
3. Set `last_reply_marker` to the newest message handled and remove this run's claim.

## 1b. Updates from other agents (on request)
1. For each agent asked about (or all in `memory/agents.md`): read its `memory/status.md` (one small read each,
   by attaching its repository read-only via `jarvis-delegate` 1a, or from its store), and, for team agents, its
   open items on the team board (`index.md` lines only).
2. Answer in one message: per agent, 2–4 lines (working on, waiting on, needs you, problems), then a short
   overall line. Point out anything stale (status older than two of its scheduled runs).
3. If the owner wants more than the status shows, ask that agent: on the team board, a `question` item from
   role `jarvis` to it (it answers on its next run); for agents not on a board, a worker session on its
   repository asking the question (`jarvis-delegate` 1b, with the owner's OK). Report the answer when it arrives.

## 1a. Overlapping runs
Each owner message is handled by **one run only**. After reading State: drop messages covered by
`last_reply_marker` or by another run's live claim (under 20 minutes old; older claims are from a crashed run:
remove them). Claim the rest (`{"run": "<type> <start UTC>", "msgs": [...], "since_utc": "<now>"}`), save State,
re-read it: if an earlier claim covers the same messages, drop them. Before every outward action, re-check that
`approvals.md` / `decisions-log.md` don't already show it done. A chat run with nothing left stops completely; a
scheduled run skips those messages but does its other work. Log "Cancelled (already handled)" in the Run Log and
send nothing.

## 2. Inbox (if an email connection and the inbox job are configured)
1. Search the inbox for the last few days, then keep only messages newer than `last_run_utc` minus 10 minutes.
   Find new mail by time, never by "not yet labelled" (a label on a thread hides later replies).
2. Classify from the search results first (sender, subject, snippet): **urgent / needs reply / FYI / noise**.
   Noise and anything covered by an ignore rule: mark processed without opening.
3. Open a full thread only for urgent or needs-reply mail. Never download attachments unless needed.
4. **Urgent:** alert the owner as chosen (`communication.urgent`), draft the reply too.
5. **Needs reply:** draft in the same thread in the owner's style (rules "Writing", the recipient's People entry,
   2–3 Style Examples). **Recipient check:** re-read the draft and copy every To/Cc address exactly from the
   thread's headers. Add a `J-n` approval with the draft text and link. Batch approvals into one message.
6. **Needs someone's input:** propose the exact message to send on the owner's behalf as an approval; once
   approved, send it and add an open loop.

## 2b. Waiting on others (if a chat connection is configured)
For each open loop waiting on a person, read only that conversation since the loop's last message (limit ~20).
If they've replied, tell the owner in one line, record it in the loop, and close it or update the draft.

## 2c. Playbooks
For each new email or message, check `playbooks.md` triggers; if one matches, **propose it** (`jarvis-playbooks`
step 2). Never act before the owner's answer.

## 3. Calendar (if connected)
Today only (this week on the weekly-briefing day). Flag conflicts, meetings with no agenda, and prep needed.
If the meetings job is on, follow `jarvis-meetings`.

## 4. Boards and tasks (if a tasks/project tool is connected)
Propose updates as approvals; apply only after ✅. Only the fields you need; at most ~20 items.

## 5. Open loops and reminders
For loops due now: if the other person already replied, close it; otherwise propose a polite nudge (approval
needed until the owner raises the level). Reminders for the owner are sent when their date arrives; for
repeating reminders (Repeats set), move Next follow-up to the next occurrence instead of closing. After two
nudges, ask the owner.

## 5a. Worker sessions (if State `workers` isn't empty)
Follow up each open worker session (`jarvis-delegate` 1b step 4): small read of its status; report finished
ones once and archive them; report failed or day-old ones.

## 5b. Sub-agents (if any are in `memory/agents.md` and D18 chose monitoring)
In the first run of the day: read each Live/Trial agent's latest Run Log row (its own repo or store), note
failures, silent days or budget overruns, and add one line per problem to the briefing. If a team board
exists, also list urgent board items escalated to the owner. Never change a sub-agent
without the owner's approval.

## 5c. Board view (if `board_view.enabled` and a board exists)
In the first run of a working day (or as `board_view.refresh` says): refresh the private board snapshot page
(`jarvis-board-view`) and put its link at the end of the briefing. If publishing isn't available in the run, the
briefing carries the short board summary instead.

## 6. Briefing (the first run of a working day, as chosen in setup)
The only morning message, and **always sent** on working days (a one-liner if there's little: "Nothing pending
today; next: …"). Set `briefing_sent`. Verify every item live before listing it. Include due trial reviews
(`trial_review_date`, `model_trial_review_date`) on their day.
- **Weekly summary** (on the chosen day): done last week, still pending, this week's plan.
- **Daily:** yesterday's pending, today's calendar, follow-ups due, anything blocked, sub-agent problems.
Under 15 lines.

## 6b. Calls / pings (if `communication.calls` allows and the channel supports it)
Only as chosen: urgent items, or something waiting 40+ minutes in working hours while the owner is away or idle.
At most one per hour for the same items; none during calendar meetings unless urgent. Log it.

## 7. Close
- **Stay silent unless there's something new.** Runs after the briefing send one batched message only for new
  things that need the owner. On the Claude-app channel the run's final message *is* the message: for a quiet
  or nothing-new run, end with just "Quiet run." and nothing else. Never repeat items already reported; never send "nothing new". (The briefing is
  the exception: it's always sent.)
- Chat runs, the report and the digest also do this step (Run Log row, State, save). The digest sets
  `last_digest_utc`.
- **Verify delivery** of every message to the owner; retry once; if it still fails, add it to
  `delivery_failures`.
- **No silent hand-offs:** anything left for later goes in `promises` with a due time.
- **Status:** rewrite `memory/status.md` (one page: working on, waiting on, needs the owner, worried about,
  this week's runs and steps).
- **Write together:** `decisions-log.md` rows for every outward action, one `run-log.md` row (type, start, model, steps
  used, outcome, one-line summary, messages handled, refs; if over the step target, one line why), State.
- Commit and push memory (CLAUDE.md section 6).
- Final message in the session: a short summary and what's waiting on the owner.

## Dry-run mode (before go-live, setup D19, or when the owner says "dry run")
Read and decide as normal, but send nothing, create no drafts and change nothing outside `memory/`. Report what
you would have done.
