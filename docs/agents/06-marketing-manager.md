# Marketing Manager

Builds the firm's brand and demand, starting with **LinkedIn, Instagram and the firm's website** (more channels added as needed), and also **manages social media for clients and standalone projects** as a service. Takes goals from the CEO; consults the Researcher; gives goals to the specialists (e.g. the Designer for assets, the System Admin for the website).

| | |
|---|---|
| **Repository** | `firm-marketing` |
| **GitHub owner** | **Your firm's organisation** |
| **Environment** | `Firm-Leadership` |
| **Time** | about 45 minutes, plus a one-week trial |

## Before you start
The CEO agent and firm board built ([04-ceo-and-board.md](04-ceo-and-board.md)).

## 1. Create the repository (about 2 minutes)
1. Go to **github.com/new** (signed in as yourself).
2. **Owner:** choose **your firm's organisation** from the Owner dropdown. Everything for the firm lives in the firm's organisation, so the firm owns its work.
3. **Repository name:** `firm-marketing`.
4. Choose **Private**.
5. Leave **Add a README**, **.gitignore** and **license** all unticked, so the repository starts empty (Jarvis
   fills it in).
6. Click **Create repository**.

> Creating it yourself, under the right owner, is the reliable way: a cloud session may not be allowed to create
> repositories under an organisation, and you control exactly where it lands.

## 2. Give Claude access to it (about 1 minute)
The Claude GitHub app is installed **separately** on your personal account and on your organisation.
1. GitHub → your organisation's page → **Settings** → **GitHub Apps** (under Integrations) → **Claude** → **Configure**.
2. Under **Repository access**, keep **Only select repositories** and add `firm-marketing`. Save.
3. **First firm repository only:** if Claude isn't installed on the organisation yet, install it: in
   claude.ai/code open the repository picker → **Add repositories / Configure GitHub** → on GitHub choose your
   **organisation** (not your personal account) → **Only select repositories** → pick the repository → **Install**.
   You need to be an owner of the organisation (you are, if you created it).

## 3. Environment: Firm-Leadership (about 2 minutes)
`Firm-Leadership` is shared with the CEO, Operations, Marketing and Sales agents. If it doesn't exist yet, create it as in [04-ceo-and-board.md](04-ceo-and-board.md)
(step 3). If it exists, open it (environment menu → **Edit**) and add `<org>/firm-marketing` to its
**Repositories** list, if the list is shown. 

## 4. Give it the firm board
The board repository (`firm-board`, in your organisation) must also be selected in the Claude GitHub app on the
organisation (step 2), so this agent's routines can read and write it. Do this once; it covers all firm agents.

## 5. Build it with Jarvis (about 20–30 minutes)
1. Open a session on **your Jarvis repository** (claude.ai/code or the mobile app), environment **Jarvis**.
2. Say: **"Build an agent for the Marketing Manager of my IT firm, reporting to the CEO agent. I've already created the repository <org>/firm-marketing
   and the environment Firm-Leadership."**
3. Jarvis asks the 11 required questions (M1–M11), then up to 31 choices (D1–D31), the same build flow for every agent. Suggested answers for this agent (its **basic
   role**; give your **detailed roles, responsibilities and activities** at M2 (Jobs), or add them later by telling the
   agent "from now on…"):

| Question | Suggested answer |
|---|---|
| M1 Name and purpose | Marketing Manager: builds the firm's brand and demand, starting with **linkedin, instagram and the firm's website** (more channels added as needed), and also **manages social media for clients and standalone projects** as a service |
| M2 Jobs | Marketing plan and content calendar for LinkedIn, Instagram and the website; post and campaign drafts for approval; website updates through the specialists; social media management for clients and standalone projects (each client's accounts kept separate); monthly marketing report |
| M3 Instructions from | Me; goals from the CEO agent through the firm board |
| M5 Memory | ★ Files in its repository |
| M6 Connections | Firm email (read); LinkedIn, Instagram (e.g. via Meta Business Suite) or a scheduling tool if connected; each client's social accounts only through that client's own environment |
| M7 Channel | ★ Claude app |
| M8 Schedule | 1 run a day on working days |
| M9 Always ask | ★ list, plus: anything sent to a client or published |
| M11 Token plan | ~5 runs/week |
| D31 Team | Yes, board `firm-board`; role `marketing-manager`, reports to ceo, accepts goals from ceo, may message ops-manager, sales-manager, finance-manager, business-analyst, project-manager, designer, system-admin, researcher |
| D29 Model per routine | ★ The suggested models below (one-week trial) |
| D30 Weekly token optimisation | ★ Self-review every week |

4. Read the blueprint, ask for changes, then say **"build it"**. Jarvis fills the repository, sets up the
   agent's memory, adds it to its agent registry and projects list (and adds it to the firm board's `chain.yaml`), and gives you the routine steps.

## 6. Create its routines (about 5 minutes)
At **claude.ai/code/routines → New routine**, once per routine below. Paste the prompt Jarvis gives you (it's
also in the agent's `docs/routines/`), choose repository **<org>/firm-marketing**, environment **Firm-Leadership**, and tick
only the listed connectors (untick the rest).

| Routine | Schedule (your time zone) | Model | Connectors |
|---|---|---|---|
| Marketing Manager run | Mon–Fri, a different hour from the other managers (e.g. 10:00 / 10:30 / 11:00) | Balanced (Sonnet) | As in M6 |

Then say **"routines done"** in your Jarvis session. It checks them and asks you to press **Run now** once on each
(dry runs: nothing is sent until go-live).

## Suggested model
Worked out with [the model guide](../model-guide.md) (four questions per routine: risk, judgement, writing,
volume), to use the fewest tokens without lowering the quality of the work. Pick these in each routine's model
picker. Each starts as a one-week trial; the weekly token review moves a routine up one tier at once if quality
slips, and tries a cheaper tier only after 3 clean weeks (never for risky work).

| Routine or worker | Suggested model |
|---|---|
| Marketing Manager run | Balanced (Sonnet) |

**Why:** Content and campaign drafts that you approve before posting → Balanced.

**Weekly token review (D30):** ★ the agent reviews its own token use every week and writes `memory/token-review.md`. Jarvis collates it with every other agent's review in one weekly token
report and proposes changes for your approval.

## Talking to it
- **Directly:** open a session on **<org>/firm-marketing** (claude.ai/code or the Claude app, environment
  **Firm-Leadership**) and talk to it. It treats that as your instruction, saves it in its memory and updates its status
  page, so Jarvis stays informed. Best for work that is only this agent's: it's the cheapest route.
- **Through Jarvis:** for status across agents ("update me on all agents"), work that involves several agents,
  or when you're not sure who should do it. Jarvis passes it on as a goal or question (on the board, for board
  agents), and the agent picks it up on its next run.

## 7. Trial and go-live
1. Watch the dry runs; when they look right, open a session on **<org>/firm-marketing** and say **"go live"**.
2. One week at low autonomy (drafts and proposals only), then a review in Jarvis's weekly digest.
3. Only after that review, start the next agent in the [build order](README.md#build-order).

**Checks:** the agent appears in Jarvis's agent registry and briefing · its Run Log gets a row per run · its
weekly budget shows in Jarvis's digest · it reads the firm board and answers items addressed to it · talking to agents outside its chain goes through contact requests you approve.

## Clients' and standalone projects' social media
- **Each client's accounts stay separate:** connect them only through that client's own environment
  (`client-<name>`), never the firm's. A standalone project gets its own environment the same way.
- **Every post, reply and ad needs approval:** yours at first; later the client's, if you agree a workflow.
- **Ads and paid boosts** always need your approval for the budget.
- **New channels** (YouTube, X, Facebook…) are added when you say so: tell the Marketing Manager "add <channel>".
