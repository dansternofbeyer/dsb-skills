---
name: citing-sources
description: The owner's rule for crediting every paper, dataset, library, model, image or other outside work a project uses — cited on the page and in the README, never from memory, with third-party licenses respected. Use whenever a page uses a published result, formula, dataset, catalog, 3D model, photo, font or someone else's code or skill, when adding a References or Credits section, or before publishing anything that contains outside material.
---

# Citing sources

Anything we didn't make ourselves gets credited, and nothing is cited from memory.

## Rules

1. **Cite in both places.** Each source goes in the page (an About → References list,
   `<ol class="references">`, or the footer for data credits) **and** in `README.md` → References
   (or a `CREDITS.md` when the list is long). Code that uses a result names the source in a comment
   (`// Moser et al. 2002, Fig. 3`).
2. **Full details.** Authors, title, journal/venue, year, and DOI or URL. If a detail comes from a
   secondary source, say so instead of guessing.
3. **Never from memory.** Look each reference up in a retrievable record (Crossref, OpenAlex, arXiv,
   publisher page). For more than a couple of references, run the `citation-verification` skill.
4. **Data keeps its own terms.** Note where each dataset, image, model or font came from and its
   license in `README.md`. Some sources set conditions (a required credit line, a link, "don't
   redistribute the raw files") — follow them exactly and record them in the project's `AGENTS.md`.
5. **Unknown license stays out of git.** Put such files in `.gitignore` (e.g. `docs/` reference images,
   `data/raw/`) and ask the owner before publishing anything that depends on them.
6. **Vendored code and skills.** Record origin repo, commit hash and license (keep their LICENSE file),
   e.g. in a `VENDORED.md`.

## Page snippet

```html
<details class="section"><summary>About</summary>
  <h3>References</h3>
  <ol class="references">
    <li>J. Moser, et al., "Title of the paper," <i>Journal</i> <b>12</b>, 345 (2002).
        <a href="https://doi.org/10.xxxx/xxxxx">doi:10.xxxx/xxxxx</a></li>
  </ol>
</details>
```
