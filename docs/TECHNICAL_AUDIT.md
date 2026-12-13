# FPL Toolz — Technical Audit

**Audit date:** 2026-12-14  
**Source:** Uploaded V1 and V2 repository snapshots; V2 compared with GitHub `main` at `b2a0697`.  
**Scope:** Static source review, safe local checks and backlog-to-code verification. No live FPL API or account actions.

## Verification performed
- Python `compileall` completed for both supplied source trees.
- V1 and V2 Git histories inspected; the V1 root commit is not present in the V2 object database.
- V2 source blob hashes for `app.py`, `ui_engine.py` and `.gitignore` match the remote `main` tree.
- No dedicated automated test suite is present in either supplied snapshot.
- No live API requests, login attempts or FPL account writes were made.

## Confirmed findings

### FPL-V1-01 — CLI Review and Setup shortcuts are wired incorrectly
**Severity:** High · **Confidence:** Confirmed

In `main.py`, `run_module(module_name, func_name, description)` expects the function name second and description third. The `r` and `s` branches pass those values in the opposite order. Pressing either shortcut attempts to look up the description string as a function and skips the intended action.

**Required correction:** Fix argument order and add a menu dispatch test for `w`, `r`, `s` and numeric choices.

### FPL-V1-02 — Bench Boost sums a ranking score, not FPL points
**Severity:** High · **Confidence:** Confirmed

`player_gw_projection()` calls `calculate_captain_score()`. That function computes a composite score from form, ICT and points-per-game, multiplied by an FDR factor. `get_optimal_bb_gw()` then sums the four lowest player scores as the bench projection. This is not an expected-points model, so the displayed Bench Boost value is not in FPL points. The backlog's proposed “divide by 10” fix is not mathematically justified.

**Required correction:** Create a separate per-player expected-points projection using explicit FPL point units and fixture count; use it for Bench Boost. Keep captaincy/TC ranking scores separate. Test BGW, SGW, DGW and availability cases.

### FPL-V2-01 — Explicit 0% availability can become 100%
**Severity:** Critical · **Confidence:** Confirmed by direct function call

Both `health_weight()` and `bench_reliability()` use:
`chance_of_playing_next_round or chance_of_playing_this_round`.

Because zero is falsy, an explicit 0% next-round value can fall through to a missing current-round value and be interpreted as unknown/100%. A direct call to `health_weight({"chance_of_playing_next_round": 0, "chance_of_playing_this_round": None})` returned `1.0`.

**Required correction:** Distinguish `None` from numeric zero. Add tests for 0, 25, 50, 75, 100 and both fields absent.

### FPL-V2-02 — H2H modifier is not connected to fixture data
**Severity:** High · **Confidence:** Confirmed by source shape

`fixtures_map()` emits `gw`, `opp`, `opp_short`, `ha` and `fdr`; it does not emit `team_h_id`. Both `project_player()` and `captain_score()` call the H2H function with `fx.get("team_h_id", 0)`. The default zero causes `h2h_modifier_for()` to return no adjustment. The UI can display H2H CSV rows while projections do not consume the data.

There is a second matching defect in `h2h_adjuster.py`: it accepts any intersection between the requested team pair and a CSV pair rather than requiring the two teams to match the same fixture.

**Required correction:** Carry explicit home/away team IDs and player-team context in the fixture record; match exact unordered pairs; add tests proving a non-zero H2H row changes the expected player's FDR and that unrelated rows do not match.

### FPL-V2-03 — Squad Sync captain and vice choices are not applied
**Severity:** High · **Confidence:** Confirmed by source flow

The Squad Sync UI captures `captain_id` and `vice_id` in `st.session_state.override_seed`, but `run_engine()` does not use either field when producing `captain` and `vice`; it selects the top two model-ranked `cap_rows`. The call to `save_seed()` also omits the selected captain and vice IDs. The UI reports the selected names as saved even though the analysis/auto-sub path continues to use the model's picks.

**Required correction:** Keep manager selections separate from model recommendations, pass them through the engine output, persist them to the seed and use the selected captain/vice in the auto-sub simulation. Add a round-trip test.

### FPL-V2-04 — Auto-sub implementations are duplicated and inconsistent
**Severity:** High · **Confidence:** Confirmed by source inspection

`app.py` imports `auto_sub` but never calls it. The dashboard implements a separate inline single-starter simulation. The standalone `auto_sub.simulate()` module supports multiple missing starters, but when no legal replacement exists it appends the missing starter back into the XI. That incorrectly counts a player who did not play and can distort later substitutions. The module's `stress_test()` computes a `lost` value but does not return it.

**Required correction:** Choose one tested auto-sub implementation and use it in the UI. Model absent starters as absent when no legal replacement exists; implement bench priority and multiple absences; test official formation constraints.

### FPL-V2-05 — Fixture-swing blank detection can miss blanks
**Severity:** Medium · **Confidence:** Confirmed by algorithm

`fixture_swing.detect()` derives its six-gameweek window from the first fixture returned for a team. If the team has no fixture in the first horizon gameweek, the range begins too late and that blank is not detected. It also uses fixture count as a proxy for gameweek coverage, which is unsafe in double gameweeks.

**Required correction:** Pass the explicit horizon start/end gameweeks; compare against the set of gameweeks with fixtures, not the number of fixture rows.

### FPL-V2-06 — Chip history infers Wildcard from transfer count
**Severity:** Medium · **Confidence:** Confirmed by source inspection

`chips_state()` marks a gameweek as Wildcard when `event_transfers >= 8`. Transfer count alone cannot reliably distinguish a Wildcard from a Free Hit or a large hit/other chip scenario. This can corrupt the local chip ledger.

**Required correction:** Use authoritative chip history when available and require an explicit manager confirmation for unresolved historical cases. Do not infer a specific chip solely from transfer count.

### FPL-V2-07 — No-next-gameweek fallback silently resets to GW1
**Severity:** Medium · **Confidence:** Confirmed

`next_gw_info()` returns GW1 if no event has `is_next`. At season end or during an unexpected API shape, this can make the engine produce a plausible but stale GW1 analysis rather than fail closed.

**Required correction:** Return an explicit unresolved state and ask the UI to explain that no next gameweek is available.

### FPL-V2-08 — Dependencies are not pinned
**Severity:** Medium · **Confidence:** Confirmed

The remote `requirements.txt` uses minimum versions (`pandas>=2.0.0`, `requests>=2.28.0`, `streamlit>=1.30.0`). This allows unreviewed dependency drift.

**Required correction:** Pin a tested compatibility set or use a lockfile and a documented update process.

### FPL-V2-09 — V2 documentation is excluded from Git
**Severity:** Medium · **Confidence:** Confirmed

The remote `.gitignore` contains `*.md`, and the remote tree contains only eight tracked files with no README, specification or validation record. The uploaded V2 archive includes `README_V2.md`, `SPEC_V2.md`, `VALIDATION.md` and the backlog, but they are not part of the remote baseline.

**Required correction:** Decide which docs are canonical and explicitly track them. Do not silently discard the existing ignore decision; make the documentation policy explicit.

## Additional audit notes
- V2's `auto_sub.py` is imported but unused by `app.py`; the UI's inline path handles only one absent starter.
- V2's `health_weight()` and `bench_reliability()` share the zero-value bug.
- V2's H2H tab is a data-display surface; it does not prove H2H is active in scoring.
- The V2 specification is dated 2026-10-30 and calls itself V2.0, while the source history later reaches V2.2.1. Reconcile version/status language.
- V1's `.gitignore` contains the literal line `data/ <-- ADD THIS LINE`; this does not express a clean `data/` ignore rule.
- The V1 same-fixture captain/vice warning and the backlog's proposed replacement both need product-rule review. Do not change the wording without validating the exact FPL vice-captain activation rule.
- The V1 backlog's Bench Boost diagnosis is incomplete: the core defect is a score-unit/model mismatch, not merely an index scaling issue.
- The V2 backlog marks team-dependency injury penalties as “Implemented”; no corresponding `get_team_penalties` implementation was found in either supplied code snapshot.

## Not changed
No application code, formulas, API behavior, account settings, dependencies or runtime configuration were changed during this audit.
