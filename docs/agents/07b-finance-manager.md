# Finance Manager (accounts, billing, bookkeeping)

Runs the firm's money in **Zoho Books** and **Zoho Payroll**: invoices and billing, payment reminders, expenses, bookkeeping, payroll preparation and monthly reports, in **INR under Indian tax (GST)** at first, adding **AED and UAE VAT** later. Works alongside Operations, Marketing and Sales, reporting to the CEO. Every money and payroll action needs your approval.

| | |
|---|---|
| **Repository** | `firm-finance` |
| **GitHub owner** | **Your firm's organisation** |
| **Environment** | `Firm-Finance` |
| **Time** | about 45 minutes, plus a one-week trial |

## Before you start
The CEO agent and firm board built ([04-ceo-and-board.md](04-ceo-and-board.md)). An accounting tool for the
firm: **Zoho Books** and **Zoho Payroll**, connected in claude.ai → Settings → Connectors (a Zoho connector
signed in as **you or a finance user**, never someone else's account), or, if no connector covers them, their API
access added to the **Firm-Finance** environment as a secure network secret (the System Admin gives you the steps).

## 1. Create the repository (about 2 minutes)
1. Go to **github.com/new** (signed in as yourself).
2. **Owner:** choose **your firm's organisation** from the Owner dropdown. Everything for the firm lives in the firm's organisation, so the firm owns its work.
3. **Repository name:** `firm-finance`.
4. Choose **Private**.
5. Leave **Add a README**, **.gitignore** and **license** all unticked, so the repository starts empty (Jarvis
   fills it in).
6. Click **Create repository**.

> Creating it yourself, under the right owner, is the reliable way: a cloud session may not be allowed to create
> repositories under an organisation, and you control exactly where it lands.

## 2. Give Claude access to it (about 1 minute)
The Claude GitHub app is installed **separately** on your personal account and on your organisation.
1. GitHub → your organisation's page → **Settings** → **GitHub Apps** (under Integrations) → **Claude** → **Configure**.
2. Under **Repository access**, keep **Only select repositories** and add `firm-finance`. Save.
3. **First firm repository only:** if Claude isn't installed on the organisation yet, install it: in
   claude.ai/code open the repository picker → **Add repositories / Configure GitHub** → on GitHub choose your
   **organisation** (not your personal account) → **Only select repositories** → pick the repository → **Install**.
   You need to be an owner of the organisation (you are, if you created it).

## 3. Environment: Firm-Finance (about 2 minutes)
1. claude.ai/code → environment menu → **Add environment**.
2. **Name:** `Firm-Finance` · **Personal** · **Network access: Limited** with **Allow package managers** ticked.
3. Leave variables and setup script empty. Never put keys in variables (they're stored as plain text).
4. If the settings show a **Repositories** list, add `<org>/firm-finance`.
   **Firm-Finance** is separate from the other firm environments on purpose: accounting and banking keys
   live only here. Add them as secure **network secrets** for their host, never as variables.
5. Save.

## 4. Give it the firm board
The board repository (`firm-board`, in your organisation) must also be selected in the Claude GitHub app on the
organisation (step 2), so this agent's routines can read and write it. Do this once; it covers all firm agents.

## 5. Build it with Jarvis (about 20–30 minutes)
1. Open a session on **your Jarvis repository** (claude.ai/code or the mobile app), environment **Jarvis**.
2. Say: **"Build an agent for the Finance Manager of my IT firm (accounts, billing, bookkeeping), reporting to the CEO agent. I've already created the repository <org>/firm-finance
   and the environment Firm-Finance."**
3. Jarvis asks the 11 required questions (M1–M11), then up to 31 choices (D1–D31), the same build flow for every agent. Suggested answers for this agent (its **basic
   role**; give your **detailed roles, responsibilities and activities** at M2 (Jobs), or add them later by telling the
   agent "from now on…"):

| Question | Suggested answer |
|---|---|
| M1 Name and purpose | Finance Manager: accounts, invoicing, billing, bookkeeping and monthly financial reports for the firm |
| M2 Jobs | Draft invoices in Zoho Books for won and delivered work (GST-compliant, INR), payment reminders, record expenses and receipts, monthly bookkeeping and P&L summary, payroll preparation in Zoho Payroll, cash-flow warnings. Later: AED invoices and UAE VAT when the firm starts operating there |
| M3 Instructions from | Me; goals from the CEO agent through the firm board |
| M5 Memory | ★ Files in its repository (no card numbers or passwords, ever) |
| M6 Connections | Zoho Books, Zoho Payroll, firm email (read + drafts). Read only for any bank feed. Payroll data (salaries, personal details) stays in Zoho Payroll, never copied into its files |
| M7 Channel | ★ Claude app |
| M8 Schedule | 1 run a day on working days + monthly close |
| M9 Always ask | ★ list, plus: **every** invoice, payment, refund, price, tax filing, payroll run or bank action; it drafts, you approve |
| M11 Token plan | ~6 runs/week |
| D31 Team | Yes, board `firm-board`; role `finance-manager`, reports to ceo, accepts goals from ceo, may message ops-manager, marketing-manager, sales-manager, project-manager, researcher |
| D29 Model per routine | ★ The suggested models below (one-week trial) |
| D30 Weekly token optimisation | ★ Self-review every week |

4. Read the blueprint, ask for changes, then say **"build it"**. Jarvis fills the repository, sets up the
   agent's memory, adds it to its agent registry and projects list (and adds it to the firm board's `chain.yaml`), and gives you the routine steps.

## 6. Create its routines (about 5 minutes)
At **claude.ai/code/routines → New routine**, once per routine below. Paste the prompt Jarvis gives you (it's
also in the agent's `docs/routines/`), choose repository **<org>/firm-finance**, environment **Firm-Finance**, and tick
only the listed connectors (untick the rest).

| Routine | Schedule (your time zone) | Model | Connectors |
|---|---|---|---|
| Finance run | Mon–Fri 16:00 | Most capable (Opus) | Zoho Books, firm email |
| Monthly close and payroll prep | 1st working day of the month, 10:00 | Most capable (Opus) | Zoho Books, Zoho Payroll |

Then say **"routines done"** in your Jarvis session. It checks them and asks you to press **Run now** once on each
(dry runs: nothing is sent until go-live).

## Suggested model
Worked out with [the model guide](../model-guide.md) (four questions per routine: risk, judgement, writing,
volume), to use the fewest tokens without lowering the quality of the work. Pick these in each routine's model
picker. Each starts as a one-week trial; the weekly token review moves a routine up one tier at once if quality
slips, and tries a cheaper tier only after 3 clean weeks (never for risky work).

| Routine or worker | Suggested model |
|---|---|
| Finance run | Most capable (Opus) |
| Monthly close and payroll prep | Most capable (Opus) |

**Why:** Money, GST and payroll: a subtle mistake costs real money, and it runs about 6 times a week → Most capable.

**Weekly token review (D30):** ★ the agent reviews its own token use every week and writes `memory/token-review.md`. Jarvis collates it with every other agent's review in one weekly token
report and proposes changes for your approval.

## Talking to it
- **Directly:** open a session on **<org>/firm-finance** (claude.ai/code or the Claude app, environment
  **Firm-Finance**) and talk to it. It treats that as your instruction, saves it in its memory and updates its status
  page, so Jarvis stays informed. Best for work that is only this agent's: it's the cheapest route.
- **Through Jarvis:** for status across agents ("update me on all agents"), work that involves several agents,
  or when you're not sure who should do it. Jarvis passes it on as a goal or question (on the board, for board
  agents), and the agent picks it up on its next run.

## 7. Trial and go-live
1. Watch the dry runs; when they look right, open a session on **<org>/firm-finance** and say **"go live"**.
2. One week at low autonomy (drafts and proposals only), then a review in Jarvis's weekly digest.
3. Only after that review, start the next agent in the [build order](README.md#build-order).

**Checks:** the agent appears in Jarvis's agent registry and briefing · its Run Log gets a row per run · its
weekly budget shows in Jarvis's digest · it reads the firm board and answers items addressed to it · talking to agents outside its chain goes through contact requests you approve.

## Money rules
- It **never** sends an invoice, makes or approves a payment, or changes bank details on its own: it drafts, you
  approve each one (a `J-n` approval ref).
- Sales tells it about won deals and the Project Manager about delivered milestones, on the board; it drafts the
  matching invoices.
- Tax and legal questions are flagged for you or your accountant; it never gives a final answer on them (GST now,
  UAE VAT later).
- Payroll: it prepares runs and payslip checks in Zoho Payroll; you approve every run. Salary and personal data
  never leave Zoho Payroll.
- Currency: INR at first; when the UAE entity starts, Jarvis helps you add AED, UAE VAT and the new organisation
  in Zoho Books with the Finance Manager.
