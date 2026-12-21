---
title: Plan the ck-testing-kit implementation
date: 2026-12-21
summary: "Design agreed, 10-phase plan written, red-team review applied 15 findings before any code exists."
---

# Plan the ck-testing-kit implementation

## What happened

- Reviewed an existing, much larger workflow plugin against four needs (ticket analysis, test case generation, replayable automated tests, locked terminology) and chose to build a smaller kit instead.
- Agreed a smaller design and recorded it in `docs/design.md`; added `README.md`, `LICENSE` (PolyForm Noncommercial 1.0.0), `NOTICE`, and a `commit-msg` hook that rejects AI agent attribution.
- Wrote the implementation plan at `plans/261221-0243-implement-ck-testing-kit/` (10 phases, about 24 days).
- Two research passes settled what the design listed as unverified: Codex and Antigravity both support blocking pre-tool hooks; Node 22 is the oldest supported LTS; `xlsx-populate` is the first choice for Excel, pending a round-trip spike.
- Four red-team reviewers returned 40 findings, 15 after deduplication, all accepted and applied.

## What the review changed

- The first draft's guard would have denied the kit's own CLI inside a source repo, and its repo list was editable by the agent it guards. Phase 3 now has an allow rule for kit commands, protected control files, secret-path read rules and a Backlog tool allowlist.
- Hooks pointed at a bundle with no fixed location. Installs now copy it to `<kit-home>/bin/<version>/` and write an absolute Node path and `--home` into each hook command.
- Phase 8 used Phase 7 artifacts without depending on it. The order is now linear from Phase 5 on.
- Replay would have kept passing against an edited test case. `state.json` now stores a case hash.

## Decisions

- Web applications only; per-case data setup (`web` or `manual`) with a consolidated data request for testers.
- Output language is a project setting; kit home is `~/.ck-testing`.
- The kit prints the native deny rules of Codex and Antigravity and never writes their permission configuration.
- `ck-test-kit initial` installs dependencies; `init` runs it as its last step.

## Next steps

- Confirm the command name: `ck-test-kit initial` or a second binary `ck-testing`.
- Start Phase 1 (scaffold) when the user approves implementation.
- Three spikes gate later phases: xlsx round-trip (Phase 6), spec module resolution (Phase 7), recorded hook input from each agent (Phases 3 and 9).

> Historical work record — not durable authority. Prefer docs/specs/ADRs for current decisions.
