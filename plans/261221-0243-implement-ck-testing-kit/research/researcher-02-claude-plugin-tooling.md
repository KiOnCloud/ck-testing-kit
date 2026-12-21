# Research 02: Claude Code plugin tooling, Playwright, xlsx, npm

Date: 2026-12-21. Every claim below comes from docs or registry data fetched today, not from memory. Lines marked **Inference** are my reasoning, not something a doc states. Versions checked: Claude Code 2.1.353, playwright 1.66.1, @playwright/cli 0.1.27, @playwright/mcp 0.0.88.

## Outcome

- One GitHub repo can be the plugin and its own marketplace. Put `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` at the repo root, with one marketplace entry whose `source` is `"./"`.
- If the kit is installed both as a plugin and by the script install, its hooks run twice. The same goes for skills and agents: both copies load, because plugin components are namespaced. The installer has to detect this and refuse one of the two modes.
- Put the guard hook on `PreToolUse` with matcher `Edit|Write|NotebookEdit|Bash`. Block either by exiting 2 (the reason goes on stderr) or by exiting 0 with JSON `hookSpecificOutput.permissionDecision: "deny"`. Pick one per hook. Add `"onFailure": "block"` so a crashing guard blocks instead of letting the call through.
- For driving the browser step by step, use Playwright's own agent CLI (`playwright-cli`, also run as `npx playwright cli`). For replay, use `npx playwright test --reporter=json`.
- For .xlsx, rank **xlsx-populate first**, exceljs second, SheetJS CE rejected (section F).
- `PolyForm-Noncommercial-1.0.0` is a valid SPDX id. As of today the oldest Node LTS that still gets fixes is Node 22, which reaches end of life on 2027-04-30.

## A. Claude Code plugins and marketplace in one repo

**Layout** ([manifest reference, standard layout](https://code.claude.com/docs/en/plugins/manifest-reference.md#standard-layout)):
```
<repo-root>/
├── .claude-plugin/plugin.json        # optional manifest; only `name` is required
├── .claude-plugin/marketplace.json   # marketplace catalog
├── skills/<name>/SKILL.md
├── agents/<name>.md
├── hooks/hooks.json                  # must wrap events in a top-level "hooks" key
├── bin/                              # on the Bash tool PATH while the plugin is enabled
└── scripts/...                       # anything that hooks call
```
- Only `plugin.json` goes inside `.claude-plugin/`. `skills/`, `hooks/` and the other component folders stay at the plugin root ([manifest file](https://code.claude.com/docs/en/plugins/manifest-reference.md#manifest-file)).
- `bin/`: "Files here are on the Bash tool's `PATH` while the plugin is enabled". claude.ai and Cowork refuse to install a plugin that has a top-level `bin/` ([standard layout](https://code.claude.com/docs/en/plugins/manifest-reference.md#standard-layout)).
- A `CLAUDE.md` at the plugin root is not loaded as context. Put such instructions in a skill instead (same page).

**plugin.json fields** ([fields table](https://code.claude.com/docs/en/plugins/manifest-reference.md#fields)):
- `name` is the only required field. It must be kebab-case and contain no spaces, `@`, `:` or `/`.
- Names that start with `claude-`, `anthropic-` or `cc-plugin-` are reserved, so `ck-testing-kit` is fine.
- Optional fields: `version`, `description`, `author{name,email,url}`, `homepage`, `repository`, `license` (SPDX), `keywords`, `displayName`, `defaultEnabled`, `dependencies`, `engines{"claude-code": "<semver>"}`, `userConfig`, `skills`, `commands`, `agents`, `hooks`, `mcpServers`, `outputStyles`.
- Unknown top-level keys are stripped with a warning. Component paths must start with `./` and must not escape the plugin root.
- `engines` needs Claude Code v2.1.323 or later. Claude Code v2.0.15 through v2.1.75 rejects the whole manifest when `engines` is present.

**marketplace.json** ([marketplace reference](https://code.claude.com/docs/en/plugins/marketplace-reference.md#top-level-fields)):
- Required fields: `name`, `owner{name}` and `plugins[]`. Each entry needs `name` and `source`.
- The pattern for one repo ([publish](https://code.claude.com/docs/en/plugins/publish.md#add-the-marketplace-file-to-your-repository)):
```json
{ "name": "<unique-marketplace-name>", "owner": { "name": "..." },
  "plugins": [ { "name": "ck-testing-kit", "source": "./" } ] }
```
- Give the entry the same `name` as `plugin.json`.
- The marketplace name must avoid the reserved names, including anything containing `claude-plugins`, `anthropic-...` or a `claudeai-` prefix ([reserved names](https://code.claude.com/docs/en/plugins/marketplace-reference.md#reserved-names)).

**`${CLAUDE_PLUGIN_ROOT}`** ([environment variables](https://code.claude.com/docs/en/plugins/manifest-reference.md#environment-variables)):
- It is the absolute path of the installed version. It is substituted in hook `command` and `args`, in MCP and LSP configs, and in skill and agent Markdown bodies.
- It is also exported to hook processes. It is not set for commands Claude runs through the Bash tool.
- The path changes on every update. Persistent state belongs in `${CLAUDE_PLUGIN_DATA}` (`~/.claude/plugins/data/<id>/`).
- For hooks, prefer exec form: `{"type":"command","command":"node","args":["${CLAUDE_PLUGIN_ROOT}/scripts/guard.js"]}`. In shell form, wrap the variable in double quotes ([exec form](https://code.claude.com/docs/en/hooks.md#exec-form-and-shell-form)).

**Install commands** ([CLI reference](https://code.claude.com/docs/en/plugins/cli-reference.md#plugin-marketplace-add)):
- `claude plugin marketplace add owner/repo`. `owner/repo#ref` also works. The default scope is `user`, and `--scope project` is available.
- `claude plugin install ck-testing-kit@<marketplace-name>` (alias `i`). Supports `--scope user|project|local` and `--json`.
- One-step form: `claude plugin install ck-testing-kit --marketplace owner/repo` needs v2.1.292 or later ([publish](https://code.claude.com/docs/en/plugins/publish.md#tell-users-how-to-install)).
- Local test without installing: `claude --plugin-dir ./`.
- Validate before pushing: `claude plugin validate . --strict`.

**How updates are detected** ([loading reference, versions](https://code.claude.com/docs/en/plugins/loading.md#versions-and-updates)):
- Claude Code computes a version from, in order: `plugin.json` `version`, then the marketplace entry's `version`, then the git commit SHA (relative-path source in a git-hosted marketplace).
- It updates only when the computed version differs from the one in `installed_plugins.json`. So if `version` is pinned and not bumped, pushed commits never reach users.
- Users get updates through `claude plugin update ck-testing-kit@<mkt>` or through auto-update. Auto-update is **off by default** for third-party marketplaces. It runs at a random delay of up to 10 minutes after the first message. New code loads after `/reload-plugins` or a restart ([when auto-update runs](https://code.claude.com/docs/en/plugins/loading.md#when-auto-update-runs)).
- `claude plugin marketplace update` with no name refreshes the listings but does not update installed plugins ([install](https://code.claude.com/docs/en/plugins/install.md)).

**Node dependencies inside the plugin** ([Node.js package dependencies](https://code.claude.com/docs/en/plugins/loading.md#node-js-package-dependencies)):
- Claude Code installs the plugin's packages automatically only when the plugin root has both `package.json` and `package-lock.json` (lockfileVersion 2 or 3).
- The install has limits: registry packages pinned to exact versions only, `--ignore-scripts`, no `overrides`, and a 60-second timeout.
- If that install fails or is skipped, install the packages from a SessionStart hook into `${CLAUDE_PLUGIN_DATA}` instead.
- **Inference:** because lifecycle scripts are skipped, Playwright browser binaries will not be downloaded. The kit needs an explicit `npx playwright install chromium` step, for example in a `ck-test-kit doctor` command.

## B. Claude Code hooks contract

Source for this whole section: [hooks reference](https://code.claude.com/docs/en/hooks.md).

**Fields every hook receives on stdin:**
- `session_id`, `prompt_id`, `transcript_path`, `cwd`, `scratchpad_dir`, `permission_mode`, `hook_event_name`.
- Inside a subagent, also `agent_id` and `agent_type`.

**PreToolUse:**
- Extra input fields are `tool_name`, `tool_input` and `tool_use_id`.
- For `Write` and `Edit`, `tool_input.file_path` is always absolute. `~` and relative paths are expanded before the hook runs. On Windows the path uses backslashes, so normalize before comparing.
- For `Bash`, the command is in `tool_input.command`.
- The file-editing tools today are `Edit`, `Write` and `NotebookEdit`. `MultiEdit` is no longer listed ([tools reference](https://code.claude.com/docs/en/tools-reference.md)).

There are two ways to deny a call:
1. Exit `2`. Claude Code blocks the call and shows stderr to Claude as the reason. Even a JSON `allow` cannot override exit 2.
2. Exit `0` and print only this JSON:
   `{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"..."}}`
   The other decisions are `allow`, `ask` and `defer`. When several hooks answer, `deny` > `defer` > `ask` > `allow`.

Other PreToolUse rules:
- The old top-level `decision: approve|block` is deprecated for this event.
- Any other exit code is a non-blocking error, so the call proceeds unless the hook sets `"onFailure": "block"` (v2.1.295 or later).
- Any extra text on stdout, for example from a shell profile, makes the JSON unreadable.
- `if: "Bash(git commit *)"` narrows when a hook runs, but the docs call it best-effort. The guard should parse the command itself.

**PostToolUse:**
- Input adds `tool_response` and an optional `duration_ms`.
- The call cannot be blocked because the tool already ran. Exit 2 shows stderr to Claude.
- JSON `{"decision":"block","reason":"..."}` or `hookSpecificOutput.additionalContext` sends lint feedback to Claude.
- Matcher `Edit|Write` does not fire when Bash rewrites a file. The `FileChanged` event covers that case.

**SessionStart:**
- Matcher values are `startup`, `resume`, `clear`, `compact` and `fork`. Only `command` and `mcp_tool` hook types are supported.
- To add context, either print plain text on stdout or print `{"hookSpecificOutput":{"hookEventName":"SessionStart","additionalContext":"..."}}`.
- Strings are capped at 10,000 characters. Anything longer is saved to a file and replaced by a 2,000-character preview.
- Write the context as factual statements, not imperative "system" commands. Text framed as system commands can trigger Claude's prompt-injection defenses.

**Stop:**
- No matcher support.
- Input includes `stop_hook_active`, `last_assistant_message`, `background_tasks` and `session_crons`.
- `{"decision":"block","reason":"..."}` or exit 2 keeps Claude working.
- At most 8 continuations in a row are allowed (`CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`). Check `stop_hook_active` to avoid loops.

**Matcher syntax:**
- `"*"`, `""` or an omitted matcher matches everything.
- A value with only letters, digits, `_`, `-`, spaces, `,` and `|` is an exact name or a list of exact names, for example `Edit|Write` or `Edit, Write`.
- Anything else is an unanchored JavaScript regex, so `Edit.*` also matches `NotebookEdit`.
- Matching hooks run in parallel.

**Duplicate execution:**
- Documented: "If you define the same handler in more than one settings file, it runs once. A plugin's or skill's copy of the same handler stays separate."
- So a plugin hook plus the same hook in `~/.claude/settings.json` **both run**. Plugin hooks "merge with your user and project hooks" ([reference scripts by path](https://code.claude.com/docs/en/hooks.md#reference-scripts-by-path)).
- Skills behave the same way: "A plugin skill and a skill at any of the locations above: Both load" ([skills](https://code.claude.com/docs/en/skills.md#resolve-skills-that-share-a-name)).

**Subagent limits:**
- Hooks from settings and plugins also fire inside subagents.
- Plugin subagents ignore the frontmatter fields `hooks`, `mcpServers` and `permissionMode`. Ship hooks in `hooks/hooks.json` instead ([sub-agents](https://code.claude.com/docs/en/sub-agents.md#choose-the-subagent-scope)).

## C. Claude Code without plugins (script install)

**Paths:**
- Skills: `~/.claude/skills/<name>/SKILL.md` ([skills, where skills load](https://code.claude.com/docs/en/skills.md#choose-where-skills-load)).
- Agents: `~/.claude/agents/*.md`. The folder is scanned recursively, and an agent's identity comes from its frontmatter `name`, which must not contain `:` ([sub-agents](https://code.claude.com/docs/en/sub-agents.md)).
- Hooks: the `hooks` key in `~/.claude/settings.json` ([hook locations](https://code.claude.com/docs/en/hooks.md#hook-locations)).
- Do not name a skill folder `synced`. That name is reserved.

**What changes without the plugin:**
- `${CLAUDE_PLUGIN_ROOT}` and `${CLAUDE_PLUGIN_DATA}` are substituted only in plugin skills. A script-installed skill must use `${CLAUDE_SKILL_DIR}` instead ([string substitutions](https://code.claude.com/docs/en/skills.md#available-string-substitutions)).
- **Inference:** hooks in `settings.json` need absolute script paths written by the installer, because no plugin variable exists there.

**SKILL.md frontmatter.** All fields are optional, and unknown fields are ignored silently ([frontmatter reference](https://code.claude.com/docs/en/skills.md#frontmatter-reference)):
- `name`, `description`, `when_to_use`: the description and `when_to_use` together are truncated at 1,536 characters.
- `argument-hint`, `arguments` (named positional arguments).
- `disable-model-invocation`, `user-invocable`.
- `allowed-tools`, `disallowed-tools`.
- `model`, `effort`, `context: fork`, `agent`, `background`.
- `hooks`, `paths`, `shell`, `metadata`, `license`, `compatibility`.
- Only `name`, `description`, `license`, `compatibility`, `metadata` and `allowed-tools` are portable to claude.ai or the Skills API. Other fields make an upload fail.

**Agent frontmatter** ([sub-agents fields](https://code.claude.com/docs/en/sub-agents.md)):
- Required: `name` and `description`.
- Optional: `tools`, `disallowedTools`, `model`, `permissionMode`, `maxTurns`, `skills`, `mcpServers`, `hooks`, `memory`, `effort`, `isolation`, `color` and others.

**How arguments reach a skill** ([pass arguments](https://code.claude.com/docs/en/skills.md#pass-arguments-to-skills)):
- `/testcase --template --import ./a.xlsx` delivers the raw string to `$ARGUMENTS`.
- `$0`, `$1`, ... split it with shell-style quoting. A named `arguments:` list maps names to positions.
- If the body has no placeholder, Claude Code appends `ARGUMENTS: <input>`.
- There is no flag parsing.
- **Inference:** let the `ck-test-kit` CLI own flag parsing, and have the skill tell Claude to run `ck-test-kit <cmd> $ARGUMENTS`. Do not interpolate `$ARGUMENTS` into `` !`...` `` injected shell commands.

## D. Attribution settings

Source: [settings reference, Git and attribution](https://code.claude.com/docs/en/settings-reference.md#git-and-attribution).
- `attribution` is valid. It is an object `{commit: string, pr: string, sessionUrl: boolean}`, or `false` to turn all three off. `false` needs v2.1.281 or later, and older versions skip the whole settings file that contains it.
- `attribution.commit: ""` hides the commit trailer, and `attribution.pr: ""` hides the PR text.
- The docs' advice for a file that older versions also read: use `commit: ""`, `pr: ""` and `sessionUrl: false` rather than `false`.
- `includeCoAuthoredBy` is **deprecated since v2.0.62**. It is still read, but ignored once `attribution.commit` or `attribution.pr` is set.
- The user's own CLAUDE.md or memory instructions about attribution take precedence over these settings, except when the setting comes from managed settings.

## E. Playwright

**(1) Driving the browser step by step while an agent decides.** Ranked:

1. **`playwright-cli`** ([repo README](https://github.com/microsoft/playwright-cli); bundled as `npx playwright cli` since v1.62 per the [release notes](https://github.com/microsoft/playwright/blob/main/docs/src/release-notes-js.md)).
   - Each Bash call is one step, for example `playwright-cli open <url>`, `type`, `press`, `click <ref>`, `snapshot`.
   - Named sessions (`-s name`) keep the browser alive between calls. A headless session closes itself after one hour without commands.
   - Output includes the generated Playwright code by default (`--raw` strips it). `--json` gives structured replies.
   - Built-in commands: `state-save`/`state-load`, `tracing-start`/`tracing-stop`, `screenshot`, `run-code`, `generate-locator`.
   - Risk: the package is pre-1.0 (0.1.27), so the command surface may still change. It is Apache-2.0, maintained by Microsoft, about 16k stars, and pushed 2026-12-17.
2. **Own long-lived browser process.** `browser.bind(title)` (v1.59 or later) or `browserType.launchServer()`, then `chromium.connect(endpoint)` from each step script ([class Browser](https://github.com/microsoft/playwright/blob/main/docs/src/api/class-browser.md), [class BrowserType](https://github.com/microsoft/playwright/blob/main/docs/src/api/class-browsertype.md)). This gives full control but means more code to write and test.

**(2) Persisting a logged-in session** ([auth guide](https://playwright.dev/docs/auth)):
- Save it with `await context.storageState({ path: 'playwright/.auth/user.json' })`. Add `indexedDB: true` if auth tokens live in IndexedDB.
- Reuse it with `use: { storageState: '...' }` or `browser.newContext({ storageState })`.
- Add `playwright/.auth` to `.gitignore`. The CLI equivalents are `state-save` and `state-load`.

**(3) Headless replay with a JSON report:**
- Headless is the default.
- Command: `PLAYWRIGHT_JSON_OUTPUT_FILE=<abs>/results.json npx playwright test <spec> --reporter=json --output <dir>`.
- The same reporter can be set in config: `reporter: [['json', { outputFile }]]` ([reporters](https://playwright.dev/docs/test-reporters#json-reporter), [CLI](https://playwright.dev/docs/test-cli)).
- Test runner package: `@playwright/test`. Library package: `playwright`. Browsers: `npx playwright install chromium` ([library vs test](https://playwright.dev/docs/library), [browsers](https://playwright.dev/docs/browsers)).

**(4) Evidence capture:**
- In config: `use: { screenshot: 'on' | 'only-on-failure', trace: 'on' | 'retain-on-failure', video: ... }`. Output goes to `test-results/` ([test-use-options](https://playwright.dev/docs/test-use-options)). The CLI flag `--trace on` does the same.
- From library code: `context.tracing.start({ screenshots: true, snapshots: true })`, then `tracing.stop({ path: 'trace.zip' })`, and `page.screenshot({ path, fullPage: true })`.
- View a trace with `npx playwright show-trace trace.zip`.

**Playwright MCP:**
- It exists officially: `@playwright/mcp` (0.0.88, Apache-2.0, about 41k stars), also bundled as `npx playwright mcp` since v1.62 ([repo](https://github.com/microsoft/playwright-mcp)).
- It emits replayable code. `--codegen typescript` is the default language for the code it generates. The `browser_start_recording` and `browser_stop_recording` tools "return the recorded actions as Playwright code".
- Relevant options: `--storage-state`, `--save-session`, `--output-dir`.
- The Playwright CLI README itself recommends the CLI over MCP for coding agents because it uses fewer tokens.
- `npx playwright init-agents --loop=claude` (v1.56 or later) generates planner, generator and healer agent definitions. That is an alternative route to writing spec files.

## F. Node .xlsx library for filling an existing "shell" workbook

| Criterion | xlsx-populate | exceljs | SheetJS CE (`xlsx`) |
|---|---|---|---|
| Keeps parts it doesn't model | **Yes, by design**: edits the XML in place ([README, how it works](https://github.com/dtjohnson/xlsx-populate#how-xlsx-populate-works)) | No: rebuilds the file from its own object model | No |
| Styles on write | Keeps existing styles; `cell.style()` API | Yes | **No**: styling is a Pro feature ([issue 2850](https://git.sheetjs.com/sheetjs/sheetjs/issues/2850), [issue 3214](https://git.sheetjs.com/sheetjs/sheetjs/issues/3214)) |
| Data validation | Read and write API, plus untouched XML is kept | Supported, but **[#1184 "Template data validation lost"](https://github.com/exceljs/exceljs/issues/1184)** has been open since 2020; the parser mishandles some validations | Not applicable |
| Merged cells, other sheets | Kept | Supported; splice operations break merges ([README, known issues](https://github.com/exceljs/exceljs#known-issues)) | Not applicable |
| License | MIT | MIT | Apache-2.0 |
| Maintenance | **Dormant**: last release 1.21.0 on 2020-03-01, last commit 2020 | **Slow**: last release 4.4.0 on 2023-10-19, last master commit 2024-01 | npm copy frozen at 0.18.5 (2022); current 0.20.3 only from cdn.sheetjs.com ([install docs](https://docs.sheetjs.com/docs/getting-started/installation/nodejs)) |
| Weekly downloads (npm API, today) | 289k | 31.6M | 14.1M |

Repo stats come from GitHub API calls made today.

**Recommendation:**
1. **xlsx-populate**, pinned to 1.21.0 and wrapped in one adapter module (`workbook-io`). It is the only maintained-enough option whose design keeps formatting, data validation and unknown parts intact.
   - It has 4 small pure-JS dependencies (jszip, sax, lodash, cfb).
   - Its abandonment risk is real but bounded. The kit only needs open, read and write values, copy a row style, and save.
2. **Fallback: exceljs.** Use it only if xlsx-populate fails the round-trip check. Data validation loss is the specific risk.
3. **Last resort: patch the OOXML directly** with jszip. This gives the highest fidelity but means the most code to write.

Not ranked:
- `xlsx-template` (MIT, released 2026-01) needs `${}` placeholders authored into the shell.
- `@cj-tech-master/excelts` has since been renamed to `documonster`. Its license changed (MIT on npm, Apache-2.0 in the current repo) and it churns quickly.

Acceptance gate: open the real shell workbook, write cells, save, then unzip both files. Every XML part except the target sheet, `sharedStrings` and `styles` must be byte-identical, and data validations and merges must still be present in the target sheet.

## G. npm

**License:**
- `PolyForm-Noncommercial-1.0.0` is on the SPDX list (list version 4103e93, 2026-11-25; not OSI-approved) ([SPDX data](https://github.com/spdx/license-list-data/blob/main/json/licenses.json)).
- It is also in `spdx-license-ids` 3.0.24, which npm's license validation depends on.
- So `"license": "PolyForm-Noncommercial-1.0.0"` is valid. npm docs say to use an SPDX id, or `SEE LICENSE IN <file>` for a custom license ([package.json docs](https://docs.npmjs.com/cli/configuring-npm/package-json#license)).
- `plugin.json` `license` also takes an SPDX id.

**bin:**
- Use `"bin": { "ck-test-kit": "bin/ck-test-kit.js" }`.
- The file must start with `#!/usr/bin/env node`.
- npm symlinks it on Unix and creates a `.cmd` shim on Windows ([package.json bin](https://docs.npmjs.com/cli/configuring-npm/package-json#bin)).

**Node LTS today** ([nodejs/Release schedule.json](https://github.com/nodejs/Release/blob/main/schedule.json)):

| Version | Status on 2026-12-21 | End of life |
|---|---|---|
| Node 20 | **EOL since 2026-04-30** | 2026-04-30 |
| Node 22 | Maintenance LTS | 2027-04-30 |
| Node 24 | Maintenance LTS | 2028-04-30 |
| Node 26 | Active LTS since 2026-10-28 | 2029-04-30 |

- `playwright@1.66.1` declares `engines.node >=20`.
- **Recommendation:** set `"engines": { "node": ">=22" }` and run CI on 22, 24 and 26. Node 22 reaches end of life four months from now.

## Unresolved

1. **Not confirmed:** whether Claude Code's automatic plugin dependency install includes or skips `devDependencies`. Keep runtime dependencies minimal, or install them into `${CLAUDE_PLUGIN_DATA}` from a hook.
2. **Not confirmed:** whether the playwright packages download fit within the 60-second install limit on slow networks. Browser binaries always need a separate `npx playwright install chromium` (inference from `--ignore-scripts`).
3. **Not confirmed:** whether xlsx-populate 1.21.0 keeps `x14` extension data validations (lists that reference another sheet) and conditional formatting byte-for-byte. Its design implies yes, but only the acceptance gate against the real shell workbook settles it.
4. **Not confirmed:** how stable `playwright-cli` command names are across 0.x releases. Pin the version and wrap it behind one module.
5. **Decision needed:** how the installer should handle a user who has both the plugin and the script install. The docs confirm hooks, skills and agents would all be duplicated; the options are to refuse, to uninstall the other copy, or to warn.
6. **Not covered:** Windows path normalization in the guard (only noted from the docs), Codex and Antigravity targets (phase 09), and claude.ai/Cowork distribution, which a top-level `bin/` blocks.
