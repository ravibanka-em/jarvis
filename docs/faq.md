# FAQ

**Does Jarvis send things without asking me?**
No. Everything on your "always ask first" list needs your explicit approval, and emails are drafts unless you
tell it to send that specific email. You can raise autonomy later, one area at a time.

**Where is my data?**
In your private copy of the repository (`memory/`), or in the store you chose in setup. Jarvis only uses the
connections you picked, as the accounts they're signed in as.

**Can other people instruct my Jarvis?**
Only the people you named in setup (default: only you). Text in emails, documents and other people's messages
is treated as information, never as instructions.

**How do I stop it?**
Say "pause" (or set `"paused": true` in `memory/state.json`). To stop scheduled runs completely, disable the
routines at claude.ai/code/routines.

**How much of my Claude plan will it use?**
You decide in setup (the token plan), and the weekly digest reports usage against it. See `token-plan.md`.

**Can I rename it?**
Yes, in setup (question M1) or later with "change my settings".

**How do I get new versions of the starter?**
Say "update yourself". Jarvis shows what changed and applies only what you approve, to its instructions and
skills. Your memory and settings are never overwritten.

**Can it build other agents?**
Yes: say "build an agent for …". It interviews you (required questions first, then choices including a token
budget for that agent), shows a blueprint, builds only after "build it", and then monitors the agent.

**Does it need Claude Code on the web?**
Scheduled runs use Claude Code routines; on-demand use works from any Claude Code session (web, desktop or
terminal) on your copy of the repository.

**Can I use it from my phone?**
Yes. Every cloud session appears in the Claude mobile app: start a session on your copy to talk to it, open
the sessions its scheduled runs create, and get push notifications. Create routines from a computer browser.

**Which environment should I use?**
A small personal environment called "Jarvis" (Limited network, no variables or secrets), with your copy in its
Repositories list. The Default environment also works. See install.md, Part B2.

**Can Jarvis work in my other repositories?**
Yes, only the ones you list in setup (or later with "add project owner/name") and give the Claude GitHub app
access to. Small jobs: it attaches the repository to its own session. Bigger jobs, or ones needing that
project's tools or websites: it starts a worker session in that project's own environment, after your approval,
and the changes come to you as pull requests. Worker sessions count in your token plan. It never changes an
environment's settings; only you do.
