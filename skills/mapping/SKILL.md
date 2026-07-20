---
name: mapping
description: Build visual maps and plan views for the current project as local HTML - product maps, feature zooms, plan timelines. Use when the user says "map this", "map the product", "visualise this", "show me how it fits together", "draw the plan", "I can't picture this", asks for a diagram, or when presenting any plan longer than about six steps (offer /birds-eye:plan-view rather than a wall of text).
---

# Birds-eye mapping

The user is a visual processor. Large .md plans and long text explanations are hard to follow; a picture with one plain English line per element is easy. This skill is the shared method behind /birds-eye:map, /birds-eye:plan-view and /birds-eye:screenshot.

## Output form

Every visual is a self-contained HTML file built from `${CLAUDE_PLUGIN_ROOT}/assets/template.html` with the active stylesheet inlined (see Styling). Diagrams are Mermaid; the raw `.mmd` source saves alongside the HTML so maps render in GitHub and VS Code and diff as the product evolves.

Save to `docs/maps/` in the repo (create it if missing):
- `docs/maps/product.html` + `product.mmd` - whole-product map
- `docs/maps/feature-<slug>.html` + `.mmd` - feature zooms
- `docs/maps/plan-<slug>.html` + `.mmd` - plan views
- `docs/maps/snapshots/` - dated screenshots (see /birds-eye:screenshot)

After saving, open the HTML in the browser: `open <file>` on macOS, `xdg-open <file>` elsewhere. Then give the user a one-line summary and the file path - never a paragraph re-describing the map.

## Styling

Check for a custom stylesheet, in this order, and inline the first one found:

1. `docs/maps/custom.css` in the current repo (per-project styling)
2. `~/.claude/birds-eye.css` (the user's global styling)
3. `${CLAUDE_PLUGIN_ROOT}/assets/custom.css` (styling bundled into this copy of the plugin, if present)
4. `${CLAUDE_PLUGIN_ROOT}/assets/default.css` (built-in minimalist monochrome)

Custom stylesheets override the variables and classes defined in default.css - the structural class names (.you-are-here, .legend, .decision-pin, .step and the status classes) are the contract and stay stable. If a custom stylesheet defines several `.theme-*` classes, read their comments or names, pick the one that fits the current project, set it as `{{THEME_CLASS}}` on the body, and record the choice in `docs/maps/.theme` so later runs reuse it without asking. With no theme classes, leave `{{THEME_CLASS}}` empty.

Derive Mermaid's themeVariables from the active stylesheet's variables rather than hard-coding colours - background from `--bg`, node fill from `--surface`, text from `--text`, lines and borders from the accent variables, `fontFamily` from the body font. Check contrast before delivering: a map nobody can read is worse than no map.

## Zoom levels - same language at every level

- **Product**: the whole system. Major features or areas as nodes, one plain English line each, arrows only where one part feeds another.
- **Feature**: one feature or update expanded into its parts. Always opens with the you-are-here strip (the `.you-are-here` breadcrumb) showing where this feature sits in the product, with the current node highlighted.
- **Component**: only when asked. Individual files or functions, still one plain line each.

Same shapes, same colours, same layout logic at every level, so zooming in never means relearning the picture.

## Plain English rule

One line per node, written for a product-experienced non-developer. Name what the thing does for the user or the system, never what the code construct is called. "Checks who you are before letting you in", never "JWT middleware".

## Status overlay

When a map is re-run mid-build, colour nodes by current status using the status variables from the active stylesheet (read status from the plan file, todo list, or git history - say which source you used):

- done `--status-done` / in progress `--status-progress` / not started `--status-todo` / blocked `--status-blocked`

Include the `.legend` strip whenever statuses appear. This turns the map into a dashboard the user can re-open at any point.

## Decision pins

When the session has produced significant decisions, pin them to the map as `.decision-pin` elements next to the relevant area: one sentence, the date, and whether it is easily reversed. The map carries the "why", never just the "what".

## Restraint

Minimalist is the brief. One diagram per view where possible, no decoration that carries no information, no more than roughly 12 nodes per diagram - split into a second view rather than crowd one.
