---
phase: 2
title: "Phase 2: Kit home and core CLI"
status: todo
priority: P1
effort: "1.5d"
dependencies: [1]
---

# Phase 2: Kit home and core CLI

## Overview

Create the data folder layout, project registration and the shared CLI plumbing every later phase builds on: path resolution, config, safe file writes, confirmation prompts and the Desktop default for empty paths.

## Context

- [docs/design.md](../../docs/design.md), sections 2 and 9

## Requirements

- [ ] Kit home is `~/.ck-testing`, overridable with `CK_TESTING_HOME`; created on first use.
- [ ] Kit home resolution order, the same in every process: `--home <abs>` argument, then `CK_TESTING_HOME`, then the pointer file `~/.ck-testing-home`, then the default. When the home is not the default, the CLI writes the pointer file, so a hook started without the user's shell environment still finds the same home. <!-- Red Team: finding 4 -->
- [ ] Every JSON file in the kit home carries `schemaVersion`. Readers ignore unknown keys and refuse only a `schemaVersion` newer than they know, with a message naming both versions. <!-- Red Team: finding 5 -->
- [ ] The list of protected repos is also written to `guard-repos.json` (schema: `schemaVersion`, absolute repo paths), atomically, on every project change. It is the only file the guard reads. <!-- Red Team: finding 5 -->
- [ ] Removing a source repo from a project, or removing a project, needs a confirmation typed by a human in a terminal. The `--json` / `--confirm` path used by skills cannot do it. <!-- Red Team: finding 2 -->
- [ ] A project is registered with: key, Backlog project key, source repo paths, output language, glossary languages, and test environments (name, base URL, login URL pattern, optional build id source). `project env add | remove | list` manages environments. <!-- Red Team: finding 7 -->
- [ ] `project.json` holds an optional `outputStyle` and `config.json` an optional `defaultStyle`; both are set by the `style` command of Phase 5, not by `project init`. <!-- Updated: Validation Session 2 - report output styles -->
- [ ] The CLI accepts the flag syntax of the design verbatim (`term --init --lang …`, `testcase --template --import <path>`) and maps it to its internal verbs in one place, `args.ts`. <!-- Red Team: finding 6 -->
- [ ] Every write goes through one helper that refuses a path inside a registered source repo.
- [ ] An overwrite of existing data shows a diff and needs confirmation; `--yes` is accepted only for non-destructive defaults.
- [ ] An empty import / export path resolves to the OS Desktop folder (OneDrive-redirected on Windows).
- [ ] All commands support `--json` so skills can read results without parsing prose.

## Data layout

```
~/.ck-testing/
  config.json                 projects, last used template per project, default output style
  guard-repos.json            protected repo paths, the only file the guard reads
  install.json                install manifest (Phase 8)
  bin/<version>/ck.mjs        the bundle hooks and skills run (Phase 8)
  logs/guard.log              guard denials (Phase 3)
  runtime/                    Playwright and its browsers (Phase 7); kit files, not data
  templates/<name>/           shared test case templates (Phase 6)
  styles/<name>.md            user report output styles (Phase 5)
  <project>/
    project.json              source repos, output language, output style, environments
    glossary.csv              (Phase 4)
    auth/                     saved browser sessions, never printed (Phase 7)
    <ticket>/                 report.md · report.<style>.md · cases.yaml · data-values.yaml · specs/ · runs/ · state.json
```

`state.json` is owned by Phase 7 (`src/run/state.ts`). `state show` in this phase reports only which artifacts exist; Phase 7 extends it with run results.

## Files to Create / Modify

- Create: `src/core/paths.ts` (kit home, project and ticket paths, Desktop folder)
- Create: `src/core/config.ts` (read / write `config.json` and `project.json`, schema check)
- Create: `src/core/fs-safe.ts` (atomic write, source-repo refusal, backup before overwrite)
- Create: `src/core/confirm.ts` (cell and line diff rendering, confirmation contract for CLI and `--json`)
- Create: `src/core/args.ts` (flag parser shared by all subcommands)
- Create: `src/cli/project.ts` (`project init | list | show | set`)
- Create: `src/cli/state.ts` (`state show <ticket>`: which artifacts exist, next step)
- Create: `test/core-paths.test.mjs`, `test/core-config.test.mjs`, `test/fs-safe.test.mjs`, `test/args.test.mjs`
- Modify: `src/cli/main.ts`

## Implementation Steps

1. Implement `paths.ts`. Desktop: `~/Desktop` on macOS / Linux (honour `XDG_DESKTOP_DIR`), the registry `Desktop` shell folder on Windows.
2. Implement `config.ts` with a hand-written schema check: required keys and types are enforced, unknown keys are kept and ignored, a newer `schemaVersion` is refused. Write `guard-repos.json` on every project change.
3. Implement `fs-safe.ts`: resolve real paths (follow symlinks) before the source-repo check, write to a temp file and rename.
4. Implement `confirm.ts`: in a terminal it prompts; with `--json` it returns `needs_confirmation` plus the diff, so the skill can show it to the user and call again with `--confirm <token>`.
5. Implement `project init`: asks for the Backlog project key, source repo paths (must be git work trees), output language, glossary languages and at least one test environment; writes `project.json`. Implement `project env add | remove | list`. Repo or project removal checks `process.stdin.isTTY` and refuses otherwise.
5a. Add `test/args-design-flags.test.mjs`: every row of the flag tables in `docs/design.md` sections 4, 6 and 10 parses to the expected verb and options.
6. Implement `state show`.
7. Wire the subcommands into `main.ts`.

## Todo

- [ ] Path and Desktop resolution on three operating systems
- [ ] Config and project registration
- [ ] Safe write helper with source-repo refusal
- [ ] Confirmation contract for terminal and `--json`
- [ ] `project` and `state` commands

## Success Criteria

- `ck-test-kit project init` creates `~/.ck-testing/<project>/project.json`; running it again shows a diff instead of overwriting.
- A write to a path under a registered source repo fails with a clear error, including through a symlink.
- With an empty path, `--json` output names the resolved Desktop path and asks for confirmation.
- Tests cover path resolution with `CK_TESTING_HOME` set and unset, with only the pointer file present, and with `--home`.
- A config file with an extra unknown key loads; one with a newer `schemaVersion` is refused with both versions named.
- `project set` that drops a repo, run without a terminal, exits non-zero and changes nothing.

## Risk Assessment

- **Confirmation in a non-interactive agent shell.** A prompt would hang. Signal: a skill call never returns. Response: the two-step `--json` contract above is the only path skills use; the interactive prompt is for humans only.
- **Windows Desktop redirection.** Signal: export lands in a folder the user cannot find. Response: the resolved path is always printed before writing.
