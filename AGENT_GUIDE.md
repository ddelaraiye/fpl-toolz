# Agent Guide — FPL Toolz

Read before planning or editing.

## Read order
1. `README.md`
2. `docs/PROJECT_HANDOFF.md`
3. `docs/TECHNICAL_AUDIT.md`
4. `docs/BACKLOG_RECONCILIATION.md`
5. Inspect the current branch, source, ignored/untracked files, state files and tests.
6. Read the original backlog and project conversation records where available. Separate owner decisions, proposals and reported implementation.

## Product invariants
- Official FPL public API is the upstream source of truth.
- The tool is advisory and read-only with respect to the FPL account. Never submit transfers, captain changes, chips or lineups.
- Keep the manager responsible for team news, press conferences and final decisions.
- Recommendations must expose their evidence, uncertainty and data freshness.
- Do not silently change frozen formulas; classify proposed changes as environment correction, additive feature or specification defect.
- Do not treat a composite ranking score as projected FPL points.
- Blank gameweeks and double gameweeks must be represented explicitly in horizon calculations.
- Local JSON/CSV state is not durable on ephemeral cloud filesystems; state limitations must be visible.

## Security
- Never commit `config.py`, `.env`, credentials, session cookies, private team exports or local account state.
- Use only public endpoints unless a separately approved, secure authentication design exists.
- Never copy secrets from local files into issues, logs, documentation or code.
- Do not execute account-mutating operations.

## Engineering rules
- Preserve the V1 CLI snapshot separately until its history and relationship to V2 are reconciled. Do not force-merge unrelated Git histories.
- Add regression tests for every confirmed formula or selection defect before changing engine behavior.
- Keep the UI thin; business rules belong in testable engine functions.
- Pin runtime dependencies for reproducible deployment.
- Treat the backlog as candidate work, not proof that a feature is implemented or approved.
- Inspect the exact source before resolving a backlog item.
- Record branch/commit, changed files, commands, test output and limitations.
- Do not claim a test passed unless it was run.
