> Update at the end of any session that changed state. Keep it lean. Detail lives in `docs/HANDOVER.md`.

## Status
- Status: Shipped
- Updated: 2026-12-25
- This session (24 Dec, builder): the open PRs (#11 status block, #13 vite security update) and the Dependabot group #9 are now one draft, so Vin merges once. the README opens with the live link, the stage and a picture. Dependabot now follows house's preset (monthly, one group, a week's wait after a release).
- Earlier: added this Status block so the DevPulse hub can show the project's stage (docs only, no code change). The 21 Dec live-site check found nothing to fix.
- 25 Dec: on an iPhone held sideways words and buttons stood under the notch; they keep clear of it now (`--edge-l`, `--edge-r` in style.css)
- Next step: check it on a real GPU and note the fps; v2 (Kerr black hole) after that.
- Waiting on Vin: merge Dependabot #9; the real-GPU fps check.

Continue work on **Black Hole (3D-18)** (repo `vincentwesley/black-hole`, deploys to GitHub Pages).

## Before anything
1. Read this file, `docs/HANDOVER.md`, then `docs/PLAN.md` / `docs/DECISIONS.md` as needed.
2. `npm ci --ignore-scripts` and run the checks below to confirm green.

## How to work here
- Branch `claude/...`, one PR per session; automerge squashes it when CI passes. Identity: `vincentwesley` noreply.
- Checks: `npm run typecheck && npm run lint && npm test && npm run build && PW_CHROMIUM=/opt/pw-browsers/chromium npm run test:e2e`
- Shader `scene.frag` mirrors `traceRay()` in `src/physics/schwarzschild.ts`; change both.

## Current state
- MVP + M3a merged and live at https://vincentwesley.github.io/black-hole/. Repo is public (owner's choice, 2026-10-17).
- UI: grouped panel, lens shift beside the panel, F = full screen, H = hide interface (DECISIONS #21).
- Input model (DECISIONS #20): plain wheel scrolls the page; Ctrl/⌘ + wheel, trackpad pinch, +/− buttons and keys zoom; touch: sideways drag orbits, two fingers tilt/zoom.
- Brand: draggable Vin's Atelier logo + sign-off after the credits card (`src/brand/`, `public/logo-init.js`, `e2e/logo.spec.ts`).

## Known gaps
1. See HANDOVER.md "Known issues" and "Next".
- 2026-11-17: re-copied kit tokens.css per UPGRADING.md (src/credits/credits.css still older kit).
- 2026-11-17: logo spec waits for the --logo-x transition before measuring (15s polls).
- 2026-11-18: credits.css upgraded to kit (UPGRADING.md step 6); fireflies now styled in CSS, no inline style attrs.
- 2026-11-18: progressive accumulation when the view is still (DECISIONS #22); sample cap `SAMPLE_CAP` in src/render/accum.ts.
