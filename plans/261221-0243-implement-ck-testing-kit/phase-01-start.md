---
phase: 1
title: "Phase 1: Project scaffold and toolchain"
status: todo
priority: P1
effort: "0.5d"
dependencies: []
---

# Phase 1: Project scaffold and toolchain

## Overview

Turn the docs-only repository into a buildable, testable Node.js project with CI, and bring the design document in line with the decisions made since it was written.

## Context

- [docs/design.md](../../docs/design.md)
- [Research: Claude plugin and tooling](./research/researcher-02-claude-plugin-tooling.md), sections A and G

## Requirements

- [ ] Node.js 22 or later is the only supported runtime (`engines.node >=22`); Node 20 is past end of life.
- [ ] One bundle `dist/ck.mjs` is built from `src/` and committed, so a plugin installed from git runs without a build.
- [ ] The package is licensed `PolyForm-Noncommercial-1.0.0` and exposes the CLI `ck-test-kit`.
- [ ] CI runs lint, tests and a "dist is up to date" check on macOS, Linux and Windows.

## Files to Create / Modify

- Create: `package.json`, `package-lock.json`, `tsconfig.json`, `build.mjs`, `eslint.config.mjs`, `.gitignore`
- Create: `src/cli/main.ts` (entry: prints usage and `version`), `bin/ck-test-kit` (no extension, `#!/usr/bin/env node`, loads `dist/ck.mjs`; the plugin puts `bin/` on the agent's PATH, so the file name is the command name) <!-- Red Team: finding 6 -->
- Create: `dist/ck.mjs` (build output, committed)
- Create: `test/cli-version.test.mjs`
- Create: `.github/workflows/ci.yml`
- Create: `.githooks/pre-commit` (rebuild `dist/` from staged sources, run tests)
- Modify: `docs/design.md`, `README.md`

## Implementation Steps

1. Create `package.json`: name `ck-test-kit`, `type: module`, `bin: {"ck-test-kit": "bin/ck-test-kit"}`, `license: PolyForm-Noncommercial-1.0.0`, `engines.node >=22`, scripts `build`, `test`, `lint`, `check:dist`.
2. Add dev dependencies: `typescript`, `esbuild`, `eslint`. Use the built-in `node --test` runner; add no test framework.
3. Write `build.mjs`: bundle `src/cli/main.ts` to `dist/ck.mjs` (platform node, format esm, `playwright` marked external).
4. Write `src/cli/main.ts` with a subcommand table and the `version` command reading the version from `package.json` at build time.
5. Write `.githooks/pre-commit`: when `src/` or `build.mjs` is staged, rebuild `dist/` and add it; run `npm test`; fail the commit on error.
6. Write `ci.yml`: matrix macOS / Ubuntu / Windows on Node 22; steps `npm ci`, `npm run lint`, `npm test`, `npm run check:dist` (rebuild and fail on a git diff in `dist/`).
7. Update `docs/design.md`: kit home is `~/.ck-testing` (`CK_TESTING_HOME`), web only, output language per project, per-case data setup, hooks confirmed on Codex and Antigravity with their caveats, Node 22, npm package name `ck-test-kit`, the `initial` command, report output styles with the `style` command and the `--style` flag, and the fifth skill `style`. Keep section 13 (tester console, deferred) as it is. Move settled items out of "Open decisions" and "Unverified".
8. Update `README.md`: Node 22 requirement.

## Todo

- [ ] package.json, tsconfig, build script, lint config
- [ ] CLI entry with `version`
- [ ] Committed `dist/ck.mjs` and `check:dist`
- [ ] pre-commit hook and CI workflow
- [ ] design.md and README synced with decisions

## Success Criteria

- `npm ci && npm run build && npm test && npm run lint` exit 0 on a clean clone.
- `node bin/ck-test-kit version` prints the version from `package.json`.
- `npm run check:dist` fails when `src/` changes without a rebuild.
- CI is green on the three operating systems.

## Risk Assessment

- **`dist/` drifts from `src/`.** Signal: `check:dist` fails in CI. Response: the pre-commit hook rebuilds; CI blocks the merge.
- **A bundled dependency cannot be bundled** (native module). Signal: esbuild error or a runtime `require` failure. Response: mark it external and install it into the kit home runtime like Playwright (Phase 2).
