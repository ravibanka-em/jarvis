# Cybersecurity Manager

Makes sure everything the developers produce is secure and doesn't expose the firm or its clients to intellectual-property theft or cyber threats: secure-code review, dependency and secret scanning, access and licensing checks, and a required security gate in every client pipeline. Works alongside the Business Analyst and Project Manager, reporting to Operations.

| | |
|---|---|
| **Repository** | `firm-security` |
| **GitHub owner** | **Your firm's organisation** |
| **Environment** | `Security` |
| **Time** | about 45 minutes, plus a one-week trial |

## Before you start
The CEO, firm board and managers built ([04](04-ceo-and-board.md)–[07b](07b-finance-manager.md)). Ideally the System Admin too ([11-system-admin.md](11-system-admin.md)), since they work on the pipelines together.

## 1. Create the repository (about 2 minutes)
1. Go to **github.com/new** (signed in as yourself).
2. **Owner:** choose **your firm's organisation** from the Owner dropdown. Everything for the firm lives in the firm's organisation, so the firm owns its work.
3. **Repository name:** `firm-security`.
4. Choose **Private**.
5. Leave **Add a README**, **.gitignore** and **license** all unticked, so the repository starts empty (Jarvis
   fills it in).
6. Click **Create repository**.

> Creating it yourself, under the right owner, is the reliable way: a cloud session may not be allowed to create
> repositories under an organisation, and you control exactly where it lands.

## 2. Give Claude access to it (about 1 minute)
The Claude GitHub app is installed **separately** on your personal account and on your organisation.
1. GitHub → your organisation's page → **Settings** → **GitHub Apps** (under Integrations) → **Claude** → **Configure**.
2. Under **Repository access**, keep **Only select repositories** and add `firm-security`. Save.
3. **First firm repository only:** if Claude isn't installed on the organisation yet, install it: in
   claude.ai/code open the repository picker → **Add repositories / Configure GitHub** → on GitHub choose your
   **organisation** (not your personal account) → **Only select repositories** → pick the repository → **Install**.
   You need to be an owner of the organisation (you are, if you created it).

## 3. Environment: Security (about 2 minutes)
1. claude.ai/code → environment menu → **Add environment**.
2. **Name:** `Security` · **Personal** · **Network access: Limited** with **Allow package managers** ticked.
3. Leave variables and setup script empty. Never put keys in variables (they're stored as plain text).
4. If the settings show a **Repositories** list, add `<org>/firm-security`.
   **Security** is its own environment: keys for security tools (e.g. a scanning service) go here as secure
   **network secrets**. It never holds client hosting keys; those stay in each client's environment.
5. Save.

## 4. Give it the firm board
The board repository (`firm-board`, in your organisation) must also be selected in the Claude GitHub app on the
organisation (step 2), so this agent's routines can read and write it. Do this once; it covers all firm agents.

## 5. Build it with Jarvis (about 20–30 minutes)
1. Open a session on **your Jarvis repository** (claude.ai/code or the mobile app), environment **Jarvis**.
2. Say: **"Build an agent for the Cybersecurity Manager of my IT firm, reporting to the Operations Manager. I've already created the repository <org>/firm-security
   and the environment Security."**
3. Jarvis asks the 11 required questions (M1–M11), then up to 31 choices (D1–D31), the same build flow for every agent. Suggested answers for this agent (its **basic
   role**; give your **detailed roles, responsibilities and activities** at M2 (Jobs), or add them later by telling the
   agent "from now on…"):

| Question | Suggested answer |
|---|---|
| M1 Name and purpose | Cybersecurity Manager: keep everything we build secure and protect our and our clients' intellectual property |
| M2 Jobs | Security standards for all projects; a required security check in every client pipeline (code scan, dependency and licence check, secret scan); security review of pull requests; access reviews of repositories and environments; IP protection (licences, code provenance, no client code leaving its repository); incident response plan; monthly security report |
| M3 Instructions from | Me; goals from the Operations, Marketing and Sales managers through the firm board |
| M5 Memory | ★ Files in its repository |
| M6 Connections | GitHub (client repositories, read), security scanning tools if any |
| M7 Channel | ★ Claude app; critical findings also alert you directly |
| M8 Schedule | 2 runs a day on working days |
| M9 Always ask | ★ list, plus: any access change, any finding it wants to accept as a known risk, anything sent to a client |
| M11 Token plan | ~10 runs/week + up to 3 security-review workers/week |
| D31 Team | Yes, firm board; role `cybersecurity-manager`, reports to ops-manager, accepts goals from ops-manager, marketing-manager, sales-manager; starts workers: security-reviewer |
| D32 Worker sessions | Allowed: security-review workers per client project |
| D29 Model per routine | ★ The suggested models below (one-week trial) |
| D30 Weekly token optimisation | ★ Self-review every week |

4. Read the blueprint, ask for changes, then say **"build it"**. Jarvis fills the repository, sets up the
   agent's memory, adds it to its agent registry and projects list (and adds it to the firm board's `chain.yaml`), and gives you the routine steps.

## 6. Create its routines (about 5 minutes)
At **claude.ai/code/routines → New routine**, once per routine below. Paste the prompt Jarvis gives you (it's
also in the agent's `docs/routines/`), choose repository **<org>/firm-security**, environment **Security**, and tick
only the listed connectors (untick the rest).

| Routine | Schedule (your time zone) | Model | Connectors |
|---|---|---|---|
| Security run | Mon–Fri, two times offset from the others (e.g. 12:30 and 16:30) | Most capable (Opus) | GitHub, scanning tools |

Then say **"routines done"** in your Jarvis session. It checks them and asks you to press **Run now** once on each
(dry runs: nothing is sent until go-live).

## Suggested model
Worked out with [the model guide](../model-guide.md) (four questions per routine: risk, judgement, writing,
volume), to use the fewest tokens without lowering the quality of the work. Pick these in each routine's model
picker. Each starts as a one-week trial; the weekly token review moves a routine up one tier at once if quality
slips, and tries a cheaper tier only after 3 clean weeks (never for risky work).

| Routine or worker | Suggested model |
|---|---|
| Security run | Most capable (Opus) |
| Security-review workers | Most capable (Opus) |

**Why:** Security review is judgement where a miss is costly → Most capable, including its review workers.

**Weekly token review (D30):** ★ the agent reviews its own token use every week and writes `memory/token-review.md`. Jarvis collates it with every other agent's review in one weekly token
report and proposes changes for your approval.

## Talking to it
- **Directly:** open a session on **<org>/firm-security** (claude.ai/code or the Claude app, environment
  **Security**) and talk to it. It treats that as your instruction, saves it in its memory and updates its status
  page, so Jarvis stays informed. Best for work that is only this agent's: it's the cheapest route.
- **Through Jarvis:** for status across agents ("update me on all agents"), work that involves several agents,
  or when you're not sure who should do it. Jarvis passes it on as a goal or question (on the board, for board
  agents), and the agent picks it up on its next run.

## 7. Trial and go-live
1. Watch the dry runs; when they look right, open a session on **<org>/firm-security** and say **"go live"**.
2. One week at low autonomy (drafts and proposals only), then a review in Jarvis's weekly digest.
3. Only after that review, start the next agent in the [build order](README.md#build-order).

**Checks:** the agent appears in Jarvis's agent registry and briefing · its Run Log gets a row per run · its
weekly budget shows in Jarvis's digest · it reads the firm board and answers items addressed to it · talking to agents outside its chain goes through contact requests you approve.

## Its place in the pipeline
The Cybersecurity Manager owns the **security gate** in every client pipeline (step 2 of the CI/CD flow): code
scanning, dependency and licence checks and secret scanning run as **required checks**, so insecure code can't
auto-merge. It reviews findings, blocks or approves exceptions (your approval for accepted risks), and keeps a
`roles/security-reviewer.md` playbook for its security-review workers.

## IP protection basics it enforces
- Client code stays in that client's repository and environment; no copying between client projects.
- Every dependency's licence is checked; incompatible licences block the merge.
- No secrets in code; keys only as environment network secrets or GitHub Actions secrets.
- Repository access reviewed monthly: only the agents and people who need it.
