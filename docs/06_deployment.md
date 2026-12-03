# Deployment & Release Notes — TSIS #01

## 1. Hosting Environment & Live URL
- **Hosting Provider:** InfinityFree (free static hosting tier).
- **Account & Subdomain:** `24b031140.page.gd` (`if0_43600248`).
- **Live HTTPS URL:** `https://24b031140.page.gd`

## 2. Build & Upload Procedure
1. Exported the generated React + TypeScript + Vite project from Bolt.new.
2. Installed dependencies locally using `npm install --legacy-peer-deps` and generated the production bundle via `npm run build` (`dist/index.html` and `dist/assets/`).
3. Copied the compiled static output from `dist/` into the repository's `src/` folder (`src/index.html` and `src/assets/`).
4. Uploaded `index.html` and the `assets/` folder directly into the `/htdocs` root directory in InfinityFree File Manager.

## 3. Post-Deployment Verification
- Verified that `https://24b031140.page.gd` serves the updated `index.html` over HTTPS without mixed-content errors.
- Confirmed language switching (`KK`, `RU`, `EN`) and narrow-screen responsiveness (`375px`) on the live deployment, with screenshots archived in `docs/evidence/`.