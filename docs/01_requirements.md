# Requirements & Backlog — TSIS #01

## 1. Target Audience & Goals
- **Target audience:** course instructors and graders (KBTU), potential employers/internship recruiters, and peers/teammates.
- **Goals:** present a personal developer profile for Danial Kozhakhmet (KBTU Computer Science / ВТиПО student in Almaty) with education, coursework, projects, activities, plans, and contact info in Kazakh (`kk`), Russian (`ru`), and English (`en`).

## 2. Scope & Out-of-Scope
- **In scope:** responsive static personal website built with Bolt.new (React/TypeScript/Vite), localized into KK, RU, and EN, and hosted over HTTPS on InfinityFree (`https://24b031140.page.gd`).
- **Out of scope:** server-side databases, user accounts/authentication, paid e-commerce features, or storing sensitive personal data.

## 3. Constraints & Risks
- **Constraints:** free hosting limits and static asset delivery on InfinityFree (`htdocs`); strict deadline and academic requirements for TSIS #01.
- **Risks:** DNS propagation or SSL certificate delay on a new subdomain, layout issues at narrow mobile width (`375px`), and accidental inclusion of sensitive personal information.

## 4. Iterations & Checkpoint Changes
- **Iteration 1:** initial Bolt.new generation, core profile sections, and trilingual (`kk` / `ru` / `en`) UI switching.
- **Iteration 2:** production build (`npm run build`), deployment to `htdocs` on InfinityFree, mobile (`375px`) and language verification, and requirement/test alignment.