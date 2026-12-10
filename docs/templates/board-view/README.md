# Board view template (private snapshot page)

`snapshot.html` is the page Jarvis publishes as a **private Claude page** so the owner can see the team boards
like a Notion or Trello board: what needs you, a Kanban board by status, a filterable table with each item's
thread, and every agent's status. It works on a phone in the Claude app, in light and dark mode.

- **The boards stay files in GitHub** (`docs/templates/team-board/`). This page is only a view of them.
- **Jarvis fills in only the JSON** inside `<script type="application/json" id="board-data">`; the rest of the
  page never changes, which keeps each refresh cheap. Procedure: `.claude/skills/jarvis-board-view/SKILL.md`.
- **Read-only.** The owner acts by replying in the Jarvis chat with the approval ref (for example `J-41 ✅`).
- **Fresh as of the last refresh:** the first run of each working day, and whenever the owner says "show me the
  board". The time is shown at the top.
- **Private.** Never publish it with GitHub Pages or any public site, and never commit a filled-in copy to a
  public repository.

The file in this folder contains **sample data** (`"sample": true`), so you can open it to see how the board
looks before any agents exist.

## Later: your own board app
When the firm agents exist, the board app can become an internal project: a small web app behind the owner's
login that reads the board repositories live with a read-only GitHub key limited to those repositories, then an
editable version where approve, comment and move actions are saved as commits that agents pick up on their next
run. Hosting, login, keys and a security review come from the System Admin and Cybersecurity Manager. Record its
address in `board_view.app_url`; the snapshot page stays as the fallback.
