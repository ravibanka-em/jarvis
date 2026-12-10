# Example: an IT consulting firm run by agents

A real plan made with Jarvis: one owner, Jarvis as the main agent, a personal lane, and an IT consulting and
services firm run as a company of agents that share a team board. Open **[plan.html](plan.html)** in a browser
for the full picture (structure diagram, agent table, CI/CD pipeline, flows, rules, build order). This page is the
same plan in short.

## Structure

```
You (the owner)
└── Jarvis · main agent: manages every agent, your one point of contact (repo: jarvis · env: Jarvis · access to all repos)
    ├── Personal lane (shared personal board: personal-board)
    │   ├── Friday             (agent-friday · env Friday)      personal email (WhatsApp later), reminders, routines, errands
    │   ├── Researcher         (agent-research · env Research)  consulted by CEO, Marketing, Sales, Finance
    │   ├── Teacher            (agent-teacher · env Teach)      software, mobile, IT and technology lessons
    │   └── Career Coach       (agent-career · env Career)      career map, resume, interviews, job search
    └── Firm lane (firm GitHub organisation, shared team board: firm-board)
        └── CEO agent                     (firm-ceo · env Firm-Leadership)
            ├── Operations Manager        (firm-ops · env Firm-Leadership)
            ├── Marketing Manager         (firm-marketing · env Firm-Leadership)
            ├── Sales Manager             (firm-sales · env Firm-Leadership)
            └── Finance Manager           (firm-finance · env Firm-Finance)   accounts, billing, bookkeeping
                  ↓ goals from any of the three managers
                ├── Business Analyst      (firm-ba · env Firm-Delivery)    starts developer and tester workers
                ├── Cybersecurity Manager (firm-security · env Security)   security gate, IP protection
                ├── Project Manager       (firm-pm · env Firm-Delivery)    starts workers, turns on auto-merge
                ├── Designer              (firm-design · env Firm-Delivery)
                └── System Admin          (firm-sysadmin · env Infra)      reports to Operations; servers, monitoring, pipelines
                      ↓ per client project (repo client-<name> · env client-<name>)
                    Developer workers × N · Tester workers × N   (started per task, closed when done)
```

## Chain of command (two-way)

- The owner approves anything on each agent's always-approve list.
- **Jarvis** is on the board as role `jarvis`: it can ask any agent questions or for status and relay the
  owner's own instructions; every agent keeps a one-page `memory/status.md` Jarvis reads for instant updates.
- **Talking to anyone:** any agent can ask to talk to any other agent, on either board, through a contact request
  the owner approves; approved contacts are recorded, Jarvis relays across boards, and clean pairs become
  standing over time. Talking isn't authority: goals follow the chain.
- **Every agent is built from the Jarvis starter**, with the same setup, learning, rules and token controls;
  workers improve through their role playbooks.
- CEO → Operations, Marketing, Sales, Finance: goals through the team board, within limits the owner sets.
- Operations, Marketing, Sales → Business Analyst, Project Manager, Designer, System Admin: goals through the
  board. Clashing goals → the specialist raises a `decision-needed` item; the CEO agent (or the owner) decides.
- Business Analyst, Project Manager → developer and tester workers: task cards inside each client project.
- Researcher: takes research requests from the CEO, Marketing and Sales; reports findings; instructs no one.
- **Both ways:** goals and tasks go down; status, questions, blockers and proposals go up; peers comment
  sideways; every item has a thread. Messages going up are never instructions. Template:
  [`docs/templates/team-board/`](../../docs/templates/team-board/), with this firm's roles already in its
  `chain.yaml` as the example.
- **Models and tokens:** each agent has a suggested model per routine ([`docs/model-guide.md`](../../docs/model-guide.md)),
  reviews its token use weekly (or Jarvis does it for small agents), and Jarvis collates all agents into one
  weekly token report for the owner's approval. The owner can talk to any agent directly (cheapest for its own
  work) or through Jarvis (status and cross-agent work).
- **Where the boards live:** both are private GitHub repositories of files. The owner sees them through a
  private board page that Jarvis rebuilds daily and on request (sample: [`docs/templates/board-view/snapshot.html`](../../docs/templates/board-view/snapshot.html));
  later the firm can build its own board app behind a login. Never GitHub Pages (public on normal plans).

## Merging and releases (CI/CD)

The "approval" is a set of required pipeline checks, not a GitHub review (agents share one GitHub identity, and
GitHub doesn't let a pull request's author approve it):
1. Pull request with auto-merge on → 2. build, tests, lint, type checks, security scan → 3. preview + smoke
tests → 4. AI review inside the pipeline (Claude Code GitHub Action) → 5. tester sign-off → 6. auto-merge into
staging → 7. staging deploys and is monitored → 8. production: one click from the owner, or automatic for
repositories marked low-risk (with rollback).

Stages: day one, auto-merge into staging; after a clean run, auto-merge into main for trusted repositories;
for chosen low-risk repositories, automatic production releases. Always the owner's: production releases of
client systems (unless marked low-risk), server and security changes, database changes, money, contracts,
client data, and pipeline rules.

## Rules

Goals only through the board · only Jarvis has access to every repository · separate environments for personal,
firm leadership, firm delivery, infrastructure and each client · server keys stay in each project's environment,
saved by the owner as secure network secrets · the pipeline decides merges, production stays with the owner · a
token budget per agent (workers count in their starter's budget) · approval first, autonomy earned · firm work in
a firm GitHub organisation.

## Build order

1. Jarvis → 2. Personal board + Friday → 3. Researcher, Teacher, Career Coach → 4. CEO + team board → 5. Operations, Marketing,
Sales, Finance (one at a time) → 6. Business Analyst, Cybersecurity Manager, Project Manager, Designer, System Admin → 7. first client project through the
full flow. Each agent: interview, blueprint, "build it", one-week trial, review, then the next.

Step-by-step build guides for every agent in this plan: [docs/agents/](../../docs/agents/README.md).
