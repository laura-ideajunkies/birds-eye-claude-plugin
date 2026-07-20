# birds-eye

Visual maps for agent coding sessions, for people who think in pictures.

Large .md plans and long text updates are hard work for visual processors. This plugin turns the same information into minimalist visuals: a map of the whole product, a zoom into the feature in hand, a plan rendered as a timeline. Everything is local HTML that opens straight in the browser, with the Mermaid source saved alongside so maps render on GitHub and diff as the product evolves.

## Commands

**`/birds-eye:map`** - whole-product map. At brainstorm stage it builds from the conversation and notes; once a codebase exists it builds from a repo scan. One plain English line per node, roughly 12 nodes maximum, arrows only where one part feeds another.

**`/birds-eye:map <feature>`** - one feature expanded, always opening with a you-are-here strip showing where it sits in the whole product. Zooming keeps the same shapes, colours and layout logic, so the picture never has to be relearnt.

**`/birds-eye:plan-view`** - the current plan (plan mode output or a plan/spec file) as a phase timeline, a dependency graph where steps genuinely block each other, and a step list with one sentence per step. Re-running updates the same page, so one file shows the work moving.

**`/birds-eye:screenshot`** - saves the current visual as a dated PNG in `docs/maps/snapshots/` (`2026-07-19-1430-product.png`), building a review trail as the project develops.

## Built in

- **Status overlay**: re-run any map mid-build and nodes colour by status - done, in progress, not started, blocked - with a legend. The map doubles as a dashboard.
- **Decision pins**: significant decisions get annotated onto the map with their date and whether they can be reversed, so the picture carries the "why".
- **A nudge, held back**: the skill offers `/birds-eye:plan-view` when a plan runs past about six steps. It never auto-generates visuals on every plan - that would slow sessions down.

## Styling - monochrome by default, yours if you want

Out of the box, every map is minimalist monochrome: white page, near-black ink, grey panels. Functional status colours are the only colour.

To use your own palette, add a stylesheet in one of two places. Claude checks these in order and falls back to the default when none exist:

1. `docs/maps/custom.css` in your repo - per-project styling
2. `~/.claude/birds-eye.css` - your global styling, every project
3. `assets/custom.css` inside the plugin itself - for private builds distributed as a zip (cloud environments where the two paths above don't exist)

Your stylesheet overrides the variables from `assets/default.css`:

```css
:root {
  --bg: #FFFFFF;            /* page background */
  --surface: #F6F6F6;       /* panels, nodes */
  --text: #111111;
  --text-secondary: #6B6B6B;
  --accent-a: #111111;      /* rules, highlights */
  --accent-b: #111111;      /* breadcrumb underline, pin border */
  --rule: #E5E5E5;          /* borders, dividers */
  --gradient: none;         /* optional, used for header rules */
  --annotation-font: Georgia, serif;   /* decision pins */
}
```

You can also define several `.theme-*` classes in one custom file (say, one per brand or product); Claude picks the fitting one per project, remembers the choice in `docs/maps/.theme`, and only asks once. The structural classes - `.you-are-here`, `.legend`, `.decision-pin`, `.step` and the status classes - are the stable contract; restyle them freely, keep the names. Mermaid diagram colours follow whichever stylesheet is active automatically.

## Install

```
/plugin marketplace add https://github.com/laura-ideajunkies/birds-eye-claude-plugin
/plugin install birds-eye@birds-eye
```

Or from a local copy: `/plugin install ./birds-eye`

Screenshots use Playwright via npx - the first run downloads a headless browser once.

## Structure

```
birds-eye/
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json     # lets the repo be added as a marketplace directly
├── assets/
│   ├── default.css          # built-in minimalist monochrome + structural styles
│   └── template.html        # the self-contained page each command fills in
├── commands/
│   ├── map.md
│   ├── plan-view.md
│   └── screenshot.md
└── skills/
    └── mapping/SKILL.md     # shared method: zoom levels, plain English rule, styling
```

## Licence

MIT. Fork and adapt freely.
