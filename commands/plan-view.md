---
description: Render the current plan as a visual - phase timeline, dependency graph, one plain sentence per step, status colours
argument-hint: [optional plan file or focus]
---

Render a plan visually following the mapping skill's method (`${CLAUDE_PLUGIN_ROOT}/skills/mapping/SKILL.md`).

1. **Source.** In priority order: a file named in $ARGUMENTS; the plan just produced in this conversation (plan mode output or a compound-engineering plan); the most relevant .sdd spec; otherwise ask which plan is meant.

2. **Contents**, in this order on the page:
   - **Timeline** - phases left to right (mermaid gantt or a flowchart of phase blocks), so the shape of the work reads at a glance
   - **Dependency graph** - only where steps genuinely block each other; skip it for a straight line of steps
   - **Step list** - each step as a `.step` element: one plain sentence on what it achieves, status class (done / progress / todo / blocked), and a note where a step is a decision point rather than a task
   - **Decision pins** for choices already made inside this plan, with reversibility

3. **Styling** follows the mapping skill: custom stylesheet if present, monochrome default if missing.

4. **Statuses** come from the plan file's own markers, the todo list, or git - say which. Include the legend.

5. **Save and open** as per the mapping skill: `docs/maps/plan-<slug>.html` + `.mmd`, browser opened, one-line confirmation with the path.

Re-running against the same plan updates the same file, so the user watches one page change as work progresses.
