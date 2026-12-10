# SPY Realized Volatility Forecasting

A six-person **ML 1 course project** exploring whether SPY options data can help forecast realized volatility. Team attribution is recorded in the notebook and report.

**Status:** Research prototype with saved outputs. Target construction, feature units, and notebook execution need correction before the results can be treated as reliable forecast performance.

## Data and methods

- CRSP and OptionMetrics IvyDB data obtained through WRDS, covering 2010–2024. Saved loading outputs show 3,774 daily SPY rows and 9,087,063 option rows; multiple contracts share the same underlying outcome on a date.
- Ridge regression, random forest, and XGBoost using implied volatility, Greeks, expiration/moneyness measures, volume, open interest, and return features.
- Intended horizons: 5, 10, and 20 trading days. The latest evaluation uses fixed chronological training (2010–2018), validation (2019–2021), and test (2022–2024) periods with 20-business-day boundary buffers. This section is not a repeated walk-forward evaluation.

## Results and validation status

The repository contains saved experiment outputs. Forecasting scores need to be regenerated after correcting target alignment and feature units, so this README does not report a validated holdout score. The current work does not establish transaction-cost-aware options profitability.

## Known issues and next checks

1. **Targets:** The 5-day target is rebuilt from daily prices, but the 10-day and 20-day targets use row shifts on the option panel. Option rows are not trading days. Construct all targets on unique underlying trading dates before joining contracts.
2. **Units and alignment:** Displayed strikes and underlying prices have different apparent scales, and the ATM filter returns zero rows. Verify units and review return, lag, difference, and rolling calculations for daily or contract-level alignment.
3. **Clean execution:** Earlier leakage-prone experiments remain; a SHAP cell references undefined `best_model`, and model inputs are reused across feature changes. Consolidate one workflow and restart/run the notebook in order.
4. **Evaluation and reporting:** Add matched-horizon historical-volatility baselines and daily-weighted metrics. Reconcile the final narrative and report with regenerated tables; do not reuse the unsupported 0.54 R² claim.

## Files and reproduction

- [`notebooks/options_model_analysis.ipynb`](notebooks/options_model_analysis.ipynb): analysis and saved outputs.
- [`exports/options_model_analysis.html`](exports/options_model_analysis.html): notebook export.
- [`reports/Final Project Paper Report-2.pdf`](reports/Final%20Project%20Paper%20Report-2.pdf): team report.

The notebook expects `spy_crsp_daily_2010_2024.parquet`, `spy_option_chain_2010_2024.parquet`, and `spy_underlying_om_2010_2024.parquet`; these inputs are absent. Reproduction also needs authorized data access, extraction instructions, pinned dependencies, and a permitted example dataset. Do not commit licensed source data. Until the issues are resolved, use the repository to review the research process rather than as verified forecasting or trading performance.
