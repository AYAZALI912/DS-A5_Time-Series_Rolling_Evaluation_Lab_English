# DS-A5: Time-Series Rolling Evaluation Lab

### One-Hour-Ahead PM2.5 Air Pollution Forecasting Using Machine Learning

**Author:** Ayaz Ali  
**Repository:** [DS-A5_Time-Series_Rolling_Evaluation_Lab_English](https://github.com/AYAZALI912/DS-A5_Time-Series_Rolling_Evaluation_Lab_English)

---

## 1. Project Overview

This project focuses on time-series forecasting of hourly PM2.5 (Particulate Matter 2.5) concentrations using historical air-quality observations.

The primary objective is to predict PM2.5 concentration one hour ahead using a Random Forest Regression model and evaluate its performance against a Persistence Baseline.

The project applies chronological data splitting, historical feature engineering, rolling-origin evaluation, and monthly performance analysis to investigate the reliability of short-term air-pollution forecasting.

## 2. Project Objectives

- Develop a machine-learning model for one-hour-ahead PM2.5 forecasting.
- Create historical and lag-based features for time-series prediction.
- Preserve chronological order during model training and testing.
- Implement five-fold rolling-origin evaluation.
- Compare Random Forest performance with a Persistence Baseline.
- Analyze prediction errors and monthly forecasting performance.
- Investigate temporal variations that may indicate changing pollution patterns.

## 3. Methodology

The project follows these major stages:

1. **Data Preprocessing:** Prepare and clean the historical air-quality dataset.
2. **Feature Engineering:** Generate lag-based historical features for forecasting.
3. **Chronological Train-Test Split:** Divide the observations into training and testing periods while preserving temporal order.
4. **Model Development:** Train a Random Forest Regression model.
5. **Baseline Comparison:** Evaluate the model against a Persistence Baseline, which uses the current PM2.5 observation as the next-hour prediction.
6. **Rolling-Origin Evaluation:** Perform five chronological evaluation folds.
7. **Error Analysis:** Calculate MAE and RMSE and examine prediction errors.
8. **Monthly Evaluation:** Investigate changes in forecasting performance over time.

## 4. Models and Evaluation Metrics

### Random Forest Regression

A Random Forest Regressor is used to learn relationships between historical air-quality features and future PM2.5 concentrations.

### Persistence Baseline

The baseline predicts that the next-hour PM2.5 concentration will remain equal to the current observed concentration.

### Evaluation Metrics

- **Mean Absolute Error (MAE):** Measures the average absolute difference between actual and predicted concentrations.
- **Root Mean Squared Error (RMSE):** Measures prediction error while giving greater weight to larger errors.

## 5. Final Results

The following results were obtained across 8,014 test predictions.

| Model | MAE | RMSE |
|---|---:|---:|
| Random Forest | 11.0991 | 19.9906 |
| Persistence Baseline | 11.5061 | 21.1196 |

### Model Improvement

- **MAE improvement:** 3.54%
- **RMSE improvement:** 5.35%

The Random Forest model outperformed the Persistence Baseline on both evaluation metrics.

## 6. Rolling-Origin Evaluation

Five chronological evaluation folds were used to assess model performance over different periods.

This approach provides a more realistic assessment of time-series forecasting than randomly splitting observations because it respects the temporal structure of the dataset.

The evaluation includes:

- Fold-wise training and testing performance.
- Random Forest versus Persistence comparison.
- MAE and RMSE across evaluation folds.
- Overall performance across all test predictions.

## 7. Temporal Performance Analysis

Monthly forecasting performance was examined using MAE and RMSE.

The monthly comparison investigates whether model accuracy changes over time and whether certain periods present greater forecasting challenges.

These variations may motivate further investigation of seasonal effects and potential concept drift.

## 8. Repository Structure

```text
DS-A5_Time-Series_Rolling_Evaluation_Lab_English/
│
├── README.md
├── .gitignore
│
├── PM2_5_One_Hour_Ahead_Forecasting.ipynb
│
├── final_model_comparison.csv
├── monthly_forecasting_performance.csv
├── monthly_model_comparison.csv
├── rolling_fold_results.csv
└── rolling_forecast_predictions.csv
```

## 9. Technologies Used

- Python
- Jupyter Notebook / Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

## 10. How to Run the Project

1. Clone or download this repository.
2. Open the Jupyter Notebook in Google Colab or Jupyter Notebook.
3. Install the required Python libraries if they are not already available.
4. Ensure the original dataset is available at the file path expected by the notebook.
5. Execute the notebook cells in chronological order.

## 11. Limitations and Future Work

Although the Random Forest model achieved better performance than the Persistence Baseline, the improvement was relatively modest.

Potential future improvements include:

- Incorporating meteorological variables such as temperature, humidity, and wind speed.
- Exploring additional seasonal and temporal features.
- Evaluating alternative forecasting algorithms.
- Conducting formal concept-drift detection.
- Performing systematic hyperparameter optimization.
- Investigating longer forecasting horizons.

## 12. Conclusion

This project demonstrates the application of machine learning and chronological validation techniques to one-hour-ahead PM2.5 forecasting.

The Random Forest Regression model achieved an MAE of 11.0991 and RMSE of 19.9906, improving upon the Persistence Baseline by 3.54% and 5.35%, respectively.

The results highlight the potential of historical-feature-based machine learning for short-term air-quality forecasting while identifying opportunities for further model improvement.

---

**Author:** Ayaz Ali  
**GitHub:** [@AYAZALI912](https://github.com/AYAZALI912)

*DS-A5 — Time-Series Rolling Evaluation Lab*
