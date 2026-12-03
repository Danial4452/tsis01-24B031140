# Testing & Verification — TSIS #01

## 1. Test Scope & Environment
- **Target URL:** `https://24b031140.page.gd` (deployed from built static files in `src/` to `htdocs` on InfinityFree).
- **Viewports & Browsers:** desktop browser view and narrow mobile viewport (`375px`).
- **Evidence:** screenshots archived in `docs/evidence/` alongside `docs/tests.csv`.

## 2. Executed Test Scenarios
- **Localization (`KK` / `RU` / `EN`):** verified switching between Kazakh, Russian, and English interfaces on the live deployment.
- **Responsive Layout (`375px`):** verified mobile menu toggle and vertical card flow without breaking readability.
- **Deployment & Privacy Check:** confirmed static assets load properly after uploading `index.html` and `assets/` into `htdocs`, and checked that no sensitive personal data or credentials are exposed.

## 3. Defects Found & Resolution Notes
- **Dependency conflict during local build:** `npm install` hit a peer dependency conflict between `@vitest/ui` and `vitest`; resolved using `npm install --legacy-peer-deps && npm run build` before copying `dist/` into `src/`.
- **Repository hygiene:** removed `.DS_Store` from tracked files and added `.DS_Store` to `.gitignore` to keep Git history clean.