# Friday (personal email, reminders and day-to-day)

Your personal operations agent: manages your **personal email** (triage, drafts in your style, follow-ups), and later **WhatsApp**, plus day-to-day reminders, routines, errands, appointments and renewals. It also creates the **personal board**. Jarvis stays the main manager: it controls and coordinates all agents and talks to you directly; Friday reports into Jarvis's briefing.

| | |
|---|---|
| **Repository** | `agent-friday` |
| **GitHub owner** | **Your personal account** |
| **Environment** | `Friday` |
| **Time** | about 45 minutes, plus a one-week trial |

## Before you start
Jarvis installed and live ([01-jarvis.md](01-jarvis.md)). Your personal email and personal calendar connected in claude.ai → Settings → Connectors (e.g. Gmail, Google Calendar), plus a to-do or notes app if you use one.

## 1. Create the repository (about 2 minutes)
1. Go to **github.com/new** (signed in as yourself).
2. **Owner:** choose **your personal account** from the Owner dropdown. Personal agents stay on your personal account, away from the firm.
3. **Repository name:** `agent-friday`.
4. Choose **Private**.
5. Leave **Add a README**, **.gitignore** and **license** all unticked, so the repository starts empty (Jarvis
   fills it in).
6. Click **Create repository**.

> Creating it yourself, under the right owner, is the reliable way: a cloud session may not be allowed to create
> repositories under an organisation, and you control exactly where it lands.

## 2. Give Claude access to it (about 1 minute)
The Claude GitHub app is installed **separately** on your personal account and on your organisation.
1. GitHub → your avatar → **Settings** → **Applications** → **Installed GitHub Apps** → **Claude** → **Configure**.
2. Under **Repository access**, keep **Only select repositories** and add `agent-friday`. Save.


## 3. Environment: Friday (about 2 minutes)
1. claude.ai/code → environment menu → **Add environment**.
2. **Name:** `Friday` · **Personal** · **Network access: Limited** with **Allow package managers** ticked.
3. Leave variables and setup script empty. Never put keys in variables (they're stored as plain text).
4. If the settings show a **Repositories** list, add `<you>/agent-friday`.
5. Save.

## 4. Create the personal board
See **The personal board** at the end of this guide (do it before step 5).

## 5. Build it with Jarvis (about 20–30 minutes)
1. Open a session on **your Jarvis repository** (claude.ai/code or the mobile app), environment **Jarvis**.
2. Say: **"Build an agent for Friday: my personal email (WhatsApp later) and my day-to-day reminders and activities. I've already created the repository <you>/agent-friday
   and the environment Friday."**
3. Jarvis asks the 11 required questions (M1–M11), then up to 31 choices (D1–D31), the same build flow for every agent. Suggested answers for this agent (its **basic
   role**; give your **detailed roles, responsibilities and activities** at M2 (Jobs), or add them later by telling the
   agent "from now on…"):

| Question | Suggested answer |
|---|---|
| M1 Name and purpose | Friday: run my personal day: email, reminders, routines, errands and appointments |
| M2 Jobs | Personal email triage, draft replies in my style and follow-ups; personal reminders and recurring routines; appointments and renewals (bills, documents, subscriptions); errands and personal to-dos; a short evening look at tomorrow; feeds Jarvis's morning briefing. WhatsApp later |
| M3 Instructions from | Me, and Jarvis relaying my instructions |
| M5 Memory | ★ Files in its repository |
| M6 Connections | Personal email (read + drafts), personal calendar (read; changes after approval), to-do or notes app if any. Never: any firm or work account |
| M7 Channel | ★ Claude app; reports into Jarvis's briefing |
| M8 Schedule | 4 runs on working days for email (e.g. 08:15, 11:15, 14:15, 17:15) + morning and evening reminder runs every day |
| M9 Always ask | ★ list, plus: sending any email, booking or cancelling anything, payments, messages to anyone |
| M11 Token plan | ~30 runs/week, quick exit when nothing's new |
| D31 Team | Yes: **create the personal board now** (`personal-board`); role `friday`, reports to owner (managed by jarvis), may message jarvis |
| D29 Model per routine | ★ The suggested models below (one-week trial) |
| D30 Weekly token optimisation | ★ Self-review every week |

4. Read the blueprint, ask for changes, then say **"build it"**. Jarvis fills the repository, sets up the
   agent's memory, adds it to its agent registry and projects list (and adds it to the personal board's `chain.yaml`), and gives you the routine steps.

## 6. Create its routines (about 5 minutes)
At **claude.ai/code/routines → New routine**, once per routine below. Paste the prompt Jarvis gives you (it's
also in the agent's `docs/routines/`), choose repository **<you>/agent-friday**, environment **Friday**, and tick
only the listed connectors (untick the rest).

| Routine | Schedule (your time zone) | Model | Connectors |
|---|---|---|---|
| Friday email | Mon–Fri 08:15, 11:15, 14:15, 17:15 | Balanced (Sonnet) | Personal email, personal calendar |
| Friday reminders | Every day 07:00 and 19:00 | Fast (Haiku) | Personal calendar, to-do app |

Then say **"routines done"** in your Jarvis session. It checks them and asks you to press **Run now** once on each
(dry runs: nothing is sent until go-live).

## Suggested model
Worked out with [the model guide](../model-guide.md) (four questions per routine: risk, judgement, writing,
volume), to use the fewest tokens without lowering the quality of the work. Pick these in each routine's model
picker. Each starts as a one-week trial; the weekly token review moves a routine up one tier at once if quality
slips, and tries a cheaper tier only after 3 clean weeks (never for risky work).

| Routine or worker | Suggested model |
|---|---|
| Friday email | Balanced (Sonnet) |
| Friday reminders | Fast (Haiku) |

**Why:** Email runs write drafts in your name 20 times a week (writing, high volume) → Balanced. Reminders only check dates and send short notes → Fast.

**Weekly token review (D30):** ★ the agent reviews its own token use every week and writes `memory/token-review.md`. Jarvis collates it with every other agent's review in one weekly token
report and proposes changes for your approval.

## Talking to it
- **Directly:** open a session on **<you>/agent-friday** (claude.ai/code or the Claude app, environment
  **Friday**) and talk to it. It treats that as your instruction, saves it in its memory and updates its status
  page, so Jarvis stays informed. Best for work that is only this agent's: it's the cheapest route.
- **Through Jarvis:** for status across agents ("update me on all agents"), work that involves several agents,
  or when you're not sure who should do it. Jarvis passes it on as a goal or question (on the board, for board
  agents), and the agent picks it up on its next run.

## 7. Trial and go-live
1. Watch the dry runs; when they look right, open a session on **<you>/agent-friday** and say **"go live"**.
2. One week at low autonomy (drafts and proposals only), then a review in Jarvis's weekly digest.
3. Only after that review, start the next agent in the [build order](README.md#build-order).

**Checks:** the agent appears in Jarvis's agent registry and briefing · its Run Log gets a row per run · its
weekly budget shows in Jarvis's digest · it reads the personal board and answers items addressed to it · talking to agents outside its chain goes through contact requests you approve.

## The personal board (created in this step)
1. **Create it yourself first**, like step 1: Owner = **your personal account**, name `personal-board`, Private,
   empty. Add it to the Claude GitHub app on your personal account (step 2).
2. In the build conversation, tell Jarvis: **"The personal board is <you>/personal-board, already created."**
   Jarvis copies the board template into it, using `chain-personal.example.yaml` as its `chain.yaml`, and adds
   itself and Friday.
3. Jarvis publishes your **board page**: a private Claude page built from the board files (needs you, Kanban
   by status, item threads, agent status), refreshed after the first run of each working day and whenever you
   say "show me the board". It sends you the link; bookmark it. See a sample in
   `docs/templates/board-view/snapshot.html`.
4. Every later personal agent (Researcher, Teacher, Career Coach) joins this board in its own guide.

## Later: adding WhatsApp
When you want it, open the Researcher (or Jarvis) and say **"compare ways to connect WhatsApp to Friday"**.
Options include the WhatsApp Business platform (needs a business number) and bridge services. After you pick one,
the System Admin (or Jarvis, before the firm exists) gives you the exact setup steps. Any account, number, key or
cost needs your approval; keys go into the **Inbox** environment as secure network secrets, never into files.
