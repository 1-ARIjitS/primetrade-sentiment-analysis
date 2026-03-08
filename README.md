# Trader Performance vs Market Sentiment on Hyperliquid

Analysis of how Bitcoin market sentiment (Fear/Greed Index) relates to trader behavior and performance on Hyperliquid DEX.

## Objective

Uncover patterns between market sentiment regimes and trader outcomes to inform smarter trading strategies.

## Datasets

| Dataset | Rows | Description |
|---------|------|-------------|
| `fear_greed_index.csv` | 2,644 | Daily Bitcoin Fear/Greed Index (Feb 2018 – May 2025) |
| `historical_data.csv` | 211,224 | Granular trade-level data from Hyperliquid (Dec 2024 – Apr 2025) |

## What's Inside

The analysis is contained in a single notebook: **`primetrade_analysis.ipynb`**

### Part A — Data Preparation
- Load, clean, and document both datasets (missing values, duplicates, dtypes)
- Timestamp conversion and date alignment (inner join on overlap period)
- Key metrics: daily PnL, win rate, trade count, avg position size, long/short ratio

### Part B — Analysis
- **Performance comparison**: PnL and win rate distributions on Fear vs Greed days, with Mann-Whitney U tests for significance
- **Behavioral shifts**: Trade frequency, position sizing, L/S bias, and fee intensity across sentiment regimes
- **Trader segmentation**: 3 segments (frequency, consistency, position size) compared across sentiment
- **4 visual insights**: Cumulative PnL timeline with sentiment overlay, heatmaps, L/S ratio evolution, top coins by regime

### Part C — Actionable Output
- **Strategy 1**: Sentiment-Adaptive Position Sizing — scale down for high-frequency traders during Fear, scale up for consistent winners
- **Strategy 2**: Contrarian Long Bias — increase long exposure during sustained Fear for small-position traders

### Bonus
- **Predictive model**: Random Forest classifier for next-day profitability using sentiment + lagged behavioral features
- **Clustering**: K-Means trader archetypes with PCA visualization

## Setup & How to Run

### Requirements

- Python 3.10+
- Libraries: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `scikit-learn`

### Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn
```

### Run the notebook

```bash
jupyter notebook primetrade_analysis.ipynb
```

Or execute from command line:

```bash
jupyter nbconvert --to notebook --execute primetrade_analysis.ipynb
```

## Project Structure

```
├── README.md                     # This file
├── .gitignore                    # Git ignore rules
├── primetrade_analysis.ipynb     # Complete analysis notebook (with outputs)
├── fear_greed_index.csv          # Bitcoin Fear/Greed Index data
├── historical_data.csv           # Hyperliquid trader data
└── Data Science Intern project .txt  # Assignment brief
```

## Key Findings

1. **Sentiment significantly affects PnL**: Traders experience measurably different PnL distributions on Fear vs Greed days (statistically confirmed).
2. **Behavioral shifts are segment-dependent**: High-frequency traders over-trade into Fear volatility; consistent winners maintain discipline.
3. **Consistent winners show resilience during Fear**: Above-median win-rate traders preserve or improve performance during fearful markets.
4. **Coin diversity shifts with sentiment**: The variety of traded assets changes across regimes, suggesting sentiment influences asset selection.
