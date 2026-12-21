---
phase: 7
title: "Phase 7: Run: record and replay"
status: todo
priority: P1
effort: "4.5d"
dependencies: [6]
---

# Phase 7: Run: record and replay

## Overview

Build the `run` skill and the `test-runner` subagent: the first run is driven by the agent in a browser and recorded as Playwright specs; later runs replay the specs and bring the agent in only for failed steps. Web applications only. This phase also owns the Playwright runtime and the `initial` command that installs it.

## Context

- [docs/design.md](../../docs/design.md), section 5
- [Research: Claude plugin and tooling](./research/researcher-02-claude-plugin-tooling.md), section E

## Requirements

### Runtime

<!-- Red Team: findings 7 and 12 -->
- [ ] This phase owns the runtime. `src/run/runtime.ts` exposes `ensureRuntime()`; nothing else installs or locates Playwright.
- [ ] `ck-test-kit initial` installs the kit's dependencies and nothing else: `@playwright/test` and `@playwright/cli` at exact pinned versions into `<kit-home>/runtime/`, and Chromium into `<kit-home>/runtime/browsers` (`PLAYWRIGHT_BROWSERS_PATH` is set on every Playwright invocation). It is safe to run again and reports what it skipped. <!-- Updated: user request 2026-12-21 - dependency install command -->
- [ ] `ck-test-kit init` (Phase 8) runs the same step last; `doctor` reports when it is missing and names `ck-test-kit initial` as the fix. A user who installed only the plugin runs `initial` once; the `run` skill says so when the runtime is absent.
- [ ] Specs live in `<project>/<ticket>/specs/` and must load the test runner from the runtime, which is not an ancestor directory. How that is done is settled by the spike in step 1.
- [ ] `playwright-cli` and `playwright` are always called by absolute path inside the runtime.
- [ ] The runtime is a kit file, not data: `uninstall --all` removes it.

### Run

- [ ] Only cases with `status: approved` and `automation: auto` are run.
- [ ] **Login:** the user signs in themselves in a headed browser opened by `ck-test-kit auth login <env>`, where `<env>` is an environment of `project.json` (Phase 2). The session is saved with `storageState` under `<project>/auth/`. The agent never sees or types a password.
- [ ] **Data:** before a case runs, its `data_setup` is resolved (Phase 6). `mode: web`, `reuse: per-run` → the setup steps are recorded as a setup spec that runs before the case on every replay, with `{{unique}}` values generated per run. `reuse: once` → the setup runs on the first run only and its identifiers are stored as values. `mode: manual` → values come from `data-values.yaml`; a case with a missing value is reported `blocked: data`, and the run goes on with the others.
- [ ] **First run:** `test-runner` drives the browser one step at a time with `playwright-cli`; each step that passes contributes its generated code to `specs/<case-id>.spec.ts`. An expected result is recorded as an assertion.
- [ ] **Replay:** the specs run headless with the JSON reporter. Passed cases need no agent call.
- [ ] **Invalidation:** `state.json` stores, per case, a hash of the case's steps, expected result and data. `run plan` marks a case "re-record" when the hash differs from the one its spec was recorded for, and "first run" when it has no spec. <!-- Red Team: finding 14 -->
- [ ] **Failure triage:** for each failed step the agent gets a sanitized summary from `run triage-list`: case and step, error message, screenshot path, and the failing locator with a short DOM excerpt. It never gets the raw trace, the network log or the JSON report. It classifies the failure as `spec-broken` (UI changed: re-record that case from the failed step) or `bug` (record NG with evidence). It never edits a spec to make a real failure pass. <!-- Red Team: finding 8 -->
- [ ] **State:** `state.json` (owned by `src/run/state.ts`, the only writer) holds, per case: last result, run id, date, case hash, spec hash, evidence paths, and the build id when the environment defines a build id source. `runs/<run-id>/` holds the JSON report, screenshots and traces for the human user.
- [ ] `runs/` and `auth/` are created with mode 0700 and their files 0600. The last 10 runs per ticket are kept; older ones are deleted at the start of a run.
- [ ] Every run ends with a summary: counts of OK / NG / blocked / re-recorded / flaky, and the cases kept from an earlier run.

## Files to Create / Modify

- Create: `src/run/runtime.ts` (`ensureRuntime()`, version pins, browser path)
- Create: `src/run/playwright-config.ts` (generates the config used for a replay)
- Create: `src/run/auth.ts` (headed login, `storageState` save, expiry check)
- Create: `src/run/record.ts` (session control for `playwright-cli`, collect per-step code)
- Create: `src/run/spec-build.ts` (assemble steps and assertions into a spec file with the case id and step labels)
- Create: `src/run/data-setup.ts` (resolve `data_setup`, unique values, read values by key)
- Create: `src/run/replay.ts` (run specs, parse the JSON report, map results to cases)
- Create: `src/run/triage.ts` (sanitized failure summaries)
- Create: `src/run/state.ts` (read / write `state.json`, case hash, run ids, retention)
- Create: `src/run/evidence.ts` (screenshots and traces per case)
- Create: `src/cli/initial.ts`, `src/cli/auth.ts`
- Create: `src/cli/run.ts` (`run plan | record-step | finish-case | replay | triage-list | summary`)
- Create: `skills/run/SKILL.md`, `skills/run/triage.md`, `agents/test-runner.md`
- Modify: `src/cli/state.ts` (show run results from `state.json`)
- Create: `test/run-state.test.mjs`, `test/spec-build.test.mjs`, `test/replay-report.test.mjs`, `test/triage-sanitize.test.mjs`, `test/fixtures/demo-app/` (a static page set), `test/e2e-record-replay.test.mjs`

## Implementation Steps

1. **Module resolution spike (first, about two hours).** With `CK_TESTING_HOME` pointing at a temp directory outside the kit repo: install the runtime, put one spec under `<project>/<ticket>/specs/`, and make `playwright test` run it on macOS, Linux and Windows. Try in this order: a `node_modules` link in the ticket folder pointing at the runtime (a junction on Windows); a generated config in `runtime/` with `testDir` on the ticket folder plus an import path alias. Record what works in this file and build on it.
2. Implement `runtime.ts` and `initial`. Version pins live in one place; `initial` verifies the installed versions afterwards.
3. Implement `auth.ts`: open a headed browser at the environment's base URL, wait for the user to finish, save `storageState`; the path is never printed in full and the file is never copied.
4. Implement `record.ts` on `playwright-cli` (pre-1.0: pinned, command names may change).
5. Implement `spec-build.ts`: one `test()` per case, one `test.step()` per case step with the step text as its title, so a failure maps back to a step.
6. Implement `data-setup.ts`, `state.ts`, `replay.ts`. `run plan` prints which cases will be replayed, recorded for the first time, re-recorded, or are blocked on data.
7. Implement `triage.ts`. The test feeds it a report and trace containing a cookie and an `Authorization` header and asserts neither appears in the output.
8. Write `agents/test-runner.md`: drives one case; reports per step pass or fail with evidence paths; no edit tools outside the kit home.
9. Write `skills/run/SKILL.md`: check the runtime (else tell the user to run `initial`) → load locked terms → `report check --stale` → `run plan` → resolve data → first-time and re-record cases through `test-runner` → `replay` for recorded cases → triage failures per `triage.md` → `summary`.
10. Build the demo app fixture and the end-to-end test, run with the kit home in a temp directory outside the repo: record two cases, one with a `per-run` web setup; replay green twice; change one selector and one expected text in the fixture, replay, and check that the triage list holds exactly those two failures; edit one case's expected result and check that `run plan` marks it "re-record".
11. Measure and record the token use of a replay with no failures against the first run on the demo app.

## Todo

- [ ] Module resolution spike on three operating systems
- [ ] Runtime module and `initial` command
- [ ] User-driven login and saved session
- [ ] Step recording through `playwright-cli`
- [ ] Spec assembly with step mapping
- [ ] Data setup resolution (`web` per-run / once, `manual`)
- [ ] Replay, case-hash invalidation and `state.json`
- [ ] Sanitized triage summaries
- [ ] `test-runner` subagent, `run` skill and triage guide
- [ ] Demo app end-to-end test and token measurement

## Success Criteria

- The end-to-end test passes with the kit home outside the repo: record → two green replays (the per-run setup does not collide) → two induced failures correctly listed → an edited case marked "re-record".
- A replay with no failure completes with zero `test-runner` calls.
- A case with `data_setup.mode: manual` and a missing value is reported `blocked: data` while other cases run.
- No session file content, cookie or authorization header appears in a transcript, a triage summary, a report or a spec.
- `ck-test-kit initial` on a machine without the runtime installs it; a second run changes nothing; Chromium is under `<kit-home>/runtime/browsers`.
- No file is created inside a registered source repo during a run.

## Risk Assessment

- **Token saving is unverified.** Signal: step 11 shows a clean replay costs more than about 10% of the first run. Response: find what the agent is still reading and move it behind `run summary`; report the measured numbers to the user either way.
- **No resolution approach works on all three systems.** Signal: the spike fails on one OS. Response: keep specs under `runtime/specs/<project>/<ticket>/` instead and update the design's data layout; ask the user before changing the layout.
- **`playwright-cli` changes between 0.x releases.** Signal: `record-step` fails after an update. Response: the version is pinned; an upgrade is a deliberate change gated by the end-to-end test. If the tool is withdrawn, the fallback is the official Playwright MCP server, which also returns recorded actions as code.
- **Specs are flaky** (timing, animations, data-dependent text). Signal: a case fails then passes on an unchanged build. Response: `replay` retries a failed case once and marks it `flaky`; flaky cases are listed in the summary and never counted as OK silently.
- **Session expiry mid-run.** Signal: a navigation lands on the environment's login URL pattern. Response: `replay` stops and asks the user to run `auth login` again; cases not yet run are reported "not run", not NG.
- **Chromium download is slow or blocked.** Response: it happens only in `initial` / `init`, never inside a hook or the plugin's dependency install; `initial` reports progress and can be re-run.

## Security Considerations

Saved sessions and handed-back data values are credentials. They are secret paths the guard refuses to read (Phase 3), are opened only by the kit CLI and the Playwright runtime, and never leave the kit home. Traces contain cookies and headers; they stay in `runs/` for the human user and are never given to the agent.
