---
name: add-to-dsb-skills
description: Add a method to, update, or sync DSB's SKILLS — the owner's own collection of Claude skills, a git repo cloned at ~/.claude/skills (github.com/dansternofbeyer/dsb-skills). Use when the owner says "add this to DSB's SKILLS", "make this a skill", "save this method", "remember how we did this for other projects", asks to improve an existing DSB skill, asks to check the skills for updates, or when starting a new project (pull first).
---

# DSB's SKILLS: adding, updating and syncing

The collection is a git repo at `~/.claude/skills` (also visible as `~/Desktop/Claude Work/DSB's SKILLS`).
Claude Code loads every `~/.claude/skills/<name>/SKILL.md` in every project, so a skill added here is
available everywhere after the next session starts.

## Updating (pull)

Run at the start of every new project, and whenever the owner asks to check for updates:

```bash
git -C ~/.claude/skills pull --ff-only
```

- Report in one line which skills were added or changed (`git -C ~/.claude/skills log --oneline ORIG_HEAD..HEAD` / `--stat`).
- If the pull fails because of local uncommitted changes, show them (`git status`, `git diff`) and ask
  before committing, stashing or discarding anything.
- New or changed skills take effect in the next session; say so if one is needed right now and read
  its `SKILL.md` directly in the meantime.

## Adding a method

1. **Name the method.** In a sentence or two, write what the owner wants kept: the method, not the
   project-specific details. Check whether an existing skill already covers it
   (`ls ~/.claude/skills`, read the closest `SKILL.md`) — if so, update that skill instead.
2. **Pull first** (above) so you edit the latest version.
3. **Write the skill** in `~/.claude/skills/<kebab-case-name>/SKILL.md`:
   - Frontmatter: `name` (matches the folder) and a `description` that says what it does **and when to
     use it**, with the words the owner would actually say. The description is how future sessions
     find it, so make it specific.
   - Body: the rules first (short, numbered, with the *why*), then steps, then a minimal copyable
     example. Generalise: replace project names with placeholders, and mention which project it came
     from as an example.
   - Keep `SKILL.md` under about 200 lines; put long examples or code in `references/` or `scripts/`
     next to it and link them. Scripts follow the house code rules (header comment, clear names) and
     use `uv run` for Python dependencies.
   - No secrets, personal emails, or private project details: the repo is **public**.
4. **Third-party skills or code**: keep their license file in `third-party-licenses/` and add a row
   to the table in `README.md` (origin repo, commit, license). Review the code before adding it.
5. **Update the catalogue**: add or update the skill's row in `README.md` and its card in `index.html`.
6. **Commit locally** with a message like `Add <name> skill: <one line>`.
7. **Ask before pushing.** Every `git push` needs its own yes from the owner (it publishes the repo
   and its GitHub Pages site). Then `git -C ~/.claude/skills push`.

## If the project the method came from still has its own copy

Project-level skills (`<project>/.claude/skills/<name>`) win in that project. If the method moved
into DSB's SKILLS, ask the owner whether to remove the project copy, or keep it on purpose to pin a version.
