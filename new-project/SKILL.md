---
name: new-project
description: Set up a new project the DSB way — one standalone index.html that opens by double-clicking, human- and AI-readable code, MIT license stated on the page, README.md, AGENTS.md, LICENSE, git from day one, and asking before every push. Use when the owner starts a new project, asks to "make a new project", or moves an old project (versioned filenames, no git) into the standard layout. Also use to check an existing project against the house rules.
---

# New project, the DSB way

Every project is a folder with a page anyone can open by double-clicking, code a stranger can read,
and notes an AI agent can pick up cold.

## Step 0: get the latest skills

Before anything else, update this skills collection (see the `add-to-dsb-skills` skill, "Updating"):

```bash
git -C ~/.claude/skills pull --ff-only
```

If the pull brought in new or changed skills, tell the owner in one line which ones.

## The standard layout

```
Project Name/
├── index.html     the standalone page
├── README.md      what it is, for people (with a screenshot when there is one)
├── AGENTS.md      what it is, for AI agents
└── LICENSE        MIT
```

Add `assets/`, `docs/`, `tools/`, `data/` only when needed.

## Rules

1. **One standalone page.** `index.html` opens straight from disk (a `file://` address): HTML, CSS and
   JavaScript in one file where practical. No build step, no npm, no server needed to view it.
   Libraries come from a CDN at a pinned version (`three@0.160.0`, never `@latest`).
   A page opened from disk can't `fetch()` local files: see the `standalone-pages` skill.
2. **Works on desktop and phone.** Test at about 375px wide as well as desktop (`browser-testing` skill).
3. **Human readable.** A short comment at the top of each file saying what it is. Full names
   (`playerScore`, not `ps`). Small named functions with one job. Comments explain *why*.
   Labelled sections: `// ===== Camera controls =====`.
4. **Open source, MIT.** `LICENSE` with `Copyright (c) <year> Dan Sternof Beyer`. Every public page
   says so, e.g. in the footer: `Open source under the MIT License.` linking to `LICENSE` or the repo.
   Media, data and fonts from elsewhere keep their own license: note the source in `README.md`
   (see `citing-sources`). If unsure whether something may be published, ask.
   A project may choose a different license (e.g. share-alike GPL-3.0 / CC BY-SA); if so, record it in
   its `AGENTS.md` and keep SPDX headers in code files.
5. **AI readable.** `AGENTS.md` says: what the project is and its current state, which files matter
   and what each does, how to run or view it, project rules, decisions already made (and not to undo
   without asking), known issues. Update it whenever the project changes meaningfully.
6. **Git, not version numbers.** One `index.html`, not `page_v017.html`. `git init` at the start and
   commit locally as work lands.
7. **Ask before every push.** Committing is fine; each `git push` needs its own yes from the owner,
   because pushing can publish a GitHub Pages site.

## Steps

1. Pull the skills (step 0).
2. Ask only what you can't infer: the project's name and a one-line goal.
3. Create the folder in `~/Desktop/Claude Work/<Project Name>/` with the four standard files.
   Start `index.html` from `templates/index.html` in this skill.
4. `git init -b main`, add a `.gitignore` (`.DS_Store`, raw third-party files of unknown license), commit.
5. If the parent folder has an `AGENTS.md` listing projects, add the new one there.
6. When the owner wants it online: create the GitHub repo and turn on GitHub Pages from `main`
   (`gh repo create <name> --public --source . ` then `gh api -X POST repos/<owner>/<name>/pages -f "source[branch]=main" -f "source[path]=/"`)
   — but only after asking, since that is a push.
