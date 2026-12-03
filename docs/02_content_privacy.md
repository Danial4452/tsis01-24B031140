# Content, Localization & Privacy — TSIS #01

## 1. Trilingual Content Matrix (KK / RU / EN)
- **Hero & About:** full name (Danial Kozhakhmet / Даниал Кожахмет), status as a Computer Science (ВТиПО) student at KBTU in Almaty, and short summary of interests in TypeScript, web/campus tools, and Unity development.
- **Education:** KBTU Bachelor's program in Computing Technology & Software (ВТиПО) and secondary education background in mathematics and informatics.
- **Coursework, Activities, Projects & Plans:** overview of university coursework, practical software/game projects, campus/extracurricular activities, and plans for internships and team projects.
- **Contact:** public academic/developer contact points without private or sensitive details.
- **Languages:** all main interface elements and sections support switching across Kazakh (`kk`), Russian (`ru`), and English (`en`) on `https://24b031140.page.gd`.

## 2. Privacy & Sensitive Data Audit
- **Sensitive personal data check:** the website and repository intentionally exclude sensitive personal data such as government IDs, passwords, home addresses, private phone numbers, financial details, or confidential third-party information.
- **Client-side / static behavior:** the site is delivered as static files (`index.html`, CSS, JS) from `htdocs` on InfinityFree without server-side user databases or login forms.

## 3. Content & Privacy Risk Assessment
- **Risk 1 — Accidental exposure of personal/account details:** keep screenshots and docs free of hosting passwords, account secrets, or private contact info; review diffs before each commit.
- **Risk 2 — Translation or layout drift across KK/RU/EN:** verify text length and line wrapping in all three languages, especially at `375px` mobile width.
- **Risk 3 — Free hosting / HTTPS availability:** monitor subdomain reachability and HTTPS loading on `https://24b031140.page.gd` and keep a clean static build in `src/`.