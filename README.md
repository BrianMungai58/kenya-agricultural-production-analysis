# kenya-agricultural-production-analysis
Analysis of 60 years of Kenya's agricultural production data (FAOSTAT, 1961–2021) with forecasting to 2031. Includes EDA, driver regression, Random Forest yield modeling, risk classification, and policy recommendations. Python • pandas • scikit-learn • statsmodels.


Kenya Agricultural Production Analysis

Analysis of 60 years of Kenya's crop production data (FAOSTAT, 1961–2021) — exploratory analysis, forecasting to 2031, machine learning, and policy recommendations.

What it does
- Cleans and pivots FAOSTAT data into reusable datasets
- Explores production, area, and yield trends
- Forecasts top crops with 95% prediction intervals (Holt-Winters, ARIMA)
- Identifies growth drivers (OLS regression, Random Forest)
- Scores crops for production-drop risk

Key finding
Growth is area-driven, not yield-driven — the next frontier is productivity.
Stack
Python · pandas · scikit-learn · statsmodels · matplotlib · seaborn

## Run it
```bash
git clone https://github.com/[YOUR-USERNAME]/kenya-agricultural-production.git
cd kenya-agricultural-production
pip install -r requirements.txt
jupyter notebook notebooks/kenya_agri_analysis.ipynb
```

Outputs
Cleaned datasets, model results workbook, figures, and a reproducibility snapshot — all in `kenya_agri_outputs/`.


## License
MIT — data source: FAOSTAT.
