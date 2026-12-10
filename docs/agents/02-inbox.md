# Inbox agent (personal email)

Triages your **personal** email, drafts replies in your style for approval, tracks follow-ups. Email only for now; WhatsApp is added later (see the end of this guide).

| | |
|---|---|
| **Repository** | `agent-inbox` |
| **GitHub owner** | **Your personal account** |
| **Environment** | `Inbox` |
| **Time** | about 45 minutes, plus a one-week trial |

## Before you start
Jarvis installed and live ([01-jarvis.md](01-jarvis.md)). Your personal email connected in claude.ai → Settings → Connectors (e.g. Gmail).

## 1. Create the repository (about 2 minutes)
1. Go to **github.com/new** (signed in as yourself).
2. **Owner:** choose **your personal account** from the Owner dropdown. Personal agents stay on your personal account, away from the firm.
3. **Repository name:** `agent-inbox`.
4. Choose **Private**.
5. Leave **Add a README**, **.gitignore** and **license** all unticked, so the repository starts empty (Jarvis
   fills it in).
6. Click **Create repository**.

> Creating it yourself, under the right owner, is the reliable way: a cloud session may not be allowed to create
> repositories under an organisation, and you control exactly where it lands.

## 2. Give Claude access to it (about 1 minute)
The Claude GitHub app is installed **separately** on your personal account and on your organisation.
1. GitHub → your avatar → **Settings** → **Applications** → **Installed GitHub Apps** → **Claude** → **Configure**.
2. Under **Repository access**, keep **Only select repositories** and add `agent-inbox`. Save.


## 3. Environment: Inbox (about 2 minutes)
1. claude.ai/code → environment menu → **Add environment**.
2. **Name:** `Inbox` · **Personal** · **Network access: Limited** with **Allow package managers** ticked.
3. Leave variables and setup script empty. Never put keys in variables (they're stored as plain text).
4. If the settings show a **Repositories** list, add `<you>/agent-inbox`.
5. Save.

## 4. Create the personal board
See **The personal board** at the end of this guide (do it before step 5).

## 5. Build it with Jarvis (about 20–30 minutes)
1. Open a session on **your Jarvis repository** (claude.ai/code or the mobile app), environment **Jarvis**.
2. Say: **"Build an agent for my personal email (email only for now). I've already created the repository <you>/agent-inbox
   and the environment Inbox."**
3. Jarvis asks the 11 required questions, then up to 31 choices. Suggested answers for this agent (its **basic
   role**; give your **detailed roles, responsibilities and activities** at M3, or add them later by telling the
   agent "from now on…"):

| Question | Suggested answer |
|---|---|
| M1 Name and purpose | Inbox agent: keep my personal inbox under control: triage, drafts, follow-ups |
| M3 Jobs | Inbox triage and draft replies (every run), follow-ups I'm waiting on (every run), daily inbox summary into Jarvis's briefing |
| M4 Instructions from | Only me |
| M5 Memory | ★ Files in its repository |
| M6 Connections | Personal email (read + drafts). Never: any firm or work account |
| M7 Channel | ★ Claude app; urgent items also reported to Jarvis |
| M8 Schedule | ★ 4 runs on working days |
| M9 Always ask | ★ list, plus: sending any email |
| M10 Token plan | ~20 runs/week, quick check only at the cap |
| D31 Team | Yes: **create the personal board now** (`personal-board`); role `inbox`, reports to owner, may message jarvis, friday |

4. Read the blueprint, ask for changes, then say **"build it"**. Jarvis fills the repository, sets up the
   agent's memory, adds it to its agent registry and projects list (and adds it to the personal board's `chain.yaml`), and gives you the routine steps.

## 6. Create its routines (about 5 minutes)
At **claude.ai/code/routines → New routine**, once per routine below. Paste the prompt Jarvis gives you (it's
also in the agent's `docs/routines/`), choose repository **<you>/agent-inbox**, environment **Inbox**, and tick
only the listed connectors (untick the rest).

| Routine | Schedule (your time zone) | Model | Connectors |
|---|---|---|---|
| Inbox run | Mon–Fri 08:15, 11:15, 14:15, 17:15 (offset from Jarvis's runs) | Lighter (trial) | Personal email |

Then say **"routines done"** in your Jarvis session. It checks them and asks you to press **Run now** once on each
(dry runs: nothing is sent until go-live).

## 7. Trial and go-live
1. Watch the dry runs; when they look right, open a session on **<you>/agent-inbox** and say **"go live"**.
2. One week at low autonomy (drafts and proposals only), then a review in Jarvis's weekly digest.
3. Only after that review, start the next agent in the [build order](README.md#build-order).

**Checks:** the agent appears in Jarvis's agent registry and briefing · its Run Log gets a row per run · its
weekly budget shows in Jarvis's digest · it reads the personal board and answers items addressed to it · talking to agents outside its chain goes through contact requests you approve.

## The personal board (created in this step)
1. **Create it yourself first**, like step 1: Owner = **your personal account**, name `personal-board`, Private,
   empty. Add it to the Claude GitHub app on your personal account (step 2).
2. In the build conversation, tell Jarvis: **"The personal board is <you>/personal-board, already created."**
   Jarvis copies the board template into it, using `chain-personal.example.yaml` as its `chain.yaml`, and adds
   itself and the Inbox agent.
3. Every later personal agent (Friday, Researcher, Teacher, Career Coach) joins this board in its own guide.

## Later: adding WhatsApp
When you want it, open the Researcher (or Jarvis) and say **"compare ways to connect WhatsApp to my Inbox agent"**.
Options include the WhatsApp Business platform (needs a business number) and bridge services. After you pick one,
the System Admin (or Jarvis, before the firm exists) gives you the exact setup steps. Any account, number, key or
cost needs your approval; keys go into the **Inbox** environment as secure network secrets, never into files.
