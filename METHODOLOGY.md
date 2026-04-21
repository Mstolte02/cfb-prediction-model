# CFB Prediction Model: Methodology

## Objective

To create forward-looking team strength projections and game-level win probabilities for the college football season using a blend of:

- Prior team performance
- Talent level indicators
- Strength of schedule adjustments
- Quantitative regression and probabilistic modeling

---

## Data Sources

| Source | Used For |
|--------|----------|
| **2024 Statistical Data** | Actual team-level performance from the prior season |
| **PFF, CFB Data, Ourlads** | Player-level talent projections and depth chart aggregation |
| **TruMedia** | Average point spreads and spread metrics |
| **Game Schedule** | Game-level opponent list for 2025 SOS computation |

---

## 1. Model Inputs

### A. Historical Team Performance

Team-level stats from the prior season form the statistical foundation of the projection. Core features include:

- Red Zone TD%
- 1st Down + Score %
- Inside 40 Drives Rate
- Explosive Play %
- Turnover EPA
- Success Rate
- Offensive Rush EPA
- EPA per Dropback

*(Additional stats are included in the full feature set but are not individually listed here.)*

### B. Talent Baseline

Each team's talent level is derived from player-level metrics aggregated up to the team level.

After building depth charts, I compute a **weighted average across multiple metrics for each player** to determine their projected contribution to each team-level stat — from Red Zone % to EPA per dropback. These player contributions are summed to produce a team-level talent baseline.

The talent baseline serves two purposes:
1. It **anchors the regression model** for non-outlier teams
2. It **controls the severity of regression** for teams whose statistical performance diverges significantly from their talent level

### C. Regression to the Mean Logic

Pre-season projections apply a talent-informed regression to the mean:

- **Outlier Identification:** Each team's 2024 statistical performance is compared against its talent baseline. Teams whose results significantly exceeded or missed their talent level are flagged as outliers.

- **Outlier Adjustment:** Regression severity is applied on a continuous scale — the further a team's performance is from their talent expectation, the harder they regress. This is not binary; it's a smooth function of outlier magnitude.

- **Uncertainty Bonus:** Teams with high structural uncertainty (e.g., a new starting quarterback at a program like Oregon, Notre Dame, Ohio State, or Alabama) receive an additional regression factor. A new QB introduces variance that historical stats cannot capture, so the projection leans more heavily on talent priors and regresses further from prior-season results.

---

## 2. Win Probability Model

### Matchup-Based Strength Score

The core model uses both team and opponent feature vectors and outputs **a win probability from 0 to 1**, representing the probability a team wins given their projected stats and their opponent's projected stats.

A **Monte Carlo simulation** is then run with every team playing every other team hundreds of times, randomly varying home-field advantage across simulations. This produces a single composite strength score per team that represents their expected win probability against the average field — a clean, interpretable power rating.

---

## 3. Mathematical Details

### 3.1 Feature Engineering

Each team's feature vector is built from the subset of advanced metrics found to be predictive of team-level scoring margin or win probability.

All features are **standardized (z-scored) prior to modeling**. Missing data is handled by dropping that sample — the dataset is large enough to avoid imputation.

### 3.2 Feature Selection

Features were selected using a combination of:

- Correlation with win probability
- Variance Inflation Factor (VIF) to remove multicollinear features
- Year-to-year stability (only features that are repeatable are useful for projection)
- Domain knowledge

### 3.3 Logistic Regression Model

The logistic regression model converts a team's projected stats into a win probability against an average opponent on a neutral field:

$$\log\left(\frac{p}{1-p}\right) = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \ldots + \beta_n x_n$$

Where:
- *p* is the win probability
- *x_i* are the projected features
- *β_i* are the coefficients trained on historical matchups

Coefficients were trained on **3 years of historical game-level outcomes** and regularized using an **L2 (Ridge) penalty** to prevent overfitting. Calibration was verified using Brier score and a reliability curve.

### 3.4 Adjusting for Schedule Strength

Strength of schedule (SOS) is defined as the **average opponent predicted score**, derived by mapping each team's 2025 opponents to their model-predicted strength.

Because SOS is in point-spread units and the model outputs probabilities, a linear adjustment is applied based on:
- Historical correlation between SOS and win probability: **r = 0.72**
- Empirical conversion rate: **1 point of spread = 2.33% win probability**

This anchors ratings to opponent quality while recognizing that tougher schedules modestly reduce raw win probability.

---

## 4. In-Season Adjustments

### 4.1 Elo Model

Pre-season model probabilities are converted into Elo ratings for easy weekly updates:

$$\text{Elo} = 1100 + 347 \cdot \ln\left(\frac{p}{1-p}\right)$$

The constants **347** (scale) and **1100** (center) were determined through back-testing. This transformation allows the same Elo update framework used across all major sports rating systems to be applied here.

### 4.2 Elo to Spread

Elo rating differences between two teams are mapped to a point spread via **linear regression on historical spread data**.

Key calibration notes:
- The relationship between spread and win probability is exponential with **R² ≈ 76%**
- The model is effective for spreads **up to ±30 points** — larger mismatches are ignored
- Win probability gains per additional point of spread are linear up to ~10 points, then flatten out significantly (a 12-point favorite and a 20-point favorite have relatively similar outcome distributions)

### 4.3 Elo Updates After Each Game

Traditional Elo uses a binary win/loss result. This model extends it with three components:

**Margin-of-Victory Multiplier (MOV):** Rating changes scale with the point differential, but are dampened when the Elo gap between teams is already large (to avoid overcounting expected blowouts).

**Blended Pregame Probability:** Before each game, expected win probability is a weighted blend of the model's forecast and the betting market's implied probability. The blend weight *λ* is a tunable parameter.

**Postgame Win Expectancy (PGWE):** Rather than binary 1/0, the actual outcome is expressed as a continuous value. A team that wins by 3 in a sloppy game has a PGWE much closer to 50% than a team that wins by 3 with dominant efficiency. This captures *how* a team won, not just *that* they won.

**Elo Adjustment formula:**

$$\Delta \text{Elo} = K \cdot \text{MOV} \cdot (\text{PGWE} - p_{\text{blended}})$$

Where *K* is a tunable K-factor that controls rating volatility.

### 4.4 Time-Based Rating Blending

Ratings are not static between games — they evolve via three mechanisms:

- **Blended Ratings:** A team's current rating is a weighted blend of (i) its prior rating, (ii) performance-based Elo updates, and (iii) talent- or market-informed priors. Weights shift as the season progresses: early weeks lean heavily on priors; late-season ratings weight observed performance more.

- **Bayesian Shrinkage:** Extreme rating movements are moderated by shrinking estimates back toward the prior distribution. This is particularly important early in the season and for statistical outliers unsupported by talent data.

- **Temporal Decay:** Older games carry diminishing weight, allowing recent performance to dominate. This prevents early-season results from anchoring ratings and keeps the model aligned with real team evolution.

> The final weekly rating is a combination of the original pre-season projection (adjusted by Elo for observed results) and a new in-season model rating computed from current-season stats. While this might appear to double-count information, the two systems operate on different signals: Elo updates capture margin and postgame expectancy; the statistical model captures matchup-level efficiency patterns. Overlap is minimal.

---

## Summary of Key Parameters

| Parameter | Value | Determined By |
|-----------|-------|---------------|
| Elo scale factor | 347 | Back-testing |
| Elo center | 1100 | Back-testing |
| SOS conversion rate | 1 pt = 2.33% | Empirical |
| SOS–win probability correlation | 0.72 | Historical data |
| Spread model R² | ~76% | Historical data |
| Max spread modeled | ±30 pts | Model stability |
| Regularization | L2 / Ridge | Logistic regression |
| Training window | 3 seasons | Cross-validation |
