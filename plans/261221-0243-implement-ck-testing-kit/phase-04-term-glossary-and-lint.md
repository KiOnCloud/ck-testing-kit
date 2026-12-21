---
phase: 4
title: "Phase 4: Term glossary and lint"
status: todo
priority: P1
effort: "2d"
dependencies: [2]
---

# Phase 4: Term glossary and lint

## Overview

Build the per-project glossary of locked terms, the `term` skill with its four flags, the lint that warns when a locked term is translated away, and the session-start injection of locked terms.

## Context

- [docs/design.md](../../docs/design.md), sections 6 and 7
- [Research: Claude plugin and tooling](./research/researcher-02-claude-plugin-tooling.md), sections B and C

## Requirements

- [ ] `glossary.csv` columns: `term`, `policy` (`keep` | `translate`), one column per language, `forbidden` (semicolon separated), `note`. UTF-8 with BOM so Excel opens it correctly; RFC 4180 quoting.
- [ ] `term --init [--lang a,b,c]`: default `vi,en,ja`; with `--lang` the list is exactly the set of language columns. On an existing glossary, adding a column is immediate; removing one with data shows the affected row count and needs confirmation.
- [ ] `term --upsert "<description>"`: the agent turns the description into rows and passes them to the CLI as JSON. A new row is written at once. A row that touches an existing one returns a cell diff and is written only after confirmation.
- [ ] "Touches" means: same `term` (case-insensitive); the new term appears in a language cell of another row; or a forbidden word of the new row equals an approved rendering of another row (reported as a conflict showing both rows).
- [ ] `term --import [path]` and `term --export [path]`: CSV; import merges under the upsert rules; a language column missing from the glossary prompts to add it; an empty path uses the Desktop default from Phase 2.
- [ ] Lint: per sentence, a forbidden word without the original term in the same sentence is a warning. A sentence holding both passes. The lint never blocks.
- [ ] Locked terms reach the agent in two ways. Every skill, once it has resolved the project, runs `term list --project <key> --locked` as its first step; this is the mechanism that works on all three agents. At session start the hook injects the locked terms only when the working directory lies inside the repos of exactly one project, within the 10,000-character cap; otherwise it prints one line naming the registered projects. <!-- Red Team: finding 15 -->
- [ ] **CLI locator contract** (how a skill reaches the CLI), fixed here before the first skill is written: plugin skills call `node "${CLAUDE_PLUGIN_ROOT}/dist/ck.mjs"`; script, Codex and Antigravity installs get a one-line preface written at install time with the absolute path `<kit-home>/bin/<version>/ck.mjs`. Skill bodies refer to the CLI only as `{{ck}}`, replaced at build or install time. <!-- Red Team: finding 6 -->

## Files to Create / Modify

- Create: `src/term/csv.ts` (parse / write with BOM and quoting)
- Create: `src/term/glossary.ts` (load, column changes, row merge, conflict detection)
- Create: `src/term/sentences.ts` (sentence split for Latin, Vietnamese and Japanese text; skips fenced code)
- Create: `src/term/lint.ts`
- Create: `src/cli/term.ts` (`term init | upsert | import | export | list | lint`)
- Create: `src/cli/session-start.ts` (prints the locked-term block)
- Create: `skills/term/SKILL.md`, `src/build/skill-build.ts`
- Modify: `hooks/hooks.json` (`PostToolUse` on `Write|Edit` → `term lint --hook --agent claude`; `SessionStart` → `session-start --agent claude`)
- Modify: `src/agents/claude.ts` (format lint warnings as `additionalContext`)
- Create: `test/term-csv.test.mjs`, `test/term-glossary.test.mjs`, `test/term-lint.test.mjs`, `test/fixtures/lint-cases.json`

## Implementation Steps

1. Write `lint-cases.json` first, including: "scheduled" for `yotei` (warn), "yotei is a CK app schedule" (pass), a forbidden word inside a code block (pass), a forbidden word as part of a longer word such as "rescheduled" (pass: whole-word match), Japanese and Vietnamese sentences.
2. Implement `csv.ts` and round-trip tests with commas, quotes, newlines and non-ASCII text in cells.
3. Implement `glossary.ts`: column add / remove, row merge producing a cell diff, the three "touches" checks.
4. Implement `sentences.ts` and `lint.ts`. Matching is whole-word for space-delimited languages and substring for Japanese.
5. Implement the `term` subcommands on top of the Phase 2 confirmation contract.
6. Write `skills/term/SKILL.md`: frontmatter `name`, `description`, `argument-hint`; the body tells the agent to pass `$ARGUMENTS` unchanged to `{{ck}} term` (the CLI accepts the design's flag syntax, Phase 2), how to turn an `--upsert` description into row JSON, to leave a cell empty when the description gives no basis, and to show a returned diff to the user before confirming.
7. Register the two hooks. The lint hook runs only when the written file is under the kit home.
8. Implement `session-start`: map the working directory to a project through `guard-repos.json`; with exactly one match print its terms with `policy: keep`, their allowed gloss and forbidden words, truncated with a "see `term list`" line if over the cap; otherwise print the project list line.
9. Implement `src/build/skill-build.ts`: replace `{{ck}}` in skill sources for the plugin build; Phase 8 and Phase 9 reuse it for the other targets.

## Todo

- [ ] CSV reader / writer with round-trip tests
- [ ] Glossary merge, column changes and conflict detection
- [ ] Sentence splitter and lint with the fixture table
- [ ] `term` subcommands
- [ ] `term` skill
- [ ] PostToolUse lint hook and SessionStart injection

## Success Criteria

- Every row of `lint-cases.json` gets its expected result.
- `term --init --lang vi,en,ja,ko` creates four language columns; `--init --lang en,ja` on that glossary reports how many rows lose a `vi` or `ko` value and waits.
- An upsert that changes an existing row prints the old and new cell values and writes nothing until confirmed.
- In a live session, writing a report that says "the scheduled list" for a locked `yotei` produces a warning the agent sees; the corrected sentence produces none.
- A glossary exported, edited in Excel and imported again keeps its non-ASCII text intact.
- With two projects registered, a session started in the home directory gets the project list line and no terms; a session started inside one project's repo gets that project's terms only.
- The built plugin skill contains no bare `ck-test-kit` command and no `{{ck}}` placeholder.

## Risk Assessment

- **False positives of the lint** (a forbidden word used in another sense, for example "scheduled batch"). This is unverified until tried on real reports. Signal: more than one false warning in five on the acceptance ticket. Response: add an optional `context` hint per forbidden word in a later version; for 0.1 the warning text tells the agent it may keep the word when the sense differs.
- **Shell writes bypass the lint** (`cat > file`). Signal: none at runtime. Response: skills write output files only through file tools or the CLI; `ck-test-kit term lint <file>` is also run by `analyze` and `testcase` before they report done.
