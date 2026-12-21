---
phase: 6
title: "Phase 6: Testcase skill and templates"
status: todo
priority: P1
effort: "3d"
dependencies: [5]
---

# Phase 6: Testcase skill and templates

## Overview

Build the test case model, the Excel template store with import, suggest, folder import and export, and the `testcase` skill that generates cases from the report into a chosen template.

## Context

- [docs/design.md](../../docs/design.md), section 4
- [Research: Claude plugin and tooling](./research/researcher-02-claude-plugin-tooling.md), section F

## Requirements

- [ ] `cases.yaml` is the source of truth. Fields: `id`, `title`, `viewpoint`, `type`, `priority`, `precondition`, `data`, `steps`, `expected`, `basis`, `automation`, `status`, plus an `ext` map for template-only columns. The file header holds the template name and the content hash of the template it was written for. <!-- Red Team: finding 14 -->
- [ ] A case id never changes once the case is approved. Editing the steps, expected result or data of an approved case sets it back to `draft`; `run` then re-records it (Phase 7 compares a case hash). <!-- Red Team: finding 14 -->
- [ ] Each case carries a `data_setup` block. `data` describes what data the case uses; `data_setup` says how that data comes to exist. <!-- Red Team: finding 14 -->
  - `mode: web` — the agent creates the data in the app. Fields: `steps` (what the agent did, logged in the case) and `reuse: per-run | once`. With `per-run`, each run creates fresh data and every value that must be unique is written as a `{{unique}}` placeholder filled at run time; with `once`, the data is created on the first run and its identifiers are stored as values.
  - `mode: manual` — the data cannot be created through the web app. Fields: `instructions` for the tester (which accounts or records are needed, in which system, how long preparation takes) and `needs`, a list of `{ key, description }` naming each value to hand back.
- [ ] `cases data-request <ticket>` gathers every `manual` block of a ticket into one document, so the tester prepares all data in one pass and the agent then tests in one run. It also writes a fill-in file listing every `needs` key.
- [ ] Handed-back values never go through the conversation and never into `cases.yaml`. The tester fills the file and runs `cases data-provide <ticket> <file>`, which stores them in `<ticket>/data-values.yaml` (mode 0600, a secret path the guard refuses to read, Phase 3). Values are never rendered into Excel. <!-- Red Team: finding 8 -->
- [ ] A template is `templates/<name>/template.yaml` plus `shell.xlsx`. The shell holds no data rows from the original workbook.
- [ ] `--template --import <file.xlsx>`: the CLI extracts structure only; the agent proposes the column mapping; on acceptance it is named and saved; a name clash asks overwrite or rename.
- [ ] Rendering a `cases.yaml` whose recorded template hash differs from the stored template (it was overwritten or re-imported) shows the mapping differences and needs confirmation before it renders and updates the hash. <!-- Red Team: finding 14 -->
- [ ] `--template --suggest`: needs `report.md`; proposes columns that fit the ticket; on acceptance it is named, a shell is generated and saved.
- [ ] `--template --import <folder>` and `--template --export <folder> [name]`: packaged templates; invalid ones are skipped with the reason; an empty path uses the Desktop default.
- [ ] Generating cases asks which template to use, listing the project's last used one first; later additions to the same `cases.yaml` reuse its template without asking.
- [ ] A case with an unclear expected result stays `draft` with a question; it is never guessed.
- [ ] Rendering to Excel fills a copy of `shell.xlsx` and keeps its styles, merged cells, data validation and other sheets.

## Files to Create / Modify

- Create: `src/cases/model.ts` (schema, validation, id allocation), `src/cases/yaml.ts`
- Create: `src/template/extract.ts` (sheet names, header rows, merges, validations, sample rows)
- Create: `src/template/store.ts` (save, list, import folder, export folder, validation)
- Create: `src/template/render.ts` (fill the shell from `cases.yaml`), `src/template/shell.ts` (strip data rows; build a shell for `--suggest`)
- Create: `src/cli/cases.ts` (`cases validate | add | approve | data-request | data-provide | render`), `src/cases/data-values.ts`
- Create: `src/cli/template.ts` (`template extract | save | list | import | export`)
- Create: `skills/testcase/SKILL.md`, `skills/testcase/case-writing.md`
- Create: `templates/default/template.yaml`, `templates/default/shell.xlsx` (built-in default)
- Create: `test/cases-model.test.mjs`, `test/template-roundtrip.test.mjs`, `test/template-store.test.mjs`, `test/fixtures/sample-checksheet.xlsx`

## Implementation Steps

1. **Library spike first (half a day, before any other step).** Take one real team checksheet (formatting, merged cells, data validation lists pointing at another sheet, a cover sheet). With `xlsx-populate`: open, write 30 rows, save, reopen in Excel and compare. If anything is lost, repeat with `exceljs`. Record the result in the phase file and pick the library. Commit an anonymised copy as `sample-checksheet.xlsx`.
2. Implement the case model and YAML read / write with stable key order, so diffs stay readable.
3. Implement `template extract`: output is JSON small enough for the agent to read (headers, first three data rows, merges, validation lists), never the whole sheet.
4. Implement `shell.ts`: remove data rows below the header while keeping one styled row as the row pattern.
5. Implement `template.yaml`: sheet name, header row, first data row, column → field (or `ext.<name>`), enum mappings, header language.
6. Implement `render.ts`: copy the shell, write rows using the row pattern, apply enum mappings, leave unmapped columns empty.
7. Implement the store: save with name-clash handling, list, folder import with validation, folder export.
8. Implement `cases data-request`, `cases data-provide` and `data-values.ts` (0600 file, values readable only through the CLI by key).
9. Write `skills/testcase/SKILL.md`: pass `$ARGUMENTS` unchanged to `{{ck}} testcase`, which parses the design's template flags (Phase 2) and answers with the next action for the agent; load the locked terms; run `report check --stale`; for generation read `report.md` (regression risk areas first), ask for the template, write cases, run `cases validate`, `term lint`, render, and report counts by status.
10. Write `case-writing.md`: one expected result per case, `basis` required, when to choose `data_setup.mode`.

## Todo

- [ ] xlsx library spike and decision
- [ ] Case model and YAML
- [ ] Template extract, shell and `template.yaml`
- [ ] Render into the shell
- [ ] Template store with folder import / export
- [ ] `data_setup` and `data-request`
- [ ] `testcase` skill and built-in default template

## Success Criteria

- The round-trip test opens the rendered workbook and finds the original styles, merges and validations on the sample checksheet.
- Importing `sample-checksheet.xlsx` yields a template whose shell contains none of the sample's data rows.
- Export to a folder, delete the template, import from that folder: the template is restored and renders the same output.
- On a real ticket the skill produces `cases.yaml` and an Excel file in the chosen template, with every case holding a `basis`.
- `cases data-request` lists every manual data need of the ticket in one document; after `cases data-provide`, the values are in `data-values.yaml`, absent from `cases.yaml` and from the rendered workbook.
- Editing the expected result of an approved case turns it back to `draft` and keeps its id.
- Re-importing a template under an existing name and rendering an older ticket shows the mapping differences before anything is written.

## Risk Assessment

- **Neither library preserves the real workbook.** `xlsx-populate` has had no release since 2020 and `exceljs` has an open bug losing template data validations. Signal: the spike in step 1 shows loss with both. Response: stop and replan this phase with the user; the fallback to discuss is writing cell values directly into the workbook XML for the mapped sheet only.
- **A template's column meaning is ambiguous.** Signal: the agent cannot map a column. Response: the skill asks the user; an unmapped column becomes an `ext` field.
- **Real data leaks through a template export.** Signal: `shell.xlsx` contains rows below the pattern row. Response: `template save` refuses a shell with data rows; the round-trip test asserts it.
