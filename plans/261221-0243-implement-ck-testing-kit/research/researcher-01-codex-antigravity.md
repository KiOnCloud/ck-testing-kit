# Research: extending OpenAI Codex CLI and Google Antigravity for ck-testing-kit

Date: 2026-12-21. Versions in scope: Codex CLI `rust-v0.179.0` (released 2026-12-17); Antigravity App 2.42.0, CLI 1.5.30 and IDE 2.10.0 ([releases.json](https://antigravity.google/api/releases.json)).
Sources are official vendor docs, read as raw Markdown, plus the `openai/codex` source on GitHub. Third-party guides from web search were not used for any claim.

## Bottom line

Both agents can host every part of the kit: instructions, skills, subagents, blocking pre-tool hooks, post-write hooks, MCP servers and a package or plugin installer. Neither target needs a fallback design. Three points shape the plan:

1. **Both agents read the same shared skill folders.** Codex and Antigravity both read `AGENTS.md`, `<repo>/.agents/skills/` and `~/.agents/skills/`. One copy of each skill in the Agent Skills format (`SKILL.md` with `name` and `description`) can serve both agents.
2. **The repo-guard can be a real blocking hook on both, but each has a gotcha.**
   - Codex will not run a new or changed hook until the user reviews and trusts it in `/hooks`.
   - Antigravity user and workspace hooks fail open. The guard must catch its own errors, always exit 0, and print `{"decision":"deny"}` when it wants to block.
   - Neither vendor calls hooks a complete enforcement boundary. Add a native layer as well: a Codex permission profile that makes the source repo `read`, or an Antigravity `write_file(...)` deny rule plus the sandbox.
3. **Recommended install method, ranked:**
   - **Antigravity:** (1) one plugin folder at `~/.gemini/config/plugins/ck-testing-kit/`, installed with `agy plugin install <dir>` or by copying the folder; (2) loose files under `~/.gemini/config/`.
   - **Codex:** (1) a plugin served from a local marketplace (`codex plugin marketplace add <path>` then `codex plugin add ck-testing-kit@<mkt>`), which carries skills, hooks and MCP, plus custom-agent TOML files copied into `~/.codex/agents/` because the plugin manifest has no agents field; (2) loose files, which means merging the kit's entries into the user's own `hooks.json` and `config.toml`.

## 1. OpenAI Codex CLI

**Q1. Instructions.**
- **User level:** `$CODEX_HOME/AGENTS.override.md` is read if it exists, otherwise `$CODEX_HOME/AGENTS.md`. `CODEX_HOME` defaults to `~/.codex`. [agents-md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- **Project level:** Codex walks from the git root down to the working directory. In each directory it reads one file: `AGENTS.override.md`, else `AGENTS.md`, else a name listed in `project_doc_fallback_filenames`. Files are joined from the root down, so the closest file wins. The combined size is capped by `project_doc_max_bytes` (32 KiB by default). [agents-md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- **Config files:** `~/.codex/config.toml` and `<repo>/.codex/config.toml`. Project config loads only for trusted projects. The system config is `/etc/codex/config.toml` on Unix. [config-basic](https://learn.chatgpt.com/docs/config-file/config-basic)
- **Windows:** the user directory is `%USERPROFILE%\.codex`, and the system hooks file is `%ProgramData%\OpenAI\Codex\hooks.json`. [hooks](https://learn.chatgpt.com/docs/hooks)
- **"Rules" in Codex are a command policy, not instructions.** They are Starlark `.rules` files in `rules/` next to any config layer, for example `~/.codex/rules/default.rules`, or `<repo>/.codex/rules/` for a trusted project. See Q3. [rules](https://learn.chatgpt.com/docs/agent-configuration/rules)

**Q2. Skills and slash commands.**
- **Format:** a skill is a folder containing `SKILL.md`. The frontmatter needs `name` and `description`. Optional subfolders are `scripts/`, `references/` and `assets/`. [build-skills](https://learn.chatgpt.com/docs/build-skills)
- **Optional `agents/openai.yaml`:** holds `interface.*` (display name, icons, default prompt), `policy.allow_implicit_invocation` and `dependencies.tools` (MCP servers the skill needs). [build-skills](https://learn.chatgpt.com/docs/build-skills)
- **Where skills are read from:**
  - `.agents/skills` in every directory from the working directory up to the repo root
  - `$HOME/.agents/skills` (user)
  - `/etc/codex/skills` (admin)
  - skills bundled with Codex

  Symlinked skill folders are followed, and changes are detected without a restart. [build-skills](https://learn.chatgpt.com/docs/build-skills)
- **Invocation:** run `/skills` or type `$skill-name`. Since 0.176.0 the model's initial skill list shows only names and locations, not descriptions. Name skills after the task, or set `[features] omit_skill_descriptions = false` to include descriptions again. [build-skills](https://learn.chatgpt.com/docs/build-skills)
- **Disabling a skill:** add a `[[skills.config]]` entry with `path` or `name` and `enabled = false`. [build-skills](https://learn.chatgpt.com/docs/build-skills)
- **Custom prompts:** the legacy `~/.codex/prompts/*.md` mechanism no longer appears in the current docs. Whether it still works is **not confirmed**. Treat skills as the mechanism.

**Q3. Hooks: yes, they can block.** All claims in this answer come from [hooks](https://learn.chatgpt.com/docs/hooks) unless noted.
- **Where hooks live:**
  - `/etc/codex/hooks.json` (system; `%ProgramData%\OpenAI\Codex\hooks.json` on Windows)
  - `$CODEX_HOME/hooks.json` (user)
  - `.codex/hooks.json` (trusted projects only)
  - inline `[hooks]` tables in any `config.toml`
  - a plugin's `hooks/hooks.json`

  All matching hooks from all sources run, and matching command hooks run concurrently. Hooks are on by default; `[features] hooks = false` turns them off.
- **Trust review:** a non-managed hook runs only after the user reviews and trusts it in `/hooks`. Trust is recorded against a hash, so a changed hook, or a plugin update that changes a script, needs review again. Two ways skip this: `--dangerously-bypass-hook-trust` for a single run, and managed hooks defined in `requirements.toml`.
- **Events:** `PreToolUse`, `PermissionRequest`, `PostToolUse`, `PreCompact`, `PostCompact`, `UserPromptSubmit`, `SubagentStart`, `SubagentStop`, `Stop`, `PreModelRequest`, `PostModelRequest`, `Interrupt`, `SessionStart` and `SessionEnd`.
- **Matchers:** `matcher` is a regex on the tool name.
  - Shell commands, including `exec_command`, match `Bash`.
  - File edits through `apply_patch` match `apply_patch`, `Edit` or `Write`.
  - MCP tools match `mcp__<server>__<tool>`.
  - Hosted tools such as web search are not hooked.
- **Input (JSON on stdin):** `session_id`, `cwd`, `hook_event_name`, `model`, `permission_mode`, `tool_name`, `tool_use_id` and `tool_input`. For both `Bash` and `apply_patch`, the content is in `tool_input.command`, so an edit hook receives the raw patch text. Pulling file paths out of the patch headers is our own inference and is not documented.
- **Blocking in `PreToolUse`:** any of these three works:
  - print `{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"..."}}`
  - print the legacy `{"decision":"block","reason":"..."}`
  - exit with code 2 and write the reason to stderr

  `permissionDecision: "allow"` plus `updatedInput` rewrites the call. `"ask"` is parsed but not supported, and Codex continues the call when it sees it.
- **After a write (`PostToolUse`):** the hook can return `additionalContext`, which reaches the model. `decision:"block"` or exit 2 replaces the tool result with the hook's feedback. Neither undoes the write. This fits the terminology lint.
- **Hook settings:** `timeout` is in seconds (600 by default). `async: true` runs the hook in the background, and a background hook cannot block. `commandWindows` overrides the command on Windows. Hook commands run with the session's working directory.
- **Limits:** the docs say: "Some specialized tool paths can opt out of the default hook path. Treat tool hooks as a useful guardrail, not a complete enforcement boundary." Errors and timeouts in local `PreToolUse` hooks probably let the tool run (fail open). The docs state this only for cloud orchestration, so it is **not confirmed** for local hooks.
- **Native controls that back up the hook:**
  - **Permission profiles (beta).** Under `[permissions.<name>.filesystem]`, set `"<path>" = "read" | "write" | "deny"` and select the profile with `default_permissions`. A `read` path is OS-enforced as read-only for the commands Codex runs. [permissions](https://learn.chatgpt.com/docs/permissions)
  - **Sandbox setting.** The older `sandbox_mode` (`read-only`, `workspace-write` or `danger-full-access`) together with `approval_policy`. Profiles and `sandbox_mode` cannot be combined. [config-basic](https://learn.chatgpt.com/docs/config-file/config-basic)
  - **Protected paths.** In `workspace-write`, `.git`, `.agents` and `.codex` stay read-only. [approvals-security](https://learn.chatgpt.com/docs/agent-approvals-security)
  - **Command rules.** `prefix_rule(pattern=[...], decision="allow" | "prompt" | "forbidden")` in `.rules` files. These are documented as controlling commands run outside the sandbox. [rules](https://learn.chatgpt.com/docs/agent-configuration/rules)

**Q4. Subagents.**
- **Location and format:** one TOML file per agent, in `~/.codex/agents/` (personal) or `.codex/agents/` (project).
- **Required fields:** `name`, `description` and `developer_instructions`.
- **Optional fields:**
  - model settings: `model`, `model_reasoning_effort`, `model_reasoning_summary` and `model_verbosity`
  - capability switches set to `false`: `features.shell_tool`, `features.apps`, `features.plugins`, `features.memories` and `features.request_permissions_tool`
  - per-agent skill control: `skills.config`
- **What an agent file cannot set:** `sandbox_mode`, `approval_policy` or `mcp_servers`. Agents inherit these from the parent session, so "read-only" in agent instructions is not enforced by a separate sandbox.
- Built-in agents are `default`, `worker` and `explorer`.

Source: [subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents).

**Q5. MCP.**
- **Configuration:** `[mcp_servers.<name>]` tables in `~/.codex/config.toml` or in a trusted project's `.codex/config.toml`.
  - Local stdio servers use `command`, `args` and `env`.
  - Streamable HTTP servers use `url`, with OAuth through `codex mcp login`.
  - `enabled_tools` and `disabled_tools` filter the tools a server exposes.
- **CLI:** `codex mcp add <name> -- <cmd>` and `codex mcp list`. Plugins can also bundle MCP servers.

  Source: [mcp](https://learn.chatgpt.com/docs/extend/mcp)
- **Browser:** "Browser isn't available in Codex CLI or the Codex IDE extension." Browser testing therefore needs a browser MCP server; the MCP doc's own example is `chrome_devtools`. [browser](https://learn.chatgpt.com/docs/browser), [mcp](https://learn.chatgpt.com/docs/extend/mcp)

**Q6. Install and uninstall.**
- **A plugin system exists.** A plugin is `.codex-plugin/plugin.json` plus `skills/`, `hooks/hooks.json`, `.mcp.json` and `assets/`. [plugins](https://learn.chatgpt.com/docs/plugins), [build plugins](https://developers.openai.com/plugins/build/plugins)
- **Manifest fields** (read from source): `name`, `version`, `description`, `keywords`, `skills`, `mcpServers`, `apps`, `hooks`, `interface` and `extensions`, with `commands` parsed separately. There is **no field for custom agents or `AGENTS.md`**. [manifest.rs](https://github.com/openai/codex/blob/main/codex-rs/plugin-materialization/src/manifest.rs)
- **CLI commands** (in source at the release tag):
  - `codex plugin marketplace add|list|upgrade|remove`. Sources can be a local path, `owner/repo[@ref]` or a Git URL. [marketplace_cmd.rs](https://github.com/openai/codex/blob/rust-v0.179.0/codex-rs/cli/src/marketplace_cmd.rs)
  - `codex plugin add <plugin>@<mkt>`, `codex plugin list`, and `codex plugin remove`, which "uninstall[s] a plugin and remove[s] its local cache". [plugin_cmd.rs](https://github.com/openai/codex/blob/rust-v0.179.0/codex-rs/cli/src/plugin_cmd.rs)
  - In the TUI, `/plugins` opens a browser that can install and uninstall. [plugins](https://learn.chatgpt.com/docs/plugins)
- **Details from a fetched summary, not checked against raw text:**
  - Personal marketplace file: `~/.agents/plugins/marketplace.json`. Repo marketplace: `.agents/plugins/marketplace.json`. The legacy `.claude-plugin/marketplace.json` is also read.
  - Plugin cache: `~/.codex/plugins/cache/<mkt>/<plugin>/<version>/`.
  - Enable or disable with `[plugins."name@mkt"] enabled = true|false`.

  Source: [build plugins](https://developers.openai.com/plugins/build/plugins)
- **Compatibility with existing Claude plugins:** plugin hooks receive `PLUGIN_ROOT` and `PLUGIN_DATA`, and also `CLAUDE_PLUGIN_ROOT` and `CLAUDE_PLUGIN_DATA`. [hooks](https://learn.chatgpt.com/docs/hooks)
- **Copying files** into the folders listed above is also documented and supported.

## 2. Google Antigravity (App, CLI `agy` and the standalone IDE)

**Q1. Instructions.**
- **Workspace (also called "rules"):** Antigravity checks the workspace folder and each parent up to the repo root. At each level it reads:
  - `<dir>/AGENTS.md` or `<dir>/GEMINI.md`
  - `<dir>/.agents/AGENTS.md` or `<dir>/.agents/GEMINI.md`
  - `<dir>/.agents/rules/*.md`, one level deep only

  It does not read subfolders below the workspace folder. Rules add up rather than override each other, within a 20,000-token budget for rules. [rules](https://antigravity.google/docs/rules)
- **Global:**
  - `~/.gemini/AGENTS.md`, `~/.gemini/GEMINI.md`, or the same two names under `~/.gemini/config/`. These are always on and need no frontmatter.
  - Modular rules in `~/.gemini/config/rules/*.md`.

  Source: [rules](https://antigravity.google/docs/rules)
- **Frontmatter for files in `rules/`:** it is required. `trigger` must be one of `always_on`, `model_decision`, `glob` or `manual`. `description` is required for `model_decision`, and `globs` for `glob`. A file with an invalid trigger is silently dropped. [rules](https://antigravity.google/docs/rules)
- **Windows:** `~` means `%USERPROFILE%`, so the global folder is `%USERPROFILE%\.gemini\config\`. [customization-discovery](https://antigravity.google/docs/customization-discovery)
- **Legacy folder names:** `.agent/`, `_agents/` and `_agent/` are also recognized. [customization-discovery](https://antigravity.google/docs/customization-discovery)

**Q2. Skills and slash commands.**
- **Format:** `SKILL.md` frontmatter has `name` (optional; defaults to the folder name), `description` (required) and `disable-slash-command`. [skills](https://antigravity.google/docs/skills)
- **App and CLI locations:**
  - `<ws>/.agents/skills/<name>/`
  - `~/.gemini/config/skills/<name>/`
  - `~/.agents/skills/<name>/`, which has lower priority than the line above
  - plugin skills

  The CLI also reads `~/.gemini/antigravity-cli/skills/` and `~/.gemini/skills/`. [skills](https://antigravity.google/docs/skills)
- **IDE locations:** only `<ws>/.agents/skills/` and `~/.gemini/config/skills/`, plus the legacy `~/.gemini/antigravity/skills/`. [skills](https://antigravity.google/docs/skills)
- **Slash commands:** every skill becomes `/<skill-name>`. Run `/skills reload` after changes. [skills](https://antigravity.google/docs/skills)
- **Discovery manifests:** `skills.json`, `rules.json` and `agents.json` can point at other folders. [customization-discovery](https://antigravity.google/docs/customization-discovery)
- **Legacy workflows:** Markdown workflows in `.agents/workflows/` and `~/.gemini/config/global_workflows/` are deprecated. Use skills instead. [workflows-to-skills](https://antigravity.google/docs/migration/workflows-to-skills)

**Q3. Hooks: yes, they can block.** All claims in this answer come from [hooks](https://antigravity.google/docs/hooks) unless noted.
- **Where hooks live:**
  - `.agents/hooks.json` (workspace). In the App this is blocked in Restricted Mode until the folder is trusted.
  - `~/.gemini/config/hooks.json` (global).
  - a plugin's `hooks.json`.

  Hooks placed in `~/.gemini/antigravity-cli/settings.json` are not loaded.
- **File format:** top-level keys are named hook groups, each with an optional `enabled`.
  - `PreToolUse` and `PostToolUse` take `{matcher, hooks:[{type:"command", command, timeout}]}`.
  - `SessionStart`, `PreInvocation`, `PostInvocation` and `Stop` take a flat list of handlers.
- **How commands run:** through `sh` on macOS and Linux and through `cmd.exe` on Windows. Use `node script.js` so one command works on every OS. The default timeout is 30 s.
- **Tool names to match:** `run_command` (args include `CommandLine`), `write_file` (`Path`, `Content`), `edit_file` (`Path`, `Target`, `Replacement`), `read_file`, `call_mcp_tool` or `mcp_<server>_<tool>`, and `browser_.*`.
- **Input (camelCase JSON on stdin):** `toolCall {id, name, args}`, `stepIdx`, `conversationId`, `rootConversationId`, `workspacePaths`, `cwd`, `transcriptPath`, `modelName`, `lastUserInput` and `hookEventName`.
- **Blocking in `PreToolUse`:** exit 0 and print `{"decision":"deny","reason":"..."}`.
  - Other decisions are `allow`, `auto_approve`, `ask`, `force_ask` and `deny_unless_prior_grant`.
  - `overwrite` merges replacement arguments into the call.
  - **User and workspace hooks fail open.** A crash, timeout, non-zero exit or invalid JSON is ignored and the tool runs. The guard must catch its own errors and still print `deny`. Only hooks required by an enterprise administrator fail closed.
- **After a write (`PostToolUse`):** the hook receives `result` and `error`. It can only answer with `overwriteResult`, which replaces the output the agent sees; this needs App 2.38+ or CLI 1.5.21+. There is no separate additional-context field, so lint findings have to be appended to `result` through `overwriteResult`.
- **Portable hooks:** App 2.39+ also accepts the Agent Plugins 1.1.0 portable `hooks.json` format, which uses `PreToolUse`, `PostToolUse` and the other standard event names. [build-plugins](https://antigravity.google/docs/build-plugins)
- **Native controls that back up the hook:**
  - **Permission rules.** Rules have the form `action(target)` and sit in `allow`, `ask` or `deny` lists, with deny taking priority over ask, and ask over allow. Actions are `read_file`, `write_file`, `command(prefix | regex:...)`, `mcp(server/tool)`, `read_url`, `execute_url` and `unsandboxed`. Denying `read_file` on a path also blocks writes there. [permissions](https://antigravity.google/docs/permissions)
  - **CLI rule file:** `~/.gemini/antigravity-cli/settings.json` under `permissions`. [permissions](https://antigravity.google/docs/permissions)
  - **App rule file:** the docs describe only the Settings UI. A file location is **not confirmed**.
  - **Terminal sandbox** (on by default). Seatbelt on macOS, kernel namespaces on Linux, AppContainer on Windows 11 24H2 or later. Only project folders and `write_file`-allowed paths are writable. [sandbox](https://antigravity.google/docs/sandbox)
  - **Risk for the guard:** `auto` mode approves "safe edits inside other version-controlled repositories" without asking, so an explicit `write_file(<source-repo>)` deny rule matters. [permissions](https://antigravity.google/docs/permissions)

**Q4. Subagents.**
- **Location and format:** Markdown with YAML frontmatter at `.agents/agents/<name>.md` or `.agents/agents/<name>/agent.md`, at `~/.gemini/config/agents/`, or in a plugin's `agents/` folder.
- **Frontmatter fields:**
  - `name` and `description` (required)
  - `tools` (a tool allowlist)
  - `excludeDefaultComponents`, `mainAgent` and `subagent`
  - `model` (`inherit`, `flash` or `pro`)
  - `commandExecutionPolicy`, `mcpServers`
  - `skills`, `rules` and `hooks` as dependency paths
- **System prompt:** the Markdown body.
- **Inheritance:** subagents inherit the parent's command prefixes, file scopes and sandbox.

Source: [subagents](https://antigravity.google/docs/subagents).

**Q5. MCP.**
- **Configuration:** `mcp_config.json` with `{"mcpServers":{...}}`, either global at `~/.gemini/config/mcp_config.json` or per workspace at `.agents/mcp_config.json`. Workspace configs need a trusted folder in the App.
  - Local stdio servers use `command`, `args` and `env`.
  - Remote servers must use Streamable HTTP via `serverUrl` (or `url`). SSE is not supported.
- **CLI:** `agy mcp add <name> <cmdOrUrl>`, `agy mcp list` and `/mcp`.

  Source: [mcp](https://antigravity.google/docs/mcp)
- **Browser:** `/browser` hands the task to a built-in browser subagent. It uses the App's built-in browser, or, in the CLI and IDE, local Chrome 144+ through an automatically started Chrome DevTools MCP server. [browser](https://antigravity.google/docs/commands/browser)

**Q6. Install and uninstall.**
- **One plugin can carry everything the kit needs:** skills, rules (`rules/AGENTS.md`, `rules/*.md`), `agents/`, `hooks.json`, `mcp_config.json` and `scripts/`, described by `plugin.json` or `.antigravity-plugin/plugin.json`. [plugins](https://antigravity.google/docs/plugins), [build-plugins](https://antigravity.google/docs/build-plugins)
- **CLI commands:**
  - `agy plugin install <name | github-url | ./local-dir>`
  - `agy plugin uninstall`, `agy plugin enable` and `agy plugin disable`
  - `agy plugin list --json`, `agy plugin validate --strict` and `agy plugin import claude`

  Source: [plugins](https://antigravity.google/docs/plugins)
- **Manual install:** copy the plugin folder into `~/.gemini/config/plugins/<name>/` or `.agents/plugins/<name>/`. [plugins](https://antigravity.google/docs/plugins)
- **Paths inside a plugin:** installed plugin folders are read-only. Hook commands run with the plugin root as their working directory, and `${PLUGIN_DATA}` points to a writable data folder. [build-plugins](https://antigravity.google/docs/build-plugins)
- **Sync:** plugins installed in the App also appear in the CLI. [plugins](https://antigravity.google/docs/plugins)

## Comparison

| Capability | Codex CLI | Antigravity |
|---|---|---|
| Instructions | `~/.codex/AGENTS.md`; `AGENTS.md` per directory from the repo root down | `~/.gemini/{config/}AGENTS.md`/`GEMINI.md`; `AGENTS.md` and `.agents/rules/*.md` from the workspace up to the repo root |
| Skills | `SKILL.md` in `.agents/skills`, `~/.agents/skills`; `$name` or `/skills` | `SKILL.md` in `.agents/skills`, `~/.gemini/config/skills`, `~/.agents/skills`; `/name` |
| Blocking pre-hook | Yes: `PreToolUse` with `Bash` or `apply_patch` matchers; JSON deny or exit 2. Needs trust review | Yes: `PreToolUse` with `run_command` or `write_file` or `edit_file` matchers; exit 0 with `deny`. Fails open on errors |
| Post-write hook | `PostToolUse` with `additionalContext` or a block message | `PostToolUse` that can only rewrite the result (`overwriteResult`) |
| Native deny layer | Permission profile path set to `read`; sandbox; `.rules` | `deny` list (`write_file`, `command`); terminal sandbox |
| Subagents | TOML files in `~/.codex/agents/`, `.codex/agents/` | Markdown files in `~/.gemini/config/agents/`, `.agents/agents/` |
| MCP | `[mcp_servers]` in `config.toml`; `codex mcp add` | `mcp_config.json`; `agy mcp add`; HTTP servers must be Streamable HTTP |
| Browser | No built-in browser in the CLI; use an MCP server | Built-in `/browser` subagent |
| Installer | `codex plugin marketplace add` plus `codex plugin add/remove` (no agents in plugins) | `agy plugin install/uninstall/enable/disable` (plugins carry everything) |

## Implications for the plan, inferred and not vendor-stated

- **Install the repo-guard at user level.** Use `~/.codex/hooks.json` or a plugin for Codex, and `~/.gemini/config/hooks.json` or a plugin for Antigravity. Codex skips project hooks in untrusted projects, and the Antigravity App blocks them in Restricted Mode.
- **Write one Node guard script for both agents.** It should read both input shapes:
  - Codex: snake_case fields, with `tool_input.command` holding either a shell command or patch text.
  - Antigravity: camelCase fields, with `toolCall.args.CommandLine` or `toolCall.args.Path`.

  It must exit 0 with a deny response even when it fails internally. That satisfies Antigravity's fail-open rule and is harmless on Codex.
- **The terminology lint misses shell writes on both agents.** A command such as `cat > file` in `run_command` or `Bash` writes a file without triggering the write-tool matcher. Scope the lint to the write and edit tools, and record this gap.

## Unresolved

1. Codex: where hook trust is stored, and whether an installer can legitimately pre-approve its hooks. Today that is possible only through managed `requirements.toml` or the single-run bypass flag.
2. Codex: whether a local `PreToolUse` crash or timeout fails open. The docs say so only for cloud orchestration.
3. Codex: whether a permission profile's `read` rule also stops `apply_patch` edits, or only shell commands.
4. Codex: the Windows path for user skills (`$HOME/.agents/skills`), and whether legacy `~/.codex/prompts` still works. Neither is documented.
5. Codex: the plugin marketplace file paths and the cache path come from a fetched summary. The CLI commands were checked in source; these paths were not checked against the raw docs.
6. Antigravity App: where global permission rules are saved on disk. Only the Settings UI is documented. Also not confirmed: whether global `hooks.json` needs a trust step.
7. Antigravity IDE 2.10.0 documents fewer locations than the App and CLI. It lists no plugin-level hooks and does not list `~/.agents/skills`. Feature parity needs a live test.
8. Which Backlog MCP server to use, and its transport and authentication, was not researched. It must offer stdio or Streamable HTTP to work with Antigravity.
