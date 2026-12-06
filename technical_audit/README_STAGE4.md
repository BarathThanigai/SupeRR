# PressurePrint — Stage 4

Stage 4 audits the provisional Stage 3 rankings, corrects bowling run accounting, checks temporal and competition coverage, and aggregates ranks across model variants.

## Key correction
The Stage 3 bowling calculation restricted both runs conceded and balls to legal deliveries. Stage 4 correctly includes bowler-conceded runs from all deliveries (including wides/no-balls) in the numerator, while counting only legal deliveries in the denominator. Wicket and dot-ball rates are still based on legal deliveries.

## Final ranking method
- Batters: average rank across eight Stage 3 configurations (primary plus seven alternative pressure/weight/eligibility configurations). If a player is absent from a scenario Top 10, rank 11 is assigned.
- Bowlers: corrected economy model; average capped rank across seven corrected scenarios. Ranks are taken from saved Top 20 scenario files; absence is assigned rank 21.
- Eligibility in the primary model: at least 40 effective pressure balls and at least 8 distinct matches with at least 2 effective pressure balls.

## Main files
- `STAGE4_FINAL_AUDIT_REPORT.md`: full methodology audit, rankings, holdout diagnostics and limitations.
- `outputs/final_top10_batters.csv`: final batter candidate ordering and metrics.
- `outputs/final_top10_bowlers.csv`: corrected final bowler candidate ordering and metrics.
- `outputs/corrected_bowler_sensitivity.csv`: corrected bowler robustness checks.
- `outputs/bowling_correction_impact.csv`: before/after effect of bowling run-accounting correction.
- `outputs/corrected_*_candidate_season_competition.csv`: corrected unique match counts by player, season and competition.
- `outputs/*_candidate_train_holdout.csv`: candidate pressure-adjusted residuals in 2022–24 vs 2025–26.
- `outputs/final_*_match_consistency.csv`: match-level positive rates and match-concentration diagnostics.

## Reproduce
Run the scripts from a Python environment with pandas and numpy installed. The original Stage 3 state file is required at:
`PressurePrint_Stage3/output/delivery_states_pressure_features.csv`

Scripts:
- `correct_bowling_and_coverage.py`
- `bowler_sensitivity.py`
- `holdout_and_loo.py` (the optional leave-one-calendar-year-out section may take several minutes)
- `build_stage4_final.py`

## Limitations
The pressure index is a transparent heuristic, not a calibrated win-probability model. The `other` extras classification remains an inference from the data pattern. The temporal holdout is descriptive, not a clean prospective test, because the model and candidate selection were informed by the full period. Check exact player dropdown availability on Unstop before submission.
