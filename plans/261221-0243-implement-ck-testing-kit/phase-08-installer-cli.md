---
phase: 8
title: "Phase 8: Installer CLI"
status: todo
priority: P2
effort: "3d"
dependencies: [7]
---

# Phase 8: Installer CLI

## Overview

Build the user-facing commands `init`, `update`, `doctor`, `uninstall` and `version`, the install manifest, and the two Claude Code targets: `claude-plugin` and the script target `claude`. The install script wraps the same code. This phase follows Phase 7 because `init` and `doctor` use its runtime, sessions and environments. <!-- Red Team: finding 7 -->

## Context

- [docs/design.md](../../docs/design.md), section 10
- [Research: Claude plugin and tooling](./research/researcher-02-claude-plugin-tooling.md), sections A, C and D
- [Phase 7](./phase-07-run-record-and-replay.md) (`ensureRuntime()`, `initial`)

## Requirements

### Commands

- [ ] `init --target claude-plugin` and `init --target script all|claude|codex|antigravity` (the last two land in Phase 9; until then they report "not available yet").
- [ ] `init` ends by installing the kit's dependencies: the same step as `ck-test-kit initial` (Phase 7). `--skip-deps` leaves it out; `doctor` then reports it. <!-- Updated: user request 2026-12-21 - dependency install step -->
- [ ] `update`, `doctor` and `uninstall` work only from the manifest; they never guess paths.
- [ ] `uninstall --all | --target <t>` removes exactly what the manifest lists and keeps the data folder (projects, reports, cases, glossary, templates, styles). `--all` also removes `bin/` and `runtime/`, which are kit files. It says what it kept.
- [ ] `update` reads the install method of each target from the manifest. It shows the installed and the new version and asks for confirmation before replacing hook code. For an npm install it updates the package; for an `install.sh` install it downloads the new release; then it re-applies each target and moves the plugin pin. <!-- Red Team: finding 5 -->
- [ ] `version` prints the CLI version and the version of each installed target.

### One stable bundle

<!-- Red Team: finding 3 -->
- [ ] `init` copies the bundle to `<kit-home>/bin/<version>/ck.mjs` and records it in the manifest. Every script-target hook, every skill preface and `install.sh` point at that copy, never at the npm folder, an npx cache or a download directory.
- [ ] Hook commands written by the installer use the absolute path of the Node binary that ran `init` (`process.execPath`) and pass `--home <abs>`, so they work in a process started without the user's shell environment. <!-- Red Team: finding 4 -->
- [ ] The manifest is written at the resolved kit home (Phase 2 resolution order), as `install.json`: per target the version, install method, install time, and every file, config entry and external record it created.

### Targets

- [ ] `claude-plugin`: runs `claude plugin marketplace add KiOnCloud/ck-testing-kit#v<version>` (pinned to the release tag) and `claude plugin install ck-testing-kit@ck-testing-kit`. The manifest records the marketplace and plugin names; `uninstall` runs `claude plugin uninstall` and `claude plugin marketplace remove`. The repo carries `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` with `source: "./"`. <!-- Red Team: finding 5 -->
- [ ] `claude` (script): copies skills to `~/.claude/skills/ck-<name>/` (built with the stable bundle path, Phase 4 `skill-build.ts`), agents to `~/.claude/agents/`, and merges hook entries into `~/.claude/settings.json`, each with `"onFailure": "block"`. <!-- Red Team: finding 3 -->
- [ ] The kit's entries in `settings.json` are recognised by their command path under `<kit-home>/bin/`; no custom key is added to a hook entry. `uninstall` removes those entries only. A backup is taken before the first change and kept for manual recovery; it is never restored automatically, because the user or Claude Code may have changed the file since. <!-- Red Team: finding 3 -->
- [ ] Installing `claude` while `claude-plugin` is installed (or the reverse) is refused, naming the installed target and the `uninstall` command, because hooks and skills would load twice.
- [ ] Each target declares how its skills are invoked (`/ck-analyze`, `/ck-testing-kit:analyze`, …). "Next step" messages of the CLI read that name from the manifest. <!-- Red Team: finding 6 -->

### Doctor

- [ ] Each check returns a status, a detail and a fix line; exit code 1 when any check fails; `--json` for agents. Checks:
  - Node version; the bundle recorded in the manifest exists and matches its version.
  - Each target's files and config entries against the manifest.
  - **Hooks as registered:** each registered hook command line is run exactly as written, in a clean environment (no inherited variables), once with a sample that must be denied and once with one that must pass. The kit home the hook resolves must equal the CLI's. <!-- Red Team: findings 3, 4 -->
  - Plugin version against CLI version; a mismatch is a failure with the `update` command as the fix. <!-- Red Team: finding 5 -->
  - Claude Code version for `onFailure: block`.
  - `guard-repos.json` matches the registered projects.
  - Backlog MCP reachable.
  - Runtime present with pinned versions (fix: `ck-test-kit initial`); saved sessions present per environment.
  - Installed version against the latest release.

### Install script

- [ ] `install.sh <all|claude|codex|antigravity>`: checks Node 22+, downloads the release tarball and `SHA256SUMS` attached to the latest GitHub Release (Phase 10 builds both), verifies the checksum, extracts into `<kit-home>/bin/<version>/`, and runs `init --target script <agent>` from there. It needs no global npm install. `install.sh --from <tarball>` installs a local file, used to test a release candidate. <!-- Red Team: finding 5 -->

## Files to Create / Modify

- Create: `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`
- Create: `src/install/manifest.ts`, `src/install/targets.ts` (target registry), `src/install/bundle.ts` (copy to `bin/<version>/`), `src/install/claude-plugin.ts`, `src/install/claude-script.ts`
- Create: `src/install/settings-merge.ts` (add and remove the kit's hook entries in a JSON settings file, with backup and parse-after-write check)
- Create: `src/install/release.ts` (latest release lookup, tarball download, checksum verification)
- Create: `src/cli/init.ts`, `src/cli/update.ts`, `src/cli/doctor.ts`, `src/cli/uninstall.ts`
- Create: `src/doctor/checks.ts` (one function per check)
- Create: `install.sh`
- Modify: `src/agents/types.ts` (add the install descriptor and skill invocation name to the adapter interface), `src/agents/claude.ts`
- Modify: `package.json` (version sync check between `package.json` and `plugin.json`)
- Create: `test/manifest.test.mjs`, `test/settings-merge.test.mjs`, `test/install-claude-script.test.mjs` (against a temp home), `test/doctor-checks.test.mjs`, `test/bundle-survives.test.mjs`

## Implementation Steps

1. Write `plugin.json` (`name: ck-testing-kit`, `version`, `description`) and `marketplace.json` (marketplace `ck-testing-kit`, one plugin, `source: "./"`). Add a test that the two versions and `package.json` match.
2. Implement `manifest.ts`, `bundle.ts` and `settings-merge.ts`. A `settings.json` that fails to parse stops the install untouched; after a write the file is parsed again and the kit's entries counted.
3. Implement `claude-script.ts` against a temp `HOME`: copy, build skills with the stable path, merge, record.
4. Implement `claude-plugin.ts`: shell out to `claude plugin …` with the pinned ref, record the result; a missing `claude` binary is a clear error.
5. Implement the double-install refusal and the final dependency step in `init`.
6. Implement `uninstall`.
7. Implement `doctor` check by check, including the clean-environment hook run.
8. Implement `release.ts` and `update`.
9. Write `install.sh` (POSIX sh). Windows users use the npm CLI; this is stated in the README.
10. `test/bundle-survives.test.mjs`: install from a temp package folder, delete that folder, and assert the registered hook command still denies and allows correctly.
11. Update `README.md` and `docs/design.md`: the `initial` command, the dependency step of `init`, and the install locations.

## Todo

- [ ] Plugin and marketplace manifests with version sync test
- [ ] Install manifest, stable bundle copy and settings merge
- [ ] `claude` script target
- [ ] `claude-plugin` target with pinned marketplace ref
- [ ] Double-install refusal and dependency step in `init`
- [ ] `uninstall`
- [ ] `doctor` checks, hooks run as registered
- [ ] `update` and release lookup
- [ ] `install.sh` with checksum verification
- [ ] Bundle-survives test

## Success Criteria

- In a temp home: `init --target script claude` then `uninstall --target claude` leaves no kit entry in `settings.json` and every non-kit key and entry unchanged, including one added between install and uninstall; a data folder created in between is intact.
- After the package folder used for the install is deleted, hooks still work.
- On a real machine: after `init --target claude-plugin`, a new Claude Code session lists the five skills (`analyze`, `testcase`, `run`, `term`, `style`), the guard blocks a commit in a registered repo, and the runtime is installed.
- `init --target script claude` with the plugin installed exits non-zero with the refusal message.
- `doctor` on a healthy install prints all checks green; removing the runtime turns one check red with `ck-test-kit initial` as the fix; a hook whose bundle path was moved turns the hook check red.
- With `CK_TESTING_HOME` set at install time and unset when the hook runs, the hook still resolves the same kit home.
- `version` output matches `plugin.json`, `package.json` and the manifest.

## Risk Assessment

- **Corrupting the user's `settings.json`.** Signal: the merge test or a real install produces invalid JSON or drops a foreign key. Response: backup before the first write, parse-after-write verification, and on failure the installer stops and prints the backup path for the user to restore.
- **Plugin updates not reaching users.** Claude Code detects updates by the `version` field and third-party marketplaces do not auto-update. Signal: `doctor` sees a plugin version different from the CLI's. Response: the release checklist (Phase 10) bumps all version fields together; `update` moves the pinned ref and runs the plugin update.
- **A broken hook blocks every tool call** (`onFailure: block`). Signal: the user reports all commands denied. Response: the stable bundle path removes the common cause; `ck-test-kit guard --disable` (Phase 3) is the documented way out and is printed in every denial.
- **Plugin dependency install is limited** (no lifecycle scripts, 60 s). Response: the bundle has no runtime dependencies to install; the runtime comes through `initial` / `init`.
- **The Node binary recorded in a hook is removed** (a version manager uninstalls it). Signal: `doctor` hook check fails. Response: `doctor --fix` rewrites the hook commands with the current Node path.
