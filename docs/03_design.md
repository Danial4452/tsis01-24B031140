# System Architecture & UI Design — TSIS #01

## 1. Architecture Overview
- The website is a client-side static single-page application built with **React, TypeScript, Vite, and Tailwind CSS** via Bolt.new and deployed to `htdocs` on InfinityFree (`https://24b031140.page.gd`).
- All localization dictionaries (`kk`, `ru`, `en`) are bundled into the static JavaScript output (`src/assets/`), allowing instant language switching without backend API calls or database queries.
- Source diagrams are maintained in `docs/diagrams/architecture.mmd` and `docs/diagrams/user_flow.mmd`.

## 2. Layout & Responsive Wireframe Structure
- **Header (`<header>`):** brand name (`Danial Kozhakhmet`) on the left, section anchors (`About`, `Education`, `Coursework`, `Activities`, `Projects`, `Plans`, `Contact`) in the center on desktop, and `KK | RU | EN` language switcher buttons on the right.
- **Mobile Adaptation (`375px`):** navigation links collapse into a hamburger toggle button to prevent horizontal overflow, and content cards stack in a single vertical column.
- **Main Sections:**
  1. **Hero / About:** name, KBTU Computer Science (ВТиПО) specialty in Almaty, summary, and developer workspace visual.
  2. **Education:** KBTU Bachelor's degree in Computing Technology & Software (ВТиПО) and secondary school background.
  3. **Coursework & Learning Portfolio:** university subjects and practical tracks.
  4. **Activities, Projects & Plans:** TypeScript/Unity work and internship goals.
  5. **Contact:** public academic/developer contact block.

## 3. Design Trade-offs & Decisions
- **Static SPA Bundle vs. Multi-Page HTML:** a single compiled `index.html` + `assets/` bundle simplifies deployment to InfinityFree `htdocs` and makes language switching instantaneous, at the cost of requiring a local `npm run build` step before uploading.
- **Client-Side i18n vs. Separate Subpaths (`/kk`, `/ru`, `/en`):** storing all three locales in client state keeps URLs clean and avoids duplicate HTML files, while keeping all sections synchronized across languages.