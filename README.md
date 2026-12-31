# NIFTY 50 Futures — Quantitative Research Portfolio

A systematic historical study of technical-indicator combinations in NIFTY 50 index futures. The project covers futures-contract data preparation, indicator and feature research, trade-ledger construction, rollover-aware execution, and walk-forward evaluation.

> **Research conclusion: no tradable edge has been demonstrated.** The archived walk-forward portfolio lost **₹491,271.76 net** under the documented transaction-cost and one-tick slippage assumptions. This negative aggregate result is reported prominently; profitable exploratory variants are not presented as evidence of a deployable strategy.

## At a glance

| Item | Description |
|---|---|
| Instrument | NSE NIFTY 50 index futures |
| Historical coverage | 1 Jan 2018 – 11 Dec 2026 (2,216 sessions) |
| Standardised master | 6,648 contract-session records; 110 contracts |
| Expiry-selected continuous series | 108 selected contracts; 107 roll events |
| Rollover convention | Previous trading session before expiry |
| Execution model | Signal at close; next-session actual futures-contract open; historical lot size |
| Environment | Python 3.11.4; pinned packages in `requirements.txt` |

The standardised master and expiry-selected continuous series are different datasets, explaining the 110-versus-108 contract counts. Predictive-feature train/validation/test splits (2018–2022 / 2023–2024 / 2025–11 Dec 2026) are distinct from the annual walk-forward portfolio folds (2022–2026). The 2026 fold is partial. The 2025 portfolio fold had no qualifying family and generated no trades.

## Walk-forward results

| Measure | Result |
|---|---:|
| Qualifying fold-family runs | 15 |
| Trade records | 369 |
| Closed trades / open MTM positions | 356 / 13 |
| Gross P&L | −₹358,576.00 |
| Modelled transaction costs | ₹130,540.26 |
| One-tick slippage | ₹2,155.50 |
| **Net P&L** | **−₹491,271.76** |
| Net profit factor | 0.83 |
| Net win rate | 34.96% |
| Combined maximum drawdown | −₹1,170,079.26 |

Both directions lost net over the full sample: long −₹71,571.08 and short −₹419,700.68. The short side accounted for most of the aggregate loss. See the result tables and report for annual, family, direction, slippage, and drawdown breakdowns.

## Research workflow

The notebook contains 16 stages spanning research design and data quality; continuous-futures construction and rollover analysis; technical indicators and feature engineering; predictive analysis, forward returns, ICs, HAC regressions and multiple-testing correction; standalone strategies and indicator combinations; robustness checks and rollover-aware trade ledgers; walk-forward family selection, transaction costs, slippage and reporting.

## Repository contents

- `notebooks/NIFTY_research_framework.ipynb` — cleaned research notebook; outputs and execution counters cleared.
- `reports/NIFTY_Research_Report.pdf` — archived written report.
- `experiments/research_experiment_registry.csv` — historical experiment registry export.
- `results/tables/` — curated portfolio and diagnostic tables.
- `results/figures/` — four archived performance figures.
- `build_continuous_data.py` — continuous-series and roll-event construction.
- `REPRODUCIBILITY_CHECKLIST.md` — reproducibility status and outstanding checks.
- `data/README.md` — input-data requirements and licensing precautions.

## Reproducing the research

1. Install Python **3.11.4**.
2. Install the pinned dependencies: `python -m pip install -r requirements.txt`.
3. Obtain the required historical futures data independently and confirm that your licence permits the intended use.
4. Place the six input CSV files at the exact paths documented in [data/README.md](data/README.md).
5. From the project root, run `python build_continuous_data.py` and then `jupyter lab`.
6. Open the notebook and execute cells from top to bottom.

**Important reproducibility qualification:** the published notebook is valid notebook JSON and has had saved outputs and execution counters cleared. A fresh-environment end-to-end execution of this exact published copy has not yet been independently completed. The archived report and result tables are historical research artefacts, not a fresh reproduction by this repository publication.

## Limitations

- The 2025–2026 period was inspected during research and is not a fully untouched holdout.
- Strategy selection followed inspection of the 2018–2026 sample; no strategy-return significance test or correction for the full number of variants tried was performed.
- The portfolio assumes one lot per selected family run and does not include a full capital, margin, or financing model.
- Open positions at fold boundaries are marked to market without eventual exit costs.
- Drawdown is based on trade-exit equity, not a complete daily mark-to-market portfolio series.
- Cost assumptions require validation against broker contract notes; market data require independent source validation.

This is historical quantitative research for educational purposes, not investment advice or a recommendation to trade futures. No persistent or deployable trading edge is claimed.
