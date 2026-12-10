# Researcher

An experienced researcher for any topic or domain. Works for you, and later takes research requests from the CEO, Marketing and Sales agents through the firm's team board.

| | |
|---|---|
| **Repository** | `agent-research` |
| **GitHub owner** | **Your personal account** |
| **Environment** | `Research` |
| **Time** | about 45 minutes, plus a one-week trial |

## Before you start
Jarvis live. Optional: a notes tool connected (e.g. Notion or Google Drive) if you want reports saved there.

## 1. Create the repository (about 2 minutes)
1. Go to **github.com/new** (signed in as yourself).
2. **Owner:** choose **your personal account** from the Owner dropdown. Personal agents stay on your personal account, away from the firm.
3. **Repository name:** `agent-research`.
4. Choose **Private**.
5. Leave **Add a README**, **.gitignore** and **license** all unticked, so the repository starts empty (Jarvis
   fills it in).
6. Click **Create repository**.

> Creating it yourself, under the right owner, is the reliable way: a cloud session may not be allowed to create
> repositories under an organisation, and you control exactly where it lands.

## 2. Give Claude access to it (about 1 minute)
The Claude GitHub app is installed **separately** on your personal account and on your organisation.
1. GitHub → your avatar → **Settings** → **Applications** → **Installed GitHub Apps** → **Claude** → **Configure**.
2. Under **Repository access**, keep **Only select repositories** and add `agent-research`. Save.


## 3. Environment: Research (about 2 minutes)
1. claude.ai/code → environment menu → **Add environment**.
2. **Name:** `Research` · **Personal** · **Network access: Limited** with **Allow package managers** ticked.
3. Leave variables and setup script empty. Never put keys in variables (they're stored as plain text).
4. If the settings show a **Repositories** list, add `<you>/agent-research`.
   Research mostly uses web search and connectors. Add specific websites to **Allowed domains** only when a
   real need shows up; don't choose Unrestricted.
5. Save.

## 4. Give it the personal board
The personal board repository (`personal-board`, on your personal account) must also be selected in the Claude
GitHub app on your personal account (step 2), so this agent's routines can read and write it. Do this once; it
covers all personal agents.

## 5. Build it with Jarvis (about 20–30 minutes)
1. Open a session on **your Jarvis repository** (claude.ai/code or the mobile app), environment **Jarvis**.
2. Say: **"Build an agent for research on any topic or domain, for me and later for my firm's CEO, Marketing and Sales agents. I've already created the repository <you>/agent-research
   and the environment Research."**
3. Jarvis asks the 11 required questions (M1–M11), then up to 31 choices (D1–D31), the same build flow for every agent. Suggested answers for this agent (its **basic
   role**; give your **detailed roles, responsibilities and activities** at M2 (Jobs), or add them later by telling the
   agent "from now on…"):

| Question | Suggested answer |
|---|---|
| M1 Name and purpose | Researcher: deep, sourced research on any topic |
| M2 Jobs | Research on request (on event), a short daily check for new requests |
| M3 Instructions from | Me; research requests (only) from the CEO, Marketing and Sales agents once the firm board exists |
| M5 Memory | ★ Files in its repository; reports saved in `reports/` |
| M6 Connections | None required; optionally a notes tool |
| M7 Channel | ★ Claude app |
| M8 Schedule | 1 check a day on working days + on demand |
| M9 Always ask | ★ list (it doesn't send anything outside) |
| M11 Token plan | ~8 runs/week; research jobs over 25 steps need your OK |
| D31 Team | Personal board: role `researcher`, reports to owner, may message jarvis, teacher, career-coach. Later also the firm board (research requests from ceo, marketing-manager, sales-manager, finance-manager) |
| D29 Model per routine | ★ The suggested models below (one-week trial) |
| D30 Weekly token optimisation | ★ Self-review every week |

4. Read the blueprint, ask for changes, then say **"build it"**. Jarvis fills the repository, sets up the
   agent's memory, adds it to its agent registry and projects list (and adds it to the personal board's `chain.yaml`), and gives you the routine steps.

## 6. Create its routines (about 5 minutes)
At **claude.ai/code/routines → New routine**, once per routine below. Paste the prompt Jarvis gives you (it's
also in the agent's `docs/routines/`), choose repository **<you>/agent-research**, environment **Research**, and tick
only the listed connectors (untick the rest).

| Routine | Schedule (your time zone) | Model | Connectors |
|---|---|---|---|
| Research check | Mon–Fri 09:30 | Most capable (Opus) | None (or your notes tool) |

Then say **"routines done"** in your Jarvis session. It checks them and asks you to press **Run now** once on each
(dry runs: nothing is sent until go-live).

## Suggested model
Worked out with [the model guide](../model-guide.md) (four questions per routine: risk, judgement, writing,
volume), to use the fewest tokens without lowering the quality of the work. Pick these in each routine's model
picker. Each starts as a one-week trial; the weekly token review moves a routine up one tier at once if quality
slips, and tries a cheaper tier only after 3 clean weeks (never for risky work).

| Routine or worker | Suggested model |
|---|---|
| Research check | Most capable (Opus) |

**Why:** Research means judging and synthesising many sources, and it runs only a few times a week → Most capable.

**Weekly token review (D30):** ★ the agent reviews its own token use every week and writes `memory/token-review.md`. Jarvis collates it with every other agent's review in one weekly token
report and proposes changes for your approval.

## Talking to it
- **Directly:** open a session on **<you>/agent-research** (claude.ai/code or the Claude app, environment
  **Research**) and talk to it. It treats that as your instruction, saves it in its memory and updates its status
  page, so Jarvis stays informed. Best for work that is only this agent's: it's the cheapest route.
- **Through Jarvis:** for status across agents ("update me on all agents"), work that involves several agents,
  or when you're not sure who should do it. Jarvis passes it on as a goal or question (on the board, for board
  agents), and the agent picks it up on its next run.

## 7. Trial and go-live
1. Watch the dry runs; when they look right, open a session on **<you>/agent-research** and say **"go live"**.
2. One week at low autonomy (drafts and proposals only), then a review in Jarvis's weekly digest.
3. Only after that review, start the next agent in the [build order](README.md#build-order).

**Checks:** the agent appears in Jarvis's agent registry and briefing · its Run Log gets a row per run · its
weekly budget shows in Jarvis's digest · it reads the personal board and answers items addressed to it · talking to agents outside its chain goes through contact requests you approve.

## When the firm board exists
After the CEO agent and board are built ([04-ceo-and-board.md](04-ceo-and-board.md)), tell Jarvis: **"Add the
Researcher to the firm board as role researcher, taking research requests from the CEO, Marketing, Sales and Finance."**
Add the board repository (`firm-board`, in the organisation) to the Claude GitHub app on the organisation, so the
Researcher's routine can read it. The Researcher only reads `research-request` items and replies in their threads.
