# Project Manager

Plans the work into task cards and timelines, starts developer and tester workers, turns on auto-merge and chases failed checks. Takes goals from Operations, Marketing and Sales.

| | |
|---|---|
| **Repository** | `firm-pm` |
| **GitHub owner** | **Your firm's organisation** |
| **Environment** | `Firm-Delivery` |
| **Time** | about 45 minutes, plus a one-week trial |

## Before you start
The CEO, the firm board and the three managers built ([05](05-operations-manager.md), [06](06-marketing-manager.md), [07](07-sales-manager.md)).

## 1. Create the repository (about 2 minutes)
1. Go to **github.com/new** (signed in as yourself).
2. **Owner:** choose **your firm's organisation** from the Owner dropdown. Everything for the firm lives in the firm's organisation, so the firm owns its work.
3. **Repository name:** `firm-pm`.
4. Choose **Private**.
5. Leave **Add a README**, **.gitignore** and **license** all unticked, so the repository starts empty (Jarvis
   fills it in).
6. Click **Create repository**.

> Creating it yourself, under the right owner, is the reliable way: a cloud session may not be allowed to create
> repositories under an organisation, and you control exactly where it lands.

## 2. Give Claude access to it (about 1 minute)
The Claude GitHub app is installed **separately** on your personal account and on your organisation.
1. GitHub → your organisation's page → **Settings** → **GitHub Apps** (under Integrations) → **Claude** → **Configure**.
2. Under **Repository access**, keep **Only select repositories** and add `firm-pm`. Save.
3. **First firm repository only:** if Claude isn't installed on the organisation yet, install it: in
   claude.ai/code open the repository picker → **Add repositories / Configure GitHub** → on GitHub choose your
   **organisation** (not your personal account) → **Only select repositories** → pick the repository → **Install**.
   You need to be an owner of the organisation (you are, if you created it).

## 3. Environment: Firm-Delivery (about 2 minutes)
`Firm-Delivery` is shared with the Business Analyst, Project Manager and Designer. If it doesn't exist yet, create it as in [08-business-analyst.md](08-business-analyst.md)
(step 3). If it exists, open it (environment menu → **Edit**) and add `<org>/firm-pm` to its
**Repositories** list, if the list is shown. 

## 4. Give it the firm board
The board repository (`firm-board`, in your organisation) must also be selected in the Claude GitHub app on the
organisation (step 2), so this agent's routines can read and write it. Do this once; it covers all firm agents.

## 5. Build it with Jarvis (about 20–30 minutes)
1. Open a session on **your Jarvis repository** (claude.ai/code or the mobile app), environment **Jarvis**.
2. Say: **"Build an agent for the Project Manager of my IT firm, reporting to the Operations Manager. I've already created the repository <org>/firm-pm
   and the environment Firm-Delivery."**
3. Jarvis asks the 11 required questions (M1–M11), then up to 31 choices (D1–D31), the same build flow for every agent. Suggested answers for this agent (its **basic
   role**; give your **detailed roles, responsibilities and activities** at M2 (Jobs), or add them later by telling the
   agent "from now on…"):

| Question | Suggested answer |
|---|---|
| M1 Name and purpose | Project Manager: plans the work into task cards and timelines, starts developer and tester workers, turns on auto-merge and chases failed checks |
| M2 Jobs | Plans, task cards and timelines, starting developer and tester workers, opening pull requests with auto-merge, chasing failed pipeline checks, status on the board |
| M3 Instructions from | Me; goals from the Operations, Marketing and Sales managers through the firm board |
| M5 Memory | ★ Files in its repository |
| M6 Connections | GitHub (client repositories), task board if any |
| M7 Channel | ★ Claude app |
| M8 Schedule | 2 runs a day on working days |
| M9 Always ask | ★ list, plus: anything sent to a client |
| M11 Token plan | ~10 runs/week + up to 5 workers/week |
| D31 Team | Yes, board `firm-board`; role `project-manager`, reports to ops-manager, accepts goals from ops-manager, marketing-manager, sales-manager; starts workers: developer, tester |
| D32 Worker sessions | Allowed, each with a task card from the board |
| D29 Model per routine | ★ The suggested models below (one-week trial) |
| D30 Weekly token optimisation | ★ Self-review every week |

4. Read the blueprint, ask for changes, then say **"build it"**. Jarvis fills the repository, sets up the
   agent's memory, adds it to its agent registry and projects list (and adds it to the firm board's `chain.yaml`), and gives you the routine steps.

## 6. Create its routines (about 5 minutes)
At **claude.ai/code/routines → New routine**, once per routine below. Paste the prompt Jarvis gives you (it's
also in the agent's `docs/routines/`), choose repository **<org>/firm-pm**, environment **Firm-Delivery**, and tick
only the listed connectors (untick the rest).

| Routine | Schedule (your time zone) | Model | Connectors |
|---|---|---|---|
| Project Manager run | Mon–Fri, two times offset from the managers' runs (e.g. 11:30 and 15:30) | Balanced (Sonnet) | As in M6 |

Then say **"routines done"** in your Jarvis session. It checks them and asks you to press **Run now** once on each
(dry runs: nothing is sent until go-live).

## Suggested model
Worked out with [the model guide](../model-guide.md) (four questions per routine: risk, judgement, writing,
volume), to use the fewest tokens without lowering the quality of the work. Pick these in each routine's model
picker. Each starts as a one-week trial; the weekly token review moves a routine up one tier at once if quality
slips, and tries a cheaper tier only after 3 clean weeks (never for risky work).

| Routine or worker | Suggested model |
|---|---|
| Project Manager run | Balanced (Sonnet) |
| Developer workers it starts | Balanced (Sonnet) |
| Tester workers it starts | Balanced (Sonnet) |

**Why:** Plans, task cards and chasing checks: coordination → Balanced. Workers → Balanced (a developer moves to Most capable after two failed attempts or for architecture tasks).

**Weekly token review (D30):** ★ the agent reviews its own token use every week and writes `memory/token-review.md`. Jarvis collates it with every other agent's review in one weekly token
report and proposes changes for your approval.

## Talking to it
- **Directly:** open a session on **<org>/firm-pm** (claude.ai/code or the Claude app, environment
  **Firm-Delivery**) and talk to it. It treats that as your instruction, saves it in its memory and updates its status
  page, so Jarvis stays informed. Best for work that is only this agent's: it's the cheapest route.
- **Through Jarvis:** for status across agents ("update me on all agents"), work that involves several agents,
  or when you're not sure who should do it. Jarvis passes it on as a goal or question (on the board, for board
  agents), and the agent picks it up on its next run.

## 7. Trial and go-live
1. Watch the dry runs; when they look right, open a session on **<org>/firm-pm** and say **"go live"**.
2. One week at low autonomy (drafts and proposals only), then a review in Jarvis's weekly digest.
3. Only after that review, start the next agent in the [build order](README.md#build-order).

**Checks:** the agent appears in Jarvis's agent registry and briefing · its Run Log gets a row per run · its
weekly budget shows in Jarvis's digest · it reads the firm board and answers items addressed to it · talking to agents outside its chain goes through contact requests you approve.

## Developer and tester role playbooks
The playbooks live in the Business Analyst's repository (`firm-ba/roles/`). In the build conversation, say:
**"Use the developer and tester playbooks in firm-ba/roles."** Both agents then start workers from the same
instructions. Workers themselves are set up per client project:
[12-client-projects-and-workers.md](12-client-projects-and-workers.md).
