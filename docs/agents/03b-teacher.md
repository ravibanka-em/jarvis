# Teacher

Your personal teacher for software development, mobile app development, IT and technology in general: learning plans, lessons, hands-on exercises, quizzes and spaced review, adapted to your progress.

| | |
|---|---|
| **Repository** | `agent-teacher` |
| **GitHub owner** | **Your personal account** |
| **Environment** | `Teach` |
| **Time** | about 45 minutes, plus a one-week trial |

## Before you start
Jarvis live. Optional: a notes tool connected if you want lessons saved there; the Researcher built ([03-researcher.md](03-researcher.md)) if you want lessons checked against the latest information.

## 1. Create the repository (about 2 minutes)
1. Go to **github.com/new** (signed in as yourself).
2. **Owner:** choose **your personal account** from the Owner dropdown. Personal agents stay on your personal account, away from the firm.
3. **Repository name:** `agent-teacher`.
4. Choose **Private**.
5. Leave **Add a README**, **.gitignore** and **license** all unticked, so the repository starts empty (Jarvis
   fills it in).
6. Click **Create repository**.

> Creating it yourself, under the right owner, is the reliable way: a cloud session may not be allowed to create
> repositories under an organisation, and you control exactly where it lands.

## 2. Give Claude access to it (about 1 minute)
The Claude GitHub app is installed **separately** on your personal account and on your organisation.
1. GitHub → your avatar → **Settings** → **Applications** → **Installed GitHub Apps** → **Claude** → **Configure**.
2. Under **Repository access**, keep **Only select repositories** and add `agent-teacher`. Save.


## 3. Environment: Teach (about 2 minutes)
1. claude.ai/code → environment menu → **Add environment**.
2. **Name:** `Teach` · **Personal** · **Network access: Limited** with **Allow package managers** ticked.
3. Leave variables and setup script empty. Never put keys in variables (they're stored as plain text).
4. If the settings show a **Repositories** list, add `<you>/agent-teacher`.
   For hands-on exercises the Teacher may need package registries (already allowed) and, for some topics,
   specific websites: add them under **Allowed domains** only when a lesson needs them.
5. Save.

## 4. Give it the personal board
The personal board repository (`personal-board`, on your personal account) must also be selected in the Claude
GitHub app on your personal account (step 2), so this agent's routines can read and write it. Do this once; it
covers all personal agents.

## 5. Build it with Jarvis (about 20–30 minutes)
1. Open a session on **your Jarvis repository** (claude.ai/code or the mobile app), environment **Jarvis**.
2. Say: **"Build an agent for a teacher to help me learn software development, mobile app development, IT and general technology. I've already created the repository <you>/agent-teacher
   and the environment Teach."**
3. Jarvis asks the 11 required questions, then up to 31 choices. Suggested answers for this agent (its **basic
   role**; give your **detailed roles, responsibilities and activities** at M3, or add them later by telling the
   agent "from now on…"):

| Question | Suggested answer |
|---|---|
| M1 Name and purpose | Teacher: help me learn software development, mobile apps, IT and technology, at my pace |
| M3 Jobs | Learning plan per topic (on request), a short daily lesson or exercise, quizzes and spaced review of past topics, weekly progress summary |
| M4 Instructions from | Only me |
| M5 Memory | ★ Files in its repository: what I've learned, quiz results, topics to review |
| M6 Connections | None required; optionally a notes tool. It may create practice repositories under my personal account, with my OK |
| M7 Channel | ★ Claude app (lessons arrive as the run's message; reply there to answer quizzes) |
| M8 Schedule | 1 lesson a day at a time I choose (e.g. 07:30) + on demand |
| M9 Always ask | ★ list, plus: creating repositories or accounts, anything that costs money |
| M10 Token plan | ~7 runs/week + on-demand sessions |
| D7 Learning | ★ all: it adapts lessons from my quiz results and feedback |
| D31 Team | Personal board: role `teacher`, reports to owner, may message jarvis, researcher, career-coach |

4. Read the blueprint, ask for changes, then say **"build it"**. Jarvis fills the repository, sets up the
   agent's memory, adds it to its agent registry and projects list (and adds it to the personal board's `chain.yaml`), and gives you the routine steps.

## 6. Create its routines (about 5 minutes)
At **claude.ai/code/routines → New routine**, once per routine below. Paste the prompt Jarvis gives you (it's
also in the agent's `docs/routines/`), choose repository **<you>/agent-teacher**, environment **Teach**, and tick
only the listed connectors (untick the rest).

| Routine | Schedule (your time zone) | Model | Connectors |
|---|---|---|---|
| Daily lesson | Every day at your chosen time (e.g. 07:30) | Capable | None (or your notes tool) |

Then say **"routines done"** in your Jarvis session. It checks them and asks you to press **Run now** once on each
(dry runs: nothing is sent until go-live).

## 7. Trial and go-live
1. Watch the dry runs; when they look right, open a session on **<you>/agent-teacher** and say **"go live"**.
2. One week at low autonomy (drafts and proposals only), then a review in Jarvis's weekly digest.
3. Only after that review, start the next agent in the [build order](README.md#build-order).

**Checks:** the agent appears in Jarvis's agent registry and briefing · its Run Log gets a row per run · its
weekly budget shows in Jarvis's digest · it reads the personal board and answers items addressed to it · talking to agents outside its chain goes through contact requests you approve.

## Using it
- **Start a topic:** open a session on `agent-teacher` and say e.g. **"Teach me React Native from scratch; I have
  30 minutes a day."** It builds a plan with milestones and starts the daily lessons.
- **Practice:** for hands-on exercises it can create a practice repository under your personal account (with
  your OK) and review your code there.
- **Progress:** each week it summarises what you've learned, what to review, and what's next.
