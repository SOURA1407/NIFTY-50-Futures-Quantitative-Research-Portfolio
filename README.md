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
| Environment | Python 3.11.4; core numerical packages pinned in `requirements.txt` |

The standardised master and expiry-selected continuous series are different datasets, explaining the 110-versus-108 contract counts. Predictive-feature train/validation/test splits (2018–2022 / 2023–2024 / 2025–11 Dec 2026) are distinct from the annual walk-forward portfolio folds (2022–2026). The 2026 fold is partial. The 2025 portfolio fold had no qualifying family and generated no trades.

## Walk-forward portfolio results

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
| Worst single-run drawdown | −₹341,674.93 |

### Results by strategy family

| Family | Trades | Net P&L | Net PF | Net win rate |
|---|---:|---:|---:|---:|
| CMF + ADX + DMI | 17 | −₹63,452.17 | 0.79 | 35.29% |
| MACD + CMF | 28 | −₹371,745.53 | 0.48 | 25.00% |
| OBV + MFI | 122 | −₹64,921.61 | 0.86 | 39.34% |
| RSI + VWMA + BB | 91 | −₹128,129.23 | 0.74 | 34.07% |
| StochRSI + ADX + DMI | 49 | −₹96,769.99 | 0.74 | 30.61% |
| StochRSI + NATR | 62 | **+₹233,746.77** | **1.47** | 35.48% |

Only the StochRSI + NATR family was profitable net in the archived aggregate family results. That outcome does not establish a deployable edge: the research involved extensive strategy exploration, historical test-period exposure, and no correction for the full number of variants examined.

### Results by annual walk-forward fold

| Fold | Trades | Net P&L | Net PF | Net win rate |
|---|---:|---:|---:|---:|
| 2022 | 16 | −₹238,716.51 | 0.30 | 25.00% |
| 2023 | 169 | +₹227,946.25 | 1.34 | 38.46% |
| 2024 | 159 | −₹724,464.08 | 0.42 | 31.45% |
| 2025 | 0 | No qualifying family | — | — |
| 2026* | 25 | +₹243,962.58 | 1.41 | 40.00% |

*The 2026 fold is partial and ends on 11 Dec 2026. Annual fold results are not evidence of stable performance: the combined portfolio remained materially negative.*

Both directions lost net over the full sample: long **−₹71,571.08** and short **−₹419,700.68**. The short side accounted for most of the aggregate loss.

### Slippage sensitivity

| Slippage assumption | Net P&L |
|---|---:|
| 1 tick | −₹491,271.76 |
| 2 ticks | −₹493,427.26 |
| 3 ticks | −₹495,582.76 |
| 5 ticks | −₹499,893.76 |

These scenarios hold the trade set and modelled transaction costs constant and vary the assumed slippage per trade. See the CSV exports for the underlying values and additional breakdowns.

## Research workflow

The notebook contains 16 stages spanning research design and data quality; continuous-futures construction and rollover analysis; technical indicators and feature engineering; predictive analysis, forward returns, ICs, HAC regressions and multiple-testing correction; standalone strategies and indicator combinations; robustness checks and rollover-aware trade ledgers; walk-forward family selection, transaction costs, slippage and reporting.

The experiment registry records 31 experiment IDs, including exploratory research, validation work, and the final walk-forward research stages. It distinguishes superseded work from completed experiments and points to the relevant notebook sections.

## Repository contents

- `notebooks/NIFTY_Research.ipynb` — research notebook; saved outputs and execution counters cleared for publication.
- `reports/NIFTY_Research_Report.pdf` — 17-page research report.
- `results/tables/` — 11 CSV files covering portfolio results, family/year/direction breakdowns, selection decisions, drawdowns, slippage sensitivity, exploratory references and the experiment registry.
- `results/figures/` — four figures: cumulative P&L, drawdown, performance by family and performance by year.
- `requirements.txt` — core Python dependencies used by the notebook.
- `.gitignore` — excludes local Python, notebook and editor artefacts.

The TSI + NATR results in `10_tsi_appendix.csv` are an auxiliary research appendix and are **not included** in the headline six-family portfolio totals above.

The historical input datasets and auxiliary data-construction scripts are not included. The notebook expects local input files; see its data-path configuration before running it.

## Reproducing the research

The repository contains the research notebook, report and selected result exports, but not the historical input data or the auxiliary data-construction scripts. It is therefore **not a self-contained, end-to-end reproducible release**.

1. Use Python 3.11.4.
2. Install the listed dependencies with `python -m pip install -r requirements.txt`.
3. Obtain the historical NIFTY futures source files independently, subject to the applicable data licence.
4. Review the dataset filenames and expected locations in the notebook's Stage 2 configuration.
5. Add the required input data and supporting scripts before attempting a clean end-to-end run from this repository.

**Reproducibility qualification:** the published notebook is the same research notebook code that generated the reported results. It was renamed for publication and its saved outputs and execution counters were cleared afterwards. The notebook was successfully executed before this cleanup, but the cleaned public copy has not been rerun since. Historical input data and auxiliary rebuild scripts are not included, so independent end-to-end reproduction is not currently possible from this repository alone.

## Limitations

- The 2025–2026 period was inspected during research and is not a fully untouched holdout.
- Strategy selection followed inspection of the 2018–2026 sample; no strategy-return significance test or correction for the full number of variants tried was performed.
- The portfolio assumes one lot per selected family run and does not include a full capital, margin, or financing model.
- Open positions at fold boundaries are marked to market without eventual exit costs.
- Drawdown is based on trade-exit equity, not a complete daily mark-to-market portfolio series.
- Cost assumptions require validation against broker contract notes; market data require independent source validation.

This is historical quantitative research for educational purposes, not investment advice or a recommendation to trade futures. No persistent or deployable trading edge is claimed.
