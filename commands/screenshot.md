---
description: Save the current map or plan view as a dated PNG in docs/maps/snapshots/ for review over time
argument-hint: [optional map name, defaults to the most recently generated]
---

Capture a dated snapshot of a birds-eye visual so progress can be reviewed later.

1. **Target.** The map named in $ARGUMENTS, else the most recently generated or updated file in `docs/maps/`.

2. **Filename.** `docs/maps/snapshots/YYYY-MM-DD-HHMM-<slug>.png` using the current local date and time. Create the folder if missing. Never overwrite an existing snapshot - the point is the trail.

3. **Render**, trying in this order and stopping at the first success:
   - **Playwright**: `npx playwright screenshot --full-page --wait-for-timeout=1500 <file.html> <out.png>` (the timeout lets Mermaid finish drawing). If Playwright reports no browser installed, run `npx playwright install chromium` once - tell the user this is a one-off download of a headless browser - then retry.
   - **Mermaid CLI**, if the visual is a single diagram: `npx @mermaid-js/mermaid-cli -i <file.mmd> -o <out.png> -b <theme background colour>`.
   - **Honest fallback**: copy the HTML itself to `docs/maps/snapshots/YYYY-MM-DD-HHMM-<slug>.html` and tell the user plainly that no PNG renderer was available on this machine, with the install command that would fix it.

4. **Verify** the output file exists and is non-trivial in size before claiming success, then confirm in one line with the path.

If run at a natural close of session, offer - once, without pushing - to snapshot the product map too, so the review trail stays continuous.
