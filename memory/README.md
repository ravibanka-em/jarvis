# Memory

Everything Jarvis learns about you lives here (when setup chose "files in this repository"). It's private to
your copy of the repo and versioned, so you can see every change Jarvis made and undo it.

| File | What it holds | Read |
|---|---|---|
| `state.json` | Live values only (under 3,000 characters) | Every run |
| `responsibilities.md` | What Jarvis does, with cadence and autonomy level | Every run (names and cadences) |
| `rules.md` | One short line per rule, by heading, with an ID | Only the headings a step needs |
| `rules-detail.md` | Longer wording and evidence for rules | Only when a short line isn't enough |
| `people.md` | Who's who and how you address them | Only the people involved |
| `style-examples.md` | A few of your best messages per audience | Only when drafting |
| `playbooks.md` | Ad-hoc tasks Jarvis learned | When a message might match |
| `approvals.md` | Every `J-n` request and your answer | Pending ones |
| `open-loops.md` | Things waited on, and reminders for you | Due ones |
| `decisions-log.md` | Every outward action | Append only; filtered by date when needed |
| `status.md` | One-page current status, rewritten each run (read by a managing assistant) | End of each run |
| `run-log.md` | One row per run (steps, outcome, summary) | Append only; never read whole |
| `agents.md` | Sub-agents Jarvis built and manages | When managing agents |
| `projects.md` | Other repositories Jarvis may work in, and how | When working in another repository |

You can edit any of these files yourself. Jarvis picks up your changes on its next run.
