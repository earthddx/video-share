# Migrate video-share from CRA to Vite Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace `react-scripts` (CRA) with Vite as the build tool, with no behavior changes, keeping the GitHub Pages deploy working at `https://earthddx.github.io/video-share`.

**Architecture:** Two tasks. Task 1 gets `npm run dev` working end-to-end (Vite config, root `index.html`, env var rename). Task 2 finishes the `package.json` cleanup (scripts, deps, deploy path) and verifies `npm run build` + `npm run preview` produce a working production bundle.

**Tech Stack:** Vite, `@vitejs/plugin-react`, React 18, Apollo Client — all existing app code is unchanged except the one `process.env` reference.

**Spec:** `docs/superpowers/specs/2026-12-20-vite-migration-design.md`

## Global Constraints

- Deployed under a GitHub Pages subpath: `base: '/video-share/'`, not domain root.
- Keep `.js` extensions for JSX files — no renames to `.jsx` (Approach A from the spec).
- Only one env var exists today: `REACT_APP_GRAPHQL_ENDPOINT` → `VITE_GRAPHQL_ENDPOINT`.
- No test files exist; don't add a test runner as part of this migration.
- No dependency version bumps beyond what dropping `react-scripts` requires.

## Review Focus

- **Public asset paths under a non-root base** — favicon/manifest/apple-touch-icon links must resolve to `/video-share/...`, not `/...`, or they 404 on GitHub Pages. Covered by Task 1's manual verification of `%BASE_URL%` substitution in the built `dist/index.html`.
- **JSX parsing of plain `.js` files** — if the esbuild loader config is wrong, the dev server fails immediately on the first component import. Covered by Task 1's dev-server smoke check.
- **Vite dependency pre-bundling of `.js` JSX source** — without the `optimizeDeps.esbuildOptions.loader` half of the fix, `npm run build` can fail even if `npm run dev` works (dev and build use esbuild differently for first-pass optimization). Covered by Task 2's build verification.
- **Env var not renamed locally** — `import.meta.env.VITE_GRAPHQL_ENDPOINT` will be `undefined` if the developer's local `.env` still says `REACT_APP_GRAPHQL_ENDPOINT`, causing a silent GraphQL connection failure with no build-time error. Covered by Task 1's step calling this out explicitly as a manual action.
- **Deploy script pointing at the wrong output dir** — `gh-pages -d build` would silently publish a stale/missing directory since Vite outputs to `dist/`, not `build/`. Covered by Task 2's deploy script update + build verification.

---

### Task 1: Vite config, root HTML entry, env var rename

**Files:**
- Create: `vite.config.js`
- Create: `index.html` (project root)
- Delete: `public/index.html`
- Modify: `src/graphql/client.js:6`

**Interfaces:**
- Produces: a working `vite` dev server reachable via `npm run dev` (script added in Task 2, but can be run via `npx vite` for this task's verification), serving the app at `/video-share/`.

- [ ] **Step 1: Install Vite tooling**

Run: `npm install -D vite @vitejs/plugin-react`

- [ ] **Step 2: Create `vite.config.js`**

```js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  base: "/video-share/",
  plugins: [react()],
  esbuild: {
    loader: "jsx",
    include: /src\/.*\.js$/,
  },
  optimizeDeps: {
    esbuildOptions: {
      loader: {
        ".js": "jsx",
      },
    },
  },
});
```

- [ ] **Step 3: Create root `index.html`**

Move `public/index.html` content to a new `index.html` at the project root. Replace `%PUBLIC_URL%/` with `%BASE_URL%` for the favicon, apple-touch-icon, and manifest links (Vite's analog to CRA's placeholder — resolves to `/video-share/` at build and dev time). Add the module entry script. Strip the CRA boilerplate comments.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <link rel="icon" href="%BASE_URL%favicon.svg" type="image/svg+xml" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta name="theme-color" content="#000000" />
    <meta name="description" content="Web site created using create-react-app" />
    <link rel="apple-touch-icon" href="%BASE_URL%logo192.png" />
    <link rel="manifest" href="%BASE_URL%manifest.json" />
    <link href="https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;500;700&display=swap" rel="stylesheet">
    <title>Video Share</title>
  </head>
  <body>
    <noscript>You need to enable JavaScript to run this app.</noscript>
    <div id="root"></div>
    <script type="module" src="/src/index.js"></script>
  </body>
</html>
```

- [ ] **Step 4: Delete `public/index.html`**

Vite serves everything else remaining in `public/` (favicon.ico, logo192.png, logo512.png, manifest.json, robots.txt) as static assets automatically — only `index.html` needed to move.

- [ ] **Step 5: Update the env var in `src/graphql/client.js`**

Change line 6 from:
```js
const GRAPHQL_ENDPOINT = process.env.REACT_APP_GRAPHQL_ENDPOINT;
```
to:
```js
const GRAPHQL_ENDPOINT = import.meta.env.VITE_GRAPHQL_ENDPOINT;
```

If you have a local `.env` file, rename the variable in it from `REACT_APP_GRAPHQL_ENDPOINT` to `VITE_GRAPHQL_ENDPOINT` now — Vite only exposes client-side vars prefixed `VITE_`, and there's no build-time error if this is missed, only a runtime connection failure.

- [ ] **Step 6: Smoke-test the dev server**

Run: `npx vite`
Expected: Vite prints a local URL (e.g. `http://localhost:5173/video-share/`) with no esbuild/JSX parse errors in the terminal. Open it in a browser and confirm the app renders (video list / header visible, no blank page, no console errors about failed module loads).

- [ ] **Step 7: Commit**

```bash
git add vite.config.js index.html src/graphql/client.js
git rm public/index.html
git commit -m "feat: add Vite config and root HTML entry"
```

---

### Task 2: package.json cleanup, build/deploy verification

**Files:**
- Modify: `package.json`

**Interfaces:**
- Consumes: Task 1's `vite.config.js` and `index.html`.
- Produces: `npm run dev`, `npm run build`, `npm run preview`, `npm run deploy` scripts backed by Vite; `dist/` as the build output directory.

- [ ] **Step 1: Update `scripts` in `package.json`**

```json
"scripts": {
  "dev": "vite",
  "build": "vite build",
  "preview": "vite preview",
  "predeploy": "npm run build",
  "deploy": "gh-pages -d dist"
}
```

Remove the `start`, `test`, and `eject` entries (CRA-specific; no tests exist to port).

- [ ] **Step 2: Remove CRA-only `package.json` fields and dependencies**

Remove the `eslintConfig` and `browserslist` top-level fields (tied to `react-scripts`'/babel's build pipeline, unused by Vite).

Remove from `dependencies`: `react-scripts`, `@testing-library/jest-dom`, `@testing-library/react`, `@testing-library/user-event`.

Run: `npm uninstall react-scripts @testing-library/jest-dom @testing-library/react @testing-library/user-event`

- [ ] **Step 3: Verify the production build**

Run: `npm run build`
Expected: exits 0, creates `dist/` with `index.html` and hashed asset files, no esbuild/JSX errors.

- [ ] **Step 4: Verify `%BASE_URL%` resolved correctly in the build output**

Run: `grep video-share dist/index.html` (or open the file)
Expected: the favicon/manifest/apple-touch-icon `href` values are prefixed `/video-share/...`, not left as `%BASE_URL%` or bare `/...`.

- [ ] **Step 5: Verify the preview server**

Run: `npm run preview`
Expected: prints a local URL ending in `/video-share/`; opening it in a browser loads the app with no 404s for favicon/manifest/JS assets (check the browser Network tab) and the queue/video list renders using data from `VITE_GRAPHQL_ENDPOINT`.

- [ ] **Step 6: Commit**

```bash
git add package.json package-lock.json
git commit -m "chore: finish CRA-to-Vite migration — scripts, deps, deploy path"
```
