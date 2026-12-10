# Jarvis's token plan

Every time Jarvis runs, it uses part of your Claude plan's usage. You decide how much in setup (required
question M10, plus choices D22–D30), and nothing scheduled runs until you have.

## Why runs cost what they cost
A run is a conversation of 10–35 steps. **Every step re-sends everything read so far** in that run: the setup
instructions, the tool list, and every email, message or file read. So:
- a quiet run that stops early is cheap; a full run that reads a lot is not;
- anything read early in a run is paid for on every later step;
- more connections attached to a routine means a bigger starting point on every step.

## What you control
| Control | Recommended | Effect |
|---|---|---|
| How often it runs (M8) | 4 times on working days | Biggest single factor |
| Weekly cap (M10) | The number your schedule implies | Hard ceiling on scheduled runs |
| At the cap (M10) | Quick check only, and tell you | Keeps urgent items visible without full runs |
| Step targets (M10) | ~10 chat, ~8 quiet, < 25 busy | Runs note why when they go over |
| Quick exit (D22) | On | Quiet runs ≈ 8 steps instead of ~30 |
| Memory only when needed (D23) | On | Rules, people and examples loaded only for drafting |
| Efficient habits (D24) | On | Parallel reads, no re-reads, writes at the end |
| Connections per routine (D25) | Only what each uses | Smaller starting point on every step |
| Short instructions (D26) | On | Instructions are re-sent on every step |
| Compact rules (D27) | On | One short line per rule |
| Small reads (D28) | On | Lists first; open only what needs action |
| Model per routine (D29) | The suggested model per routine from [model-guide.md](model-guide.md) (trial) | Fewest tokens without lowering quality |
| Weekly token optimisation (D30) | Each agent reviews itself; Jarvis collates all agents in one report | Fixes proposed weekly; you approve each |

## What it learned from the original Jarvis
Measured on the original Jarvis's own runs: going from hourly runs around the clock with a large state file to 4 runs on
working days with a tiny state file cut scheduled-run usage by about 80–90% (from roughly 440–700M to ~80M
tokens a week). The other controls above were added after that. See `legacy-jarvis-memory.md`, "Lessons on
token use".

## The weekly token review
Every agent's weekly digest checks its own use (runs vs cap, steps per run type, quiet runs, over-target runs,
models and quality signals) and writes `memory/token-review.md`. Small agents can leave this to Jarvis instead
(D30 "by Jarvis"). Jarvis collates all of them into one table, `memory/token-report.md`, and its digest proposes
changes for each agent, plus fixes that would help every agent, each with an approval ref. You approve; Jarvis
applies them in each agent's repository and sends you the commit link. Model changes follow
[model-guide.md](model-guide.md): a cheaper model only by a trial week, and straight back up on any quality
failure.

## Honest limit
Jarvis can't see its exact token count from inside a run. It controls usage through what it can see and
enforce: the number of runs, steps per run and how much it reads. Your Claude account's usage page shows the
real totals; the weekly digest reminds you to check it.
