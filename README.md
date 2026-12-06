
# PressurePrint
### Identifying Cricket's Top Performers Under Pressure

**SupeRR Selector – Season 2 | Round 1**  
**Challenge by Rajasthan Royals × Unstop**

PressurePrint is a cricket analytics project designed to identify the top 10 pressure-performing batters and bowlers using IPL and T20I ball-by-ball data from 2022 onwards.

Instead of evaluating players solely through conventional statistics such as total runs, wickets or strike rate, PressurePrint focuses on the context in which those performances occur.

The objective is simple: **identify players who deliver when the pressure is highest.**

---

## Problem Statement

Traditional cricket statistics do not always capture the difficulty of a match situation.

A boundary during a comfortable chase and a boundary while chasing a steep required run rate do not carry the same context.

PressurePrint addresses this by developing a pressure-based evaluation framework that considers match situations, individual performance baselines, consistency and reliability.

The final objective is to produce two rankings:
- Top 10 pressure-performing batters
- Top 10 pressure-performing bowlers

---

## Dataset

The analysis uses ball-by-ball data from IPL and T20I competitions covering 2022 onwards.

| Dataset characteristic | Value |
|---|---:|
| Selected match records | 853 |
| Matches with ball-by-ball data | 837 |
| Delivery records analysed | 193,988 |
| Matches without ball-by-ball data | 16 |

The analysis focuses on the first two innings of matches. Additional innings are excluded to maintain consistency in the evaluation framework.

---

## Methodology

### 1. Pressure Index

A custom Pressure Index (PI) was developed to estimate the pressure associated with a particular match situation.

The index combines four factors:

- Required run-rate tension or first-innings scoring difficulty
- Wicket-loss pressure relative to the relevant match phase
- Proportion of scheduled legal balls already used
- Knockout match importance

The Pressure Index is calculated as:

\[
PI = 100(0.35R + 0.35W + 0.20T + 0.10K)
\]

Where:
- R = Run-rate pressure component
- W = Wicket pressure component
- T = Time or innings progression component
- K = Knockout importance indicator

A continuous pressure weight is then calculated:

\[
w = \operatorname{clip}\left(\frac{PI-40}{40},0,1\right)
\]

This gives greater importance to performances in higher-pressure situations.

### 2. Match Phases

Each innings is divided into three phases based on legal balls elapsed:

| Phase | Legal balls elapsed |
|---|---|
| Powerplay | 0–36 |
| Middle overs | 37–90 |
| Death overs | 91–120 |

### 3. Batting Evaluation

Batters are evaluated using five components:

| Component | Weight |
|---|---:|
| Context-adjusted execution | 35% |
| Improvement over personal baseline | 30% |
| Positive match rate | 20% |
| Boundary-rate lift | 10% |
| Dismissal suppression | 5% |

The framework considers whether a batter performs better than expected under pressure, rather than simply rewarding high aggregate run totals.

### 4. Bowling Evaluation

Bowlers are evaluated using:

| Component | Weight |
|---|---:|
| Context-adjusted run suppression | 35% |
| Improvement over personal economy baseline | 25% |
| Positive match rate | 20% |
| Wicket-rate lift | 10% |
| Dot-ball-rate lift | 10% |

Bowling performance is measured relative to personal baselines and relevant competition and match-phase benchmarks.

**Important accounting consideration:** Bowler-conceded runs include applicable runs from all deliveries, including wides and no-balls, while the economy-rate denominator uses legal balls only. Wicket and dot-ball rates use legal-ball denominators.

### 5. Reliability and Eligibility

The model incorporates reliability adjustments based on effective pressure-ball exposure and the number of distinct pressure matches.

\[
Reliability =
\sqrt{\frac{n_{eff}}{n_{eff}+40}}
\times
\sqrt{\frac{m}{m+10}}
\]

Where:
- \(n_{eff}\) = Effective pressure balls
- \(m\) = Distinct pressure matches meeting the exposure condition

Primary eligibility requirements:

- At least 40 effective pressure balls
- At least 8 distinct pressure matches

### 6. Ranking Robustness

To avoid relying on a single set of arbitrary weights, multiple configurations were evaluated.

The final rankings use rank aggregation across alternative model configurations. Players missing from a scenario's Top 10 are assigned a rank immediately below the eligible Top 10.

This helps assess whether a player's position is stable under reasonable changes to model assumptions.

---

## Final Rankings

### Top 10 Batters

| Rank | Player |
|---:|---|
| 1 | Naman Dhir |
| 2 | Suryakumar Yadav |
| 3 | Tim David |
| 4 | Sherfane Rutherford |
| 5 | Mark Chapman |
| 6 | Fakhar Zaman |
| 7 | Shreyas Iyer |
| 8 | Glenn Maxwell |
| 9 | Shai Hope |
| 10 | Andre Russell |

### Top 10 Bowlers

| Rank | Player |
|---:|---|
| 1 | Abrar Ahmed |
| 2 | Sunil Narine |
| 3 | Jasprit Bumrah |
| 4 | Mustafizur Rahman |
| 5 | Jamie Overton |
| 6 | Sufiyan Muqeem |
| 7 | Varun Chakravarthy |
| 8 | Shaheen Afridi |
| 9 | Salman Mirza |
| 10 | Kuldeep Yadav |

These are the final Stage 4 corrected rankings.

---

## Validation and Key Findings

The analysis included multiple validation steps:

- Reconciliation of player-level effective pressure balls and match counts.
- Verification of positive match rates against independent match-level outputs.
- Sensitivity testing across different pressure thresholds, eligibility requirements and component weights.
- Temporal performance diagnostics across 2022–24 and 2025–26.
- Match-level consistency and performance concentration analysis.

During Stage 4 validation, a bowling economy accounting issue from the earlier version was identified and corrected. The correction affected some player rankings, demonstrating the importance of validating the underlying calculations before interpreting results.

The temporal diagnostics showed positive peer-relative residuals for the final candidates across both periods. These are descriptive diagnostics, not an independent prospective test.

---

## Technology Stack

- **Python** – Data processing and analytical calculations
- **Pandas / NumPy** – Data manipulation and numerical analysis
- **Statistical methods** – Percentile scaling, baseline comparisons and reliability adjustments
- **Data visualisation** – Charts and analytical reporting
- **Streamlit / Plotly** – Dashboard development

---

## Key Takeaways

PressurePrint explores how data science can provide a more contextual understanding of cricket performance.

The project reinforced three important ideas:

1. Performance statistics should account for match context.
2. Individual baselines and consistency matter when evaluating players.
3. Model validation is just as important as model development.

Rather than treating pressure performance as a single statistic, PressurePrint approaches it as a combination of execution, consistency, context and reliability.

---

## Acknowledgements

Developed as part of **SupeRR Selector – Season 2, Round 1**, organised by **Rajasthan Royals** and **Unstop**.

This project combines my interest in cricket with my interest in data science and analytical problem-solving.
