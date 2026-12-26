# Andhra Pradesh Power Demand: Stress Analysis and Forecasting

![Python](https://img.shields.io/badge/Python-pandas%20%7C%20scikit--learn-blue)
![SQL](https://img.shields.io/badge/SQL-SQLite-lightgrey)
![Power BI](https://img.shields.io/badge/Power%20BI-DAX-yellow)

**Business question:** When is Andhra Pradesh's electricity grid under the most stress, how well can daily demand be forecast, and what should planners do about it?

## Summary

| | |
|---|---|
| **Data** | 10 years of daily electricity demand (3,617 days, Jun 2014 to Apr 2024) joined with daily weather |
| **What I built** | Data cleaning, a SQL star schema, a forecasting experiment and a 4-page Power BI dashboard |
| **Main finding** | Average daily demand grew 59% in 8 years, and grid stress clusters in March to April |
| **Honest result** | My weather-aware model (MAE 5.0 MU) did not beat the "same as yesterday" baseline (MAE 4.6 MU) |
| **Tools** | Python, pandas, scikit-learn, SQL (SQLite), Power BI, DAX, Google Colab |

## Dashboard

![Overview](images/page1_overview.png.png)
![Forecast Accuracy](images/page2_forecast.png.png)
![Weather and Data Quality](images/page3_weather_quality.png.png)
![Insights and Recommendations](images/page4_insights.png.png)
## Key results

| Metric | Value |
|---|---|
| Average daily energy, 2015 to 2023 | 136.9 MU to 217.4 MU (+59%) |
| Highest annual peak | 6,885 MW to 13,039 MW |
| Highest and lowest demand months | March (187.1 MU) and December (159.4 MU) |
| Demand vs max temperature (trend removed) | 0.70 correlation |
| Highest stress day | 2022-04-08, 1.27 times that year's average peak |
| Persistence forecast MAE | 4.6 MU |
| Best model MAE (with weather) | 5.0 MU |
| Big-change days, model vs persistence | 9.9 vs 14.9 MU MAE |

**Stress ratio** = a day's peak demand divided by the average peak of its own year. It removes the growth trend, so 1.27 means 27% above that year's normal.

## What I did

1. **Cleaned the data** and documented 9 issues: duplicate dates, 134 missing days (interpolated and flagged), a negative value, repeated peak values and Kelvin to Celsius conversion.
2. **Audited the source files** by comparing the authors' raw and corrected versions row by row (about 20 values differ), then used the corrected files.
3. **Built a SQLite star schema** (`dim_state`, `dim_date`, `fact_demand`, `fact_weather`) and analysed it with SQL window functions: growth, rolling averages and stress ranking.
4. **Measured weather impact** by removing the demand trend and correlating with temperature.
5. **Tested forecasts fairly:** 3 naive baselines against gradient boosting, a held-out 2023 to 2024 test period and a rolling backtest for 2019 to 2023.
6. **Flagged anomalies** (9 of 482 test days), including 2023-12-05, which coincides with Cyclone Michaung.
7. **Built a Power BI dashboard** with a date table, relationships and DAX measures.

## Forecasting: what I learned

- Predicting demand levels failed (MAE 9.8 to 11.0 MU) because tree models cannot go beyond the range they saw in training, and demand kept growing.
- Predicting the **change from yesterday** brought the error to 5.0 MU, close to persistence (4.6 MU) but not better.
- Adding weather reduced model error from 6.4 to 5.0 MU.
- In the 2019 to 2023 backtest, the model and persistence were essentially tied.
- On sharp-change days (over 10 MU swing), the model did better (9.9 vs 14.9 MU). This is exploratory because the sample is small.

**Conclusion:** persistence is very hard to beat for day-ahead energy. The model's value is in explaining weather effects and handling sharp-change days.

## Business recommendations

1. Prepare extra supply for **March to April**, when stress days cluster and unmet demand has spiked.
2. Investigate the causes of the **2014 and 2022 unmet-demand periods**.
3. Use persistence as the day-ahead benchmark, and test a hybrid that uses the weather model on sharp-change days.
4. Use **forecast weather** (not observed weather) before any operational use.
5. Keep flagging imputed (134 days, 3.7%) and suspect (2 days) records.

## Limitations

- The model used observed same-day weather, so its accuracy is optimistic compared with real use.
- Correlation does not prove cause.
- The causes of the unmet-demand spikes were not investigated.
- Only Andhra Pradesh was modelled.
- The anomaly analysis covers only 9 days, so the pattern is directional.

## Future work

- Add Telangana, Karnataka, Tamil Nadu, Maharashtra and Gujarat (weather files are ready, and the schema supports more states).
- Add demand data for those states and holiday and event features.
- Replace observed weather with forecast weather.

## Repository structure
power_demand.ipynb               full analysis with written reasoning
AP_Power_Demand_Dashboard.pbix   Power BI report
daily_results.csv                dashboard fact table
forecast_test.csv                actual vs persistence vs model
backtest.csv                     yearly MAE, 2019 to 2023
anomaly_days.csv                 flagged forecast anomalies
raw_vs_corrected_energy.csv      raw vs corrected audit
raw_vs_corrected_peak.csv        raw vs corrected audit
images/                          dashboard screenshots

## How to run

1. Download the demand and weather files from the Zenodo record below.
2. Open `power_demand.ipynb` in Google Colab and place the files in `ap_power_demand/data/raw/demand/` and `ap_power_demand/data/raw/weather/`.
3. Run all cells, then open the `.pbix` file in Power BI Desktop.

## Data source

Hunt, J. & Bloomfield, H. (2025). *Daily electricity demand data for Indian states.* Zenodo. https://doi.org/10.5281/zenodo.14983362 (CC BY 4.0)

## Contact

**[Y.Rama sri sahithi]** | [https://www.linkedin.com/in/sahithi-yarramsettii/] | [sahithiyarramsetti011@gmail.com] 
