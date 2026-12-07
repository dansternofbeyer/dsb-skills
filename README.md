# DSB's SKILLS

The methods Dan Sternof Beyer and Claude have worked out across projects, written up as
[Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills) so every new project starts with them.

Browse them on the catalogue page: [`index.html`](index.html) (also on GitHub Pages).

## The skills

| Skill | What it's for | Came from |
|---|---|---|
| [`new-project`](new-project/SKILL.md) | Start a project the house way: standalone `index.html`, readable code, MIT license on the page, README/AGENTS/LICENSE, git, ask before every push. Includes a starter page. | Claude Work shared rules |
| [`add-to-dsb-skills`](add-to-dsb-skills/SKILL.md) | Add a new method to this collection, update one, or pull the latest. | This repo |
| [`control-panels`](control-panels/SKILL.md) | Organise a busy control panel: collapsible tinted sections, tooltips, "How … works" panels, save/load settings, phone layout. Working example in `references/pattern.html`. | Diagonal 3D Chess, Halbach Arrays |
| [`standalone-pages`](standalone-pages/SKILL.md) | Make pages that open by double-clicking still load models, CAD and data, by packing them into generated `<script>` files. | Diagonal 3D Chess, Recognition |
| [`browser-testing`](browser-testing/SKILL.md) | Check pages really work: serving, hidden-tab freezes, headless Chrome, phone width, camera pages without a webcam. | Diagonal 3D Chess, User 3D |
| [`citing-sources`](citing-sources/SKILL.md) | Credit every paper, dataset, model and library on the page and in the README; never cite from memory. | Halbach Arrays, Spacetime Visualizations |
| [`verified-science`](verified-science/SKILL.md) | Keep physics and math honest: sourced formulas, a pure science core, self-tests against independent values, labelled exaggerations. | Spacetime Visualizations |
| [`citation-verification`](citation-verification/SKILL.md) | Check that every reference exists and matches (Crossref, OpenAlex, arXiv). | KalarisLabs (MIT) |
| [`astropy`](astropy/SKILL.md) | Using the Astropy library: units, coordinates, cosmology, FITS. | KalarisLabs (MIT) |
| [`uncertainty-and-units`](uncertainty-and-units/SKILL.md) | Units, error propagation and "is this number reasonable?" checks. | KalarisLabs (MIT) |

## Install

Clone into your personal skills folder, so Claude Code loads the skills in every project:

```bash
git clone https://github.com/dansternofbeyer/dsb-skills.git ~/.claude/skills
```

Update:

```bash
git -C ~/.claude/skills pull --ff-only
```

## Adding a skill

In any project, tell Claude "add this to DSB's SKILLS". It follows the
[`add-to-dsb-skills`](add-to-dsb-skills/SKILL.md) skill: writes the method up, updates this table and the
catalogue page, commits, and asks before pushing.

## Third-party skills

| Skill | Origin | License |
|---|---|---|
| `astropy`, `uncertainty-and-units`, `citation-verification` | [KalarisLabs/research-agent-skills](https://github.com/KalarisLabs/research-agent-skills) at commit `e2c8aa0fba85f4f3e42c8cc329ec06c443d9af24` (2026-11-13), copied unchanged and reviewed | MIT, see [`third-party-licenses/KALARIS-LICENSE`](third-party-licenses/KALARIS-LICENSE) |

`citation-verification/scripts/verify_citations.py` is the only script that uses the network
(api.crossref.org, api.openalex.org, export.arxiv.org).

## License

Open source under the [MIT License](LICENSE), except the third-party skills above, which keep their own MIT notice.
