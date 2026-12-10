# Friday (day-to-day reminders and activities)

Handles your personal day-to-day: reminders, routines, errands, appointments, renewals and small personal to-dos. Jarvis stays the coordinator and your single morning briefing; it pulls Friday's items into it.

| | |
|---|---|
| **Repository** | `agent-friday` |
| **GitHub owner** | **Your personal account** |
| **Environment** | `Friday` |
| **Time** | about 45 minutes, plus a one-week trial |

## Before you start
Jarvis live; the Inbox agent and personal board built ([02-inbox.md](02-inbox.md)). Your personal calendar connected in claude.ai → Settings → Connectors (and a to-do or notes app if you use one).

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

## 4. Give it the personal board
The personal board repository (`personal-board`, on your personal account) must also be selected in the Claude
GitHub app on your personal account (step 2), so this agent's routines can read and write it. Do this once; it
covers all personal agents.

## 5. Build it with Jarvis (about 20–30 minutes)
1. Open a session on **your Jarvis repository** (claude.ai/code or the mobile app), environment **Jarvis**.
2. Say: **"Build an agent for Friday: my personal day-to-day reminders and activities. I've already created the repository <you>/agent-friday
   and the environment Friday."**
3. Jarvis asks the 11 required questions, then up to 31 choices. Suggested answers for this agent (its **basic
   role**; give your **detailed roles, responsibilities and activities** at M3, or add them later by telling the
   agent "from now on…"):

| Question | Suggested answer |
|---|---|
| M1 Name and purpose | Friday: keep my personal day running: reminders, routines, errands, appointments |
| M3 Jobs | Personal reminders and recurring routines, appointments and renewals (bills, documents, subscriptions), errands and personal to-dos, a short evening look at tomorrow; feeds Jarvis's morning briefing |
| M4 Instructions from | Only me |
| M5 Memory | ★ Files in its repository |
| M6 Connections | Personal calendar (read; write after approval), to-do or notes app if any |
| M7 Channel | ★ Claude app (or your phone's chat tool if you connect one later) |
| M8 Schedule | 2 runs a day, every day (e.g. 07:00 and 19:00), since personal life doesn't stop at weekends |
| M9 Always ask | ★ list, plus: booking or cancelling anything, payments, messages to anyone |
| M10 Token plan | ~14 runs/week, quick exit when nothing's due |
| D31 Team | Personal board: role `friday`, reports to owner, may message jarvis, inbox |

4. Read the blueprint, ask for changes, then say **"build it"**. Jarvis fills the repository, sets up the
   agent's memory, adds it to its agent registry and projects list (and adds it to the personal board's `chain.yaml`), and gives you the routine steps.

## 6. Create its routines (about 5 minutes)
At **claude.ai/code/routines → New routine**, once per routine below. Paste the prompt Jarvis gives you (it's
also in the agent's `docs/routines/`), choose repository **<you>/agent-friday**, environment **Friday**, and tick
only the listed connectors (untick the rest).

| Routine | Schedule (your time zone) | Model | Connectors |
|---|---|---|---|
| Friday morning | Every day 07:00 | Lighter (trial) | Personal calendar, to-do app |
| Friday evening | Every day 19:00 | Lighter (trial) | Same |

Then say **"routines done"** in your Jarvis session. It checks them and asks you to press **Run now** once on each
(dry runs: nothing is sent until go-live).

## 7. Trial and go-live
1. Watch the dry runs; when they look right, open a session on **<you>/agent-friday** and say **"go live"**.
2. One week at low autonomy (drafts and proposals only), then a review in Jarvis's weekly digest.
3. Only after that review, start the next agent in the [build order](README.md#build-order).

**Checks:** the agent appears in Jarvis's agent registry and briefing · its Run Log gets a row per run · its
weekly budget shows in Jarvis's digest · it reads the personal board and answers items addressed to it · talking to agents outside its chain goes through contact requests you approve.

## Friday and Jarvis
- **Friday** owns personal reminders, routines, errands and appointments.
- **Jarvis** coordinates all agents and sends your one morning briefing, including Friday's items for the day.
- **Inbox** passes personal to-dos it finds in email to Friday on the personal board.
Tell Jarvis if you'd like a different split.
