# Client projects, developer and tester workers

Developer and tester agents aren't standing agents with their own repositories. They are **workers**: started
per task by the Business Analyst or Project Manager, **inside the client project's repository and environment**,
following the role playbooks in `firm-ba/roles/`, and closed when the task is done. Each client project gets its
own repository, environment and CI/CD pipeline.

| | |
|---|---|
| **Repository** | `client-<name>` (one per client project, e.g. `client-acme-portal`) |
| **GitHub owner** | **Your firm's organisation** |
| **Environment** | `client-<name>` (one per client project) |
| **Time** | about 1 hour for the first project (pipeline included), less after |

## Before you start
All firm agents built and past their trials ([04](04-ceo-and-board.md)–[11](11-system-admin.md)). A client
engagement approved by you (usually via a Sales proposal and the CEO).

## 1. Create the project repository
1. **github.com/new** → **Owner: your firm's organisation** → name `client-<name>` → **Private** → leave
   README unticked if the code will come from the client, or tick it for a brand-new project → **Create**.
2. If the client already has code elsewhere, the System Admin will give you the import steps instead.

## 2. Give Claude access
Organisation → **Settings** → **GitHub Apps** → **Claude** → **Configure** → add `client-<name>` → Save.

## 3. Create the project's environment (you; the agents never change environments)
1. claude.ai/code → environment menu → **Add environment** → name `client-<name>` → **Personal** →
   **Network access: Limited** + **Allow package managers**.
2. **Allowed domains:** only what the project needs (e.g. its hosting provider's API, its package registry). The
   System Admin tells you the exact list.
3. **Keys** (hosting, database, payment test keys…): add each as a secure **network secret** for its host,
   never as a variable. Ask the System Admin in a session on this environment and it shows you a secure form; it
   never sees the value.
4. If the settings show a **Repositories** list, add `<org>/client-<name>`. Save.

## 4. Register the project with the agents
In a Jarvis session: **"add project <org>/client-<name>, code changes via worker sessions, environment
client-<name>"**. Then put a `goal` on the firm board (or ask the Operations Manager to): **"Set up the
client-<name> project."** From there the System Admin and Project Manager take over:

## 5. Pipeline and protection (System Admin, with a few clicks from you)
The System Admin writes the CI/CD pipeline (GitHub Actions) into the repository, with the **Cybersecurity
Manager's security gate** as required checks (code scan, dependency and licence check, secret scan): build,
tests, lint, type checks, security gate, preview deploy and smoke tests, the AI review step, auto-merge into staging, staging
deploy, and a production deploy with your approval. Then it gives you these settings to click, in the
repository's **Settings**:
1. **General → Pull Requests → Allow auto-merge:** on.
2. **Branches (or Rules → Rulesets):** for `staging`, **require status checks to pass** (the pipeline's checks),
   no required approvals. For `main` / production: **restrict who can push** to you, or require your approval.
3. **Environments → New environment `production`:** **Required reviewers: you**. This is your one-click
   release gate.
4. **Secrets and variables → Actions:** the keys the pipeline needs (e.g. deploy key, the AI review's Anthropic
   key). These are GitHub's secrets, separate from Claude environment secrets.

## 6. How workers run
- The Business Analyst writes requirements; the Project Manager breaks them into **task cards** on the board.
- For each card, the BA or PM starts a **developer worker** session on `client-<name>` in environment
  `client-<name>`, with the developer playbook: code on a branch, open a pull request, auto-merge turned on.
- A **tester worker** writes and runs tests and reviews the pull request, posting its verdict on it.
- The pipeline's checks decide the merge into staging. Production is your one click (unless you later mark the
  repository low-risk).
- Each worker counts in its starter's weekly worker limit and token budget; Jarvis reports them in the digest.

## 7. Checks for the first task
- A pull request appears, opened by a developer worker, with auto-merge on.
- The pipeline runs all checks; a deliberate failing test blocks the merge.
- After merge, staging deploys; the System Admin's monitoring sees it.
- Your production release request arrives (GitHub notification / the Project Manager's message); one click
  releases it.
- Note the author name on the pull request (you or a Claude bot): see "One GitHub detail" in the
  [plan](../../examples/it-firm-plan/README.md#merging-and-releases-cicd).
