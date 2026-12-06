# PressurePrint — Stage 4 Final Audit & Ranking Refinement

## Executive outcome

Stage 4 found and corrected a material bowling-accounting issue: the earlier model restricted both conceded runs and balls to legal deliveries. Wides/no-balls must contribute to runs conceded but not legal-ball count. The corrected model now includes conceded runs from all deliveries in the numerator and legal deliveries only in the denominator. The bowler rankings below use this corrected calculation.

A second reporting issue was fixed: the earlier season/competition breakdown summed phase-level match counts, which could count the same match more than once. Stage 4 recomputes distinct match counts directly within each player × competition × season slice.

## Final Top 10 batters — rank aggregation

The batting order uses a Borda-style average rank across eight configurations: the primary model and seven Stage 3 alternatives covering pressure ramp, component weights and eligibility. Missing from a scenario Top 10 is assigned rank 11. Primary model metrics are shown for interpretation.

|   final_rank | player              |   primary_rank |   effective_pressure_balls |   weighted_pressure_sr |   personal_lift_pct |   positive_match_rate |   distinct_pressure_matches |   mean_rank |   top10_appearances |
|-------------:|:--------------------|---------------:|---------------------------:|-----------------------:|--------------------:|----------------------:|----------------------------:|------------:|--------------------:|
|            1 | Naman Dhir          |              1 |                   164.255  |                181.687 |           11.985    |              0.857143 |                          21 |       1.125 |                   8 |
|            2 | Suryakumar Yadav    |              2 |                   451.872  |                164.001 |            0.800071 |              0.733333 |                          45 |       2     |                   8 |
|            3 | Tim David           |              3 |                   412.293  |                171.173 |            0.690919 |              0.717391 |                          46 |       3     |                   8 |
|            4 | Sherfane Rutherford |              4 |                   201.8    |                159.388 |           11.8642   |              0.708333 |                          24 |       4.375 |                   8 |
|            5 | Mark Chapman        |              5 |                   201.648  |                151.589 |            9.56691  |              0.761905 |                          21 |       5     |                   8 |
|            6 | Fakhar Zaman        |              6 |                   125.619  |                149.048 |           19.0886   |              0.8      |                          15 |       6.75  |                   7 |
|            7 | Shreyas Iyer        |              7 |                   241.963  |                157.087 |            6.98008  |              0.782609 |                          23 |       8.25  |                   7 |
|            8 | Glenn Maxwell       |              9 |                   168.714  |                161.642 |            1.77335  |              0.75     |                          24 |       8.875 |                   6 |
|            9 | Shai Hope           |              8 |                    78.5659 |                172.293 |           24.839    |              0.75     |                          12 |       8.875 |                   6 |
|           10 | Andre Russell       |             10 |                   352.8    |                163.931 |            1.62565  |              0.675676 |                          37 |       9.75  |                   7 |

## Final Top 10 bowlers — corrected economy + rank aggregation

Bowling rank aggregation uses seven corrected scenarios: primary, two pressure ramps, two eligibility thresholds and two component-weight variants. For scenarios where a player is outside the saved Top 20, rank 21 is assigned. This is a capped-rank robustness summary, not a probability.

|   final_rank | player             |   effective_pressure_balls |   pressure_economy |   personal_economy_improvement_pct |   positive_match_rate |   distinct_pressure_matches |   mean_rank_capped21 |   top10_appearances |
|-------------:|:-------------------|---------------------------:|-------------------:|-----------------------------------:|----------------------:|----------------------------:|---------------------:|--------------------:|
|            1 | Abrar Ahmed        |                   249.319  |            4.85792 |                            40.3877 |              0.791667 |                          24 |              1       |                   7 |
|            2 | Sunil Narine       |                   376.655  |            5.85313 |                            27.7204 |              0.846154 |                          39 |              2       |                   7 |
|            3 | Jasprit Bumrah     |                   418.039  |            6.73862 |                            24.1388 |              0.770833 |                          48 |              3.71429 |                   7 |
|            4 | Mustafizur Rahman  |                   496.429  |            6.85004 |                            29.112  |              0.673469 |                          49 |              4.71429 |                   7 |
|            5 | Jamie Overton      |                   179.322  |            6.5863  |                            35.4955 |              0.631579 |                          19 |              5.71429 |                   7 |
|            6 | Sufiyan Muqeem     |                   111.918  |            5.57431 |                            34.7477 |              0.818182 |                          11 |              6       |                   6 |
|            7 | Varun Chakravarthy |                   633.864  |            7.00319 |                            23.5341 |              0.661017 |                          59 |              7       |                   7 |
|            8 | Shaheen Afridi     |                   185.533  |            7.04844 |                            29.8847 |              0.655172 |                          29 |              8.85714 |                   7 |
|            9 | Salman Mirza       |                    96.0931 |            6.28981 |                            38.9336 |              0.727273 |                          11 |              9.85714 |                   6 |
|           10 | Kuldeep Yadav      |                   522.068  |            7.14937 |                            22.1921 |              0.642857 |                          56 |             10.2857  |                   4 |

## Corrected bowling accounting impact

|   rank |   bowler_id | bowler_name         |   pressure_economy_stage3 |   pressure_reliability_score_stage3 |   pressure_economy_corrected |   pressure_reliability_score_corrected |   effective_pressure_balls |   distinct_pressure_matches |
|-------:|------------:|:--------------------|--------------------------:|------------------------------------:|-----------------------------:|---------------------------------------:|---------------------------:|----------------------------:|
|      1 |        5979 | Abrar Ahmed         |                   4.8487  |                            1.45568  |                      4.85792 |                                1.51929 |                   249.319  |                          24 |
|      2 |         781 | Sunil Narine        |                   5.76359 |                            1.31583  |                      5.85313 |                                1.38926 |                   376.655  |                          39 |
|      3 |       34485 | Sufiyan Muqeem      |                   5.4671  |                            1.24582  |                      5.57431 |                                1.30963 |                   111.918  |                          11 |
|      4 |        2382 | Jamie Overton       |                   6.24137 |                            1.17192  |                      6.5863  |                                1.17685 |                   179.322  |                          19 |
|      5 |        4373 | Mustafizur Rahman   |                   6.55566 |                            1.15275  |                      6.85004 |                                1.19355 |                   496.429  |                          49 |
|      6 |        2933 | Jasprit Bumrah      |                   6.55106 |                            1.15141  |                      6.73862 |                                1.2938  |                   418.039  |                          48 |
|      7 |        6355 | Shaheen Afridi      |                   6.58896 |                            1.06775  |                      7.04844 |                                0.97973 |                   185.533  |                          29 |
|      8 |        8661 | Matheesha Pathirana |                   6.9034  |                            1.0431   |                      8.0146  |                                0.7377  |                   414.31   |                          33 |
|      9 |       20704 | Salman Mirza        |                   6.03639 |                            1.01629  |                      6.28981 |                                1.05578 |                    96.0931 |                          11 |
|     10 |        6256 | Varun Chakravarthy  |                   6.82882 |                            0.965532 |                      7.00319 |                                1.06124 |                   633.864  |                          59 |

The correction leaves Abrar Ahmed, Sunil Narine and Sufiyan Muqeem at the top, but materially increases Matheesha Pathirana’s pressure economy (from 6.90 to 8.01) and moves him out of the corrected Top 10. Mitchell Santner and Kuldeep Yadav become stronger candidates; rank aggregation favors Kuldeep.


## Season and competition coverage

### Batter candidate season/competition exposure

| role   |   striker_id | striker_name        | competition_group   | season   |   effective_pressure_balls |   distinct_matches |
|:-------|-------------:|:--------------------|:--------------------|:---------|---------------------------:|-------------------:|
| Batter |          838 | Glenn Maxwell       | IPL                 | 2022     |                  57.8764   |                  9 |
| Batter |          838 | Glenn Maxwell       | IPL                 | 2023     |                  19.8486   |                 11 |
| Batter |          838 | Glenn Maxwell       | IPL                 | 2024     |                   5.18969  |                  7 |
| Batter |          838 | Glenn Maxwell       | IPL                 | 2025     |                  18.0352   |                  4 |
| Batter |          838 | Glenn Maxwell       | T20I                | 2022     |                  13.1266   |                  8 |
| Batter |          838 | Glenn Maxwell       | T20I                | 2023     |                  27.0095   |                  2 |
| Batter |          838 | Glenn Maxwell       | T20I                | 2024     |                   9.70182  |                  5 |
| Batter |          838 | Glenn Maxwell       | T20I                | 2025     |                  17.926    |                  5 |
| Batter |         1318 | Andre Russell       | IPL                 | 2022     |                 116.179    |                 12 |
| Batter |         1318 | Andre Russell       | IPL                 | 2023     |                  90.6029   |                 12 |
| Batter |         1318 | Andre Russell       | IPL                 | 2024     |                  31.9711   |                  7 |
| Batter |         1318 | Andre Russell       | IPL                 | 2025     |                  46.934    |                 10 |
| Batter |         1318 | Andre Russell       | T20I                | 2023     |                  26.425    |                  4 |
| Batter |         1318 | Andre Russell       | T20I                | 2024     |                  23.9566   |                  4 |
| Batter |         1318 | Andre Russell       | T20I                | 2025     |                  16.7318   |                  2 |
| Batter |         1699 | Suryakumar Yadav    | IPL                 | 2022     |                  83.6936   |                  6 |
| Batter |         1699 | Suryakumar Yadav    | IPL                 | 2023     |                  87.3683   |                 13 |
| Batter |         1699 | Suryakumar Yadav    | IPL                 | 2024     |                  23.2109   |                  5 |
| Batter |         1699 | Suryakumar Yadav    | IPL                 | 2025     |                  67.4379   |                 10 |
| Batter |         1699 | Suryakumar Yadav    | IPL                 | 2026     |                  63.9266   |                  7 |
| Batter |         1699 | Suryakumar Yadav    | T20I                | 2022     |                  48.3988   |                 10 |
| Batter |         1699 | Suryakumar Yadav    | T20I                | 2022/23  |                   4.7413   |                  3 |
| Batter |         1699 | Suryakumar Yadav    | T20I                | 2023     |                  58.0923   |                 11 |
| Batter |         1699 | Suryakumar Yadav    | T20I                | 2024     |                   9.52188  |                  3 |
| Batter |         1699 | Suryakumar Yadav    | T20I                | 2025     |                   3.47836  |                  7 |
| Batter |         1699 | Suryakumar Yadav    | T20I                | 2026     |                   2.00223  |                  1 |
| Batter |         2921 | Fakhar Zaman        | T20I                | 2022     |                   1.26254  |                  2 |
| Batter |         2921 | Fakhar Zaman        | T20I                | 2023     |                   3.40563  |                  2 |
| Batter |         2921 | Fakhar Zaman        | T20I                | 2024     |                  37.8497   |                 10 |
| Batter |         2921 | Fakhar Zaman        | T20I                | 2025     |                  82.9157   |                 13 |
| Batter |         2921 | Fakhar Zaman        | T20I                | 2026     |                   0.185292 |                  1 |
| Batter |         3374 | Mark Chapman        | T20I                | 2022/23  |                  13.0915   |                  3 |
| Batter |         3374 | Mark Chapman        | T20I                | 2023     |                 140.231    |                 18 |
| Batter |         3374 | Mark Chapman        | T20I                | 2024     |                  10.016    |                  6 |
| Batter |         3374 | Mark Chapman        | T20I                | 2024/25  |                   4.46066  |                  1 |
| Batter |         3374 | Mark Chapman        | T20I                | 2025     |                  10.3674   |                  5 |
| Batter |         3374 | Mark Chapman        | T20I                | 2026     |                  23.4814   |                  4 |
| Batter |         3647 | Shreyas Iyer        | IPL                 | 2022     |                  54.3218   |                 10 |
| Batter |         3647 | Shreyas Iyer        | IPL                 | 2024     |                  33.1464   |                  8 |
| Batter |         3647 | Shreyas Iyer        | IPL                 | 2025     |                  31.6895   |                 10 |
| Batter |         3647 | Shreyas Iyer        | IPL                 | 2026     |                  31.4224   |                 11 |
| Batter |         3647 | Shreyas Iyer        | T20I                | 2022     |                  16.1335   |                  2 |
| Batter |         3647 | Shreyas Iyer        | T20I                | 2022/23  |                   0.409492 |                  1 |
| Batter |         3647 | Shreyas Iyer        | T20I                | 2023     |                  19.6605   |                  1 |
| Batter |         3647 | Shreyas Iyer        | T20I                | 2026     |                  55.179    |                 16 |
| Batter |         4369 | Shai Hope           | IPL                 | 2024     |                   8.03412  |                  4 |
| Batter |         4369 | Shai Hope           | T20I                | 2023     |                  14.2761   |                  6 |
| Batter |         4369 | Shai Hope           | T20I                | 2024     |                   7.53218  |                  3 |
| Batter |         4369 | Shai Hope           | T20I                | 2025     |                  31.5097   |                  8 |
| Batter |         4369 | Shai Hope           | T20I                | 2026     |                  17.2138   |                  3 |
| Batter |         6396 | Tim David           | IPL                 | 2022     |                  30.7808   |                  7 |
| Batter |         6396 | Tim David           | IPL                 | 2023     |                  61.3123   |                 12 |
| Batter |         6396 | Tim David           | IPL                 | 2024     |                  91.1637   |                 10 |
| Batter |         6396 | Tim David           | IPL                 | 2025     |                  67.2287   |                  8 |
| Batter |         6396 | Tim David           | IPL                 | 2026     |                  33.9986   |                 12 |
| Batter |         6396 | Tim David           | T20I                | 2022     |                  30.6758   |                  5 |
| Batter |         6396 | Tim David           | T20I                | 2023     |                  23.1138   |                  5 |
| Batter |         6396 | Tim David           | T20I                | 2024     |                  34.7857   |                 10 |
| Batter |         6396 | Tim David           | T20I                | 2025     |                  37.8784   |                  7 |
| Batter |         6396 | Tim David           | T20I                | 2026     |                   1.355    |                  1 |
| Batter |         6725 | Sherfane Rutherford | IPL                 | 2022     |                   5.56097  |                  2 |
| Batter |         6725 | Sherfane Rutherford | IPL                 | 2025     |                  38.1289   |                  9 |
| Batter |         6725 | Sherfane Rutherford | IPL                 | 2026     |                  35.2147   |                  6 |
| Batter |         6725 | Sherfane Rutherford | T20I                | 2023     |                  10.1758   |                  2 |
| Batter |         6725 | Sherfane Rutherford | T20I                | 2024     |                  27.6367   |                  9 |
| Batter |         6725 | Sherfane Rutherford | T20I                | 2025     |                  27.6467   |                 12 |
| Batter |         6725 | Sherfane Rutherford | T20I                | 2026     |                  57.4358   |                  7 |
| Batter |        37052 | Naman Dhir          | IPL                 | 2024     |                  26.5577   |                  4 |
| Batter |        37052 | Naman Dhir          | IPL                 | 2025     |                  54.0879   |                 12 |
| Batter |        37052 | Naman Dhir          | IPL                 | 2026     |                  51.8209   |                  8 |
| Batter |        37052 | Naman Dhir          | T20I                | 2026     |                  31.7887   |                  9 |
### Bowler candidate season/competition exposure

| role   |   bowler_id | bowler_name        | competition_group   | season   |   effective_pressure_balls |   distinct_matches |
|:-------|------------:|:-------------------|:--------------------|:---------|---------------------------:|-------------------:|
| Bowler |         781 | Sunil Narine       | IPL                 | 2022     |                   61.3616  |                 12 |
| Bowler |         781 | Sunil Narine       | IPL                 | 2023     |                   65.291   |                 11 |
| Bowler |         781 | Sunil Narine       | IPL                 | 2024     |                  124.231   |                 12 |
| Bowler |         781 | Sunil Narine       | IPL                 | 2025     |                   75.9155  |                  6 |
| Bowler |         781 | Sunil Narine       | IPL                 | 2026     |                   49.8553  |                 10 |
| Bowler |        2382 | Jamie Overton      | IPL                 | 2025     |                    4.22866 |                  1 |
| Bowler |        2382 | Jamie Overton      | IPL                 | 2026     |                   66.0495  |                  8 |
| Bowler |        2382 | Jamie Overton      | T20I                | 2024     |                   26.7077  |                  2 |
| Bowler |        2382 | Jamie Overton      | T20I                | 2025     |                   43.1091  |                  6 |
| Bowler |        2382 | Jamie Overton      | T20I                | 2026     |                   39.2275  |                  4 |
| Bowler |        2933 | Jasprit Bumrah     | IPL                 | 2022     |                   72.0107  |                 12 |
| Bowler |        2933 | Jasprit Bumrah     | IPL                 | 2024     |                   56.7776  |                 11 |
| Bowler |        2933 | Jasprit Bumrah     | IPL                 | 2025     |                  104.853   |                 11 |
| Bowler |        2933 | Jasprit Bumrah     | IPL                 | 2026     |                   26.258   |                 11 |
| Bowler |        2933 | Jasprit Bumrah     | T20I                | 2022     |                   10.8795  |                  3 |
| Bowler |        2933 | Jasprit Bumrah     | T20I                | 2023     |                   26.6856  |                  2 |
| Bowler |        2933 | Jasprit Bumrah     | T20I                | 2025     |                   59.1053  |                 10 |
| Bowler |        2933 | Jasprit Bumrah     | T20I                | 2026     |                   61.4694  |                  7 |
| Bowler |        4373 | Mustafizur Rahman  | IPL                 | 2022     |                   60.5237  |                  6 |
| Bowler |        4373 | Mustafizur Rahman  | IPL                 | 2023     |                    5.25522 |                  2 |
| Bowler |        4373 | Mustafizur Rahman  | IPL                 | 2024     |                   69.4653  |                  8 |
| Bowler |        4373 | Mustafizur Rahman  | IPL                 | 2025     |                   11.4992  |                  2 |
| Bowler |        4373 | Mustafizur Rahman  | T20I                | 2022     |                   48.8681  |                  8 |
| Bowler |        4373 | Mustafizur Rahman  | T20I                | 2022/23  |                    3.3251  |                  1 |
| Bowler |        4373 | Mustafizur Rahman  | T20I                | 2023     |                   81.7676  |                 10 |
| Bowler |        4373 | Mustafizur Rahman  | T20I                | 2024     |                   22.9504  |                  5 |
| Bowler |        4373 | Mustafizur Rahman  | T20I                | 2025     |                  190.105   |                 19 |
| Bowler |        4373 | Mustafizur Rahman  | T20I                | 2026     |                    2.66948 |                  2 |
| Bowler |        5979 | Abrar Ahmed        | T20I                | 2024     |                   33.9026  |                  6 |
| Bowler |        5979 | Abrar Ahmed        | T20I                | 2025     |                  149.524   |                 17 |
| Bowler |        5979 | Abrar Ahmed        | T20I                | 2026     |                   65.8916  |                  6 |
| Bowler |        6256 | Varun Chakravarthy | IPL                 | 2022     |                   49.9065  |                 10 |
| Bowler |        6256 | Varun Chakravarthy | IPL                 | 2023     |                   65.254   |                 13 |
| Bowler |        6256 | Varun Chakravarthy | IPL                 | 2024     |                  134.276   |                 13 |
| Bowler |        6256 | Varun Chakravarthy | IPL                 | 2025     |                   89.0141  |                  7 |
| Bowler |        6256 | Varun Chakravarthy | IPL                 | 2026     |                   47.8506  |                 10 |
| Bowler |        6256 | Varun Chakravarthy | T20I                | 2024     |                   82.5272  |                  7 |
| Bowler |        6256 | Varun Chakravarthy | T20I                | 2025     |                  114.353   |                 16 |
| Bowler |        6256 | Varun Chakravarthy | T20I                | 2026     |                   50.6827  |                  6 |
| Bowler |        6355 | Shaheen Afridi     | T20I                | 2023     |                   17.5691  |                  4 |
| Bowler |        6355 | Shaheen Afridi     | T20I                | 2024     |                   49.224   |                 15 |
| Bowler |        6355 | Shaheen Afridi     | T20I                | 2025     |                  104.836   |                 16 |
| Bowler |        6355 | Shaheen Afridi     | T20I                | 2026     |                   13.9048  |                  2 |
| Bowler |       20704 | Salman Mirza       | T20I                | 2025     |                   76.109   |                  9 |
| Bowler |       20704 | Salman Mirza       | T20I                | 2026     |                   19.9841  |                  3 |
| Bowler |       34485 | Sufiyan Muqeem     | T20I                | 2024     |                   34.0052  |                  5 |
| Bowler |       34485 | Sufiyan Muqeem     | T20I                | 2025     |                   77.913   |                  8 |

## Match consistency and concentration

Match consistency is recalculated from all pressure-weighted match residuals against competition × innings-phase peer expectations. A match is counted when effective pressure exposure is at least two weighted balls (for bowlers, weighted legal balls). The largest-match absolute-share column indicates how much of a player’s total absolute match residual is concentrated in their single most influential match. Lower is less concentrated.

### Batters
|   striker_id | striker_name        |   matches |   positive_match_rate |   resid_sd |   sum_abs_resid |   max_abs_resid |   largest_match_abs_share |   final_rank |
|-------------:|:--------------------|----------:|----------------------:|-----------:|----------------:|----------------:|--------------------------:|-------------:|
|        37052 | Naman Dhir          |        21 |              0.857143 |    4.46418 |         84.718  |        15.4779  |                 0.182699  |            1 |
|         1699 | Suryakumar Yadav    |        45 |              0.733333 |    5.16813 |        173.907  |        24.3743  |                 0.140157  |            2 |
|         6396 | Tim David           |        46 |              0.717391 |    5.84923 |        226.796  |        16.3884  |                 0.0722603 |            3 |
|         6725 | Sherfane Rutherford |        24 |              0.708333 |    5.94574 |         98.6881 |        19.4035  |                 0.196615  |            4 |
|         3374 | Mark Chapman        |        21 |              0.761905 |    4.14372 |         74.0362 |        16.192   |                 0.218704  |            5 |
|         2921 | Fakhar Zaman        |        15 |              0.8      |    3.03898 |         47.6365 |         8.12982 |                 0.170664  |            6 |
|         3647 | Shreyas Iyer        |        23 |              0.782609 |    4.82081 |         96.5619 |        15.6994  |                 0.162584  |            7 |
|          838 | Glenn Maxwell       |        24 |              0.75     |    5.21598 |         80.6908 |        23.0694  |                 0.285898  |            8 |
|         4369 | Shai Hope           |        12 |              0.75     |    4.91414 |         48.5744 |        16.1817  |                 0.333132  |            9 |
|         1318 | Andre Russell       |        37 |              0.675676 |    6.31535 |        186.876  |        18.8243  |                 0.100732  |           10 |

### Bowlers
|   bowler_id | bowler_name        |   matches |   positive_match_rate |   resid_sd |   sum_abs_resid |   max_abs_resid |   largest_match_abs_share |   final_rank |
|------------:|:-------------------|----------:|----------------------:|-----------:|----------------:|----------------:|--------------------------:|-------------:|
|        5979 | Abrar Ahmed        |        24 |              0.791667 |    5.3556  |        134.506  |        17.6262  |                 0.131044  |            1 |
|         781 | Sunil Narine       |        39 |              0.846154 |    5.32101 |        188.047  |        19.0144  |                 0.101115  |            2 |
|        2933 | Jasprit Bumrah     |        48 |              0.770833 |    5.92092 |        237.13   |        18.5924  |                 0.0784059 |            3 |
|        4373 | Mustafizur Rahman  |        49 |              0.673469 |    5.8805  |        232.914  |        21.8638  |                 0.0938704 |            4 |
|        2382 | Jamie Overton      |        19 |              0.631579 |    4.73084 |         82.2871 |        11.4688  |                 0.139375  |            5 |
|       34485 | Sufiyan Muqeem     |        11 |              0.818182 |    7.10945 |         74.4747 |        14.6202  |                 0.196311  |            6 |
|        6256 | Varun Chakravarthy |        59 |              0.661017 |    6.14954 |        293.837  |        16.8715  |                 0.057418  |            7 |
|        6355 | Shaheen Afridi     |        29 |              0.655172 |    3.6912  |         86.015  |        11.8799  |                 0.138114  |            8 |
|       20704 | Salman Mirza       |        11 |              0.727273 |    4.14973 |         46.384  |         7.64986 |                 0.164925  |            9 |
|        3644 | Kuldeep Yadav      |        56 |              0.642857 |    5.30823 |        224.838  |        16.7354  |                 0.0744331 |           10 |

## Temporal holdout diagnostic

We split the observation window into 2022–2024 and 2025–2026 and calculated each player’s pressure-weighted residual per 100 effective balls against peer baselines within each period. Positive values mean above-peer batting runs or bowler runs saved. This is descriptive holdout evidence, not a fully prospective model test: player selection and model development used the full historical window.

### Batter candidates
| player              | period   |   effective_pressure_balls |   distinct_matches |   net_vs_peer_per_100 |
|:--------------------|:---------|---------------------------:|-------------------:|----------------------:|
| Naman Dhir          | 2022-24  |                    26.5577 |                  4 |              83.8193  |
| Naman Dhir          | 2025-26  |                   137.697  |                 29 |              34.8335  |
| Suryakumar Yadav    | 2022-24  |                   315.027  |                 51 |              43.6705  |
| Suryakumar Yadav    | 2025-26  |                   136.845  |                 25 |               9.83984 |
| Tim David           | 2022-24  |                   271.832  |                 49 |              22.2369  |
| Tim David           | 2025-26  |                   140.461  |                 28 |              53.0563  |
| Sherfane Rutherford | 2022-24  |                    43.3735 |                 13 |              11.8265  |
| Sherfane Rutherford | 2025-26  |                   158.426  |                 34 |              33.6844  |
| Mark Chapman        | 2022-24  |                   167.799  |                 28 |              27.0983  |
| Mark Chapman        | 2025-26  |                    33.8489 |                  9 |              45.4715  |
| Fakhar Zaman        | 2022-24  |                    42.5179 |                 14 |              52.4747  |
| Fakhar Zaman        | 2025-26  |                    83.101  |                 14 |              15.9459  |
| Shreyas Iyer        | 2022-24  |                   123.672  |                 22 |               3.86219 |
| Shreyas Iyer        | 2025-26  |                   118.291  |                 37 |              52.1833  |
| Shai Hope           | 2022-24  |                    29.8424 |                 13 |              32.6522  |
| Shai Hope           | 2025-26  |                    48.7235 |                 11 |              63.1298  |
| Glenn Maxwell       | 2022-24  |                   132.753  |                 42 |              36.3463  |
| Glenn Maxwell       | 2025-26  |                    35.9612 |                  9 |              17.5872  |
| Andre Russell       | 2022-24  |                   289.134  |                 39 |              29.1482  |
| Andre Russell       | 2025-26  |                    63.6659 |                 12 |              12.3428  |
### Bowler candidates
| player             | period   |   effective_pressure_balls |   distinct_matches |   net_vs_peer_per_100 |
|:-------------------|:---------|---------------------------:|-------------------:|----------------------:|
| Abrar Ahmed        | 2022-24  |                    33.9026 |                  6 |               48.3483 |
| Abrar Ahmed        | 2025-26  |                   215.416  |                 23 |               46.9769 |
| Sunil Narine       | 2022-24  |                   250.884  |                 35 |               34.7892 |
| Sunil Narine       | 2025-26  |                   125.771  |                 16 |               62.5429 |
| Sufiyan Muqeem     | 2022-24  |                    34.0052 |                  5 |               46.3593 |
| Sufiyan Muqeem     | 2025-26  |                    77.913  |                  8 |               34.0059 |
| Jamie Overton      | 2022-24  |                    26.7077 |                  2 |               24.9442 |
| Jamie Overton      | 2025-26  |                   152.615  |                 19 |               31.3389 |
| Mustafizur Rahman  | 2022-24  |                   292.155  |                 40 |               19.6063 |
| Mustafizur Rahman  | 2025-26  |                   204.273  |                 23 |               40.357  |
| Jasprit Bumrah     | 2022-24  |                   166.353  |                 28 |               41.2663 |
| Jasprit Bumrah     | 2025-26  |                   251.686  |                 39 |               28.8653 |
| Shaheen Afridi     | 2022-24  |                    66.7931 |                 19 |               24.667  |
| Shaheen Afridi     | 2025-26  |                   118.74   |                 18 |               19.3312 |
| Salman Mirza       | 2025-26  |                    96.0931 |                 12 |               33.0676 |
| Varun Chakravarthy | 2022-24  |                   331.964  |                 43 |               12.377  |
| Varun Chakravarthy | 2025-26  |                   301.901  |                 39 |               29.2267 |

## Important limitations

- The pressure index is a transparent heuristic, not a calibrated win-probability model.
- First-innings pressure uses below-par scoring pace because no target exists at that point; this is a proxy.
- Knockout stage is treated as a stakes indicator, but a knockout match is not necessarily close.
- Opponent strength, venue, player role and batter-bowler matchups are not fully modeled.
- Competition × phase peer baselines help normalize IPL/T20I differences but do not remove all competition-strength differences.
- The no-ball-like interpretation of the `other` extras category remains an inference from the supplied data pattern.
- The temporal split is a descriptive stability check, not a clean out-of-time prediction test.
- Final dropdown names must be checked against Unstop before submission.


## Recommendation

Use the rank-aggregated lists as the final candidate ordering, subject to checking Unstop player availability. The corrected bowling model should replace the Stage 3 bowling ranking in all report tables. Keep the limitations explicit; transparency is more credible than claiming a perfect pressure measure.
