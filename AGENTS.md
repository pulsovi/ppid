# AGENTS.md

## Cursor Cloud specific instructions

`ppid` is a small Node.js CLI utility (no server, database, ports, or env vars). It prints a process and its chain of parent processes for a given PID.

- Package manager is **Yarn** (`yarn.lock` present). Dependencies are refreshed automatically by the startup update script (`yarn install --frozen-lockfile`).
- Note: the `eslint-config-pulsovi` devDependency installs from a GitHub git URL, so `yarn install` needs network/git access to GitHub.
- There are no `scripts` in `package.json`. Run things directly:
  - Run the CLI: `node bin/ppid.js <pid>` (e.g. `node bin/ppid.js 1`).
  - Lint: `node_modules/.bin/eslint index.js bin/ppid.js` (ESLint is a transitive dependency; config is `eslintConfig` in `package.json`).
  - There is no test suite and no build step (it is a plain CLI).
