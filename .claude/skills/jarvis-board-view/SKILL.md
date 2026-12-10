---
name: jarvis-board-view
description: Board snapshot page. Once a team board exists, rebuild one private Claude page from the board files (needs-you list, Kanban by status, filterable table with threads, every agent's status) after the first run of each working day and whenever the owner asks "show me the board". Read-only; the boards stay files in GitHub. Never publishes the boards anywhere public.
---

# Board view (snapshot page)

The boards are files in GitHub (`docs/templates/team-board/`). The owner sees them through a **private snapshot
page**: a fixed template (`docs/templates/board-view/snapshot.html`) whose data block Jarvis fills in and
publishes as a private Claude page, always to the **same link** (`board_view.url` in config). Later the firm may
build its own board app behind a login (`board_view.app_url`); the snapshot stays as the fallback.

## When
- **Daily:** at the end of the first scheduled run of a working day (run skill step 5c), if
  `board_view.enabled` and at least one board is in `memory/projects.md`.
- **On request:** "show me the board", "refresh the board" (chat run, run skill step 1). Reply with the link.
- Not in quick-exit runs, dry-run mode (build it, but say "dry run: not published"), or when paused.

## Steps
1. **Read small** (one step, in parallel, per board in `board_view.boards`): attach the board repository
   read-only (`jarvis-delegate` 1a) and read `index.md`, `chain.yaml` (role names only), and for each **open**
   item (and items done in the last 7 days) its front matter plus the **last 3 thread lines**. Read every agent's
   `memory/status.md` (first 10 lines) for the agent cards. Pending approvals come from `memory/approvals.md`.
   At most `board_view.max_items` items (default 60): urgent and needs-owner first, then newest.
2. **Build the data** (JSON, the shape of the sample in the template): `generated` (local time with offset),
   `next` (next refresh), `timezone`, `boards`, `names` (role → title for roles without status pages), `needs`
   (each open approval or contact request for the owner: `ref`, `item`, `title`, one-line `ask`, `board`),
   `items` (`id`, `board`, `type`, `title`, `from`, `to`, `direction`, `priority`, `status`, `due`, `updated`,
   `approval`, `thread` as `[time, role, kind, text]`), `agents` (`role`, `name`, `board`, `state` ok|warn,
   `working`, `waiting`, `last`, `runs` [used, weekly cap]). Set `"sample": false`. Text is copied as written;
   the page escapes it, so never add HTML.
3. **Fill the template:** copy `docs/templates/board-view/snapshot.html` to the scratchpad and replace only the
   JSON inside `<script type="application/json" id="board-data">`. Don't edit the rest of the page (it keeps
   refreshes cheap and the look stable). Template changes are self-updates (`jarvis-self-update`).
4. **Publish privately** with the Artifact tool: first time, a new page (title "Jarvis Board", icon "board") and
   save its link in State `board_view_url` (and in `board_view.url` at the next self-update, or right away if the owner allows config edits); after that, always the same link. Never share
   it, never publish it on GitHub Pages or any public site, and never commit the filled page to a public
   repository.
5. **If publishing isn't available in this run** (no Artifact tool in routines): don't fail the run. Add a
   5-line board summary to the briefing (needs you, urgent, blocked, done since yesterday) and the line "Say
   'show me the board' in any Claude session on this repository to open the board page." Note it once in
   `run-log.md`; don't repeat the note every day.
6. Log the refresh in the Run Log row (`board view: N items, published|summary-only`). No Decisions Log row:
   it's a private read-only page.

## Token rules
- Only index lines, front matter and the last 3 thread lines; never whole archives.
- Skip the refresh if nothing on either board changed since State `board_view_marker` (latest commit id per board), unless the
  owner asked.
- The full thread of one item is read only when the owner asks about that item.
