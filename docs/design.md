# ck-testing-kit — design

Status: design agreed in discussion on 2026-12-21; no code yet. The "Open decisions" and "Unverified" sections at the end must be settled before or during implementation.

## 1. Goal

From one Backlog ticket key, the user gets:

- an analysis report of the ticket;
- a set of test cases in a template of their choice;
- an automated test suite that can be re-run many times at low token cost.

Every text the AI writes keeps the terms defined in the glossary unchanged.

### Constraints

- The source repo is read-only. Only `git fetch` and deleting local branches are allowed.
- Backlog is read-only. Anything that needs posting is handed to the user to post.
- Secrets of the test environment never enter the conversation.
- All output lives outside the source repo.

### Out of scope

Code planning, code changes, PR review, a web dashboard, a background server, saving session knowledge. A local console for testers is planned for after the core features are stable; see section 13.

### Acceptance criteria

- One real ticket goes through the whole flow: `analyze` → `testcase` → first `run` → re-run.
- A re-run does not call the agent for steps that already passed.
- `repo-guard` blocks `git commit` and an Edit inside the source repo.
- `term-lint` catches "scheduled" written in place of `yotei`, and lets "yotei is a CK app schedule" through.

## 2. Overview

The kit is a Claude Code plugin with 4 skills, 2 hooks, 2 subagents and a small CLI.

```
ck-testing-kit/
  skills/   analyze · testcase · run · term
  agents/   code-explorer · test-runner
  hooks/    repo-guard · term-lint
  bin/      CLI: state · term · lint · export
```

This internal CLI is what the skills call. The user-facing installer CLI `ck-test-kit` is described in section 10.

Flow: `analyze` → `testcase` → user approves → first `run` → re-run when the code changes. Each step reads the files of the previous one, so work can stop and continue in another session.

### Data location

```
<kit-home>/
  templates/<name>/         template.yaml · shell.xlsx   (shared by all projects)
  <project>/
    glossary.csv            (one per project)
    <ticket>/               report.md · cases.yaml · specs/ · runs/ · state.json
```

- The template store is shared by all projects, because a checksheet format usually belongs to a team. Each project only remembers its last used template.
- The glossary is per project, because the same word can mean different things in different products.

## 3. Skill `analyze`

Fetches the ticket with its parent, children and mentioned tickets, has `code-explorer` read the related code, then writes `report.md` with 7 fixed sections:

1. What the ticket asks for.
2. What has to change: screens, APIs, DB, each with `path:line`.
3. Business rules.
4. Business conflicts with the spec or other tickets.
5. Code logic conflicts.
6. Regression risk areas.
7. Open questions.

Section 6 is the input for test case generation.

## 4. Skill `testcase`

### Data model

`cases.yaml` is the source of truth for the test run. A template only decides how cases are laid out in Excel, so changing the template breaks neither recorded specs nor saved results.

Fields of a case:

- `id`, `title`, `viewpoint` (観点), `type` (normal / abnormal / boundary / regression), `priority`
- `precondition`, `data`, `steps`, `expected`
- `basis`: the ticket, spec or `path:line` the case comes from
- `automation` (auto / manual), `status` (draft / approved)

A case whose expected result is unclear stays `draft` with a question attached; it is never guessed.

### Template

A template is a folder `<kit-home>/templates/<name>/` holding:

- `template.yaml`: which sheet holds the test cases, where the header row is, which field each column maps to, the allowed values of choice columns, the language of the headers.
- `shell.xlsx`: the original workbook with all data rows removed, keeping formatting, merged cells and cover sheets. When cases are generated, the kit fills a copy of this file.

Mapping rules:

- A template column the standard model does not have is stored as an extension field of the case.
- A standard field the template has no column for stays in the YAML; it just does not appear in Excel.

### Flags

| Command | Behavior |
|---|---|
| `--template --import <file.xlsx>` | The agent reads the workbook structure and proposes a format; once the user accepts it, asks for a name and saves it |
| `--template --import <folder>` | Imports packaged templates from a folder into the store |
| `--template --suggest` | Suggests a structure from the current ticket; once the user accepts it, asks for a name and saves it |
| `--template --export <folder>` | Exports templates from the store to a folder |
| No flag | Asks which template to use, then generates the test cases |

The two kinds of `--import` are told apart by the path type (an `.xlsx` file or a folder).

### Flows

**Import from an Excel file**

- The CLI extracts the structure: sheet names, headers, merged cells, data validation and a few sample rows. The agent does not read the whole file.
- The agent proposes a column → field mapping and asks about any column whose meaning it cannot tell.
- Once the user accepts, the template is named and saved. On a name clash, the kit asks whether to overwrite or rename.
- Real data rows of the original file are not stored in the template, so an export never leaks old test data.

**Suggest**

- The kit reads `report.md` of the current ticket; if there is none, it says to run `analyze` first.
- The suggested structure follows the kind of work. An API ticket gets method, endpoint and expected status columns; a ticket with many condition combinations gets a combination table sheet.
- Once the user accepts, the template is named, the kit builds an empty `shell.xlsx` and saves it like any other template.

**Import / export a folder**

- Export writes each template as a sub-folder. It exports all by default; a name after the flag exports only that template.
- Import validates `template.yaml` before accepting a template; an invalid one is skipped with the reason reported.
- An export path inside the source repo is blocked by `repo-guard`; the kit says to pick another place.

**Generating test cases**

- The kit lists the saved templates plus the built-in default and asks the user to pick one.
- The template the project used last is listed first as the suggested choice.
- The template name is written to `cases.yaml`, so adding cases later reuses the same template without asking again.

## 5. Skill `run`

The approach is record and replay:

- **First run:** `test-runner` drives the browser through each approved case and records the steps that passed as a Playwright spec under `specs/`. Results and evidence go to `runs/`; the state of each case with the tested commit goes to `state.json`.
- **Later runs:** only the specs run. The agent is called only when a step fails, to classify it:
  - spec broken by a UI change → fix the spec;
  - real bug → record NG with evidence.

### Approaches considered

| Approach | Depends most on | Fails first when |
|---|---|---|
| A. The agent re-runs, choosing only the cases a git diff affects | An accurate "code file → case" map | Code changes somewhere the map does not cover and a case is missed; every run still costs tokens |
| B. Record and replay (chosen) | Selectors and test data staying stable between runs | The UI changes a lot or data cannot be reset, specs fail in bulk and the agent has to record again |
| C. The agent re-runs but reads notes from the previous run | The notes still matching the deployed build | Stale notes lead the agent the wrong way and cost more tokens than a fresh run |

B is chosen because re-running the unchanged part costs almost no tokens, which fits a long feature where only a part changes. B is also the cheapest to abandon if wrong, since specs are just files generated from `cases.yaml`.

## 6. Skill `term`

### Glossary

`glossary.csv` has the fixed columns `term`, `policy` (keep / translate), `forbidden`, `note`, with the language columns in between.

- For a `keep` term, a language cell holds the term itself or the gloss that is allowed.
- `forbidden` is one column shared by all languages; values are separated by semicolons.

Example:

| term | policy | vi | en | ja | forbidden | note |
|---|---|---|---|---|---|---|
| yotei | keep | yotei | yotei | 予定 | scheduled; schedule; lịch trình | the schedule feature of the CK app |

### Flags

| Command | Behavior |
|---|---|
| `--init [--lang vi,en,ja]` | Creates `glossary.csv`, one column per language |
| `--upsert "Description"` | An LLM parses the description, then creates or updates rows |
| `--import [path]` | Imports from a CSV file |
| `--export [path]` | Exports to a CSV file |

**`--init`**

- Without `--lang` it creates `vi`, `en` and `ja`. With `--lang`, that list is exactly the set of columns.
- Run again on an existing glossary: adding a column happens at once; removing a column that holds data shows how many rows lose a value and waits for confirmation.

**`--upsert`**

- The LLM splits the description into the rows to write; one description may hold several terms.
- A fully new row is created at once and reported back.
- A change that touches an existing row shows a cell-by-cell diff (old value → new value) and is written only after confirmation.
- "Touches" covers three cases:
  - same `term`, case-insensitive;
  - the new term appears in a language column of another row;
  - a forbidden word of the new row is the approved rendering of another row. This is a contradiction; the kit shows both rows and lets the user choose.
- A cell the description gives no basis for stays empty; it is never guessed.

**`--import` / `--export`**

- Import merges into the existing glossary under the same rules as upsert.
- A language column in the imported file that the glossary lacks → the kit asks whether to add it; a missing column leaves those cells empty.
- Export writes the whole project glossary to one CSV file.

## 7. Hooks

### `repo-guard` (PreToolUse)

Allowlist based: anything not on the list is blocked.

| Group | Action |
|---|---|
| `Edit` / `Write` / `NotebookEdit` on a path inside the source repo | Block |
| Read-only git: `log`, `show`, `diff`, `status`, `grep`, `ls-tree`, `blame`, `rev-parse` | Allow |
| Housekeeping git: `fetch`, `branch -d/-D`, `remote prune` | Allow |
| Other git: `commit`, `push`, `merge`, `rebase`, `reset`, `stash`, `add`, `tag`, `cherry-pick`, `clean`, `restore` | Block |
| Bash that writes into the repo: `>` redirects, `sed -i`, `rm`, `mv`, `cp` with a target inside the repo | Block |

Code on another branch is read with `git show <branch>:<file>`, so the working tree never has to change.

### `term-lint` (after an output file is written)

- At session start the kit loads the list of `keep` terms into context.
- After an output file is written, the lint scans it sentence by sentence. A sentence with a forbidden word and without the original term raises a warning for the agent to review. A sentence with both, such as "yotei is a CK app schedule", passes.
- The lint warns and never hard-blocks, because a forbidden word can be legitimate in another sense (for example "scheduled batch").

## 8. Subagents

- `code-explorer`: answers one question about the codebase and returns conclusions with `path:line`; read-only.
- `test-runner`: drives the browser through the cases and records the specs.

## 9. Shared conventions

- **Empty path on import / export** (applies to `term` and `testcase --template`):
  - Export: show the default path on the Desktop and wait for the user to accept it or type another one.
  - Import: list the matching files or folders on the Desktop to choose from; if nothing matches, say so and ask for a path.
  - The Desktop folder is resolved through the operating system, since on Windows it may live in OneDrive.
- **A change that overwrites existing data** (a glossary row, a template with the same name, removing a language column) always shows a diff and waits for confirmation.
- **Not enough basis** (expected result of a case, meaning of a column, a glossary cell) → leave it empty or ask; never guess.
- **Language:** the repository (code, docs, commit messages) is written in English.

## 10. Distribution

The kit is an external tool. It installs into an agent's own configuration and is never copied into the repository under test.

### Channels

| Channel | For whom |
|---|---|
| npm package with the CLI `ck-test-kit` | The main entry point on every OS; also drives the other channels |
| Install script | Machines without a global npm setup; installs for `claude`, `codex`, `antigravity` or `all` |
| Claude Code plugin | Claude Code users who manage tools through the plugin system |
| Source archive of a release | Reading or changing the kit without git |

### CLI commands

| Command | Behavior |
|---|---|
| `init --target claude-plugin` | Installs the kit as a Claude Code plugin |
| `init --target script all\|claude\|codex\|antigravity` | Runs the script install for one agent, or all three |
| `update` | Brings every installed target to the latest release of the repository |
| `doctor` | Checks each part of the installation, lists what is unhealthy and how to fix it |
| `uninstall --all` | Removes the kit from every target |
| `uninstall --target claude-plugin\|claude\|codex\|antigravity` | Removes the kit from one target |
| `version` | Shows the installed version |

Rules:

- `init` records what it installed (target, version, paths) in an install manifest under `<kit-home>`. `update`, `doctor` and `uninstall` work from that manifest and never guess at paths.
- `uninstall` removes only the files listed in the manifest. The data folder (reports, test cases, glossary, templates) is always kept.
- `doctor` checks at least: runtime version, each target's files against the manifest, hook registration, the Backlog connection, the Playwright browser, the installed version against the latest release. Each failed check comes with the command or step that fixes it.
- `claude-plugin` and `claude` are two ways to install for the same agent; `init` refuses to install both at once, since hooks would run twice.

### Releases

- Versions follow semantic versioning. Each version is a git tag `vX.Y.Z` with a GitHub Release; the release provides the source `.zip` and `.tar.gz`.
- The npm package version, the plugin manifest version and the git tag are always the same number.
- `0.x` is pre-release; `1.0.0` is the first version that passes the acceptance criteria of section 1 on a real ticket.
- The first tag is cut when `init` and `doctor` work for at least one target. Nothing is tagged during the design phase.

## 11. Open decisions

- The npm package name. The CLI is `ck-test-kit`, the repository is `ck-testing-kit`; the package can match either.
- Whether Windows gets its own install script, or uses the npm CLI only.
- Whether the app under test is web only, or also mobile and API. `run` currently assumes web.
- Whether test data can be reset between runs. If not, replay needs a data setup step per case.
- Which language reports and test cases are written in.
- Whether `checkout`, `switch` and `pull` are blocked outright. Proposal: block them.
- The location of `<kit-home>` and the name of the environment variable pointing to it.

## 12. Unverified

- **Hook support on Codex and Antigravity.** `repo-guard` and `term-lint` are designed on Claude Code hooks. Whether the other two agents can run an equivalent check before a tool call has not been looked up. Until it is, the read-only guarantee holds on Claude Code only; on the other agents it is an instruction, not an enforcement.
- **Install locations for Codex and Antigravity.** The folders and file formats each agent reads skills and instructions from have not been checked against their current documentation.

- **Token saving of record and replay.** Cheapest check: take one long feature, record the specs, re-run 3 times after small commits, then compare token use against agent-driven runs.
- **False positive rate of `term-lint`.** Needs a trial on a few real reports.
- **Tightness of `repo-guard`.** The hook parses Bash command strings, so a write can hide in a script or behind `xargs`. A stronger guarantee needs OS-level read-only permissions or a dedicated clone.

## 13. Known gap: no interface for testers

Decided 2026-12-21.

**The gap.** The kit is driven from inside an agent session and from a CLI. Most testers are not used to a terminal, to Claude Code, or to reading an agent's replies. As designed, a tester cannot run the flow alone. These steps need a command or a chat today:

| Step | How it works now |
|---|---|
| Start `analyze`, `testcase`, `run` | Typing a skill command in the agent |
| Approve or edit test cases | `cases approve` |
| Hand back prepared test data | Filling a file, then `cases data-provide` |
| Read a report | A Markdown file |
| Read run results | A summary in the chat, a JSON report |

**The decision.** Build a local web console after the core features are stable, as its own plan. It is not part of `0.1`. Until then the kit is run by someone comfortable with the tools, and testers work with the files it produces.

**What the console is expected to do.** A page on `127.0.0.1` where a tester starts each step for a ticket, approves and edits test cases, enters prepared test data, signs in to the test environment, and reads reports and run results. The page queues work; an agent session does it.

**What has to be settled when it is planned.**

- It reverses two items of "Out of scope" (web dashboard, background server), so the scope section changes with it.
- An agent session must still be running behind the console. How a tester starts and keeps that session is part of the design.
- Queuing work for the agent differs between Claude Code, Codex and Antigravity.
- A local server that drives an agent needs protection against requests from other web pages, and must fit `repo-guard`.
- What testers actually struggle with should come from the acceptance run of `0.1`, not from guesses.

Not estimated. A first guess of 8 to 12 days was given in discussion and has not been researched or reviewed.
