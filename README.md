# ck-testing-kit

A testing kit for AI coding agents. Give it a Backlog ticket key and it analyses the ticket, writes test cases in your own Excel format, runs them in a browser, and replays them later at low token cost. It also keeps defined terms from being translated away.

The kit is an external tool: it installs into Claude Code, Codex or Antigravity and never changes the repository you are testing.

> **Status: design phase.** Nothing is installable yet. The commands below describe the planned interface; see [docs/design.md](docs/design.md) for the full design and its open decisions.

## What it does

| Skill | What you get |
|---|---|
| `analyze` | A report on the ticket: what it asks for, what has to change (with `path:line`), business rules, business conflicts, code logic conflicts, regression risk areas, open questions |
| `testcase` | Test cases generated from the report, exported to Excel in a template you import, or one the kit suggests for the ticket |
| `run` | A first run driven by an agent in the browser, recorded as Playwright specs; later runs replay the specs and call the agent only when a step fails |
| `term` | A per-project glossary of locked terms, with a lint that warns when a term is translated away (for example `yotei` rewritten as "scheduled") |

The steps chain through files: `analyze` → `testcase` → you approve → `run` → re-run after the code changes. Work can stop at any step and continue in another session.

## Safety

- The source repository is read-only. A guard hook blocks edits, commits, pushes and any other git command that changes it; only `git fetch` and deleting local branches are allowed.
- Backlog is read-only. Anything that needs posting is handed to you to post.
- Reports, test cases, specs and results are written to a kit folder outside the source repository.
- Secrets of the test environment never enter the conversation.

## Install

There are four ways to get the kit. All of them are planned, none is published yet.

### 1. CLI (npm)

```bash
npm install -g ck-test-kit
```

```bash
ck-test-kit init --target claude-plugin
```

Or without a global install:

```bash
npx ck-test-kit init --target script all
```

### 2. Install script

For machines without a global npm setup. The script installs the kit for one agent, or for all of them.

```bash
curl -fsSL https://raw.githubusercontent.com/KiOnCloud/ck-testing-kit/main/install.sh | sh -s -- all
```

Replace `all` with `claude`, `codex` or `antigravity`.

### 3. Claude Code plugin

```bash
claude plugin marketplace add KiOnCloud/ck-testing-kit
```

```bash
claude plugin install ck-testing-kit@ck-testing-kit
```

### 4. Source archive

Every release on the [Releases page](https://github.com/KiOnCloud/ck-testing-kit/releases) carries a `.zip` and a `.tar.gz` of the source at that tag. Download one if you want to read or change the kit without git.

## CLI

The command is `ck-test-kit`.

| Command | What it does |
|---|---|
| `init --target claude-plugin` | Installs the kit as a Claude Code plugin |
| `init --target script all\|claude\|codex\|antigravity` | Installs the kit through the install script for one agent, or for all three |
| `update` | Updates every installed target to the latest release of this repository |
| `doctor` | Checks each part of the installation, lists what is unhealthy and how to fix it |
| `uninstall --all` | Removes the kit from every target |
| `uninstall --target claude-plugin\|claude\|codex\|antigravity` | Removes the kit from one target |
| `version` | Shows the installed version |

### Targets

| Target | How the kit is installed |
|---|---|
| `claude-plugin` | Through the Claude Code plugin system: skills, hooks and subagents come as one plugin |
| `claude` | Script install into the Claude Code user folder, without the plugin system |
| `codex` | Script install into the Codex user folder |
| `antigravity` | Script install into the Antigravity user folder |

`uninstall` never deletes your data folder (reports, test cases, glossary, templates).

## Releases

Versions follow [semantic versioning](https://semver.org) and each one is a git tag `vX.Y.Z` with a GitHub Release.

- `0.x` — pre-release. Interfaces may change between minor versions.
- `1.0.0` — the first version that passes the acceptance criteria in the design on a real ticket.

`ck-test-kit update` and `ck-test-kit doctor` compare the installed version against the latest release tag.

## Documentation

- [docs/design.md](docs/design.md) — goals, skills, hooks, data layout, distribution, open decisions.

## Development

Enable the repository git hooks once per clone:

```bash
git config core.hooksPath .githooks
```

The `commit-msg` hook rejects commit messages that credit or link an AI agent.

## License

[PolyForm Noncommercial License 1.0.0](LICENSE). The source is public and may be used, changed and shared for noncommercial purposes only. Commercial use of any kind is not permitted. See [NOTICE](NOTICE).
