# mind-the-dag — notes for Claude Code

A web editor for metro-map style workflow diagrams (nf-core × Mini Metro).
Live at https://marveloushaotian.github.io/mind-the-dag/ with an optional
group library backend on CSC Rahti. Users are a small group of colleagues and
friends; accounts are invitation-only.

## Where things are described

| File | Covers |
|---|---|
| `README.md` | What the editor does, keyboard and touch use (user-facing) |
| `docs/design-spec.md` | Visual rules: geometry, stations, sections, Inter-only type, colours, labels, crossings, export scale, palettes, brand |
| `docs/interaction-design.md` | Interaction principles: first use, cursors, motion, alignment, lanes, sign-in cover, workspaces |
| `docs/workflow-design-review.md` | Design decisions with their references and validation |
| `docs/desktop-compatibility.md` | Browser/OS matrix the CI checks |
| `docs/google-sign-in.md` | Google OAuth configuration and account rules |
| `design/tokens.json` | Design tokens (mirrored in `src/tokens.ts`) |

Read the relevant doc before changing behaviour it describes, and update it in
the same commit when the behaviour changes.

## Stack and commands

React 19 + TypeScript + Vite 8, tests with Vitest (happy-dom). Node 22 in CI.
Vite `base` is `/mind-the-dag/`.

| Command | Use |
|---|---|
| `npm run dev` | Local editor |
| `npm test` | Unit/component tests (`src/*.test.ts(x)`) |
| `npm run typecheck` | `tsc -b` |
| `npm run build` | Typecheck + production build to `dist/` |
| `node e2e/compatibility.mjs <browser>` | Playwright desktop check (install `playwright` with `--no-save`) |
| `node e2e/workspace.mjs <app> <pb> <email> <pw>` | Workspace end-to-end against a local PocketBase (see `.github/workflows/e2e.yml`) |

Run `npm test` and `npm run build` before every commit.

## Code map

- `src/model.ts` document model; `src/store.ts` document state with undo/redo.
- `src/geometry.ts`, `alignment.ts`, `placement.ts`, `lane-order.ts`: routing, bundling and alignment rules from the design spec.
- `src/render.tsx` SVG rendering, including crossing gaps (`findCrossings`) and automatic labels; `europeLabels.ts` labels on the sign-in cover map.
- `src/exporters.tsx` SVG/PDF/PNG export; `src/importers.ts`, `src/mmd.ts` map-file and nf-metro `.mmd` import.
- `src/share.ts` view-only links (map compressed in the URL fragment).
- `src/drafts.ts` browser-local drafts; `src/cloud.ts`, `cloudSync.ts`, `library.ts` the group library client (`VITE_LIBRARY_URL`).
- `src/Editor.tsx`, `CloudEditor.tsx`, `Home.tsx`, `Viewer.tsx`, `Join.tsx`, `panels.tsx` UI; `interaction.ts`, `keyboard.ts`, `panzoom.ts`, `useTouchNavigation.ts` input.
- `server/` PocketBase: `pb_hooks/` (custom routes, incl. `/api/mtd/capabilities`), `pb_migrations/` (timestamp-numbered), `Dockerfile`, smoke tests (`smoke.sh`, `oauth_smoke.py`, `save_smoke.py`), `rahti.yaml`.

## Deployment

**Frontend.** `deploy.yml` on every push to `main`: compatibility matrix, tests,
build with `VITE_LIBRARY_URL=https://library-mind-the-dag.2.rahtiapp.fi`, then a
gate that waits (up to ~24 min) until the live backend's
`/api/mtd/capabilities` reports every capability the frontend needs. Only then
is GitHub Pages updated; otherwise the old site stays online.

**Backend.** `server.yml` on changes under `server/`: builds the image, runs
the three smoke tests, pushes `ghcr.io/marveloushaotian/mind-the-dag-server`
(`latest` and short SHA). On Rahti (project `mind-the-dag`) an ImageStream
re-imports `:latest` about every 15 min and the Deployment's image trigger
rolls it out. Data lives on the `library-data` PVC; strategy is `Recreate`.

Rules that follow from this:
- Backend changes ship before frontend code that depends on them. Add a
  migration, raise or add a flag in `/api/mtd/capabilities`, and extend the
  `jq` check in `deploy.yml` in the same change as the frontend that needs it.
- Migrations must be safe on the existing production data.
- Rahti resources are defined only in `server/rahti.yaml` and applied as plain
  manifests (`oc apply -f`). Since 2026-12-01 Rahti blocks creating or updating
  TemplateInstance objects; do not move the deployment to OpenShift templates.
- Changing anything on Rahti itself, or pushing images by hand, is a
  production action: describe it and get confirmation first.

`e2e.yml` runs the workspace end-to-end test on pushes touching `src/`,
`server/`, `e2e/` or the package files.

## Working conventions

- Inspect the current code and docs before changing anything; make minimal,
  coherent changes; report exact files, commands and test results.
- For multi-step work, state the concrete plan (what changes, how, output)
  and get agreement first. If the route has to change midway, say so before
  switching.
- Never delete or overwrite existing work to simplify a task. Destructive,
  exposing or publishing actions are stated before they are done.
- Git: single `main` branch, no feature branches, no PRs. Commit and push
  directly to `main`. Haotian Zheng is the sole author: no `Co-Authored-By`
  or other attribution trailers (also disabled in `.claude/settings.json`).
  Commit subjects are one plain imperative sentence, as in `git log`.
- No secrets, tokens or user data in the repository. The repository is public.
