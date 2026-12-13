# FPL Toolz

FPL Toolz is a read-only Fantasy Premier League decision-support project. It analyses the official FPL public API and presents recommendations; the manager remains responsible for decisions and all changes on the FPL website.

## Start here
- [Agent Guide](AGENT_GUIDE.md) — mandatory read order, operating boundaries and evidence rules.
- [Project Handoff](docs/PROJECT_HANDOFF.md) — product intent, V1/V2 source lineage and current project state.
- [Technical Audit](docs/TECHNICAL_AUDIT.md) — confirmed defects and verification results.
- [Backlog Reconciliation](docs/BACKLOG_RECONCILIATION.md) — original backlog items checked against the supplied code.

## Current repository state
The GitHub `main` branch is the Streamlit Command Center V2 implementation at `b2a069756f322a981804b4f575119ab22a054e72`. The companion V1 CLI snapshot is preserved in a separate local Git history and is not part of this repository's current ancestry. See the handoff before treating the two as one codebase.

No FPL account write operations, automated transfers, captain changes or lineup submissions are performed by this project.
