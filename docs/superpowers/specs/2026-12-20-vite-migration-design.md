# Migrate video-share from CRA to Vite — Design

**Intent:** Replace `react-scripts` with Vite for faster dev/build, since CRA is unmaintained. No behavior/feature changes.

**Goals:** App runs identically under `npm run dev`/`npm run build`/`npm run deploy`; GitHub Pages deploy keeps working at the same URL (`https://earthddx.github.io/video-share`).

**Non-goals:** No JSX→TSX/`.jsx` conversion, no test runner setup (none exist today — `react-scripts test` has no `*.test.js` files to run), no dependency upgrades beyond what's required to drop `react-scripts`.

**Anti-goals:** Don't let this turn into a repo-wide file rename or a dependency-version bump spree.

**Constraints:**
- Project is deployed to GitHub Pages under a subpath (`/video-share/`), not domain root.
- One client-side env var in use today: `process.env.REACT_APP_GRAPHQL_ENDPOINT` (`src/graphql/client.js`). No `.env` file is committed (gitignored).
- No test files exist despite `@testing-library/*` deps being present.

**Approaches considered:**
- **A — keep `.js` extensions, configure esbuild to parse JSX in `.js`.** Zero file renames; diff stays scoped to build tooling. *Chosen.*
- **B — rename all JSX-containing `.js` files to `.jsx`.** Matches Vite convention but touches ~20 files and their imports for no functional gain. Rejected — out of proportion to the task.

**Decided how-it's-built details:**
- `vite.config.js`: `@vitejs/plugin-react`, `base: '/video-share/'`, esbuild JSX loader applied to `src/**/*.js` (both at the transform level and in `optimizeDeps.esbuildOptions.loader`, which is the standard two-part fix for JSX-in-`.js` with Vite).
- `index.html` moves from `public/` to the project root. CRA's `%PUBLIC_URL%` placeholders become Vite's `%BASE_URL%` placeholder (Vite's direct analog) for public-asset references (favicon, manifest, apple-touch-icon); the module entry script stays `/src/index.js` since Vite rewrites that automatically for the configured base.
- `src/graphql/client.js`: `process.env.REACT_APP_GRAPHQL_ENDPOINT` → `import.meta.env.VITE_GRAPHQL_ENDPOINT`.
- `package.json`: scripts become `vite`/`vite build`/`vite preview`; `deploy` → `gh-pages -d dist` (Vite's default output dir, vs. CRA's `build`); drop `eslintConfig`, `test`/`eject` scripts, `@testing-library/*` deps, and `browserslist` (unused without `react-scripts`/babel).
- Local-only reminder (not a repo change): rename the local `.env` var from `REACT_APP_GRAPHQL_ENDPOINT` to `VITE_GRAPHQL_ENDPOINT`.

**Left to the builder:** exact esbuild include-regex syntax; confirming `public/manifest.json`'s relative icon paths still resolve correctly once `manifest.json` itself is served from the `/video-share/` subpath (they should, since they're relative to the manifest's own URL).
