---
name: jarvis-setup
description: First-time setup of the Jarvis personal assistant, and later changes to its settings. Interviews the owner one question at a time (11 mandatory questions, then 32 decisions with options, including the token plan and the other repositories it may work in), writes a blueprint for approval, then configures itself (config, memory, routine prompts) and guides the owner through the steps only they can do. Use when setup_complete is false, or when the owner says "set me up" or "change my settings".
---

# Jarvis setup

The question bank is in `questions.md` next to this file. The ★ recommended answers and the reasons behind them
come from `docs/legacy-jarvis-memory.md` (what worked for the original Jarvis, the work assistant this starter is based on). Quote a
reason in one line when it helps the owner decide.

## 0. Before the first question
1. Read `config/assistant.yaml`. If `setup_complete` is true and the owner said "change my settings", jump to
   "Changing settings later" at the end.
2. **Check what this account has, quietly** (no questions yet):
   - which connections are available to this session (look at the available MCP tools: email, calendar, chat,
     notes, task tools...) and, where a tool can tell you, which account each is signed in as;
   - whether git can push to this repository (`git push --dry-run origin HEAD:main` after a first commit, or
     check `git remote -v` and the session's GitHub access);
   - whether you can see routines (`list_triggers` or similar). Usually the owner creates routines in the web
     page, so plan for that;
   - whether repository and session tools exist (`check_repo_access` / `add_repo`, `create_session`,
     `list_environments`): needed for D31–D32 (projects and worker sessions).
3. Greet the owner in two or three lines: what Jarvis is, that setup is about 11 required questions plus up to
   32 choices (most have a recommended answer they can just ✅), that nothing runs or is sent until they approve
   the blueprint, and that they can say "pause setup" any time.
4. Start a setup record in `memory/setup-progress.md` (answers so far, next question). An interview can span
   several sessions; always continue from there.

## 1. Asking questions
- **One question per message.** Format:
  `M3 (required): <question>? Options: 1) … 2) … ★3) … Or answer in your own words.`
  For decisions: `D14 (your choice): …  Or say "skip" to use ★.`
- Give a one-line reason for the ★ option when it isn't obvious.
- Skip anything the owner has already told you, and say what you assumed.
- Save each answer to `memory/setup-progress.md` right away (`<id>: <answer>`, mark skipped decisions
  "assumed ★").
- **Mandatory (M1–M11):** can't be skipped or left blank; "use defaults" doesn't apply; an explicit ✅ on the
  ★ answer counts. Ask all of them first.
- **Decisions (D1–D32):** may be skipped one at a time, or all remaining with "use your defaults for the rest":
  then use ★ and mark each "assumed". The token decisions (D22–D30) are shown with their effect on usage.
- After M8 (schedule) and again after D29 (models), show a **usage estimate**: scheduled runs per week, and a
  steps-per-week range (low = runs × quiet-run target, high = runs × busy-run target, plus up to
  `max_workers_per_week` worker sessions at the busy target; the first run of the day,
  the report and the digest always use the busy target, since they never exit early), so the owner sees what
  they're choosing.

## 1b. Check for conflicts (before the blueprint)
Look for answers that can't all be honoured, e.g.:
- a job on a day with no scheduled run (e.g. "weekly on Saturdays" with "working days only"): add a run that day
  and raise the cap, or move the job;
- a routine outside working hours (e.g. a report after the working day ends) vs "after-hours items wait";
- two routines at the same time (e.g. the digest and a scheduled run): ★ move one 30 minutes later;
- a project in D31 that the Claude GitHub app can't reach yet (give the owner the steps), or worker sessions
  chosen when this account has no session tools (say so; use attach-only);
- holidays "from your calendar" with no calendar connected; calls chosen with a channel that can't ring;
- a cap lower than the runs the schedule needs **plus** `delegation.max_workers_per_week` (worker sessions count
  in the cap; ★ raise the cap by that number). Ask about each, one per message, with options (★ the least surprising fix). Never
silently pick one.

## 2. Blueprint
When all mandatory questions are answered and every decision is answered, skipped or assumed, write
`docs/my-blueprint.md`:
- name, purpose, owner summary, jobs with cadence and autonomy level;
- instruction-givers, always-approve list, never-do list;
- memory store and layout; connections (account, read/write, which routines use each); never-use list;
- channel; routines (name, schedule, model, connections); **token plan** (weekly cap, what happens at the cap,
  step targets, usage estimate, all D22–D30 token choices);
- **projects** Jarvis may work in (D31) and worker sessions (D32), with the GitHub-app and environment steps
  for each;
- communication (briefing, noise, urgent, calls, quiet hours, days off);
- learning, playbooks, sub-agents, dry run, trial, self-update;
- **every decision, with assumed ones marked**;
- **steps only the owner can do** (routines, connections, tokens for a chat bot).
Send it: "Your blueprint is ready (docs/my-blueprint.md, summary below). Change anything you like, then say
**set yourself up**." Include a 10–15 line summary in the message.

## 3. Configure (only after the owner says "set yourself up")
1. **Config:** fill `config/assistant.yaml` from the answers, including `home.repository` (from
   `git remote get-url origin`) and `home.environment` (the environment this session runs in) (keep `setup_complete: false` until step 6).
2. **Rename (if the owner chose a new name):** in CLAUDE.md change the title line ("# Jarvis: …" → "# <Name>:
   …"); the first paragraph already reads the name from config. Use the new name in routine names and prompts
   and in `memory/README.md`'s first line. Skill folder names stay `jarvis-*`. Offer to change
   `approval_prefix` to the new name's first letter (★ keep "J" if the owner doesn't mind). Everything else
   personal stays in config and memory. In `memory/README.md` replace "Jarvis" with the new name in the
   first paragraph.
3. **Memory:** if the store is files, fill the files in `memory/`:
   - `responsibilities.md` from M3 (+ chosen optional jobs), each with cadence and level;
   - `rules.md` with the owner's stated preferences (Active) and the chosen decisions that act as rules;
   - `people.md` with anyone named; `state.json` reset (see `jarvis-run` step 0 for keys; set `week_start` to
     this week's Monday in the owner's time zone and `runs_this_week` to 0);
   - recurring reminders for the owner go in `open-loops.md` (Owner type "Owner", with a Repeats field), not in
     `responsibilities.md`;
   - `agents.md` (empty registry), `approvals.md` (next ref = 1);
   - `projects.md` from D31, using `jarvis-delegate` section 0b for each (access and environment checks), plus
     any agents already in `agents.md` (kind "sub-agent").
   If the store is Notion or another tool: create the same structure there (one database or page per file),
   put every ID in `config.memory.ids`, and keep `state` small (live values only).
4. **Routine prompts:** for each routine write `docs/routines/<name>.md` with the exact prompt (template in
   `questions.md` → "Routine prompts"), schedule, time zone, model and the connections to tick and untick.
5. **Learn before go-live** (if D11 allows): read the owner's sent messages/email in the agreed window with the
   chosen connections, and seed People, Style Examples and **Proposed** rules. Show the owner the proposed rules
   as one list to approve.
6. Set `setup_complete: true` (keep `go_live: false`; the trial dates are set at go-live), commit (`Set up <name> for <owner>`) and push to `main`. From now on runs work, in dry-run mode
   until go-live.

## 4. Steps only the owner can do (Part E in `docs/install.md`)
Send numbered steps, one routine per message if there are several, and wait for "routines done":
1. Open **claude.ai/code/routines** → **New routine**.
2. Name, prompt (paste from `docs/routines/<name>.md`), repository (this one), schedule with time zone, model.
3. Connectors: tick exactly the ones listed for that routine; untick everything else.
4. Environment: the "Jarvis" environment (see `docs/install.md` Part B2), or Default.
5. For an on-demand chat routine: also turn on the API trigger and paste its token into the chat bot's
   handler (the owner pastes it; never ask for a token in chat).
6. Save; when all are created, say "routines done".
Then verify what you can (`list_triggers` / `get_trigger` if available: schedule, repo, model, connectors) and
ask the owner to press **Run now** once on each routine. Because `go_live` is still false, these runs are dry
runs: they read and propose but send nothing. Read the Run Log row each one writes (pull `main` first) and fix
anything wrong.

## 5. Finish
- If D19 chose a dry run: run `jarvis-run` once in **dry-run mode** on the last week of data and show the owner
  what it would have done.
- Ask the owner to say **go live**. On "go live": set `go_live: true`, set `trial_review_date` and
  `model_trial_review_date` (go-live date + the trial length from D20/D29), reset `runs_this_week` to 0 (setup
  test runs don't count), commit and push.
- Tell the owner it's live, what happens next (first briefing time, digest day, trial review date), and three
  things they can say: "pause", "change my settings", "build an agent for …".
- Remove `memory/setup-progress.md` (the blueprint keeps the record).

## Changing settings later ("change my settings")
Ask only about what the owner wants to change (same format, same ★; run the conflict check for the changed
answers), update config, memory and routine prompts consistently, give exact steps for any routine change, list
the changes, commit and push.
