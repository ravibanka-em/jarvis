# Career Coach & Counselor

Helps you map out your career: career paths and transitions, resume and profile polishing, interview preparation, job-hunting strategy and job-search planning.

| | |
|---|---|
| **Repository** | `agent-career` |
| **GitHub owner** | **Your personal account** |
| **Environment** | `Career` |
| **Time** | about 45 minutes, plus a one-week trial |

## Before you start
Jarvis live and the personal board built ([02-friday.md](02-friday.md)). Your current resume (you'll add it to the agent's repository, which is private). Optional: a notes tool connected.

## 1. Create the repository (about 2 minutes)
1. Go to **github.com/new** (signed in as yourself).
2. **Owner:** choose **your personal account** from the Owner dropdown. Personal agents stay on your personal account, away from the firm.
3. **Repository name:** `agent-career`.
4. Choose **Private**.
5. Leave **Add a README**, **.gitignore** and **license** all unticked, so the repository starts empty (Jarvis
   fills it in).
6. Click **Create repository**.

> Creating it yourself, under the right owner, is the reliable way: a cloud session may not be allowed to create
> repositories under an organisation, and you control exactly where it lands.

## 2. Give Claude access to it (about 1 minute)
The Claude GitHub app is installed **separately** on your personal account and on your organisation.
1. GitHub → your avatar → **Settings** → **Applications** → **Installed GitHub Apps** → **Claude** → **Configure**.
2. Under **Repository access**, keep **Only select repositories** and add `agent-career`. Save.


## 3. Environment: Career (about 2 minutes)
1. claude.ai/code → environment menu → **Add environment**.
2. **Name:** `Career` · **Personal** · **Network access: Limited** with **Allow package managers** ticked.
3. Leave variables and setup script empty. Never put keys in variables (they're stored as plain text).
4. If the settings show a **Repositories** list, add `<you>/agent-career`.
   Job boards and company sites are reached through web search; add specific websites to **Allowed
   domains** only when needed. Never put job-site passwords anywhere: it never logs in as you.
5. Save.

## 4. Give it the personal board
The personal board repository (`personal-board`, on your personal account) must also be selected in the Claude
GitHub app on your personal account (step 2), so this agent's routines can read and write it. Do this once; it
covers all personal agents.

## 5. Build it with Jarvis (about 20–30 minutes)
1. Open a session on **your Jarvis repository** (claude.ai/code or the mobile app), environment **Jarvis**.
2. Say: **"Build an agent for a career coach and counselor: career mapping, resume, interview prep and job-search strategy. I've already created the repository <you>/agent-career
   and the environment Career."**
3. Jarvis asks the 11 required questions, then up to 31 choices. Suggested answers for this agent (its **basic
   role**; give your **detailed roles, responsibilities and activities** at M3, or add them later by telling the
   agent "from now on…"):

| Question | Suggested answer |
|---|---|
| M1 Name and purpose | Career Coach & Counselor: map my career and help me move it forward |
| M3 Jobs | Career map and paths, resume and LinkedIn profile edits (drafts), tailored applications per role, interview prep and mock interviews, job-search plan and weekly tracker, transition advice |
| M4 Instructions from | Only me |
| M5 Memory | ★ Files in its repository: my experience, goals, applications, interview notes (private) |
| M6 Connections | None required; optionally personal email (read, to track application replies) and a notes tool |
| M7 Channel | ★ Claude app |
| M8 Schedule | 1 check a week + on demand; daily during an active job search |
| M9 Always ask | ★ list, plus: applying, messaging recruiters or employers, sharing my resume, anything public |
| M10 Token plan | ~4 runs/week (raise during a job search) |
| D31 Team | Personal board: role `career-coach`, reports to owner, may message jarvis, researcher, teacher (e.g. market research, a learning plan for a skill gap) |

4. Read the blueprint, ask for changes, then say **"build it"**. Jarvis fills the repository, sets up the
   agent's memory, adds it to its agent registry and projects list (and adds it to the personal board's `chain.yaml`), and gives you the routine steps.

## 6. Create its routines (about 5 minutes)
At **claude.ai/code/routines → New routine**, once per routine below. Paste the prompt Jarvis gives you (it's
also in the agent's `docs/routines/`), choose repository **<you>/agent-career**, environment **Career**, and tick
only the listed connectors (untick the rest).

| Routine | Schedule (your time zone) | Model | Connectors |
|---|---|---|---|
| Career check-in | Monday 18:00 | Capable | None (or personal email, notes) |

Then say **"routines done"** in your Jarvis session. It checks them and asks you to press **Run now** once on each
(dry runs: nothing is sent until go-live).

## 7. Trial and go-live
1. Watch the dry runs; when they look right, open a session on **<you>/agent-career** and say **"go live"**.
2. One week at low autonomy (drafts and proposals only), then a review in Jarvis's weekly digest.
3. Only after that review, start the next agent in the [build order](README.md#build-order).

**Checks:** the agent appears in Jarvis's agent registry and briefing · its Run Log gets a row per run · its
weekly budget shows in Jarvis's digest · it reads the personal board and answers items addressed to it · talking to agents outside its chain goes through contact requests you approve.

## Using it
- Start with **"Here's my resume and where I want to be in 3 years: build me a career map."**
- For a role you're applying to: **"Tailor my resume and prepare me for this interview: <job link or text>."**
- It can ask the Researcher about companies and salaries, and the Teacher for a plan to close a skill gap, on the
  personal board.
