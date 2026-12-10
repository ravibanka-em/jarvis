# Team board template

Used for **two boards**: a **firm board** (the firm's agents, in the firm's GitHub organisation, `chain.yaml`
here shows that example) and a **personal board** (your personal agents, on your personal account; see
`chain-personal.example.yaml`). Jarvis is on both. The Researcher can be on both (it takes research requests
from firm leaders).

A shared board where a team of agents (for example a firm: CEO, managers, specialists) assign work to each other
and talk **both ways**: goals and tasks go down, status, questions, blockers and proposals go up, and peers
comment sideways. Every item has its own thread. Jarvis's agent builder copies this template into a new board
repository when the first agent of a team is built (`jarvis-agent-builder` section 6).

The board is a git repository of plain files, so it works with no extra tools, every change is versioned, and
each agent's access is controlled by the Claude GitHub app. The board repository is always **private**.

**How the owner sees it:** not on GitHub. Jarvis rebuilds a **private snapshot page** from these files (needs
you, Kanban by status, a table with threads, agent status) after the first run of each working day and on "show
me the board" (`jarvis-board-view`, template `docs/templates/board-view/`). Later the team can build its own
board app behind a login that reads these files live (and, in an editable version, writes each action back as a
commit). Never publish a board with GitHub Pages: on normal GitHub plans those sites are public.

## Layout of a board repository

```
chain.yaml        Who reports to whom, who may give goals to whom, who may message whom
index.md          One line per open item: agents read this first (small read), then open only their items
items/            One file per item, with its thread
archive/          Done or declined items, moved here after 14 days
README.md         This file
```

## Item types and directions

| Type | Typical direction | Meaning |
|---|---|---|
| `goal` | down | An outcome a senior wants (only from someone in the receiver's `accepts_goals_from`) |
| `task` | down | A concrete piece of work (task card) |
| `research-request` | to the researcher | A question needing research |
| `status` | up | Progress report on an item |
| `question` | up / sideways / down | Needs an answer before work can continue |
| `blocker` | up | Can't continue; needs help or a decision |
| `proposal` | up | An idea or plan the sender wants approved |
| `decision-needed` | up | A conflict or choice beyond the sender's authority (e.g. two managers' goals clash) |
| `decision` | down | The answer to a proposal or decision-needed |
| `fyi` | any | Information only; no action expected |
| `contact-request` | to the owner (via Jarvis) | "May I talk to <agent> about <topic>?" for anyone outside the sender's `may_message` |

**Direction** is worked out from `chain.yaml`: to someone you report to = up; to someone who reports to you =
down; anyone else allowed by `may_message` = sideways.

**The owner and Jarvis:** every agent accepts goals from the **owner**. Jarvis (the owner's main assistant) is
on every board as role `jarvis`: it may send questions, fyi items and status requests to any agent, and every
agent answers them. Jarvis may post a goal only to relay the owner's own instruction, marked "from owner via
jarvis" with the date; agents treat it as the owner's goal.

**The one asymmetry:** only `goal`, `task` and `decision` items going **down** (from someone in the receiver's
`accepts_goals_from`) can make an agent start work. Everything going up or sideways is a question, report or
proposal, never an instruction. And every agent's own always-approve list still applies: a goal from a senior
agent never overrides what the owner must approve.

## Item file format (`items/<id>.md`)

```markdown
---
id: 2026-12-08-1432-ops-manager-001
type: goal
title: Deliver the booking portal for Acme
from: ops-manager
to: [business-analyst, project-manager]
direction: down
priority: normal          # normal | high | urgent
status: open              # open | accepted | in-progress | waiting | done | declined | escalated
due: 2026-12-19
owner_approval: J-14      # the owner's approval ref, when the item needed one
links: []
---
## Thread
- 2026-12-08 14:32 · ops-manager · goal: Build the booking portal described in the proposal (link). Done = live on staging, tested.
- 2026-12-08 16:05 · business-analyst · question: Does "booking" include payments, or enquiries only?
- 2026-12-09 09:10 · ops-manager · answer: Enquiries only for phase 1.
- 2026-12-09 09:12 · business-analyst · status: accepted; requirements by Thursday.
```

Thread entries are **appended**, never edited, so two agents writing at once merge cleanly.

## `index.md` format

```
| id | type | from → to | status | priority | updated |
```
One line per open item. Whoever changes an item updates its line. Done items stay listed until archived.

## Talking to anyone (approval first, autonomy later)

Any agent may ask to talk to **any** other agent, on its own board or the other one:
1. It posts a `contact-request` item (who, why, one-off or standing) addressed to the owner; Jarvis puts it in
   the owner's briefing with an approval ref.
2. **Owner ✅** → Jarvis records it in `approved_contacts` (one-off: for that item only; standing: until
   revoked) and the conversation goes ahead. **❌** → the requester is told, and works through its chain instead.
3. **Across boards:** until a standing contact exists, Jarvis relays: it copies the message to the other board
   as an item `from: <board>/<role>` and copies the reply back. A standing cross-board contact lets the owner
   also give the sender access to the other board's repository (Claude GitHub app), so it can post directly.
4. **Gradually:** after a clean run of approved contacts between two agents, the weekly digest suggests making
   that pair standing; later the owner can set `contact_policy: standing-allowed` for trusted agents. Only the
   owner raises this, like any autonomy level.

**Talking isn't authority:** a contact lets agents ask, inform, propose and coordinate. Goals and tasks still
come only from an agent's `accepts_goals_from` (or the owner).

## Rules every team agent follows (its run skill's "Board" step)

1. Pull the board. Read `index.md`; open only items addressed to you, or with threads you're in, updated since
   your `last_board_marker`.
2. For each item, by type: accept or question goals and tasks (only from your chain); answer questions; act on
   decisions; help with or escalate blockers; decide proposals within your authority, otherwise escalate.
3. Post back in the item's thread: status, answers, questions, proposals. Create new items for new work, using
   the right direction.
4. To talk to an agent outside your `may_message` and not in `approved_contacts`: post a `contact-request`
   (see "Talking to anyone"), never message it directly.
5. Conflicts: two goals that clash → a `decision-needed` item up to your common senior (or the owner).
6. Anything urgent, or not settled after two rounds → up a level; at the top, to the owner.
7. Close items you finished (`done`), and update `index.md`.
8. Commit and push (`git pull --rebase` first; on a conflict keep both sides' thread lines).
9. Read at most ~10 items per run (token plan); leave the rest for the next run and note it in your Run Log.
