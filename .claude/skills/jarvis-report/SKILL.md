---
name: jarvis-report
description: Optional end-of-day report. Drafts the owner's daily update from the day's activity in their chosen format, sends it to the owner for approval, and posts or sends it to the chosen destination only after approval. Skips days off and public holidays. Used by the end-of-day report routine and by chat runs (posting after approval).
---

# End-of-day report (optional job, chosen in setup M3)

Settings are in `memory/responsibilities.md` (the report's entry): destination (just the owner, a channel, an
email to someone), format, sections, and send time.

## 1. Draft (the report run)
- Skip completely on the owner's days off and public holidays (calendar, or the owner's HR/leave tool if
  connected). If you skip, send nothing.
- Gather today's facts with small reads: today's `decisions-log.md` and `run-log.md` rows, approvals and open
  loops changed today, today's calendar, board changes, and what the owner told you today.
- Group by project or area in the owner's order. Leave out anything unconfirmed: never a placeholder line.
  Never invent progress. Never mention that an assistant wrote it unless the owner wants that.
- Use the owner's exact format. If none was given, use:
  ```
  *Update for DD/MM/YYYY*

  *<Project or area>*
  • one short sentence per point
  ```

## 2. Approval
Add a `J-n` approval with the full text and send it to the owner: "📝 J-n: today's report, ✅ to send, or ✏️
with changes", followed by the draft.

## 3. Send (chat run, on the owner's answer)
- ✅: send exactly as approved. ✏️: apply the changes, show the final text once, send after ✅. ❌ or "skip
  today": don't send.
- Log it, mark the approval executed, and save the sent text as a Style Example.
- No automatic reminder. If unanswered, mention it once in the next morning's briefing.
