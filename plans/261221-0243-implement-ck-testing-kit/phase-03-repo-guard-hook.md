---
phase: 3
title: "Phase 3: Repo-guard hook"
status: todo
priority: P1
effort: "2.5d"
dependencies: [2]
---

# Phase 3: Repo-guard hook

## Overview

Build the allowlist guard with the decision core shared by all agents, and wire the Claude Code adapter as a `PreToolUse` hook. The guard enforces four things: registered source repos are read-only, the kit's own control files cannot be edited by the agent, secret files cannot be read into the conversation, and Backlog is read-only. Codex and Antigravity adapters reuse the same core in Phase 9.

## Context

- [docs/design.md](../../docs/design.md), section 7
- [Research: Claude plugin and tooling](./research/researcher-02-claude-plugin-tooling.md), section B
- [Research: Codex and Antigravity](./research/researcher-01-codex-antigravity.md), Q3 of both agents

## Threat model

<!-- Red Team: finding 2 -->
The guard protects against two things: accidental changes by the agent, and instructions planted in text the agent reads (Backlog tickets and comments, pages of the application under test) that tell it to change the repo, switch the guard off, post to Backlog or reveal a saved session. It does not protect against the human user, who can always change the kit's configuration from a terminal.

## Requirements

### Source repos are read-only

- [ ] The protected set is the repo list in `guard-repos.json` (Phase 2). Paths outside every protected repo, protected kit file and secret path pass.
- [ ] Paths are canonicalized before any comparison: real path of the nearest existing ancestor plus the remaining segments (so a file that does not exist yet still resolves), forward slashes, and case folding on case-insensitive volumes. <!-- Red Team: finding 9 -->
- [ ] File tools (`Edit`, `Write`, `NotebookEdit`) targeting a source repo are denied. The path field of each tool comes from recorded hook input; a file tool whose path cannot be extracted is denied.
- [ ] Shell commands are parsed into simple commands (split on `;`, `&&`, `||`, `|`, subshells, `cd <dir> &&`, `pushd`, `env -C`, `git -C <dir>`); each one is judged in its effective directory.
- [ ] Git allowlist: `log`, `show`, `diff`, `status`, `grep`, `ls-tree`, `ls-files`, `blame`, `rev-parse`, `cat-file`, `fetch`, `branch` (list, `-d`, `-D`), `remote` (list, `prune`), `config --get`. Every other git subcommand is denied, including `checkout`, `switch` and `pull`.
- [ ] Git options that write files, run programs or retarget the command are denied on every subcommand: `-c`, `--config-env`, `--exec-path`, `--git-dir`, `--work-tree`, any `GIT_*` variable set on the command line, `--output`, `-O` / `--open-files-in-pager`, `--upload-pack`, `--ext-diff`, `--textconv`. <!-- Red Team: finding 9 -->
- [ ] A shell write whose target resolves inside a source repo is denied: redirects, `tee`, `sed -i`, `rm`, `mv`, `cp`, `mkdir`, `touch`, `chmod`, `ln`, `truncate`, `dd of=`.
- [ ] **Fail closed on what the parser cannot understand**, when either the effective directory is inside a source repo **or** the command text contains a protected repo path in any canonical form. This covers interpreter one-liners, script files, `eval`, nested shells deeper than one level, and a write target containing an unexpanded `$VAR`, `$(…)` or backtick. <!-- Red Team: finding 9 -->

### The kit's own commands pass

<!-- Red Team: finding 1 -->
- [ ] The kit CLI is always understood: `ck-test-kit …` and `node <kit bundle path> …`, where the bundle path is the plugin root or `<kit-home>/bin/<version>/ck.mjs`. The CLI already refuses to write into a source repo (Phase 2 `fs-safe`).
- [ ] `playwright` and `playwright-cli` run from `<kit-home>/runtime/` are understood when their config and output paths resolve under the kit home.
- [ ] `guard-cases.json` holds the real command line of every skill step, each run with the working directory inside a protected repo, expected verdict allow.

### Kit control files

<!-- Red Team: finding 2 -->
- [ ] `config.json`, every `project.json`, `guard-repos.json`, `install.json`, the pointer file `~/.ck-testing-home` and `<kit-home>/bin/` cannot be written by file tools or shell commands. They change only through the kit CLI.

### Secret paths

<!-- Red Team: finding 8 -->
- [ ] `<kit-home>/*/auth/**` and every `data-values.yaml` cannot be read: the `Read` tool is denied, and so is any shell command that names such a path (`cat`, `less`, `head`, `tail`, `grep`, `cp`, `base64`, `xxd`, an interpreter, a redirect from it). Only the kit CLI and the Playwright runtime open these files.

### Backlog

<!-- Red Team: finding 10 -->
- [ ] Tools of the `backlog` MCP server are matched by the hook. Tools whose name starts with `get_` or `count_` pass; every other Backlog tool is denied with the reason "Backlog is read-only; hand the text to the user to post".

### Errors and recovery

<!-- Red Team: finding 5 -->
- [ ] An internal error of the guard denies the action.
- [ ] The guard reads only `guard-repos.json`. If that file is missing or unreadable while `install.json` shows an installed target, write-type events are denied with a message naming `ck-test-kit doctor`; read-only events pass.
- [ ] Recovery when the guard blocks everything: the user runs `ck-test-kit guard --disable` in a terminal (refused without a TTY), which creates a marker the guard honours until `ck-test-kit guard --enable` or `doctor --fix`. The denial message prints this command.
- [ ] Every denial states which rule matched and what to do instead, and is appended to `<kit-home>/logs/guard.log` (time, agent, rule, command or path; never file contents).

## Architecture

```
agent hook stdin ──> adapter.parse() ──> { kind: shell | write | read | mcp | other,
                                           command?, paths?, tool?, cwd, result? }
                                              │
                                        guard.decide()  ──> allow | deny(reason, hint)
                                              │
agent hook stdout <── adapter.format() <──────┘
```

Contract that stays stable across agents: the normalized event and the `allow | deny(reason, hint)` result. What changes per agent: field names of the input, tool names, and how a denial is expressed. The normalized event also carries the original tool result for post-tool hooks, which the Antigravity lint needs (Phase 9). Phase 9 proves the contract by adding two adapters without touching `guard.decide()`.

## Files to Create / Modify

- Create: `src/guard/shell-split.ts` (command splitting and effective-directory tracking)
- Create: `src/guard/canon-path.ts` (canonicalization)
- Create: `src/guard/git-rules.ts`, `src/guard/write-rules.ts`, `src/guard/read-rules.ts`, `src/guard/mcp-rules.ts`, `src/guard/kit-rules.ts`
- Create: `src/guard/decide.ts`, `src/guard/log.ts`
- Create: `src/agents/types.ts` (adapter interface), `src/agents/claude.ts`
- Create: `src/cli/guard.ts` (`guard --agent claude` reading the hook JSON on stdin; `guard --disable | --enable`)
- Create: `hooks/hooks.json` (plugin hook registration)
- Create: `test/guard-git.test.mjs`, `test/guard-shell.test.mjs`, `test/guard-paths.test.mjs`, `test/guard-secrets.test.mjs`, `test/guard-mcp.test.mjs`, `test/guard-claude-adapter.test.mjs`
- Create: `test/fixtures/guard-cases.json`, `test/fixtures/hook-events/claude/` (recorded stdin samples per tool)

## Implementation Steps

1. Record real Claude Code hook input for `Bash`, `Edit`, `Write`, `NotebookEdit`, `Read` and one Backlog MCP tool with a logging hook in a scratch project; save the samples as fixtures.
2. Write `guard-cases.json` first: at least 120 rows with the expected verdict, covering the git allowlist and each denied subcommand; `git -C`, `--git-dir`, `-c`, `GIT_DIR=`, `--output`; `cd x && …`, pipes, redirects, heredocs, `xargs`, `sh -c "…"`, `find -exec`, `find -delete`; absolute repo paths used from outside the repo; variable and command-substitution write targets; case-variant, backslash and not-yet-existing paths; symlinks; the kit's own command lines; reads of secret paths; writes to kit control files; Backlog read and write tools.
3. Implement `canon-path.ts` and `shell-split.ts`. Nested `sh -c`, `bash -c`, `eval` and `xargs <cmd>` are unwrapped one level; deeper nesting counts as "not understood".
4. Implement the rule modules against the fixture table.
5. Implement `decide.ts` with the catch-all deny, the registry-unreadable rule and the disable marker; implement `log.ts`.
6. Implement `agents/claude.ts`: read `tool_name`, `tool_input`, `cwd`; answer with `hookSpecificOutput.permissionDecision: "deny"` and the reason, exit 0.
7. Register in `hooks/hooks.json`: `PreToolUse`, matcher `Edit|Write|NotebookEdit|Bash|Read|mcp__backlog__.*`, command `node "${CLAUDE_PLUGIN_ROOT}/dist/ck.mjs" guard --agent claude`, `"onFailure": "block"`, timeout 5 s.
8. Measure the hook start-up time; keep it under 150 ms on the development machine. The guard loads only `guard-repos.json` and the rule modules, not the rest of the CLI.

## Todo

- [ ] Recorded hook input fixtures
- [ ] Fixture table of command lines and expected verdicts
- [ ] Path canonicalization and shell splitter
- [ ] Git, write, read, MCP and kit rules
- [ ] Fail-closed decision core, disable marker and guard log
- [ ] Claude adapter and hook registration
- [ ] Start-up time measured

## Success Criteria

- Every row of `guard-cases.json` gets its expected verdict.
- In a live Claude Code session started **inside a protected repo**, with the plugin loaded from a local path:
  - blocked with a readable reason: `git commit`, `git checkout`, `git diff --output=x`, an `Edit` on a source file, `echo x > file`, `node -e` writing a repo file, `Read` of a saved session file, an `Edit` of `project.json`, a Backlog `add_issue_comment` call;
  - passing: `git fetch`, `git branch -D tmp`, `git show main:README.md`, `ck-test-kit state show`, a write under `~/.ck-testing/<project>/<ticket>/`, a Backlog `get_issue` call.
- Killing the guard process mid-run blocks the tool call (`onFailure: block`).
- With `guard-repos.json` deleted, a write is denied with the `doctor` hint and a read passes; `guard --disable` run by the agent is refused.

## Risk Assessment

- **A write reaches the repo through a path the text does not show** (a variable set in an earlier command or the environment, a script outside the repo). Signal: a fixture or live test writes into the repo. Response: recorded in the README as the limit of a command-string guard; the native deny rule of each agent is the user's second layer (Phase 9 prints it).
- **`onFailure: block` needs Claude Code 2.1.295 or later.** Signal: the key is ignored on an older version. Response: `doctor` (Phase 8) checks the Claude Code version and reports it.
- **The guard blocks legitimate read-only work** (a build or test command that writes caches into the repo). Signal: user reports during acceptance. Response: stop and decide with the user; do not add silent exceptions.
- **The hook runs in every session on the machine**, including unrelated projects. Signal: slow or blocked tool calls elsewhere. Response: outside protected paths the guard exits on the first check; the disable command is the escape hatch; start-up time is measured in step 8.

## Security Considerations

The guard reads command strings and paths, never file contents, and logs no file contents. It cannot stop the human user and does not try to.
