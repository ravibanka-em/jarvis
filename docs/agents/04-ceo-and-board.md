# CEO agent and the firm board

The CEO agent plans and strategises like the CEO of an IT consulting and services firm: strategy, growth plan, service and market priorities, pipeline overview, weekly plan. **It approves nothing on its own at first:** every plan, goal and decision comes to you, and only after your approval does it post the goal to the firm board. This step also creates the **firm board**, the shared repository where all firm agents assign work and talk both ways.

| | |
|---|---|
| **Repository** | `firm-ceo` |
| **GitHub owner** | **Your firm's organisation** |
| **Environment** | `Firm-Leadership` |
| **Time** | about 45 minutes, plus a one-week trial |

## Before you start
Jarvis live. A **GitHub organisation** for the firm (github.com → your avatar → **Your organizations** →
**New organization**; the Free plan is fine to start). Your **firm email** connected in claude.ai → Settings →
Connectors, if you want the CEO to read it.
> **Check:** a Claude account may connect only one account per connector type (e.g. one Gmail). If Friday
> already uses your personal Gmail, the firm email may need a different connector (e.g. a Google Workspace
> or Outlook connector) or a separate setup; Jarvis will tell you what it can see.

## 1. Create the repository (about 2 minutes)
1. Go to **github.com/new** (signed in as yourself).
2. **Owner:** choose **your firm's organisation** from the Owner dropdown. Everything for the firm lives in the firm's organisation, so the firm owns its work.
3. **Repository name:** `firm-ceo`.
4. Choose **Private**.
5. Leave **Add a README**, **.gitignore** and **license** all unticked, so the repository starts empty (Jarvis
   fills it in).
6. Click **Create repository**.

> Creating it yourself, under the right owner, is the reliable way: a cloud session may not be allowed to create
> repositories under an organisation, and you control exactly where it lands.

## 2. Give Claude access to it (about 1 minute)
The Claude GitHub app is installed **separately** on your personal account and on your organisation.
1. GitHub → your organisation's page → **Settings** → **GitHub Apps** (under Integrations) → **Claude** → **Configure**.
2. Under **Repository access**, keep **Only select repositories** and add `firm-ceo`. Save.
3. **First firm repository only:** if Claude isn't installed on the organisation yet, install it: in
   claude.ai/code open the repository picker → **Add repositories / Configure GitHub** → on GitHub choose your
   **organisation** (not your personal account) → **Only select repositories** → pick the repository → **Install**.
   You need to be an owner of the organisation (you are, if you created it).

## 3. Environment: Firm-Leadership (about 2 minutes)
1. claude.ai/code → environment menu → **Add environment**.
2. **Name:** `Firm-Leadership` · **Personal** · **Network access: Limited** with **Allow package managers** ticked.
3. Leave variables and setup script empty. Never put keys in variables (they're stored as plain text).
4. If the settings show a **Repositories** list, add `<org>/firm-ceo`.
5. Save.

## 4. Create the firm board
See **The firm board** at the end of this guide (do it before step 5).

## 5. Build it with Jarvis (about 20–30 minutes)
1. Open a session on **your Jarvis repository** (claude.ai/code or the mobile app), environment **Jarvis**.
2. Say: **"Build an agent for the CEO of my IT consulting and services firm, and create the firm board. I've already created the repository <org>/firm-ceo
   and the environment Firm-Leadership."**
3. Jarvis asks the 11 required questions (M1–M11), then up to 31 choices (D1–D31), the same build flow for every agent. Suggested answers for this agent (its **basic
   role**; give your **detailed roles, responsibilities and activities** at M2 (Jobs), or add them later by telling the
   agent "from now on…"):

| Question | Suggested answer |
|---|---|
| M1 Name and purpose | CEO agent: run my IT consulting and services firm's direction and growth |
| M2 Jobs | Firm strategy and growth plan (services: website, mobile app, web app, SaaS, AI transformation, agentic AI; markets: India and the Middle East), weekly plan and priorities, pipeline and growth review, recommendations on managers' proposals, monthly firm report to me. Everything goes to me for approval; approved goals go to the firm board |
| M3 Instructions from | Only me |
| M5 Memory | ★ Files in its repository |
| M6 Connections | Firm email (read), firm calendar, CRM or a sheet of clients and leads |
| M7 Channel | ★ Claude app |
| M8 Schedule | 1 run a day on working days + weekly plan on Mondays |
| M9 Always ask | **Everything** at first: every goal, plan, priority, proposal decision, price, hire and spend. It posts goals to the firm board only with your approval ref |
| M11 Token plan | ~6 runs/week |
| D31 Team | Yes: **create the board now** (`firm-board`); role `ceo`, reports to owner, accepts goals from owner, may message ops-manager, marketing-manager, sales-manager, finance-manager, researcher. Every goal it posts carries your approval ref (`owner_approval`) |
| D29 Model per routine | ★ The suggested models below (one-week trial) |
| D30 Weekly token optimisation | ★ Self-review every week |

4. Read the blueprint, ask for changes, then say **"build it"**. Jarvis fills the repository, sets up the
   agent's memory, adds it to its agent registry and projects list (and adds it to the firm board's `chain.yaml`), and gives you the routine steps.

## 6. Create its routines (about 5 minutes)
At **claude.ai/code/routines → New routine**, once per routine below. Paste the prompt Jarvis gives you (it's
also in the agent's `docs/routines/`), choose repository **<org>/firm-ceo**, environment **Firm-Leadership**, and tick
only the listed connectors (untick the rest).

| Routine | Schedule (your time zone) | Model | Connectors |
|---|---|---|---|
| CEO run | Mon–Fri 09:00 | Most capable (Opus) | Firm email, firm calendar, CRM/sheet |
| CEO weekly plan | Mon 09:30 | Most capable (Opus) | Same |

Then say **"routines done"** in your Jarvis session. It checks them and asks you to press **Run now** once on each
(dry runs: nothing is sent until go-live).

## Suggested model
Worked out with [the model guide](../model-guide.md) (four questions per routine: risk, judgement, writing,
volume), to use the fewest tokens without lowering the quality of the work. Pick these in each routine's model
picker. Each starts as a one-week trial; the weekly token review moves a routine up one tier at once if quality
slips, and tries a cheaper tier only after 3 clean weeks (never for risky work).

| Routine or worker | Suggested model |
|---|---|
| CEO run | Most capable (Opus) |
| CEO weekly plan | Most capable (Opus) |

**Why:** Strategy and planning are judgement with real risk, about 6 runs a week → Most capable.

**Weekly token review (D30):** ★ the agent reviews its own token use every week and writes `memory/token-review.md`. Jarvis collates it with every other agent's review in one weekly token
report and proposes changes for your approval.

## Talking to it
- **Directly:** open a session on **<org>/firm-ceo** (claude.ai/code or the Claude app, environment
  **Firm-Leadership**) and talk to it. It treats that as your instruction, saves it in its memory and updates its status
  page, so Jarvis stays informed. Best for work that is only this agent's: it's the cheapest route.
- **Through Jarvis:** for status across agents ("update me on all agents"), work that involves several agents,
  or when you're not sure who should do it. Jarvis passes it on as a goal or question (on the board, for board
  agents), and the agent picks it up on its next run.

## 7. Trial and go-live
1. Watch the dry runs; when they look right, open a session on **<org>/firm-ceo** and say **"go live"**.
2. One week at low autonomy (drafts and proposals only), then a review in Jarvis's weekly digest.
3. Only after that review, start the next agent in the [build order](README.md#build-order).

**Checks:** the agent appears in Jarvis's agent registry and briefing · its Run Log gets a row per run · its
weekly budget shows in Jarvis's digest · it reads the firm board and answers items addressed to it · talking to agents outside its chain goes through contact requests you approve.

## The firm board (created in this step)
1. **Create it yourself first**, like step 1: Owner = **your organisation**, name `firm-board`, Private, empty.
2. Add `firm-board` to the Claude GitHub app on the organisation (step 2).
3. In the build conversation, tell Jarvis: **"The board repository is <org>/firm-board, already created."** Jarvis
   copies the template (`docs/templates/team-board/` in your Jarvis repository) into it and adds the CEO to
   `chain.yaml`.
4. Jarvis adds the firm board to your **board page** (the private snapshot page, `jarvis-board-view`) and sends you the
   link. That page, not GitHub, is where you look at the board.
5. Every later firm agent joins this board in its own guide.
