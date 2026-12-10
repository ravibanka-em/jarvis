# Sales Manager

Finds and wins work for the firm's services (**website development, mobile app development, web app development, SaaS, AI transformation and agentic AI**) in **India and the Middle East**: leads, pipeline, proposals, follow-ups. Takes goals from the CEO; consults the Researcher on prospects; gives goals to the specialists (e.g. the Business Analyst for scoping a proposal).

| | |
|---|---|
| **Repository** | `firm-sales` |
| **GitHub owner** | **Your firm's organisation** |
| **Environment** | `Firm-Leadership` |
| **Time** | about 45 minutes, plus a one-week trial |

## Before you start
The CEO agent and firm board built ([04-ceo-and-board.md](04-ceo-and-board.md)).

## 1. Create the repository (about 2 minutes)
1. Go to **github.com/new** (signed in as yourself).
2. **Owner:** choose **your firm's organisation** from the Owner dropdown. Everything for the firm lives in the firm's organisation, so the firm owns its work.
3. **Repository name:** `firm-sales`.
4. Choose **Private**.
5. Leave **Add a README**, **.gitignore** and **license** all unticked, so the repository starts empty (Jarvis
   fills it in).
6. Click **Create repository**.

> Creating it yourself, under the right owner, is the reliable way: a cloud session may not be allowed to create
> repositories under an organisation, and you control exactly where it lands.

## 2. Give Claude access to it (about 1 minute)
The Claude GitHub app is installed **separately** on your personal account and on your organisation.
1. GitHub → your organisation's page → **Settings** → **GitHub Apps** (under Integrations) → **Claude** → **Configure**.
2. Under **Repository access**, keep **Only select repositories** and add `firm-sales`. Save.
3. **First firm repository only:** if Claude isn't installed on the organisation yet, install it: in
   claude.ai/code open the repository picker → **Add repositories / Configure GitHub** → on GitHub choose your
   **organisation** (not your personal account) → **Only select repositories** → pick the repository → **Install**.
   You need to be an owner of the organisation (you are, if you created it).

## 3. Environment: Firm-Leadership (about 2 minutes)
`Firm-Leadership` is shared with the CEO, Operations, Marketing and Sales agents. If it doesn't exist yet, create it as in [04-ceo-and-board.md](04-ceo-and-board.md)
(step 3). If it exists, open it (environment menu → **Edit**) and add `<org>/firm-sales` to its
**Repositories** list, if the list is shown. 

## 4. Give it the firm board
The board repository (`firm-board`, in your organisation) must also be selected in the Claude GitHub app on the
organisation (step 2), so this agent's routines can read and write it. Do this once; it covers all firm agents.

## 5. Build it with Jarvis (about 20–30 minutes)
1. Open a session on **your Jarvis repository** (claude.ai/code or the mobile app), environment **Jarvis**.
2. Say: **"Build an agent for the Sales Manager of my IT firm, reporting to the CEO agent. I've already created the repository <org>/firm-sales
   and the environment Firm-Leadership."**
3. Jarvis asks the 11 required questions (M1–M11), then up to 31 choices (D1–D31), the same build flow for every agent. Suggested answers for this agent (its **basic
   role**; give your **detailed roles, responsibilities and activities** at M2 (Jobs), or add them later by telling the
   agent "from now on…"):

| Question | Suggested answer |
|---|---|
| M1 Name and purpose | Sales Manager: finds and wins work for the firm's services (**website development, mobile app development, web app development, saas, ai transformation and agentic ai**) in **india and the middle east**: leads, pipeline, proposals, follow-ups |
| M2 Jobs | Lead lists and pipeline for India and the Middle East, proposal drafts per service (prices always need your approval), follow-up reminders, weekly pipeline report, won deals passed to Finance for invoicing |
| M3 Instructions from | Me; goals from the CEO agent through the firm board |
| M5 Memory | ★ Files in its repository |
| M6 Connections | Firm email (read + drafts), CRM or sheet |
| M7 Channel | ★ Claude app |
| M8 Schedule | 1 run a day on working days |
| M9 Always ask | ★ list, plus: anything sent to a client or published |
| M11 Token plan | ~5 runs/week |
| D31 Team | Yes, board `firm-board`; role `sales-manager`, reports to ceo, accepts goals from ceo, may message ops-manager, marketing-manager, finance-manager, business-analyst, project-manager, designer, system-admin, researcher |
| D29 Model per routine | ★ The suggested models below (one-week trial) |
| D30 Weekly token optimisation | ★ Self-review every week |

4. Read the blueprint, ask for changes, then say **"build it"**. Jarvis fills the repository, sets up the
   agent's memory, adds it to its agent registry and projects list (and adds it to the firm board's `chain.yaml`), and gives you the routine steps.

## 6. Create its routines (about 5 minutes)
At **claude.ai/code/routines → New routine**, once per routine below. Paste the prompt Jarvis gives you (it's
also in the agent's `docs/routines/`), choose repository **<org>/firm-sales**, environment **Firm-Leadership**, and tick
only the listed connectors (untick the rest).

| Routine | Schedule (your time zone) | Model | Connectors |
|---|---|---|---|
| Sales Manager run | Mon–Fri, a different hour from the other managers (e.g. 10:00 / 10:30 / 11:00) | Balanced (Sonnet) | As in M6 |

Then say **"routines done"** in your Jarvis session. It checks them and asks you to press **Run now** once on each
(dry runs: nothing is sent until go-live).

## Suggested model
Worked out with [the model guide](../model-guide.md) (four questions per routine: risk, judgement, writing,
volume), to use the fewest tokens without lowering the quality of the work. Pick these in each routine's model
picker. Each starts as a one-week trial; the weekly token review moves a routine up one tier at once if quality
slips, and tries a cheaper tier only after 3 clean weeks (never for risky work).

| Routine or worker | Suggested model |
|---|---|
| Sales Manager run | Balanced (Sonnet) |
| Proposals and pricing (an on-demand session you open) | Most capable (Opus) |

**Why:** Daily pipeline work and follow-up drafts → Balanced. Proposals and pricing carry client and money risk, and are rare → Most capable, in a session you open on its repository.

**Weekly token review (D30):** ★ the agent reviews its own token use every week and writes `memory/token-review.md`. Jarvis collates it with every other agent's review in one weekly token
report and proposes changes for your approval.

## Talking to it
- **Directly:** open a session on **<org>/firm-sales** (claude.ai/code or the Claude app, environment
  **Firm-Leadership**) and talk to it. It treats that as your instruction, saves it in its memory and updates its status
  page, so Jarvis stays informed. Best for work that is only this agent's: it's the cheapest route.
- **Through Jarvis:** for status across agents ("update me on all agents"), work that involves several agents,
  or when you're not sure who should do it. Jarvis passes it on as a goal or question (on the board, for board
  agents), and the agent picks it up on its next run.

## 7. Trial and go-live
1. Watch the dry runs; when they look right, open a session on **<org>/firm-sales** and say **"go live"**.
2. One week at low autonomy (drafts and proposals only), then a review in Jarvis's weekly digest.
3. Only after that review, start the next agent in the [build order](README.md#build-order).

**Checks:** the agent appears in Jarvis's agent registry and briefing · its Run Log gets a row per run · its
weekly budget shows in Jarvis's digest · it reads the firm board and answers items addressed to it · talking to agents outside its chain goes through contact requests you approve.

## Services and markets
- **Services:** website development, mobile app development, web app development, SaaS, AI transformation,
  agentic AI.
- **Markets:** India and the Middle East. Proposals use the client's currency (INR or AED) and the Finance
  Manager's tax rules for that country; prices always need your approval.
