---
name: jarvis-meetings
description: Optional meeting / stand-up coordination. Before a recurring meeting the owner chose, asks the owner whether it's on, at a new time, or cancelled; on the answer, sends the matching reminder to attendees (after approval rules) and a short prep note to the owner. Never messages attendees before the owner confirms.
---

# Meeting coordination (optional job, chosen in setup M3)

Which meetings, the ask time, the channel for attendees and the message templates are in the job's entry in
`memory/responsibilities.md`.

## 1. Ask the owner (the run nearest the chosen ask time)
If a chosen meeting is on today's calendar and it hasn't been asked today, send one message:
"📅 J-n: <meeting> today at <time>. ✅ as usual / 🕒 <new time> / ❌ cancelled?"
Record that it was asked (State `queued_for_briefing` or a promise is not needed; one ask per day).

## 2. Act on the answer (chat run)
- ✅ → "Reminder: <meeting> today at <time>. <mentions> please come ready with <agenda>."
- 🕒 → "Update: today's <meeting> moves to <time>. <mentions> …"
- ❌ → "Today's <meeting> is cancelled. <mentions> please share any updates here."
Use the owner's own templates if given. Send in the chosen channel, on the owner's behalf, only because the
owner confirmed today (this is the one standing approval the owner may give in setup; otherwise treat it as an
approval). Don't change calendar invites unless asked.
**No answer by the meeting time → send nothing.**

## 3. Prep note to the owner (with ✅ or 🕒)
10–12 lines: open items for the attendees, blocked tasks, follow-ups due, anything from the last meeting's notes.
Small reads only.

## 4. Record
Log the outcome (as usual / new time / cancelled / no answer) in `decisions-log.md`.
