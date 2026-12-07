---
name: jarvis-self-update
description: Change the assistant's own instructions, skills or config, or take updates from the Jarvis starter repo, only when the owner explicitly says so ("merge it", "update yourself"). Keeps CLAUDE.md, skills, config and the rules file consistent, never touches the owner's memory during starter updates, and never force-pushes.
---

# Updating yourself

## A. Changing your own rules (owner says "merge it" / "update main with J-n")
A general approval of a proposal isn't enough: the owner has to say to merge or update.
1. Make the change, keeping edits minimal and only to what was asked.
2. Keep everything consistent: CLAUDE.md, the skills, `config/assistant.yaml` and `memory/rules.md` must never
   contradict each other.
3. Commit with a clear message naming the request and ref.
4. `git pull --rebase origin main`, then `git push origin HEAD:main`.
5. If the push is refused, push a branch and open a pull request; if that's refused too, send the owner the
   compare link and say exactly which step was blocked. Never claim it's merged unless it is.
6. Confirm to the owner with the commit link, and log it.
Never rewrite history or force-push.

## B. Taking starter updates (owner says "update yourself" / "check for updates")
The starter repo is `config/assistant.yaml` → `starter_repo`.
1. Fetch the starter (read-only) and compare its `starter_version` and files with yours.
2. List what changed in plain English (new features, fixes) and ask the owner which to take.
3. Apply only to **code and instructions**: `CLAUDE.md` (keeping the owner's name if renamed),
   `.claude/skills/`, `docs/` (not `docs/my-*`), `examples/`. **Never overwrite** `memory/`,
   `config/assistant.yaml` values, `docs/my-blueprint.md` or `docs/routines/`. If the new starter adds config
   keys, add them with their defaults and ask the owner about any that matter.
4. If an update changes how routines should be set up, give the owner the exact steps.
5. Update `starter_version`, commit ("Update to Jarvis starter vX.Y"), push, and confirm.
