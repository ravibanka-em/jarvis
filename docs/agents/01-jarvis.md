# Jarvis (main agent)

Your main agent and home base: the **manager of all other agents** and your one point of contact. Memory, the list of projects it may work in, the registry of every agent it
builds, your daily briefing, health checks and token budgets for all agents.

| | |
|---|---|
| **Repository** | `jarvis` (your private copy of the starter) |
| **GitHub owner** | **Your personal account** |
| **Environment** | `Jarvis` |
| **Time** | about 45 minutes, plus a one-week trial |

## Owner: your personal account, not the organisation
When you click **Use this template → Create a new repository**, the **Owner** dropdown shows your personal
account and your firm's organisation. Choose **your personal account**. Jarvis is your personal assistant; it
also manages the firm's agents, but it shouldn't belong to the firm. It reaches the firm's repositories through
the Claude GitHub app installed on the organisation (see below), not by living there.

## Steps
Follow **[docs/install.md](../install.md)**: it is the full step-by-step guide for Jarvis. While you do:

1. **Part A, step 4:** **Owner = your personal account**, **Private**.
2. **Part B1, step 8 (Claude GitHub app on your personal account):** select `jarvis`, plus `personal-board` and each
   personal agent's repository (`agent-friday`, `agent-research`, …) as you create them.
3. **Part B2:** create the `Jarvis` environment.
4. **Part D:** in setup, choice **D31 (projects)**: start with ★ none. Each agent's guide adds its repository to
   Jarvis's projects list when it's built.
5. **Part D, choices D29 and D30:** take the ★ answers (below).
6. **Part E:** create Jarvis's routines with the suggested models.

## Suggested model
From [the model guide](../model-guide.md): the fewest tokens without lowering the quality of the work.

| Routine or session | Suggested model | Why |
|---|---|---|
| Scheduled runs (4 a day) | Balanced (Sonnet) | Triage, briefing and relays: writing at high volume |
| Chat runs (on demand) | Balanced (Sonnet) | Frequent; answers, approvals and relays |
| Weekly digest | Most capable (Opus) | Learning from your edits and the token report across all agents: judgement, once a week |
| Building an agent (a session you open) | Most capable (Opus) | Blueprints and builds are judgement-heavy and rare |

Each is a one-week trial; the weekly token review moves a routine up a tier at once if quality slips.

## Weekly token optimisation (D30)
★ **Review its own use and collate everyone's.** Every week Jarvis reviews its own runs, steps, models and
quality signals, then collates every agent's weekly review into one token report (`memory/token-report.md`).
Its digest proposes changes for each agent, and fixes that would help all of them, each with a J-ref. You
approve; Jarvis applies them in each agent's repository and sends you the commit link.

## Talking to your agents
You can talk to **any agent directly** (a session on its repository) or **through Jarvis**. Directly is cheaper
for work that belongs to one agent. Use Jarvis for status across agents, work involving several agents, or when
you're not sure who should do something.

## Giving Jarvis access to the firm (when you reach step 4 of the build order)
Jarvis needs to read the firm's repositories (for health checks) and work in them when you ask.
1. Install the Claude GitHub app on the **organisation** too (each firm guide, step 2, explains how). Select the
   firm repositories there as you create them.
2. In a Jarvis session, say **"add project <org>/<repo>"** for each firm repository (the agent builder does this
   automatically for agents it builds).
3. Jarvis never changes another environment's settings; you do.

## Checks
- Jarvis's briefing arrives at the time you chose.
- Its weekly digest shows its token use against your plan and, once other agents exist, the token report for
  all agents.
- "add project …" works for a firm repository once that repository is selected in the organisation's Claude app.
