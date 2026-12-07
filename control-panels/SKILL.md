---
name: control-panels
description: How to organise a page's control panel when it has many controls (sliders, toggles, segmented buttons, catalog pickers) so it stays easy to scan and explore. Use when building or reworking the controls of an interactive visualization or tool page in Claude Work, when a panel has grown past about a dozen controls, when the owner says the controls feel busy or hard to navigate, or when adding a new group of options that needs explaining. Covers collapsible sections, tinted section backgrounds, section tooltips, "how this works" panels for each choice, a Settings section that saves and loads the whole page state (added if the page lacks one), and phone layout.
---

# Control panels for complex pages

The pages in Claude Work are single-file HTML visualizations whose control panels keep growing.
This skill is the house pattern for keeping those panels calm, scannable and self-explaining.
A working, copyable example is in `references/pattern.html` (CSS + HTML + JS, no libraries).

## The five rules

1. **Every section collapses.** Each group of related controls is a `<details class="section">` with a
   `<summary>` title. Long sections nest `<details class="subsection">` the same way. Native `<details>` is
   keyboard- and screen-reader-friendly for free; don't build custom accordions.
2. **Sections are told apart by tint, not by lines.** Each section gets a faint background tint and border in its
   own hue (`style="--hue: 215"`), spaced around the colour wheel in panel order. Subsections sit on a slightly
   darker layer inside their parent. Keep tints at about 6–8% opacity so text contrast doesn't change.
3. **Every section title has a tooltip** saying what the section controls, in one plain sentence: what it changes
   on screen, not how it works. Put it in `data-tip` on the `<summary>`. The pattern turns this into a small "?"
   that shows the tip on hover, keyboard focus or tap (phones have no hover), and stops the click from toggling
   the section.
4. **Every multiple-choice control explains its current choice.** Below each segmented button group whose options
   need explaining, a small collapsed "How *Choice* works" panel describes how the selected option is calculated
   or what it shows: the method in 2–5 sentences, the key equation in plain text, its source, and its caveats
   ("experimental", "needs ΛCDM distances"). The text comes from one `EXPLANATIONS` object keyed by group id and
   option value, so it sits in one place and updates as the choice changes. Long live status text (counts,
   timings, fit numbers) stays in the section's own note; the method text moves into the explanation panel.
5. **Every panel has a Settings section that saves the whole page state.** If the page doesn't have one, add it
   (see below). Give every section an `id`; the saved file records which sections are open (collect
   `#controls details[id]`, not a hand-kept list) so a saved view reopens the same way. Add "Expand all" and
   "Collapse all" buttons at the top of the panel.

## The Settings section (add it if the page has none)

Every page with a control panel ends its sections with `<details class="section" id="section-settings">` titled
**Settings**, closed by default, holding:

- **Export settings (.txt)**: downloads `<page>-settings-<date>.txt`, a small JSON file with every control's value
  (segmented choices, sliders, checkboxes, selects), every section's open/closed state, the camera (position,
  target, up) for 3D pages, and anything else the view depends on that isn't a control (a selected object, a
  section cut). It also records the page name, a format `version` and the time it was saved.
- **Load settings…**: a hidden file input that reads such a file back. Tolerate text around the JSON (a note added
  by hand) and say in the section's note what was loaded, or why it couldn't be.
- **A starting state**: an `INITIAL_SETTINGS` constant, `null` by default, applied at start-up. Pasting an exported
  file's contents into it makes that view the page's default, so the owner can set the landing view by saving one
  and handing it over ("drop it into a chat").

How to build it (the generic code is in `references/pattern.html`):

- Collect controls generically (`#controls .segmented[id]`, `input[id]`, `select[id]`, `details[id]`) so new
  controls are saved without extra code. Exclude ids that aren't settings (the file input, the Show/Hide button).
- Apply settings **the way a user would**: click the saved button, set a slider's value and dispatch `input` and
  `change`, click a checkbox. Then every handler runs as usual and nothing gets out of step.
- When one control limits or resets another (a radius that caps the mass, a selection that resets the camera),
  apply the limiting one first: give the page a short `SETTINGS_APPLY_FIRST` list. Restore the camera last.
- Bump `version` when the file's meaning changes, and keep reading older versions where practical.

## Wide data goes in a pop-out, never in the side panel

Tables, charts or comparisons wider than the side panel open in a **pop-out**: a panel of its own placed beside
the controls (on phones, over the top of the screen), so the side panel never scrolls sideways. A pop-out has:

- a title saying what the data are about (e.g. "Void definitions compared: Boötes Void");
- a one-line **context** listing the settings the numbers were computed with, since the user can change them while
  it's open;
- a **Recompute** button (for computed data) and a **✕ Close** button; **Esc** also closes it;
- footnotes outside the table, so they wrap at the panel's width;
- on narrow screens, only the table scrolls sideways (`overflow-x: auto` on its wrapper), never the whole pop-out.

Open it from a button whose label ends in "↗". Close it automatically when what it describes goes away (for
example, when a different item is selected).

## Choosing the sections

- Order sections the way someone explores: *what data* → *where it sits* → *how to slice it* → *analysis tools* →
  *display* → *settings* → *notes*.
- One section = one question the user is asking ("Which galaxies?", "How are walls drawn?"). Name it with that
  noun phrase. If a section needs a paragraph to say what it is, split it.
- Default open: the sections needed to understand the first view. Default closed: specialist tools, tests,
  advanced parameters, notes. Never hide a control the current view depends on in a closed section without a note
  in an open one.
- Put a control next to the thing it changes. If an option only matters in one mode, show it only in that mode
  (`hidden`) rather than greying it out, unless seeing it teaches something.
- Keep the panel's top lines (title, subtitle, expand/collapse) visible; everything else scrolls.

## Writing tooltips and explanations

- Tooltips: one sentence, ≤ 20 words, starting with a verb or noun phrase ("Slice the map with a movable slab…").
- Explanations: say what is computed, from what data, with which equation, and why it might mislead. Name sources
  the way the page's credits do. Mark experimental methods as experimental. Plain words first, symbols second.
- Don't repeat the button label; add what the label can't say.
- Physics pages: the explanation must agree with the code and the page's physics notes. If you change a method,
  change its explanation in the same commit.

## Look and feel

- Section title: small caps style (uppercase, letter-spaced, muted), with a chevron that turns when open.
- Tooltip "?" sits at the right of the title, muted until hovered.
- Explanation panels are a lighter inset box with smaller text; their summary reads "How *X* works".
- On phones (≤ 760 px) the whole panel already collapses behind a Show/Hide button; sections should default to
  closed there except the first, so the panel doesn't fill the screen.
- Test: expand all, collapse all, keyboard Tab through every "?" (the tip must show on focus), tap a "?" on a
  phone-size viewport, switch every segmented choice and watch its explanation change, export settings and check
  the sections' states are in the file, change things, load the file and check that every control, section and the
  camera come back.

## Applying it to an existing page

1. List the page's controls and group them by the question they answer; sketch the order.
2. Wrap each group in `<details class="section" id="section-…" style="--hue: …">` with a `<summary data-tip="…">`.
3. Copy the CSS and the `setUpControlSections()` / `setUpExplanations()` / `setUpSettingsSection()` functions
   (with the settings helpers) from `references/pattern.html`.
4. Write `EXPLANATIONS` for every segmented group whose choices differ in method, not just in appearance.
5. Add the Settings section if the page has none (export, load, `INITIAL_SETTINGS`); make it save every
   `details[id]` in the panel.
6. Update the page's `AGENTS.md` (which sections exist, default open states) and test as above.
