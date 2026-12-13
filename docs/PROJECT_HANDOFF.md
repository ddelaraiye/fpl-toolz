# Project Handoff — FPL Toolz

**Repository:** [ddelaraiye/fpl-toolz](https://github.com/ddelaraiye/fpl-toolz)  
**Product:** Fantasy Premier League decision-support tool  
**Status date:** 2026-12-14

## Product intent

FPL Toolz is an evidence-led FPL assistant: ingest official FPL data, analyse the user's squad, surface captain/transfer/lineup/chip options, explain the underlying factors and learn from historical outcomes. It is a recommendation system, not an account automation tool. The human manager remains the final decision-maker.

The original architecture states the governing rule clearly: decisions come from the official FPL API; news, community opinion and scouting remain with the human. The tool must not write to FPL.

## Two implementation lines

### V1 — CLI Decision Engine
- Supplied local repository snapshot: `fpl-tool/`.
- Root commit: `50a4a463b4d4d51bee750e76981a35f5906ffe3d` — “V1.0: Core CLI Decision Engine complete” (2026-10-29).
- The local Git history contains one root commit.
- The snapshot includes the CLI modules, V1 architecture/specification material, local state and a V1 backlog.
- Its origin URL points to `ddelaraiye/fpl-toolz`, but this commit is not in the V2 snapshot's Git object database and is not an ancestor of the current remote branch.

### V2 — Streamlit Command Center
- Supplied local repository snapshot: `fpl-toolz-v2/`.
- Five-commit history from `0c45eeeb` (V2.0) through `b2a0697` (V2.2.1).
- Current GitHub `main` is `b2a069756f322a981804b4f575119ab22a054e72`.
- The local V2 snapshot's `app.py`, `ui_engine.py` and `.gitignore` blob hashes match the remote `main` tree.
- The remote tree contains eight tracked files: `.gitignore`, `app.py`, `auto_sub.py`, `fixture_swing.py`, `h2h_adjuster.py`, `requirements.txt`, `ui_engine.py`, `value_tracker.py`.
- The remote repository has no README or committed test suite at this baseline.

**Important:** V1 and V2 are separate Git histories, despite sharing an origin URL. V2's specification describes V1 as an untouched advanced path, but the supplied Git histories do not demonstrate a shared lineage or a single integrated release. Preserve both snapshots until their intended relationship is explicitly decided.

## V1 architecture

The V1 architecture document defines:
- Official FPL API as the data authority.
- A layered structure: CLI presentation, analysis/application modules, `fpl_api.py` engine, public API data and local state.
- Three-tier squad resolution: authenticated my-team read, deadline-locked public picks walk-back, then local cache.
- A separation between the manual pre-deadline preview squad and actual played picks.
- A rule-based feedback loop using historical team/player outcomes, with ML deferred until enough season data exists.

The uploaded local V1 snapshot is the source for the CLI architecture. It is not currently published in the remote V2 branch.

## V2 architecture

The V2 specification describes a Streamlit single-page Command Center with:
- `ui_engine.py` as the data, squad-resolution, projection, captaincy, transfer and state engine.
- Separate modules for H2H adjustment, auto-sub simulation, fixture swings and squad value.
- Dashboard, Advanced Analytics, Post-GW Review and Squad Sync experiences.
- A three-layer squad resolver: API-locked picks, local pre-deadline seed, then previous locked picks.
- A CSV data hook for later model training; no trained ML predictor is present.

V2 is a standalone reimplementation of much of the V1 decision logic, not a shared Python package imported from V1.

## Current implementation state

### Present in V2 source
- Public FPL API ingestion with TTL cache and stale-cache fallback.
- Dynamic opponent form adjustment and multi-gameweek fixture mapping.
- Squad resolution and pre-deadline Squad Sync.
- Five-factor captain ranking.
- Formation-constrained XI selection and bench ordering.
- Transfer market scan, value floor and hit-cost logic.
- Chip ledger, price alerts and price snapshots.
- DefCon adjustment, fixture swing detection, H2H display table and squad value summary.
- Post-GW data logging hook; no predictive model.
- Streamlit Command Center UI.

### Evidence limitations
- Neither supplied implementation contains a dedicated automated test suite.
- V1's `check.py` is an import/entrypoint gate, not a behavioral test suite.
- V2's `SPEC_V2.md` records pre-delivery manual validation on 2026-10-30, but the tests and AppTest harness are not included.
- Python compilation passed for the supplied V1 and V2 source snapshots.
- The source archive contains local docs/backlogs and generated state not committed to the remote repository.
- Do not treat historical live-API validation as a fresh run.

## Backlog control

Two distinct master backlogs were supplied:
- V1: `FPL_TOOLZ_BACKLOG.md`.
- V2: `FPL-TOOLZ_BACKLOG.md`.

They share core concerns but diverge materially. V2 adds more engine, UI, AI, mobile and autonomous-agent ambitions. They are not one canonical ordered backlog and their status labels are not uniformly evidenced. Use [Backlog Reconciliation](BACKLOG_RECONCILIATION.md) as the source-grounded bridge. Do not merge the two lists by renumbering alone.

The V2 local archive also contains `README_V2.md`, `SPEC_V2.md`, `VALIDATION.md`, a backlog and other working notes that are ignored by the current `*.md` rule. They were not part of the remote baseline at the time of inspection.

## Security and local state

The uploaded V1 archive included a populated local configuration file and generated account/team state. Those are not part of the GitHub repository and must never be committed or copied into project documentation. Treat credentials contained in that upload as exposed and rotate them. The V1 and V2 archives also contain local state files that should be excluded from future source bundles unless a specific, redacted fixture is needed.

## Recommended sequence

1. Rotate any exposed FPL credentials and remove them from local configuration; use a redacted `config.example.py` only.
2. Preserve the V1 CLI snapshot as a separate historical source line. Decide whether V1 is a maintained companion, archived predecessor or intended future package.
3. Add focused regression tests for the confirmed V1 and V2 defects in the technical audit.
4. Fix correctness defects before adding more AI, mobile or autonomous-agent scope.
5. Reconcile formula definitions and data units across the two implementations.
6. Restore version-controlled project documentation and pin dependencies.
7. Only after correctness and tests are stable, prioritise backlog enhancements by user value and evidence.

## Scope and authority
This handoff is documentation and audit only. No FPL API calls, account authentication, account mutations, formula changes, UI changes or deployment were performed.
