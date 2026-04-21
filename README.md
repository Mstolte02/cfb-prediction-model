# CFB Prediction Model

A college football game prediction and playoff forecasting system combining efficiency metrics, EPA-based features, and betting market signals.

## Overview

This project is a collection of six interconnected notebooks that form a complete CFB prediction pipeline — from raw efficiency data through game-level predictions, playoff bracket simulations, and market-implied power ratings.

The core insight driving the architecture is that no single data source is sufficient. Efficiency metrics (SP+, EPA) capture sustained quality but lag on roster changes and variance. Betting markets are efficient but priced for a different objective than game-winner prediction. PFF grades capture play-level execution that aggregate stats miss. The model blends all three.

The pipeline has two complementary models:

**`cfb_pred_model.ipynb` — Full-Feature Model:** Trained on TruMedia/PFF play-level data with ~147 candidate features across offense, defense, and special teams. Feature selection via VIF and correlation analysis narrows to a core set. Predicts game outcomes with **88.8% accuracy**, **AUC 0.957**, **log loss 0.265**, and **Brier score 0.083** — with near-zero overfitting gap (Train AUC 0.9583 vs Test AUC 0.9572).

**`cfb_matchup_model.ipynb` — Matchup Predictor:** A leaner 10-feature model designed for head-to-head predictions using difference and ratio encodings. Achieves **66.9% accuracy** and **AUC 0.725** with 5-fold CV of 0.662 ± 0.047. Well-calibrated: predictions with 72–78% confidence deliver 78.3% actual accuracy.

The remaining notebooks extend the core model: market-implied ratings back out team strength from betting spreads using numerical optimization; the playoff notebook simulates the CFP bracket with Monte Carlo; roster analysis tracks returning production and transfer portal impact; regression-to-mean projects which teams over/underperformed their underlying numbers.

## Tech Stack

- **pandas / numpy** — data pipeline and feature computation
- **scikit-learn** — Logistic Regression, Random Forest, cross-validation, calibration
- **scipy** — `minimize` for market-implied rating optimization; `ks_2samp` for distribution tests
- **statsmodels** — OLS for playoff ranking regression (R² = 0.826); VIF for multicollinearity analysis
- **pycaret** — AutoML for playoff model in `cfb_playoff_predictions2025.ipynb` (large install, ~500MB)
- **matplotlib / seaborn** — feature importance charts, calibration curves, confidence distributions
- **Pillow + requests** — downloading and rendering team logos in visualizations
- **ipywidgets** — interactive dropdowns in `regression_to_mean.ipynb`

## Key Results / Highlights

- **88.8% game prediction accuracy** with AUC 0.957 and Brier score 0.083 (full-feature model)
- **Train/test AUC gap of 0.0011** — essentially zero overfitting despite 147 candidate features
- **Matchup model confidence calibration:** 50–56% confidence → 50.4% actual; 72–78% confidence → 78.3% actual
- **Playoff OLS R² = 0.826** — power rating + SOS explains 83% of CFP ranking variance
- Top predictive features: rank difference, PPG margin, down-success rate, EPA per dropback, pressure rate, 3rd/4th down conversion differential
- `market_ratings.ipynb` recovers implied team strength from market win totals using iterative optimization — useful as a prior when efficiency data is incomplete early in the season

## Data Requirements

This project relies on several data sources. **No data files are included in the repo** — you must obtain them yourself. Here's where each comes from:

| File | Notebook(s) | Source | Access |
|------|-------------|--------|--------|
| `trumedia_pred_model.xlsx` | cfb_pred_model, cfb_matchup | [TruMedia Networks](https://www.trumedianetworks.com/) | Paid subscription |
| `pff_data.csv` | cfb_pred_model | [Pro Football Focus](https://www.pff.com/college-football) | Paid subscription |
| `2025_Updates.xlsx` | cfb_pred_model, cfb_matchup | Your own compiled updates from TruMedia | Self-built from TruMedia |
| `2025_power_rankings.xlsx` | playoff, market | Self-compiled from SP+ / CFBD | See below |
| `market_ratings.xlsx` | market_ratings | Betting market win totals | [The Odds API](https://the-odds-api.com/), Covers.com |
| `cfp_history.xlsx` | playoff | CFP historical results (2014–present) | [Sports Reference CFB](https://www.sports-reference.com/cfb/playoffs/) |
| `regression_to_mean.xlsx` | regression | Season stats + prior-year data | CFBD API (see below) |
| `games.csv` | playoff | Game-level results | CFBD API (see below) |
| `SP+_Rankings.xlsx` | roster analysis | ESPN SP+ ratings | [ESPN / 247Sports](https://www.espn.com/college-football/insider/story/_/id/sp-ratings) |

### Pulling from the CFBD API (free)

Most game, team, and stats data can be pulled free from the [College Football Data API](https://collegefootballdata.com/):

```python
import requests

headers = {"Authorization": "Bearer YOUR_CFBD_API_KEY"}  # Free at cfbd.com

# Game results
games = requests.get(
    "https://api.collegefootballdata.com/games",
    params={"year": 2024, "seasonType": "regular"},
    headers=headers
).json()

# Advanced team stats (EPA, success rate, etc.)
stats = requests.get(
    "https://api.collegefootballdata.com/stats/season/advanced",
    params={"year": 2024},
    headers=headers
).json()
```

Register for a free API key at [collegefootballdata.com](https://collegefootballdata.com/).

### Building `2025_power_rankings.xlsx`

This is a compiled team-rating table. Build it by joining:
- CFBD advanced stats (EPA, success rate, explosiveness)
- SP+ ratings from ESPN
- Your Elo ratings (if applicable)

Place all data files in a `data/` folder at the project root before running the notebooks.

## How to Run

```bash
pip install -r requirements.txt
```

Then run notebooks in this order:

1. **`2025_roster_analysis.ipynb`** — roster construction and returning production
2. **`regression_to_mean.ipynb`** — regression projections for team performance
3. **`market_ratings.ipynb`** — extract implied team strength from betting lines
4. **`cfb_pred_model.ipynb`** — full-feature game prediction model
5. **`cfb_matchup_model.ipynb`** — matchup-level predictor with confidence calibration
6. **`cfb_playoff_predictions2025.ipynb`** — CFP bracket simulation

Each notebook has a `DATA_DIR = Path("data")` config cell near the top — update this if your data lives elsewhere.

## Project Structure

```
cfb-prediction-model/
├── cfb_pred_model.ipynb              # Full-feature model (88.8% acc, AUC 0.957)
├── cfb_matchup_model.ipynb           # Matchup predictor (AUC 0.725, calibrated)
├── cfb_playoff_predictions2025.ipynb # CFP bracket Monte Carlo simulation
├── market_ratings.ipynb              # Market-implied team strength via optimization
├── regression_to_mean.ipynb          # Season projection with regression adjustment
├── 2025_roster_analysis.ipynb        # Roster composition and returning production
├── requirements.txt
└── data/                             # Not committed — populate from sources above
```

## Methodology

For a detailed technical breakdown of the modeling approach — including the talent baseline, regression-to-mean logic, Elo formulas, and key calibration parameters — see [METHODOLOGY.md](METHODOLOGY.md).

## What I Learned / Future Work

The confidence calibration analysis in `cfb_matchup_model.ipynb` was the most practically useful thing I built here. Finding that high-confidence predictions actually deliver proportionally higher accuracy confirms the model is learning real signal rather than overfit noise — and it directly informs how to use the predictions (only bet or publish picks when the model is confident).

**Future directions:**
- Replace the TruMedia dependency with CFBD + PFF College data so the pipeline can run without a paid subscription
- Add an Elo layer that updates week-by-week rather than using season averages — late-season momentum matters more than early-game data in bowl/playoff contexts
- Automate market data ingestion with a weekly pull from The Odds API so `market_ratings.ipynb` runs on fresh lines without manual exports
- Build a unified prediction dashboard (Streamlit) combining all six models into one interface
