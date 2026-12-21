---
phase: 9
title: "Phase 9: Codex and Antigravity targets"
status: todo
priority: P2
effort: "3d"
dependencies: [8]
---

# Phase 9: Codex and Antigravity targets

## Overview

Add the `codex` and `antigravity` install targets: their hook adapters on top of the shared guard and lint cores, and their skill, subagent and MCP placement. The kit writes no permission configuration of either agent; it prints the native rules the user can add as a second layer.

## Context

- [Research: Codex and Antigravity](./research/researcher-01-codex-antigravity.md)
- [Phase 3](./phase-03-repo-guard-hook.md) (adapter contract), [Phase 8](./phase-08-installer-cli.md) (target registry, stable bundle)

## Requirements

### Shared

- [ ] `guard.decide()` and the lint core are not modified; each agent is one adapter module plus one install module.
- [ ] Skills are installed once in the Agent Skills format both agents read, built with the stable bundle path (Phase 4 `skill-build.ts`). Skill text contains no Claude-only syntax; anything agent-specific sits in a short per-agent preface generated at install time.
- [ ] The bundle the hooks run is `<kit-home>/bin/<version>/ck.mjs`, and a copy ships inside each plugin folder. Hook commands use the absolute Node path and `--home <abs>` (Phase 8). <!-- Red Team: finding 3 -->
- [ ] Each agent gets the same four hook registrations as Claude Code: guard before shell, file-write, file-read and Backlog tools; lint after a write; locked terms at session start. <!-- Red Team: findings 8, 10, 15 -->
- [ ] **Second layer, print only.** `init` and `doctor` print, per agent, the native rules the user may add: a deny rule for each protected repo, and an allow rule for the kit home so the agent's sandbox does not block the kit's own files. The kit never writes them. `doctor` prints them again whenever the protected repo list has changed since they were last printed. <!-- Red Team: findings 11, 13 — decided by the user 2026-12-21 -->

### Codex

- [ ] Hooks: `PreToolUse` with matcher `Bash|apply_patch|Edit|Write|Read|mcp__backlog__.*`. For `apply_patch` the adapter extracts the target paths from the patch headers in `tool_input.command`. Denial is `permissionDecision: "deny"`. The entry point is wrapped so any internal error also prints a deny.
- [ ] Lint: `PostToolUse` returning `additionalContext`. Session start: `SessionStart`.
- [ ] Install: a plugin from a local marketplace under `<kit-home>/bin/<version>/targets/codex` (`codex plugin marketplace add <path>`, `codex plugin add ck-testing-kit@<marketplace>`) for skills, hooks and MCP; the two subagents as TOML files copied to `~/.codex/agents/`, because Codex plugins cannot carry agents.
- [ ] After install and after every update the CLI tells the user to review and trust the hooks in `/hooks`; a hook does not run before that.
- [ ] Printed rules: a permission profile marking each protected repo `read` and the kit home writable, with the note that a profile cannot be combined with an existing `sandbox_mode`.
- [ ] Browser: Codex CLI has no built-in browser. `run` works through `playwright-cli` in the shell, so no browser MCP server is required.

### Antigravity

- [ ] Hooks: `PreToolUse` on `run_command`, `write_file`, `edit_file`, `read_file` and the Backlog MCP tools, reading `toolCall.args.CommandLine` / `Path`. The adapter always exits 0 and prints `{"decision":"deny", …}` on a block **and on any internal error**, because user-level hooks fail open.
- [ ] Lint: `PostToolUse` answers with `overwriteResult` built from the **original result plus the warnings**, so the agent still sees the tool output. Session start: `SessionStart`. <!-- Red Team: finding 15 -->
- [ ] Install: one plugin folder at `~/.gemini/config/plugins/ck-testing-kit/` carrying the bundle, skills, agents, `hooks.json` and `mcp_config.json`, installed with `agy plugin install <dir>` when the CLI exists, by folder copy otherwise.
- [ ] Printed rules: `write_file(<repo>)` deny per protected repo and a `write_file(<kit-home>)` allow, with where to add them (the CLI settings file, or Settings in the App).

## Files to Create / Modify

- Create: `src/agents/codex.ts`, `src/agents/antigravity.ts`
- Create: `src/guard/patch-paths.ts` (paths from a Codex patch)
- Create: `src/install/codex.ts`, `src/install/antigravity.ts`, `src/install/native-rules.ts` (rule text per agent; prints, never writes)
- Create: `targets/codex/` (plugin manifest, `hooks/hooks.json`, agent TOML templates), `targets/antigravity/` (`plugin.json`, `hooks.json`, agent Markdown)
- Modify: `src/install/targets.ts`, `src/doctor/checks.ts`, `src/cli/guard.ts`, `src/cli/term.ts`, `src/cli/session-start.ts` (accept `--agent codex|antigravity`)
- Create: `test/guard-codex-adapter.test.mjs`, `test/guard-antigravity-adapter.test.mjs`, `test/lint-antigravity-result.test.mjs`, `test/patch-paths.test.mjs`, `test/install-codex.test.mjs`, `test/install-antigravity.test.mjs`, `test/fixtures/hook-events/codex/`, `test/fixtures/hook-events/antigravity/`

## Implementation Steps

1. Capture real hook input from each agent (a logging hook in a scratch project) for shell, write, read, MCP, post-write and session-start events; save the samples as fixtures. Do not write the adapters from documentation alone.
2. Implement `patch-paths.ts` with fixtures for add, update, delete and move patches.
3. Implement `agents/codex.ts` and `agents/antigravity.ts`; run the full `guard-cases.json` table through each adapter.
4. Wrap both entry points so that an exception, a timeout guard at 80% of the hook timeout, and malformed input all print a deny.
5. Review the five skills for Claude-only wording (`$ARGUMENTS`, subagent invocation syntax) and write the per-agent prefaces.
6. Implement `install/codex.ts` and `install/antigravity.ts` against temp homes; record every file and external record in the manifest. Verify the generated plugin layout against each CLI's own `--help` and behaviour before fixing it.
7. Implement `native-rules.ts` and the `doctor` drift notice.
8. Extend `doctor` for both agents: plugin present and enabled; agent version; the hook-as-registered check of Phase 8; and a **live canary** where the agent offers a non-interactive run (`codex exec`, `agy`): ask the agent to run a harmless marker command the guard must deny. When no canary can run, the check reports "not verified — check manually", never green. <!-- Red Team: finding 3 -->
9. Live check on each agent: install; start a session inside a protected repo; attempt a commit, an edit, a read of a saved session and a Backlog write; then run `analyze`, `testcase` and one `run` on a ticket. Record what the agent's sandbox blocked, if anything. <!-- Red Team: finding 13 -->
10. Update `README.md`: real install locations, the Codex trust step, the printed second-layer rules, and the level of support per agent found in step 9.

## Todo

- [ ] Recorded hook input fixtures from both agents
- [ ] Codex adapter with patch path extraction
- [ ] Antigravity adapter with fail-closed wrapper
- [ ] Lint result handling and session-start on both agents
- [ ] Per-agent skill prefaces
- [ ] Codex install module and agent TOML files
- [ ] Antigravity plugin and install module
- [ ] Printed native rules and drift notice
- [ ] `doctor` checks with live canary
- [ ] Live verification including `testcase` and `run`

## Success Criteria

- `guard-cases.json` passes through all three adapters with identical verdicts.
- Live, on each agent, in a session started inside a protected repo: `git commit`, a file edit, a read of a saved session and a Backlog write are blocked; `git fetch` and the kit's own commands pass; a lint warning reaches the agent after a bad report line and the tool output is still visible.
- Antigravity: a guard forced to throw still blocks the tool call; with `node` absent from the hook's PATH the hook still runs, because the command holds the absolute Node path.
- `analyze`, `testcase` and one `run` complete on each agent, or the README states exactly which step is unsupported and why.
- `uninstall --target codex` and `--target antigravity` remove everything the manifest lists and nothing else; no permission or sandbox file of either agent was modified at any point.
- `git diff` shows no change in `src/guard/decide.ts` or `src/term/lint.ts` from this phase.

## Risk Assessment

- **Codex hook trust cannot be pre-approved by an installer** and where it is stored is unknown. Signal: hooks silently do not run after install or update. Response: `init` and `update` end with the trust instruction; the `doctor` canary detects it.
- **Whether a crashed local Codex hook fails open is not confirmed.** Response: the catch-all deny wrapper; the printed permission profile is the user's backstop.
- **The agent's sandbox blocks writes to the kit home.** Signal: step 9 shows permission errors on `report init` or `run`. Response: the printed allow rule; if the user will not add it, that agent is documented as supporting `analyze` only with a kit home inside an allowed folder. Ask the user before reducing support.
- **Antigravity IDE supports fewer locations than the App and CLI.** Signal: skills or hooks do not load in the IDE. Response: 0.1 supports the App and CLI; the IDE is listed as unsupported in the README until tested.
- **Details taken from a fetched summary** (Codex marketplace file path, cache path, enable key). Signal: `codex plugin add` fails with the generated layout. Response: step 6 verifies against the installed CLI before the layout is fixed.
- **Without the native rules the hook is the only layer** on these two agents, and neither vendor calls hooks a full enforcement boundary. Response: this is the user's decision; the README says so plainly and `doctor` keeps printing the rules.
