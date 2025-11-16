# Repository Guidelines

## Project Structure & Module Organization
- `src/main.js` bootstraps the Vue 3 SPA via Vite; register shared plugins or global styles here.
- `src/App.vue` holds the root layout; child features live in `src/components/` and reusable assets under `src/assets/`.
- Static files (favicons, manifest) belong in `public/` and are copied verbatim at build time.
- Configuration lives at the repo root (`vite.config.js`, `jsconfig.json`, `package.json`); keep feature-specific config close to the module that needs it.

## Build, Test, and Development Commands
- `npm install` syncs dependencies; rerun after lockfile or Node engine changes.
- `npm run dev` starts Vite with hot-module replacement on http://localhost:5173 for rapid iteration.
- `npm run build` emits a production bundle in `dist/`; inspect output before deploying.
- `npm run preview` serves the built bundle locally to validate prod behavior.

## Coding Style & Naming Conventions
- Prefer Vue `<script setup>` SFCs with 2-space indentation and kebab-case file names (e.g., `tool-list.vue`).
- Name composables `useFeature.js` in a future `src/composables/` folder; keep pure helpers in `src/lib/`.
- Co-locate component-specific styles using `<style scoped>`; share tokens via `src/assets/base.css`.
- Run `npm run build` before pushing to catch syntax issues—no formatter is enforced yet, so follow Vue Style Guide defaults.

## Testing Guidelines
- No automated harness is configured; add Vitest when introducing logic-heavy modules.
- Once Vitest is added, keep tests in `src/__tests__/` mirroring component paths and name specs `ComponentName.spec.js`.
- Favor DOM-focused unit tests over snapshot-heavy suites; validate emitted events and props explicitly.

## Commit & Pull Request Guidelines
- History starts at this commit; adopt Conventional Commits (`feat: add filters panel`) to keep changelog automation simple.
- Reference related issues in bodies (`Refs #12`) and list key UI changes, screenshots, or API contracts.
- For PRs, describe both user-facing behavior and dev impacts (migration steps, env vars). Include local verification steps so reviewers can reproduce results quickly.
