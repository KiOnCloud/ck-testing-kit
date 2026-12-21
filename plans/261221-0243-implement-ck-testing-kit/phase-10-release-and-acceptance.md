---
phase: 10
title: "Phase 10: Release and acceptance"
status: todo
priority: P1
effort: "2d"
dependencies: [9]
---

# Phase 10: Release and acceptance

## Overview

Run the whole flow on a real ticket, fix what it uncovers, then cut `v0.1.0`: git tag, GitHub Release with source archives, and the npm package.

## Context

- [docs/design.md](../../docs/design.md), sections 1 (acceptance criteria) and 10 (releases)
- [plan.md](./plan.md), success criteria

## Requirements

- [ ] The acceptance run uses a real Backlog ticket and a real test environment chosen by the user, on Claude Code first. Codex and Antigravity then run the guard checks plus `analyze`, `testcase` and one `run`, as verified in Phase 9. <!-- Red Team: finding 13 -->
- [ ] A plugin-only install is checked separately: no npm CLI on the machine, plugin installed through Claude Code, `initial` run once, then one skill end to end. <!-- Red Team: finding 6 -->
- [ ] The styled report views are judged by their readers: one PM or BA and one tester say whether the view gave them what they needed and what was missing. <!-- Updated: Validation Session 2 - report output styles -->
- [ ] Measurements recorded in `docs/acceptance-0.1.0.md`: token use of the first run and of a clean replay; lint warnings raised and how many were false; guard denials and whether each was correct.
- [ ] The release is one version number across `package.json`, `.claude-plugin/plugin.json`, the target manifests and the git tag.
- [ ] The release workflow runs from a tag: tests on three operating systems, `check:dist`, version sync check, then it builds the release tarball and a `SHA256SUMS` file, attaches both to the GitHub Release with a build provenance attestation, and publishes to npm with provenance through trusted publishing (OIDC), so no long-lived npm token is stored. GitHub adds the source `.zip` and `.tar.gz` of the tag by itself. <!-- Red Team: finding 5 -->
- [ ] The README no longer says "design phase"; every command it shows has been run as written.
- [ ] The acceptance document contains no ticket content, credentials, customer names or internal URLs.

## Files to Create / Modify

- Create: `docs/acceptance-0.1.0.md`
- Create: `.github/workflows/release.yml`
- Create: `CHANGELOG.md`
- Create: `scripts/release-check.mjs` (version sync, clean tree, dist up to date, changelog entry present)
- Modify: `README.md`, `docs/design.md` ("Unverified" items replaced by measured results), `package.json` (`files` whitelist, `publishConfig`)

## Implementation Steps

1. With the user: pick the ticket and environment; run `init`, `project init` (with the environment), `term --init`, add the project's locked terms, `auth login`; run `doctor` and add the printed second-layer rules if the user wants them.
2. Run `analyze`, then render two styled views of the same report (`--style pm` and `--style tester`) and have a person in each role read theirs; run `testcase` (import the team's real checksheet as the template), approve cases, first `run`.
3. Make or wait for a small code change on the environment, then re-run. Record which cases replayed, which were re-recorded, and the token use.
4. Induce one guard test per agent (commit, edit, allowed fetch) and one lint test (`yotei`).
5. Fix defects found. A defect that changes a decision in the design goes back to the user before it is fixed.
6. Write `docs/acceptance-0.1.0.md` with the measurements and the known limitations.
7. Write `release-check.mjs` and `release.yml`. The user sets up npm trusted publishing for the repository once; the workflow needs `id-token: write` and stores no npm token.
7a. Build a release candidate tarball locally and run `install.sh --from <tarball> claude` in a clean container; run `doctor`.
8. Set `files` in `package.json` so the package holds `bin/`, `dist/`, `skills/`, `agents/`, `hooks/`, `targets/`, `templates/`, `.claude-plugin/`, `install.sh`, `LICENSE`, `NOTICE`, `README.md` and nothing else; verify with `npm pack --dry-run`.
9. Update the README and design, write the changelog entry.
10. With the user's go-ahead: tag `v0.1.0`, push the tag, watch the workflow, then install from npm on a clean machine or container and run `doctor`.

## Todo

- [ ] Acceptance run on a real ticket (Claude Code)
- [ ] Guard, analyze, testcase and run check on Codex and Antigravity
- [ ] Plugin-only install check
- [ ] `install.sh` run against a release candidate
- [ ] Measurements written up
- [ ] Defects fixed
- [ ] Release check script and workflow
- [ ] Package contents verified with `npm pack --dry-run`
- [ ] README, design and changelog updated
- [ ] `v0.1.0` tagged, published and verified from a clean install

## Success Criteria

- Every success criterion in [plan.md](./plan.md) is met and the evidence is in `docs/acceptance-0.1.0.md`.
- `npm install -g ck-test-kit && ck-test-kit init --target claude-plugin && ck-test-kit doctor` is green on a machine that never had the kit.
- The GitHub Release page for `v0.1.0` shows the notes, the release tarball, `SHA256SUMS` and both source archives; `install.sh claude` on a clean machine verifies the checksum and installs.
- The plugin-only check passes without the npm CLI on the machine.
- `npm pack --dry-run` lists no test fixture, plan file or local config.

## Risk Assessment

- **The acceptance ticket exposes a design gap** (for example data that neither the agent nor a tester can prepare). Signal: a step of the flow cannot complete. Response: stop, describe the gap to the user with options; do not paper over it to reach the tag.
- **npm name taken before publish.** `ck-test-kit` was free on 2026-12-21. Signal: publish fails with a name conflict. Response: ask the user for the alternative name; the CLI command name can stay.
- **A release with a wrong version field** would strand plugin users on old code. Response: `release-check.mjs` blocks the workflow on any mismatch.
- **Publishing is irreversible in practice** (npm unpublish is limited). Response: the tag is cut only on the user's explicit go-ahead, after the clean-install check of a release candidate built with `npm pack`.

## Next Steps

During the acceptance run, note every step where a tester needed help with the terminal or the agent; these notes are the input for the tester console planned after `0.1` ([docs/design.md](../../docs/design.md), section 13).

After `v0.1.0`: decide with the user whether Windows needs its own install script, whether the Antigravity IDE is supported, and what `1.0.0` requires beyond this acceptance run.
