# Predicting Next-Day Mean Temperature in Boston

A project for **DATA 1030, Fall 2026, Brown University**.

## Team

**Team name:** Null

**Team members:**

- Siqi Chen
- Luehan Wang
- Xinxiong Zhao

## Project Overview

This project predicts Boston’s next-day mean temperature using mean temperature, precipitation, maximum wind speed, and snowfall from the preceding 1, 3, or 7 days, with and without season indicators.

We compared **Linear Regression, Elastic Net, Random Forest, XGBoost, and Support Vector Regression** against a **persistence baseline**, which predicts that tomorrow’s temperature will equal today’s observed temperature. Performance was evaluated using mean absolute error (MAE) in °C.

## Data

Data were collected using a Python script through the [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api), using ERA5 reanalysis data for Boston from **January 1, 2006, through December 31, 2025**.

The raw dataset contains **7,305 daily records**. After constructing lagged features and aligning all lag windows to the same target dates, each dataset contains **7,298 samples**. We compare 1-day, 3-day, and 7-day lag windows, with and without four season indicators. Data checks found no duplicate dates, calendar gaps, or missing weather measurements.

### Data Description

| Column | Description | Unit / Format |
| --- | --- | --- |
| `time` | Date of the daily record | YYYY-MM-DD |
| `temperature_2m_mean` | Daily mean air temperature at 2 m above ground | °C |
| `precipitation_sum` | Total daily precipitation | mm |
| `wind_speed_10m_max` | Daily maximum wind speed at 10 m above ground | km/h |
| `snowfall_sum` | Total daily snowfall | cm |

### Feature Engineering

| Lag window | Weather features | Total features with season indicators |
| --- | ---: | ---: |
| 1 day | 4 | 8 |
| 3 days | 12 | 16 |
| 7 days | 28 | 32 |

Season indicators represent winter, spring, summer, and fall for the target date. All weather predictors come from days before the target date.

## Data Splitting and Cross-Validation

Data are split chronologically by target date:

| Split | Years | Samples |
| --- | --- | ---: |
| Development | 2006–2021 | 5,837 |
| Test | 2022–2025 | 1,461 |

We use **five-fold expanding-window time-series cross-validation** within the development set. Models and hyperparameters are selected using the lowest mean validation MAE across the five folds.

Training always precedes validation in time. For Linear Regression, Elastic Net, and SVR, standardization is fitted only on each training fold and applied to validation data through a pipeline.

For XGBoost, the last 20% of each training fold is used for early stopping, with a patience of 10 rounds and a maximum of 2,000 trees. The model is then retrained on the full training fold using the selected tree count.

Five random seeds—**0, 42, 84, 126, and 168**—are used for Elastic Net, Random Forest, and XGBoost. Linear Regression and the configured SVR are deterministic for fixed data and settings.

The selected model is refitted on the full development set before final test evaluation. The test set is excluded from model and hyperparameter selection.

Exploratory analysis uses the **2006–2017** period. See the midterm report for the literature review and additional data documentation.

## Final Results

The selected model was **7-day SVR with season indicators**, using an RBF kernel with **C = 100**, **gamma = 0.001**, and **epsilon = 0.1**.

| Evaluation | SVR MAE (°C) | Persistence baseline MAE (°C) |
| --- | ---: | ---: |
| Mean validation MAE across five CV folds | 2.147 | 2.404 |
| Held-out test MAE | 2.028 | 2.322 |

The selected model reduced test MAE by **0.295°C (12.7%)** relative to persistence, calculated using unrounded scores.

We used grouped permutation importance and SHAP to interpret the selected model. Both global methods identified historical temperature as the most influential weather-variable group, followed by wind.

Full results are available in `results/`, figures in `figures/`, and source notebooks in `src/`.

## Model Interpretability

We used grouped permutation importance and seasonal mean absolute SHAP to explain how the selected SVR predicts Boston’s next-day mean temperature. We treated each weather variable’s seven daily lags as one group. Both methods ranked temperature history first and wind second. Shuffling temperature histories across all test dates increased mean absolute error by 6.71°C, while shuffling within seasons increased it by 2.74°C.

Local SHAP plots show how each weather variable shifted the forecast from its seasonal baseline on the days with the largest summer rise and winter drop. The model anticipated the direction of both changes but underestimated their magnitude. For example, on December 24, 2022, it predicted 4.3°C of cooling, while the observed daily mean fell by 17.1°C.

## Environment and Setup

We use the **same environment setup as the DATA 1030 course**. The environment and packages were copied from the course setup. See [`environment.yml`](environment.yml) for the specific **Python and package versions**.

Key versions:
- Python 3.14.6
- NumPy 2.4.6
- pandas 3.0.3
- Matplotlib 3.11.0
- seaborn 0.13.2
- scikit-learn 1.9.0
- XGBoost 3.2.0
- SHAP 0.52.0

Run notebooks from the `src/` directory using the specified environment.

Recommended order:
1. `01_collect_data.ipynb`
2. `02_eda.ipynb`
3. `03_data_preprocessing.ipynb`
4. `04_modeling_season.ipynb`
5. `04_modeling_no_season.ipynb`
6. `05_interpretability.ipynb`

## Limitations and Future Work

- **Data limitations:** We rely on ERA5 reanalysis data and a limited set of weather variables.
- **Extreme temperature changes:** The model has difficulty predicting abrupt temperature changes.
- **Additional evaluation metrics:** Include RMSE to better assess large prediction errors.
- **Future improvements:** Incorporate humidity, pressure, and real-time weather data for more practical forecasting.

## License

The project code is available under the [MIT License](LICENSE).
