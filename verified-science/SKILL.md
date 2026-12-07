---
name: verified-science
description: The house method for keeping science and math in a visualization honest and checkable — every formula sourced, all calculations in one pure "core" block separate from drawing code, self-tests against independently computed values, exaggerations labelled on screen, limits stated instead of hidden. Use when writing or changing physics, engineering or math in a page (fields, orbits, optics, relativity, magnets, statistics), when a number on screen needs a source, or when the owner asks "is this right?". Generalised from the Spacetime Visualizations project's spacetime-physics skill.
---

# Verified science in pages

What a page shows must be real, and anyone must be able to check it.

## The five rules

1. **Every formula has a source.** Before coding, write the equation, its symbols with units, its
   assumptions and a citation (textbook section or a verified DOI/arXiv id) into the page's
   *Notes* panel. If you can't name a source, say so and ask. Never cite from memory
   (`citing-sources`, `citation-verification`).
2. **The science lives in one pure block.** All calculation goes between
   `// ===== SCIENCE CORE START =====` and `// ===== SCIENCE CORE END =====`: only `const`s and plain
   functions — no DOM, no `THREE`, no globals but `Math`. It defines `ScienceCore` (functions) and
   `ScienceSelfTests` (checks). Drawing code calls `ScienceCore` and never computes science itself.
   (Projects may name it after the field, e.g. `PhysicsCore`.)
3. **Numbers are checked against independent values.** Each core function gets at least one test whose
   `expected` value comes from an experiment, a paper, or an independent tool (Astropy, SciPy, magpylib,
   …) run by a script — never by copying the page's own output. Test edges and limits too
   (far field → 0, approximation agrees with the full formula where it should, clamping at singularities).
4. **Honest drawing.** Exaggeration, log scales, colour maps and metaphors are allowed but labelled on
   screen ("vertical scale ×1000"). Readouts show true values with units, and say whose measurement
   it is (which observer, which sensor).
5. **State limits instead of hiding them.** Where a model breaks down, clamp or disable the control and
   say why on the page.

## Self-tests

```js
// ===== SCIENCE CORE START =====
const ScienceCore = {
  /** Schwarzschild radius r_s = 2GM/c², metres, from GM in m³/s². Source: Carroll (2004) §5.1. */
  schwarzschildRadius(gravitationalParameter) { return 2 * gravitationalParameter / 299792458 ** 2; },
};
const ScienceSelfTests = [
  { name: "Schwarzschild radius of the Sun", actual: () => ScienceCore.schwarzschildRadius(1.3271244e20),
    expected: 2953.25, relativeTolerance: 1e-5, source: "Astropy constants (IAU 2015 GM_sun)" },
];
// ===== SCIENCE CORE END =====
```

- Show a results panel when the URL has `?selftest` (PASS/FAIL, actual vs expected, relative error).
- Because the core is pure, a small Node script can extract the block and run the same tests with no browser.
- Keep independent reference values in a generated file (e.g. `physics/reference-values.json` from a
  `uv run` Python script); never type them by hand.

## Notes panel (every science page)

A collapsible panel with: **Model**, **Equations** (KaTeX from a pinned CDN reads better than code),
**Assumptions and limits**, **Visual choices** (what is exaggerated, by how much), **Sources**,
**Constants** (which data set: CODATA, IAU, Planck 2018…).

## Reporting

Tell the owner what was checked, against what, and any open uncertainty. For unit or plausibility
questions use `uncertainty-and-units`; for astronomy use `astropy`.
