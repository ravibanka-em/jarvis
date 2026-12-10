# Choosing a model for each agent

Goal: **spend as few tokens as possible without lowering the quality of the work.** Every routine (and every
worker type) gets a suggested model, worked out the same way for every agent, so the suggestion is repeatable
rather than a matter of taste. The agent builder applies this guide at question **D29** and shows you the
answers to the four questions below, so you can check the reasoning.

## The three tiers
| Tier | Model name in the routine picker (Dec 2026) | Use for |
|---|---|---|
| **Most capable** | Opus | Judgement where a mistake is costly: strategy, money and tax, security, requirements, research synthesis |
| **Balanced** | Sonnet | Most work: triage, drafting, coordination, content, code and tests |
| **Fast** | Haiku | Mechanical runs: reminders, status checks, relays, filling a template |

Model names change; use whatever the picker calls each tier and record the exact names in the agent's config.
A higher tier uses your plan's allowance noticeably faster per step, so it is reserved for the routines that
need it. **(check)** If the routine picker doesn't offer the Fast tier, use Balanced.

## Four questions per routine (answer for what the routine *mostly* does)
1. **Risk:** can a subtle mistake cost money, tax or legal trouble, a security hole, a client relationship, or
   reach someone under your name? (Your approval step catches obvious mistakes, not subtle ones such as a wrong
   GST rate or a weak firewall rule.)
2. **Judgement depth:** does it plan, synthesise many sources, design something new, or review code or
   security?
3. **Writing:** does it write substantial text that people read (email drafts, lessons, posts, reports)?
4. **Volume:** does it run more than about 15 times a week?

## The rule
| Answers | Suggested tier |
|---|---|
| Risk or Judgement = yes, Volume = no | **Most capable** |
| Risk or Judgement = yes, Volume = yes | **Balanced** for the routine; the risky part moves to a separate low-volume routine, a worker or an on-demand session on **Most capable** |
| Only Writing = yes | **Balanced** |
| All no | **Fast** (or Balanced if Fast isn't offered) |
| Interactive sessions you open yourself | Pick per task in the session's model picker: Most capable for planning, building agents and hard problems, Balanced otherwise |

## Guarding quality (the weekly token review checks this)
- Every new model choice starts as a **one-week trial**.
- **Quality signals**, counted in each agent's weekly token review: your edits and rejections, items it missed,
  factual errors you corrected, failed checks, re-runs.
- **Any quality failure on a cheaper tier → move up one tier at once** (proposed to you with a J-ref).
- **Move down only by experiment:** after 3 clean weeks, the review may propose one trial week one tier lower,
  never for a routine where Risk = yes. If quality signals worsen, revert.
- You decide every change; agents never switch their own models.

## Suggested models for the planned agents
| Agent | Routine or worker | Risk | Judgement | Writing | Volume | Suggested |
|---|---|---|---|---|---|---|
| Jarvis | Scheduled runs (4 a day) | – | some | yes | yes | **Balanced** |
| Jarvis | Chat runs | – | some | yes | yes | **Balanced** |
| Jarvis | Weekly digest (learning, token report) | – | yes | yes | no | **Most capable** |
| Jarvis | Building an agent (your session) | – | yes | yes | no | **Most capable** |
| Friday | Email runs (4 a day) | some | – | yes | yes | **Balanced** |
| Friday | Reminders (2 a day) | – | – | – | yes | **Fast** |
| Researcher | Research check and research jobs | – | yes | yes | no | **Most capable** |
| Teacher | Daily lesson | – | – | yes | no | **Balanced** |
| Career Coach | Weekly check-in | yes | yes | yes | no | **Most capable** |
| CEO | Daily run, weekly plan | yes | yes | yes | no | **Most capable** |
| Operations Manager | Daily run | – | some | yes | no | **Balanced** |
| Marketing Manager | Daily run | – | – | yes | no | **Balanced** |
| Sales Manager | Daily run (pipeline, follow-ups) | – | – | yes | no | **Balanced** |
| Sales Manager | Proposals and pricing (on demand) | yes | yes | yes | no | **Most capable** |
| Finance Manager | Daily run, monthly close and payroll prep | yes | yes | – | no | **Most capable** |
| Business Analyst | Runs (requirements, acceptance criteria) | yes | yes | yes | no | **Most capable** |
| Cybersecurity Manager | Runs and security-review workers | yes | yes | – | no | **Most capable** |
| Project Manager | Runs (plans, task cards, chasing checks) | – | some | yes | no | **Balanced** |
| Designer | Runs | – | some | yes | no | **Balanced** |
| System Admin | Runs (monitoring, routine upkeep) | – | – | – | no | **Balanced** |
| System Admin | Infrastructure changes (on demand, approved) | yes | yes | – | no | **Most capable** |
| Developer workers | Per task | – | some | – | yes | **Balanced**; Most capable after two failed attempts or for architecture tasks |
| Tester workers | Per pull request | – | – | – | yes | **Balanced** |
| CI pipeline AI review | Per pull request | – | some | – | yes | **Balanced** (the security gate uses the Cybersecurity Manager's checks) |

"some" counts as no for the rule; it's shown so you can see why a routine stays on Balanced. Opus-tier routines
are kept to low-volume agents, so most of the weekly volume (Jarvis, Friday, workers) runs on Balanced or Fast.
