---
description: Visual map of the whole product, or a single feature with a you-are-here strip. Branded HTML, opened in the browser.
argument-hint: [optional feature name] [optional theme name, if a custom stylesheet defines themes]
---

Build a visual map following the mapping skill's method (`${CLAUDE_PLUGIN_ROOT}/skills/mapping/SKILL.md`).

1. **Level.** No arguments, or "product": whole-product map. A feature or update named in $ARGUMENTS: feature-level map with the you-are-here strip.

2. **Source material.** Pick by stage:
   - Brainstorm or pre-code: build from this conversation and any notes or specs in the repo. Mark speculative areas with dashed borders and say so in the legend.
   - Existing codebase: scan the repo structure, entry points and any .sdd or plan files. Map what the product does, never the folder tree.

3. **Styling.** Follow the mapping skill's Styling section: custom stylesheet if present, built-in monochrome default if missing. A theme named in $ARGUMENTS only applies when the custom stylesheet defines it.

4. **Build** from the template, inline the CSS, keep to the plain English rule and the 12-node ceiling. If a map already exists for this level, update it in place and apply the status overlay rather than starting fresh - continuity is the point.

5. **Save** to `docs/maps/` (html + mmd), **open** in the browser, confirm in one line with the path.
