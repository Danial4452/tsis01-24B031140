# AI Exchange 04 — Local Production Build & Dependency Conflict Resolution

- **Tool / Model:** AI coding assistant (CLI troubleshooting)
- **Context:** Building the exported Bolt.new project (`project 2`) into a static bundle (`dist/`) for `src/` and InfinityFree `htdocs`.
- **Prompt Summary:** Diagnosed `npm install` `ERESOLVE` peer dependency conflict between `@vitest/ui@5.1.1` and `vitest@1.6.0` and generated the production build.
- **Outcome & Verification:** Resolved via `npm install --legacy-peer-deps && npm run build`, copied `dist/index.html` and `dist/assets/` into `src/`, and committed the build to Git.
