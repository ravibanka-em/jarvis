# System Admin

Sets up and manages hosting for the firm and each client project, starting with **Hostinger** (the firm's own website and initial projects) and handling whatever provider a client or project needs; builds and maintains each project's CI/CD pipeline; monitors websites and servers; and helps set up WhatsApp later. Reports to Operations; also takes goals from Marketing and Sales.

| | |
|---|---|
| **Repository** | `firm-sysadmin` |
| **GitHub owner** | **Your firm's organisation** |
| **Environment** | `Infra` |
| **Time** | about 45 minutes, plus a one-week trial |

## Before you start
The CEO, the firm board and the three managers built ([05](05-operations-manager.md), [06](06-marketing-manager.md), [07](07-sales-manager.md)).

## 1. Create the repository (about 2 minutes)
1. Go to **github.com/new** (signed in as yourself).
2. **Owner:** choose **your firm's organisation** from the Owner dropdown. Everything for the firm lives in the firm's organisation, so the firm owns its work.
3. **Repository name:** `firm-sysadmin`.
4. Choose **Private**.
5. Leave **Add a README**, **.gitignore** and **license** all unticked, so the repository starts empty (Jarvis
   fills it in).
6. Click **Create repository**.

> Creating it yourself, under the right owner, is the reliable way: a cloud session may not be allowed to create
> repositories under an organisation, and you control exactly where it lands.

## 2. Give Claude access to it (about 1 minute)
The Claude GitHub app is installed **separately** on your personal account and on your organisation.
1. GitHub → your organisation's page → **Settings** → **GitHub Apps** (under Integrations) → **Claude** → **Configure**.
2. Under **Repository access**, keep **Only select repositories** and add `firm-sysadmin`. Save.
3. **First firm repository only:** if Claude isn't installed on the organisation yet, install it: in
   claude.ai/code open the repository picker → **Add repositories / Configure GitHub** → on GitHub choose your
   **organisation** (not your personal account) → **Only select repositories** → pick the repository → **Install**.
   You need to be an owner of the organisation (you are, if you created it).

## 3. Environment: Infra (about 2 minutes)
1. claude.ai/code → environment menu → **Add environment**.
2. **Name:** `Infra` · **Personal** · **Network access: Limited** with **Allow package managers** ticked.
3. Leave variables and setup script empty. Never put keys in variables (they're stored as plain text).
4. If the settings show a **Repositories** list, add `<org>/firm-sysadmin`.
   **Infra** is the System Admin's own environment. Hosting and monitoring keys for a **specific client** go in
   that client's environment ([12-client-projects-and-workers.md](12-client-projects-and-workers.md)); only keys for
   firm-wide tools (e.g. the monitoring service) go here, as secure **network secrets**, never as variables.
5. Save.

## 4. Give it the firm board
The board repository (`firm-board`, in your organisation) must also be selected in the Claude GitHub app on the
organisation (step 2), so this agent's routines can read and write it. Do this once; it covers all firm agents.

## 5. Build it with Jarvis (about 20–30 minutes)
1. Open a session on **your Jarvis repository** (claude.ai/code or the mobile app), environment **Jarvis**.
2. Say: **"Build an agent for the System Admin of my IT firm, reporting to the Operations Manager. I've already created the repository <org>/firm-sysadmin
   and the environment Infra."**
3. Jarvis asks the 11 required questions, then up to 31 choices. Suggested answers for this agent (its **basic
   role**; give your **detailed roles, responsibilities and activities** at M3, or add them later by telling the
   agent "from now on…"):

| Question | Suggested answer |
|---|---|
| M1 Name and purpose | System Admin: sets up and manages hosting for the firm and each client project, starting with **hostinger** (the firm's own website and initial projects) and handling whatever provider a client or project needs; builds and maintains each project's ci/cd pipeline; monitors websites and servers; and helps set up whatsapp later |
| M3 Jobs | Hosting setup and management on Hostinger and any other provider a project needs (one provider's access per project environment), CI/CD pipeline per client repository, uptime monitoring (reads alerts from a monitoring service), deploys to staging, production releases after your one click, provider documentation per project |
| M4 Instructions from | Me; goals from the Operations, Marketing and Sales managers through the firm board |
| M5 Memory | ★ Files in its repository |
| M6 Connections | GitHub (client repositories), monitoring service alerts (email), hosting providers such as Hostinger (API access per project environment) |
| M7 Channel | ★ Claude app |
| M8 Schedule | 2 runs a day on working days |
| M9 Always ask | ★ list, plus: any server, security or database change; production releases |
| M10 Token plan | ~10 runs/week |
| D31 Team | Yes, board `firm-board`; role `system-admin`, reports to ops-manager, accepts goals from ops-manager, marketing-manager, sales-manager |
| D32 Worker sessions | ★ Not needed |

4. Read the blueprint, ask for changes, then say **"build it"**. Jarvis fills the repository, sets up the
   agent's memory, adds it to its agent registry and projects list (and adds it to the firm board's `chain.yaml`), and gives you the routine steps.

## 6. Create its routines (about 5 minutes)
At **claude.ai/code/routines → New routine**, once per routine below. Paste the prompt Jarvis gives you (it's
also in the agent's `docs/routines/`), choose repository **<org>/firm-sysadmin**, environment **Infra**, and tick
only the listed connectors (untick the rest).

| Routine | Schedule (your time zone) | Model | Connectors |
|---|---|---|---|
| System Admin run | Mon–Fri, two times offset from the managers' runs (e.g. 11:30 and 15:30) | Capable | As in M6 |

Then say **"routines done"** in your Jarvis session. It checks them and asks you to press **Run now** once on each
(dry runs: nothing is sent until go-live).

## 7. Trial and go-live
1. Watch the dry runs; when they look right, open a session on **<org>/firm-sysadmin** and say **"go live"**.
2. One week at low autonomy (drafts and proposals only), then a review in Jarvis's weekly digest.
3. Only after that review, start the next agent in the [build order](README.md#build-order).

**Checks:** the agent appears in Jarvis's agent registry and briefing · its Run Log gets a row per run · its
weekly budget shows in Jarvis's digest · it reads the firm board and answers items addressed to it · talking to agents outside its chain goes through contact requests you approve.

## Monitoring without burning tokens
Don't let the System Admin poll every website itself. Use a monitoring service (many have free tiers) that checks
your sites every few minutes and **emails alerts**; the System Admin reads those alerts on its runs and acts or
escalates. Urgent outages go to you straight away on its channel.

## Later: WhatsApp
When you decide on a WhatsApp route (the Researcher compares options), the System Admin sets it up with you: it
gives you exact steps, and any number, account, key or cost needs your approval.
