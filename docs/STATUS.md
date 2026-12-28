# Portfolio — Status

## Current state

- Astro 5 static portfolio deployed to GitHub Pages from `main` by `.github/workflows/deploy.yml` (runs `npm run check`, then `npm run build`).
- Homepage, projects grid, project popups, and Fusion gallery are live.
- The Desk Riser project now shows its finished workbench photo as the home/projects tile and link preview, with the Fusion 360 CAD photo and all copy still in the project popup.
- Verified this session: `npm run check` (0 errors, 0 warnings) and `npm run build` (14 pages, pruned to 771 assets).

## Next

- Check the GitHub Pages deploy for the Desk Riser photo update.

## History

### 2026-12-27 — Desk Riser tile photo

- Added `desk-riser-finished.jpg` and a 1500×1500 center-crop `desk-riser-finished-square.jpg` under `src/content/projects/desk-riser/images/`.
- Updated only `hero`, `heroAlt`, and added `thumb` in `src/content/projects/desk-riser/index.md`; card blurb, description, skills, and project body (Fusion 360 image and caption) are untouched.
- `npm run check` passed (0 errors/warnings); `npm run build` passed.
