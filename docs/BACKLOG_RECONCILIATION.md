# FPL Toolz — Backlog Reconciliation

**Source date:** 2026-12-14  
**Inputs:** `FPL_TOOLZ_BACKLOG.md` from V1 and `FPL-TOOLZ_BACKLOG.md` from V2, checked against both supplied code snapshots.

This document is a bridge between two backlogs, not a silent rewrite of either. Preserve the original files as historical inputs until the owner chooses a canonical backlog.

## 1. Shared core-engine items

| Concern | V1 backlog | V2 backlog | Source check | Current disposition |
|---|---|---|---|---|
| API form vs custom form | 1.1 | 1.1 | V2 `baseline_ppg()` uses API form only when minutes ≥90 and form >0; otherwise position floor. V1 CLI has separate form scoring. | Reassess by implementation; not one shared function |
| Ownership bias | 1.2 | 1.2 | V2 weights remain fixture .35, form .25, underlying .20, role .10, ownership .10. | Pending decision; do not change frozen weights without approval |
| Minutes-risk penalty | 1.3 | 1.3 | No `minutes_factor` found in supplied code. | Not implemented |
| BGW horizon treatment | 1.4 | 1.4 | V2 projection averages fixture rows; a blank gameweek is not represented as a zero-point week in the mean. | Defect candidate; define horizon denominator first |
| Ceiling/floor transparency | 1.5 | 1.5 | No explicit ceiling/floor label found. | Not implemented |
| Team-dependency injury penalty | 1.6 | 1.6 marked “Implemented” in V2 | No `get_team_penalties` implementation found in either source snapshot. | Status claim unsupported; treat as not implemented |
| H2H adjustment | 1.7 | No same-numbered item | V2 H2H display exists, but the projection calls receive no home-team ID from `fixtures_map()`; see audit. | Present in UI, ineffective in scoring |
| Core-price defender exception | — | 1.8 | V1 `plan.py` contains `CORE_PRICE = 8.0`; no corresponding V2 implementation found. | V1-only candidate |
| Recency baseline | — | 1.11 | No weighted season/form baseline found. | Not implemented |
| Team xG/xGC context | — | 1.12 | No xG/xGC integration found. | Not implemented |
| Home/away split | — | 1.13 | No separate home/away team-form model found. | Not implemented |
| Talent Gravity | — | 1.14 | No price-tier projection multiplier found. | Not implemented |
| Purchase/sell-price rule | — | 1.15 | No purchase-price tracking in the supplied V2 seed schema. | Not implemented |
| MID DefCon | — | 1.16 | V2 DefCon bonus is applied to defenders only. | Not implemented |
| Wildcard evaluator | — | 1.17 | Wildcard active mode surfaces market buys; no squad-wide wildcard evaluator found. | Partially addressed, not implemented as specified |
| Pep/rotation penalty | — | 1.18 | No club-specific rotation penalty found. | Not implemented |
| Exponential form decay | — | 1.19 | No exponential decay model found. | Not implemented |
| Regret Radar | — | 1.20 | No global non-owned top-scorer alert found. | Not implemented |
| Global Captain Scan | — | 1.21 | V2 captain board ranks the user's resolved squad only. | Not implemented |

## 2. Shared UI items

| Concern | V1 backlog | V2 backlog | Source check | Current disposition |
|---|---|---|---|---|
| Eye-test player lock | 2.1 | 2.1 | No lock-player override found. | Not implemented |
| Auto-sub ordering/simulation | 2.2 | 2.2 | `auto_sub.py` exists but app does not call it; app has a separate one-starter inline simulation. | Partially implemented; reconcile to one engine |
| Watchlist price alerts | 2.3 | 2.3 | Alerts are built from squad rows; no watchlist integration found. | Not implemented |
| F5 persistence | 2.4 | 2.4 | No `st.query_params` persistence found. | Not implemented |
| Transfer alternatives dropdown | 2.5 | 2.5 | UI/source review required; backlog claims remain unverified. | Not verified |
| Streamlit fragments | 2.6 | 2.6 | No `@st.fragment` found. | Not implemented |
| Wildcard active state | 2.7 | 2.7 | V2 market scan does show top buys when wildcard is active. | Implemented in V2 in basic form |
| Sell reason | 2.8 | 2.8 | Transfer output has a reason string, but no separate explicit sell-reason field. | Partially implemented |
| Colorblind fixture cues | 2.9 | 2.9 | Squares use color-only class styling without embedded letter labels. | Not implemented |
| Jargon tooltips | 2.10 | 2.10 | No comprehensive help/tooltips found. | Not implemented |
| Data freshness timestamp | 2.11 | 2.11 | TTL cache exists, but no explicit data-fetched timestamp/stale warning in UI. | Partially implemented |
| Demo-team onboarding | 2.12 | 2.12 | No demo-team flow found. | Not implemented |
| Visual pitch | 2.13 | 2.13 | V2 app includes visual pitch/player cards. | Implemented |
| Mobile adaptation | 2.14 | 2.14 | No tested responsive layout evidence supplied. | Unverified |
| Post-GW chart | 2.15 | 2.15 | Custom trajectory bars exist; not the requested Streamlit line chart. | Implemented differently |
| Form watchlist | V2 2.16 | — | No global form watchlist found. | Not implemented |
| Template/differential filter | V2 2.18 | — | No ownership-mode filter found. | Not implemented |
| GW Sniper | V2 2.19 | — | No single-GW global XI tab found. | Not implemented |

## 3. Architecture, AI, mobile and autonomous-agent items

| Concern | Backlog | Source check | Current disposition |
|---|---|---|---|
| PWA | V1 3.1 | No manifest or service-worker implementation found. | Not implemented |
| API rate-limit degradation | V1 3.2 | V2 returns stale TTL cache on request failure, but no freshness age or UI warning is surfaced. | Partially implemented |
| ML log persistence | V1 3.3 | CSV hook writes local/temp state; no durable remote store. | Known limitation |
| Dependency pinning | V1 3.4 / V2 requirements | Minimum versions only. | Not implemented |
| Dynamic FDR / 5-GW horizon | V1 3.5 | V2 has team-form adjustment and multi-GW fixture mapping. | Implemented in basic form; BGW mean issue remains |
| Trained ML predictor | V1 4.1 | V2 logs prediction/actual rows; no trained model. | Data hook only |
| Pep rotation pattern | V1 4.2 | No ML predictor. | Not implemented |
| AI explainer/context engine | V2 3.6–3.7 | No LLM or news ingestion integration. | Future concept |
| FastAPI backend / database / push / workers / Android | V2 4.1–4.6 | No backend/mobile code in current V2 repo. | Future architecture |
| Monte Carlo / autopilot / price sniper / behavioral agent / multi-league | V2 5.1–5.5 | No corresponding implementation found. | Future concepts |

## 4. V1 maintenance items

| Item | V1 backlog | Source check | Disposition |
|---|---|---|---|
| CLI menu mapping | 5.1 | Confirmed: `r` and `s` pass function/description arguments in the wrong order. | Confirmed defect |
| Bench Boost score | 5.2 | Confirmed unit/model mismatch: composite captaincy score is summed and displayed as bench points. | Confirmed defect; backlog's divide-by-10 fix is insufficient |
| Captain/vice same-fixture warning | 5.3 | Warning text and proposed replacement need FPL rule validation. | Product-rule review; do not auto-edit |

## 5. Reconciliation rules
- Do not delete either source backlog.
- Do not treat “Implemented” labels as verified without matching code and tests.
- Do not carry V1-only module names into V2 tasks without a V2 target and migration design.
- Add a source reference and acceptance test to every promoted backlog item.
- Prioritise correctness defects before AI/mobile/autonomous-agent scope.
