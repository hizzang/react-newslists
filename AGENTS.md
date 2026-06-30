# AGENTS.md

## Cursor Cloud specific instructions

This is a single Create React App frontend (`react-newslists`) — a Korean news reader that
fetches top headlines from the external `newsapi.org` API and renders them by category.
There is no backend or database. All scripts live in `package.json` (`start`/`build`/`test`).

### Node version (important)
- `react-scripts@3.4.1` / React 16 is an old stack and is unreliable on the VM's default Node
  (Node 22). Use **Node 16** (installed via nvm: `nvm use 16`). The update script keeps it installed.
- The VM has `/exec-daemon/node` (Node 22) ahead of nvm on `PATH`, so `nvm use 16` alone is not
  always enough. Prepend nvm's bin explicitly before running any node/npm command:
  `export PATH="$HOME/.nvm/versions/node/v16.20.2/bin:$PATH"`.
- The global `yarn` is bound to Node 22 and is not visible under Node 16. Use **npm** (a
  `package-lock.json` is committed), e.g. `npm install`, `npm start`, `npm run build`.

### Running
- Dev server: `BROWSER=none PORT=3000 npm start` → http://localhost:3000 (hot reload).
- Build: `npm run build` (succeeds with only ESLint warnings).
- Lint: there is no standalone lint script; ESLint runs as part of `start`/`build`.

### Known caveats (pre-existing, not environment issues)
- `npm run build` / `npm test` with `CI=true` treat the existing ESLint warnings as errors and
  fail. Run them **without** `CI=true` for a realistic dev build; lint warnings are pre-existing.
- The only test, `src/App.test.js`, is the stale CRA boilerplate ("renders learn react link") and
  fails because `App.js` no longer matches the template (uses `<Route>` without a `<Router>`).
  This is a pre-existing code/test mismatch, not an environment problem.
- The app hard-codes `country=kr` against `newsapi.org`, which currently returns 0 articles
  (NewsAPI no longer serves KR top-headlines on the free key). The app still loads/compiles fine;
  the empty list is an upstream data limitation. Other queries (e.g. `country=us`) do return data.
