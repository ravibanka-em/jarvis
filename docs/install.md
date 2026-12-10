# Installing Jarvis, step by step

About 30–45 minutes in total, most of it answering Jarvis's setup questions. Do it on a **computer**, in a
browser: some buttons below don't exist in the phone apps. Labels may differ slightly as GitHub and Claude
update their pages.

**You need:**
- a GitHub account (free is fine);
- a Claude account whose plan includes **Claude Code on the web**. For scheduled runs you also need
  **routines** (check your plan page at claude.ai → Settings → Billing). Without routines Jarvis still works:
  you open a session when you need it.

---

## Part A: make your own private copy on GitHub (about 3 minutes)

1. Go to **github.com** and sign in. Check the avatar in the top-right corner: it should be the account you
   want Jarvis to live in.
2. Open the Jarvis starter page: **https://github.com/ravibanka-em/jarvis**
3. Near the top right of the page, next to the green **Code** button, click the green **Use this template**
   button, then **Create a new repository**.
   - The button only exists on this page (not on your profile, dashboard or the "New repository" page).
4. Fill in the form:
   - **Owner:** **your personal account**. If you've created an organisation (e.g. for a business), it also
     appears here: don't choose it for Jarvis. Jarvis is your personal assistant; firm repositories go under the
     organisation (see [docs/agents/](agents/README.md)).
   - **Repository name:** e.g. `jarvis` (or the name you'll give your assistant).
   - **Include all branches:** leave it unticked.
   - Choose **Private**. Your copy will hold your memory, so keep it private.
5. Click **Create repository**. You're now on your own copy: `github.com/<your-username>/jarvis`.

**Can't see "Use this template"?**
- You're on the phone app, or not signed in: use a computer browser and sign in.
- **Fallback that always works:**
  1. Go to **github.com/new/import**.
  2. In "Your old repository's clone URL", paste `https://github.com/ravibanka-em/jarvis`.
  3. Choose your account as owner, give it a name, select **Private**, and click **Begin import**.
- Don't use **Fork**: a fork of a public repository can't be made private.

---

## Part B: connect Claude to your copy (about 8 minutes)

### B1. Give Claude access to your repositories
6. Go to **claude.ai** and sign in. Open **claude.ai/code**.
7. If you haven't connected GitHub before, click **Connect GitHub** (or the repository picker → **Add
   repositories / Configure GitHub**). This opens GitHub to install the **Claude** GitHub app.
8. On GitHub's screen:
   - choose your account;
   - choose **Only select repositories** and pick **your copy** (e.g. `jarvis`), plus any other repositories
     you want Jarvis to be able to work in later (you can add them any time);
   - click **Install** (or **Save** if the app was already installed).
   This list is the single place that decides which repositories Claude (and so Jarvis) can reach. To change it
   later: GitHub → your avatar → **Settings** → **Applications** → **Claude** → **Configure**.
9. Back in claude.ai/code, open the repository picker: your copy should now be listed. If not, refresh the page.

### B2. Create Jarvis's environment (recommended)
An environment is the saved setup of the cloud computer your sessions run on: which websites it can reach,
settings and an optional setup script. It is not tied to a device and doesn't hold your memory (that's in your
repository). A separate, minimal environment keeps Jarvis isolated from anything you set up for other projects.
10. In claude.ai/code, open the **environment** menu (in the session's title bar, or next to the repository
    picker when starting a session) → **Add environment** (or **New environment**).
11. Name it **Jarvis**, keep it **personal**, and set **Network access** to **Limited** with **Allow package
    managers** ticked (the default). Don't choose Unrestricted; add specific websites later only if a real need
    comes up.
12. Leave environment variables and the setup script empty. **Never** put passwords or API keys in variables
    (they're stored as plain text).
13. If the environment's settings have a **Repositories** list, add your Jarvis copy. This marks "Jarvis" as the
    environment for that repository. (The Default environment has no such list.)
14. Save. You'll pick this environment when starting Jarvis sessions and when creating its routines. The
    Default environment also works if you prefer to skip B2.

### B3. Using Jarvis from your phone
Every cloud session on your account appears in the **Claude mobile app** (the Code area), whatever environment
it uses. From the app you can start a session on your Jarvis copy and talk to it, open the sessions your
scheduled runs create and reply in them, and get push notifications when routines finish. Create and edit
routines from a computer browser (claude.ai/code/routines); the phone app may not offer it.

---

## Part C: connect the tools you want Jarvis to use (optional, about 2 minutes each)

- In claude.ai: **Settings → Connectors** (or **Customize → Connectors**).
- Connect the accounts you want Jarvis to use, e.g. your email, calendar, notes or tasks app, or a chat app.
  Connect only accounts that are yours.
- You can skip this completely: Jarvis works with just its memory files, and you can add tools later. Setup
  asks which ones to use.

---

## Part D: let Jarvis set itself up (about 20–30 minutes)

15. In **claude.ai/code** (or the mobile app), start a **new session**: pick **your copy** in the repository
    picker and the **Jarvis** environment (or Default), then open the session.
16. Type: **set me up**
17. Jarvis asks one question at a time:
    - **11 required questions first:** its name and purpose, about you, its jobs, who can instruct it, where it
      keeps memory (★ files in your repo), which connections to use, how you talk, when it runs, what it must
      always ask you first, **your token plan**, and anything else it needs;
    - **then up to 32 choices**, each with options and a ★ recommended answer: style, noise level, calls,
      days off, sub-agents, dry run, trial, self-updates, nine choices about token use, and which of your other
      repositories it may work in (and whether it may start worker sessions there).
    Reply with a number, ✅ for the recommended answer, your own words, "skip" (choices only) or "use your
    defaults for the rest" (choices only). Say "pause setup" to stop and continue later in a new session.
18. Jarvis writes **your blueprint** (`docs/my-blueprint.md`) and shows you a summary, with every assumed
    answer marked. Ask for changes, then say **set yourself up**.
19. Jarvis fills in its config and memory, writes your routine prompts into `docs/routines/`, commits to your
    repo, and sends you the steps for Part E. Until you say **go live**, every run is a dry run: it reads and
    proposes but sends nothing.

---

## Part E: create the scheduled routines (about 5 minutes; skip if you chose "on demand only")

20. Go to **claude.ai/code/routines** and click **New routine**. Do this once for each routine in your
    blueprint (e.g. "Jarvis run", "Jarvis weekly digest").
21. For each, copy from the matching file in `docs/routines/` (Jarvis also sends them to you):
    - **Name** and **Prompt** (paste exactly);
    - **Repository:** your copy;
    - **Environment:** Jarvis (or Default);
    - **Schedule** and **time zone**;
    - **Model** (as chosen in your token plan, D29; see [model-guide.md](model-guide.md));
    - **Connectors:** tick only the ones listed for that routine; untick everything else.
22. Save. When all are created, tell Jarvis **routines done** in your session.
23. Jarvis checks what it can see and asks you to press **Run now** once on each routine (these are dry runs).
    It reads the results and fixes anything wrong.
24. If you chose a dry run on last week's data, Jarvis shows you what it would have done. When you're happy,
    say **go live**.

---

## Part F: start using it

25. **Talking to Jarvis:** in the channel you chose. With the default (the Claude app), open a session on your
    copy at claude.ai/code and type; scheduled runs post their summary in their own session and send you a
    push notification.
26. **From day one it learns:** say "from now on…" for new duties or preferences; it turns your edits into
    proposed rules, and repeated tasks into playbooks.
27. **Each week** the digest shows what it learned, your token use against your plan, and suggestions to
    approve.
28. **Useful phrases:** "pause" · "change my settings" · "dry run" · "build an agent for …" · "merge it" ·
    "update yourself".

---

## Changing a project's environment (you do this; Jarvis never changes environments)

When a project's work needs a website its environment can't reach, or an API key:
1. claude.ai/code → start (or open) a session using that environment → open the **environment** menu in the
   session's title bar → **Edit**.
2. **A website:** under **Network access** (Limited), add the exact host (e.g. `api.example.com`) under
   **Allowed domains**, keeping **Allow package managers** ticked. Avoid "Unrestricted".
3. **An API key:** add it as a **network secret** (saved securely for that host), never as an environment
   variable (variables are stored as plain text). If you're unsure where, ask Jarvis in a session on that
   environment: it can show you a secure form to save the key, and never sees the value.
4. Save. New sessions in that environment use the change.

## Troubleshooting

| Problem | Fix |
|---|---|
| My copy isn't in the repository picker | Part B, step 8: add the repository to the Claude GitHub app, then refresh |
| Jarvis can't reach another repository | Add it to the Claude GitHub app (step 8) and to Jarvis's projects ("add project owner/name") |
| A job needs websites or tools Jarvis's environment doesn't have | Let Jarvis use a worker session in that project's own environment; don't widen Jarvis's environment |
| Jarvis can't save its memory (push refused) | Make sure the Claude GitHub app has access to your copy (step 8) |
| A routine runs but can't use a tool | Tick that connector on the routine (Part E, step 19), then press Run now |
| I want fewer runs or a lower budget | Say "change my settings" → token plan |
| A run says it couldn't save memory | It saved to the `memory-pending` branch; fix the GitHub app access (step 8) and the next run merges it |
| I want to start over | Say "change my settings" for specific answers, or create a fresh copy (Part A) |

## Next: building more agents
Step-by-step guides for every other agent (Inbox, Researcher, CEO and the firm board, managers, specialists,
client projects and workers), including which GitHub owner each repository uses: **[docs/agents/](agents/README.md)**.
