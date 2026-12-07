# DSB's SKILLS — notes for AI agents

## What this is

The owner's (Dan Sternof Beyer's) collection of Claude Code skills, published as the public repo
github.com/dansternofbeyer/dsb-skills. It is cloned at `~/.claude/skills`, so every skill here loads in
every Claude Code session on this Mac. `~/Desktop/Claude Work/DSB's SKILLS` is a symlink to it.

## Files

- `<skill-name>/SKILL.md` — one folder per skill; frontmatter `name` must match the folder.
  Extra material sits next to it in `references/`, `scripts/` or `templates/`.
- `README.md` — the table of skills (keep it in step when adding or changing one).
- `index.html` — catalogue page for people (GitHub Pages); its `SKILLS` list must match the README table.
- `third-party-licenses/` — license files of vendored skills.
- `LICENSE` — MIT.

## Rules

- How to add, update or sync: follow `add-to-dsb-skills/SKILL.md`.
- The repo is **public**: no secrets, personal email addresses or private project details.
- Third-party skills are copied unchanged; record origin, commit and license in the README.
- Commit locally freely; **ask before every `git push`**.
- Project-specific skills (like Spacetime Visualizations' `spacetime-physics`) stay in their project.

## State (2026-12-06)

Created with 10 skills: 7 written from the owner's projects, 3 vendored from KalarisLabs.
`control-panels` moved here from `Claude Work/.claude/skills/`.
