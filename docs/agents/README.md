# Building your agents, step by step

These guides build the full plan in [`examples/it-firm-plan/`](../../examples/it-firm-plan/README.md): Jarvis as
the main agent, a personal lane, and an IT consulting and services firm run by agents. Adapt the names to your
own plan; the steps are the same for any agent.

## Who owns which repository

On **github.com/new** the **Owner** dropdown shows your personal account and any organisation you've created.
The rule: **personal things under your personal account; everything for the firm under the firm's
organisation.** Jarvis is personal, even though it manages the firm's agents too.

| Repository | GitHub owner | Environment | Guide |
|---|---|---|---|
| `jarvis` | **Personal account** | `Jarvis` | [01-jarvis.md](01-jarvis.md) |
| `personal-board` | **Personal account** | (none; read by the personal agents) | [02-friday.md](02-friday.md) |
| `agent-friday` | **Personal account** | `Friday` | [02-friday.md](02-friday.md) |
| `agent-research` | **Personal account** | `Research` | [03-researcher.md](03-researcher.md) |
| `agent-teacher` | **Personal account** | `Teach` | [03b-teacher.md](03b-teacher.md) |
| `agent-career` | **Personal account** | `Career` | [03c-career-coach.md](03c-career-coach.md) |
| `firm-board` | **Firm organisation** | (none; read by the firm agents) | [04-ceo-and-board.md](04-ceo-and-board.md) |
| `firm-ceo` | **Firm organisation** | `Firm-Leadership` | [04-ceo-and-board.md](04-ceo-and-board.md) |
| `firm-ops` | **Firm organisation** | `Firm-Leadership` | [05-operations-manager.md](05-operations-manager.md) |
| `firm-marketing` | **Firm organisation** | `Firm-Leadership` | [06-marketing-manager.md](06-marketing-manager.md) |
| `firm-sales` | **Firm organisation** | `Firm-Leadership` | [07-sales-manager.md](07-sales-manager.md) |
| `firm-finance` | **Firm organisation** | `Firm-Finance` (kept separate: accounting keys) | [07b-finance-manager.md](07b-finance-manager.md) |
| `firm-ba` | **Firm organisation** | `Firm-Delivery` | [08-business-analyst.md](08-business-analyst.md) |
| `firm-security` | **Firm organisation** | `Security` | [08b-cybersecurity-manager.md](08b-cybersecurity-manager.md) |
| `firm-pm` | **Firm organisation** | `Firm-Delivery` | [09-project-manager.md](09-project-manager.md) |
| `firm-design` | **Firm organisation** | `Firm-Delivery` | [10-designer.md](10-designer.md) |
| `firm-sysadmin` | **Firm organisation** | `Infra` | [11-system-admin.md](11-system-admin.md) |
| `client-<name>` (one per client project) | **Firm organisation** | `client-<name>` | [12-client-projects-and-workers.md](12-client-projects-and-workers.md) |

**Why:**
- **The firm owns its work:** client code, the board and the firm's agents stay with the firm if you add
  people, sell, or change accounts. Your personal assistant and personal agents stay yours.
- **Access stays separate:** the Claude GitHub app is installed **separately** on your personal account and on
  the organisation, each with its own list of selected repositories. Jarvis can use both, because both
  installations belong to you.
- **Private, always:** choose **Private** for every repository. Only the starter you copy Jarvis from is public.

**Environments** aren't on GitHub: they belong to your Claude account (claude.ai/code → environment menu), so
there's no owner choice for them.

## Before the firm agents: create the organisation
github.com → your avatar → **Your organizations** → **New organization** → the **Free** plan is fine to start →
name it after the firm → you're its owner. (Branch protection and production-environment approvals on private
repositories may need a paid organisation plan later; the System Admin will tell you when it matters.)

## Build order

| Step | Build | Guide |
|---|---|---|
| 1 | Jarvis | [01-jarvis.md](01-jarvis.md) |
| 2 | Personal board + Friday (personal email now, WhatsApp later, reminders) | [02-friday.md](02-friday.md) |
| 3 | Researcher, Teacher, Career Coach | [03](03-researcher.md) · [03b](03b-teacher.md) · [03c](03c-career-coach.md) |
| 4 | Firm organisation, CEO agent and firm board | [04-ceo-and-board.md](04-ceo-and-board.md) |
| 5 | Operations, Marketing, Sales and Finance managers (one at a time) | [05](05-operations-manager.md) · [06](06-marketing-manager.md) · [07](07-sales-manager.md) · [07b](07b-finance-manager.md) |
| 6 | Business Analyst, Cybersecurity Manager, Project Manager, Designer, System Admin | [08](08-business-analyst.md) · [08b](08b-cybersecurity-manager.md) · [09](09-project-manager.md) · [10](10-designer.md) · [11](11-system-admin.md) |
| 7 | First client project with developer and tester workers | [12-client-projects-and-workers.md](12-client-projects-and-workers.md) |

Each agent: create its repository (right owner) → give Claude access → environment → build it with Jarvis
("build an agent for …") → routines → dry runs → "go live" → one-week trial → review. **Finish one agent's trial
review before starting the next.**

## Every agent is a full copy of Jarvis
Jarvis's agent builder creates each agent **from the Jarvis starter itself**: the same setup, learning habits
(rules from your edits, playbooks, weekly digest, autonomy ladder), hard rules, safety nets and token controls.
Only its role, jobs and permissions differ, set by the interview. Workers (developers, testers) are short-lived,
so their "learning" lives in their role playbooks, which their starting agents improve from each worker's
lessons.

## Two boards, and talking to anyone
- **Personal board** (`personal-board`, personal account): Jarvis, Friday, Researcher, Teacher, Career Coach.
- **Firm board** (`firm-board`, firm organisation): Jarvis, the CEO, managers and specialists (and the Researcher
  for research requests).
- **How you see them:** both boards are private GitHub repositories of files. Jarvis turns them into a **private
  board page** (needs you, Kanban by status, item threads, agent status) after the first run of each working day
  and whenever you say "show me the board". Sample and template: `docs/templates/board-view/`. Later the firm can
  build its own board app behind your login. Never GitHub Pages: those sites are public on normal plans.
- **Any agent can ask to talk to any other agent**, on either board, with a `contact-request`. At first you approve
  each one (Jarvis puts it in your briefing); approved contacts are recorded; Jarvis relays messages between the
  boards; and after a clean run, the weekly digest suggests making a pair standing. Talking isn't authority:
  goals still follow each agent's chain.

## Basic roles now, detailed roles at build time
Each guide gives the agent's **basic role**. Give the detailed roles, responsibilities and activities when you
build it (interview question M3), or add them any time later by telling the agent "from now on…".

## Talking to all your agents through Jarvis
Every agent rewrites a one-page `memory/status.md` at the end of each run. Ask Jarvis **"update me on all
agents"** or **"what is the Sales Manager doing?"** and it reads those pages (and the firm board) and answers in
one message. For deeper questions it asks the agent on the board (role `jarvis`) or starts a short session on
its repository, with your OK.

## Every guide follows the same shape
1. Create the repository yourself, under the right owner, private and empty.
2. Add it to the Claude GitHub app on that owner.
3. Create or reuse its environment.
4. (Firm agents) make sure the firm board is in the GitHub app.
5. Build it with Jarvis, with suggested answers for the interview.
6. Create its routines.
7. Trial and go-live.

The suggested answers are starting points: change any of them during the interview.
