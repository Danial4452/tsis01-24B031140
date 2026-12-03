# AI Usage Audit & Critical Review — TSIS #01

## 1. Summary of AI Exchanges
- **Exchanges logged:** `ai/exchange-01.md` through `ai/exchange-06.md` cover initial Bolt.new generation, `KK/RU/EN` localization, `375px` mobile responsiveness, Vite production build troubleshooting, InfinityFree `htdocs` deployment, and engineering documentation.

## 2. Critical Evaluation & Manual Corrections
- **Peer dependency conflict (`ERESOLVE`):** raw `npm install` failed due to `@vitest/ui` vs. `vitest` version mismatch; manually resolved with `--legacy-peer-deps` before `npm run build`.
- **Build artifacts vs. raw source:** avoided copying uncompiled `.tsx`/`.ts` source files or leftover template modules into `src/`; copied only `dist/index.html` and `dist/assets/` for static hosting in `/htdocs`.
- **Git hygiene & privacy:** removed tracked `.DS_Store` files, added `.DS_Store` to `.gitignore`, and verified that no sensitive personal data or credentials were included in docs or screenshots.

## 3. Verification Status
- All six exchange logs are linked to concrete repository artifacts, live deployment checks on `https://24b031140.page.gd`, and documented test results.
