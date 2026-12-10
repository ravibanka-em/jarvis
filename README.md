# Jarvis

**A personal assistant for Claude that sets itself up by asking you questions, then keeps learning your roles,
rules and style, with your approval at every step.**

Jarvis runs on Claude Code. Copy this repository, say **"set me up"**, answer its questions, and it configures
itself: what it does, where it keeps memory, which of your tools it uses, how it talks to you, when it runs and
how much of your Claude plan it may use. From then on it learns from every instruction, edit and answer.

- 🧭 **Sets itself up:** 11 required questions, then up to 32 choices, each with a recommended answer.
- 🧠 **Learns forever:** preferences become rules, edits become proposed rules, repeated tasks become playbooks,
  new duties become responsibilities.
- ✅ **Approval first:** nothing is sent or changed without your OK; autonomy grows only when you raise it.
- 🪙 **Token-aware:** you set a usage plan before it starts (run cap, step targets, model per routine,
  quick exit for quiet runs), and it reports against it weekly.
- 🗂️ **Memory in plain files:** works with no connections at all; private, versioned, editable. Or use Notion
  or another store.
- 🔌 **Tool-agnostic:** uses whichever connections you choose (email, calendar, chat, notes, tasks); none are
  required.
- 🗂️ **One home base, many repositories:** works in the other repositories you list, attaching them for small
  jobs and starting worker sessions in their own environments for bigger ones, with your approval and pull
  requests.
- 🏢 **Teams of agents:** sub-agents can share a team board (template included) where goals go down and status,
  questions, blockers and proposals go up, each item with its own thread.
- 🤖 **Builds and manages sub-agents:** "build an agent for …" starts an interview, a blueprint and a build, and
  Jarvis monitors the agents it builds.

## Install

Full step-by-step guide: **[docs/install.md](docs/install.md)**. Guides for building every other agent, with which GitHub owner each repository uses: **[docs/agents/](docs/agents/README.md)**. In short:

1. Click **Use this template → Create a new repository**, choose **Private**.
2. In claude.ai/code, connect GitHub and give Claude access to your new copy; create a minimal "Jarvis"
   environment (recommended).
3. (Optional) Connect the tools you want Jarvis to use in claude.ai → Settings → Connectors.
4. Start a session on your copy and type **set me up**.
5. Approve the blueprint, say **set yourself up**, and create the routines it lists.

You need a Claude plan that includes Claude Code on the web; scheduled runs also need routines.

## What it does

Depends on what you choose in setup. Common jobs:

| Job | What Jarvis does |
|---|---|
| Inbox | Sorts new mail, drafts replies in your style for approval, flags urgent items |
| Calendar | Daily agenda, conflicts, prep needed |
| Follow-ups | Tracks what you're waiting on and what you owe; reminds and proposes nudges |
| Morning briefing | One message: yesterday's pending, today's plan (weekly summary on Mondays) |
| End-of-day report | Drafts your daily update and sends it after your approval |
| Meetings | Asks you if a recurring meeting is on, then reminds attendees |
| Weekly digest | What it learned, proposed rules, autonomy suggestions, token use vs your plan |
| Projects | Works in your other repositories (read, docs, code via pull requests), with your approval |
| Sub-agents | Builds dedicated agents on request, then monitors them |

## How it learns

See **[docs/how-it-learns.md](docs/how-it-learns.md)**. Everything lands in `memory/`, which you can read and
edit.

## Token plan

See **[docs/token-plan.md](docs/token-plan.md)**. You decide how often it runs, a weekly cap, what happens at
the cap, step targets and the model per routine, before anything is scheduled.

## Examples

- [A finished blueprint](examples/example-blueprint.md) (for a made-up user)
- [What setup and daily use look like](examples/example-conversations.md)
- [Memory after a few weeks](examples/example-memory.md)
- [An IT consulting firm run by agents](examples/it-firm-plan/README.md): a full multi-agent plan (CEO, managers,
  specialists, developer and tester workers, team board, CI/CD with auto-merge)

## Repository layout

```
CLAUDE.md                 Operating manual (rules that apply to every run)
config/assistant.yaml     Your settings (filled in by setup)
memory/                   Everything it learns about you
.claude/skills/           jarvis-setup, jarvis-run, jarvis-report, jarvis-meetings, jarvis-digest,
                          jarvis-playbooks, jarvis-delegate, jarvis-board-view, jarvis-agent-builder,
                          jarvis-self-update
docs/                     Install guide, token plan, FAQ, legacy memory, team-board and board-view templates
plugins/                  Optional Claude Code plugin with the standalone agent builder
```

## Updates

Say **"update yourself"** in your copy. Jarvis compares it with this starter, shows what changed, and applies
only what you approve to its instructions and skills. Your memory and settings are never overwritten.

## Background

This starter is the generic, open version of the **original Jarvis**, a work assistant built and refined over
several weeks of real use. The recommended answers, safety nets and token controls come from what worked (and what went wrong) there:
see [docs/legacy-jarvis-memory.md](docs/legacy-jarvis-memory.md).

## FAQ

See **[docs/faq.md](docs/faq.md)**.

## License

MIT. See [LICENSE](LICENSE).
