---
title: "Implement ck-testing-kit"
description: "Build the testing kit described in docs/design.md: five skills, guard and lint hooks, report output styles, an installer CLI and three agent targets."
status: pending
priority: P1
effort: 25d
branch: main
tags: [feature, infra, experimental]
blockedBy: []
blocks: []
created: 2026-12-21
---

# Implement ck-testing-kit

## Overview

Build the testing kit described in [docs/design.md](../../docs/design.md): five skills (`analyze`, `testcase`, `run`, `term`, `style`), report output styles per reader role, a blocking `repo-guard` hook, a `term-lint` hook, the `ck-test-kit` CLI, and installs for Claude Code (plugin and script), Codex and Antigravity. The repository holds only docs today, so every phase creates new files.

Research backing the plan: [Codex and Antigravity](./research/researcher-01-codex-antigravity.md), [Claude plugin and tooling](./research/researcher-02-claude-plugin-tooling.md).

## Goals

| # | Goal | Priority |
|---|------|----------|
| 1 | One real Backlog ticket runs `analyze` → `testcase` → first `run` → re-run | P1 |
| 2 | A re-run calls the agent only for failed steps | P1 |
| 3 | The source repo stays read-only on all three agents | P1 |
| 4 | Locked glossary terms survive in every generated text | P1 |
| 5 | `ck-test-kit init / initial / update / doctor / uninstall / version` work for every target | P2 |
| 6 | One report can be read in the style of a tester, BA, PM, BrSE or developer | P2 |

## Architecture decisions

- **Runtime:** Node.js 22 or later, TypeScript, ESM. One esbuild bundle `dist/ck.mjs`, committed, so a plugin install from git needs no build step. Playwright stays external; `ck-test-kit initial` installs it into the kit home, and `init` runs that step last.
- **One CLI:** `ck-test-kit` carries the installer commands and the internal subcommands the skills and hooks call. Skills pass `$ARGUMENTS` unchanged; the CLI accepts the design's flag syntax and does the parsing.
- **One stable bundle:** installs copy the bundle to `<kit-home>/bin/<version>/ck.mjs`. Hooks and skills point at that copy (or at the plugin root), with an absolute Node path, never at an npm or download folder.
- **Agent adapter:** one module per agent maps that agent's hook input and output to a shared `decide()` core, and describes where its files are installed. Three real agents share this boundary; nothing else is abstracted.
- **Kit home:** `~/.ck-testing`. Every process resolves it the same way: `--home`, then `CK_TESTING_HOME`, then a pointer file, then the default. Nothing is written into a registered source repo.
- **What the guard enforces:** source repos read-only, kit control files not editable by the agent, secret files not readable into the conversation, Backlog read-only. It fails closed, with a human-only disable command as the way out.
- **Report output styles:** `report.md` is the single source; a style is a Markdown file describing a reader role, and a styled view is rendered from the report without a second analysis. The style comes from `--style`, else the project setting, else the global setting, else `full`.
- **Second layer on Codex and Antigravity:** the kit prints each agent's native deny and allow rules and never writes them.

## Phases

| # | Phase | Status | Depends on | Effort |
|---|-------|--------|------------|--------|
| 1 | [Project scaffold and toolchain](./phase-01-start.md) | Pending | — | 0.5d |
| 2 | [Kit home and core CLI](./phase-02-kit-home-and-core-cli.md) | Pending | 1 | 1.5d |
| 3 | [Repo-guard hook](./phase-03-repo-guard-hook.md) | Pending | 2 | 2.5d |
| 4 | [Term glossary and lint](./phase-04-term-glossary-and-lint.md) | Pending | 2 | 2d |
| 5 | [Analyze skill and report styles](./phase-05-analyze-skill.md) | Pending | 3, 4 | 2.5d |
| 6 | [Testcase skill and templates](./phase-06-testcase-skill-and-templates.md) | Pending | 5 | 3d |
| 7 | [Run: record and replay](./phase-07-run-record-and-replay.md) | Pending | 6 | 4.5d |
| 8 | [Installer CLI](./phase-08-installer-cli.md) | Pending | 7 | 3d |
| 9 | [Codex and Antigravity targets](./phase-09-codex-and-antigravity-targets.md) | Pending | 8 | 3d |
| 10 | [Release and acceptance](./phase-10-release-and-acceptance.md) | Pending | 9 | 2d |

Phases 3 and 4 can run in parallel; everything else is sequential.

## Success Criteria

- [ ] A real ticket goes through the whole flow on Claude Code, with the artifacts under `~/.ck-testing/<project>/<ticket>/`.
- [ ] A re-run with no code change finishes without one agent call for passed steps.
- [ ] `repo-guard` blocks `git commit` and a file edit in a registered source repo on Claude Code, Codex and Antigravity; `git fetch`, `git branch -D` and the kit's own commands pass.
- [ ] A saved session cannot be read into the conversation, and a Backlog write tool is denied.
- [ ] `analyze <ticket> --style pm` and `--style tester` render two views from one report; `style set` changes the project default.
- [ ] `term-lint` flags "scheduled" written for `yotei` and passes "yotei is a CK app schedule".
- [ ] `ck-test-kit doctor` reports every check green on a fresh install of each target, and `uninstall` leaves the data folder intact.
- [ ] `v0.1.0` is tagged, published to npm and listed on GitHub Releases.

## Out of scope

Code planning, code changes in the source repo, PR review, a web dashboard, a background server, mobile and API testing, saving session knowledge, writing the permission configuration of Codex or Antigravity.

**Known gap, deferred by the user on 2026-12-21:** testers who do not use a terminal or an agent chat cannot run the flow alone. A local web console is planned as a separate plan once the core features are stable ([docs/design.md](../../docs/design.md), section 13). This plan adds no interface for testers.

## Dependencies

- A Backlog MCP server named `backlog`, configured by the user with their own API key. The kit only reads through it.
- Node.js 22+, git, and Chromium installed through Playwright.
- The user's npm account (trusted publishing set up once), and one real ticket plus a test environment for the acceptance run.

## Red Team Review

### Session — 2026-12-21
**Findings:** 15 after deduplication of 40 raw findings from 4 reviewers (15 accepted, 0 rejected)
**Severity breakdown:** 6 Critical, 9 High, 0 Medium

| # | Finding | Severity | Disposition | Applied To |
|---|---------|----------|-------------|------------|
| 1 | The guard denies the kit's own CLI and Playwright calls inside a source repo | Critical | Accept | Phase 3 |
| 2 | The agent can edit the guard's repo list; planted instructions can switch the guard off | Critical | Accept | Phases 2, 3, 5 |
| 3 | Hook bundle path has no defined lifetime; a missing bundle blocks everything or fails open | Critical | Accept | Phases 8, 9 |
| 4 | Hooks may resolve a different kit home than the CLI and see no protected repos | Critical | Accept | Phases 2, 8 |
| 5 | No schema version, plugin and CLI version skew, unpinned marketplace, no release checksum | Critical | Accept | Phases 2, 3, 8, 10 |
| 6 | How a skill reaches the CLI is undefined per target; flag syntax differs between skill and CLI | Critical | Accept | Phases 1, 2, 4, 8, 10 |
| 7 | Phase 8 used Phase 7 artifacts without depending on it; environments had no creator | High | Accept | Phases 2, 7, 8, plan |
| 8 | No rule stops reading saved sessions; traces with cookies reached the agent | High | Accept | Phases 3, 6, 7 |
| 9 | Guard bypasses: absolute paths from outside the repo, git options, path normalization | High | Accept | Phase 3 |
| 10 | Backlog read-only rested on skill text only | High | Accept | Phases 3, 5 |
| 11 | Second-layer rules went stale, had no safe TOML merge, could override the user's sandbox | High | Accept (modified: print only, by user decision) | Phase 9 |
| 12 | Runtime lacked the test runner package; specs could not resolve it | High | Accept | Phase 7 |
| 13 | Agent sandboxes block kit-home writes; live checks on Codex and Antigravity were too narrow | High | Accept | Phases 9, 10 |
| 14 | Edited cases did not invalidate specs; data values and template changes had no rule | High | Accept | Phases 5, 6, 7 |
| 15 | "Active project" undefined at session start; no term injection on Codex and Antigravity | High | Accept | Phases 3, 4, 9 |

### Whole-Plan Consistency Sweep
- Files reread: plan.md, phase-01 … phase-10
- Decision deltas checked: 12
- Reconciled stale references: 9 (binary file name, unknown-key rejection, hook id field, byte-identical restore, npm token, secret list, runtime ownership, active project, citation format)
- Unresolved contradictions: 0

## Validation Log

### Session 1 — 2026-12-21
**Trigger:** plan creation; open decisions of the design and decisions raised by the red-team review.
**Questions asked:** 6

#### Questions & Answers

1. **[Scope]** Which kind of application will the kit test?
   - Options: Web only (Recommended) | Web and API | Web, API and mobile
   - **Answer:** Web only
   - **Rationale:** decides what `run` has to support.
2. **[Assumptions]** Can test data be reset between runs?
   - Options: Each case prepares its own (Recommended) | Whole environment can be reset | Cannot be reset
   - **Answer:** Each case prepares its own
   - **Custom input:** when data can be created on the web, the agent creates it and logs the steps in the test case file; when it cannot, the kit leaves instructions for the tester (accounts needed, time needed to prepare) to do it in another app, and may ask for the data of many cases at once so the agent tests in one run.
   - **Rationale:** replay is only stable when data is predictable.
3. **[Scope]** Which language are reports and test cases written in?
   - Options: Configured per project (Recommended) | Vietnamese | Japanese | English
   - **Answer:** Configured per project
4. **[Architecture]** Where is the kit's data folder?
   - Options: ~/ck-testing (Recommended) | Ask at init | ~/.ck-testing (hidden)
   - **Answer:** ~/.ck-testing (hidden)
5. **[Risks]** How to handle the 15 red-team findings?
   - Options: Apply all 15 (Recommended) | Review each one | Reject all
   - **Answer:** Apply all 15
6. **[Tradeoffs]** How far should the kit go with the second deny layer on Codex and Antigravity?
   - Options: Print instructions only (Recommended) | Kit writes them with consent | Drop the second layer
   - **Answer:** Print instructions only

Unprompted user input during the session: `init` gets a dependency install step, and the CLI gets a command that only installs dependencies. Recorded as `ck-test-kit initial` (Phase 7), run as the last step of `init` (Phase 8). The user wrote the command as "ck-testing initial"; the binary name `ck-test-kit` is kept and the name is listed below as an open question.

#### Confirmed Decisions
- Web only: `run` uses Playwright in a browser; mobile and API are out of scope.
- Per-case data setup with `web` and `manual` modes and a consolidated data request.
- Output language is a project setting.
- Kit home `~/.ck-testing`.
- The kit never writes Codex or Antigravity permission configuration.
- Other open decisions of the design were settled by default and can be reversed: `checkout` / `switch` / `pull` are blocked; npm package name `ck-test-kit`; Windows uses the npm CLI, with no install script in 0.1.

#### Impact on Phases
- Phase 2: environments, kit home resolution. Phase 6: `data_setup`, data request and data values. Phase 7: web only, `initial`. Phase 8: dependency step of `init`. Phase 9: print-only native rules.

### Verification Results
- **Tier:** Full
- **Claims checked:** file paths, commands and config keys cited by the plan, by four reviewers against the design and research files.
- **Verified:** research-backed claims hold | **Failed:** 1 (Phase 7 cited a guard "secret list" no phase built; fixed in Phase 3) | **Unverified:** 6, each carried as a risk with a signal and a response in its phase: Codex hook trust storage; Codex local hook failure mode; NotebookEdit path field name (settled by recorded fixtures, Phase 3 step 1); spec module resolution (Phase 7 spike); xlsx library fidelity (Phase 6 spike); Codex plugin layout details (Phase 9 step 6).

### Session 2 — 2026-12-21
**Trigger:** the user asked to add report output styles per reader role, with a command and a flag to set the style, and to validate the plan again.
**Questions asked:** 3

#### Questions & Answers

1. **[Scope]** Which outputs should the role-based output style apply to?
   - Options: Report and the summary of every skill (Recommended) | Analysis report only | Every text the kit generates
   - **Answer:** Analysis report only
   - **Rationale:** decides which skills read the style.
2. **[Tradeoffs]** Besides the role, does the style need a depth axis (brief, standard, detailed)?
   - Options: Role only (Recommended) | Role plus 3 depth levels
   - **Answer:** Role only
3. **[Architecture]** What is the dependency install command called?
   - Options: ck-test-kit initial (Recommended) | Add a second name ck-testing | Rename the CLI to ck-testing
   - **Answer:** ck-test-kit initial
   - **Rationale:** closes the open question of Session 1.

#### Confirmed Decisions
- Output styles apply to the analysis report only: styled views rendered from `report.md`.
- A style is a reader role; there is no depth axis. A shorter variant is a separate style.
- One binary name, `ck-test-kit`; the dependency command is `ck-test-kit initial`.
- Planned without asking, reversible: the flag is `--style`, the command is `style`, and it is also a fifth skill `style` so it can be called from inside an agent session.

#### Action Items
- [x] Phase 5: styles, `style` command and skill, `--style` flag, view rendering and check.
- [x] Phase 2: `outputStyle`, `defaultStyle`, `styles/` in the data layout.
- [x] Phases 1, 8, 9, 10: design sync, skill count, uninstall keeps styles, acceptance by readers.

#### Impact on Phases
- Phase 5: effort 1.5d → 2.5d. Phase 2: two optional config keys. Phase 10: two readers judge their views.

### Verification Results (Session 2)
- **Tier:** Full
- **Claims checked:** 14 (files, commands and keys added in this session, and the references to them across phases)
- **Verified:** 14 | **Failed:** 0 | **Unverified:** 1, carried as a risk in Phase 5: whether an agent-written view stays faithful to `report.md` beyond what the citation check can prove.

### Whole-Plan Consistency Sweep (Session 2)
- Files reread: plan.md, phase-01, phase-02, phase-05, phase-08, phase-09, phase-10
- Decision deltas checked: 4 (skill count four → five, total effort, Phase 5 title and effort, open question closed)
- Reconciled stale references: 5
- Unresolved contradictions: 0

## Open questions

None.

<!-- slug: implement-ck-testing-kit -->
