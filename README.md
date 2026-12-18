# Air Quality Prediction in India

A machine learning project that explores air pollution measurements across Indian cities and compares **Linear Regression** with **Random Forest Regression** to estimate the Air Quality Index (AQI).

## Project overview

Air quality is influenced by several pollutants, including PM2.5, PM10, nitrogen oxides, carbon monoxide, sulphur dioxide and ozone. This project uses historical city-level measurements to study pollutant patterns and build regression models for AQI estimation.

The complete workflow is documented in the Google Colab/Jupyter notebook: data loading, exploratory data analysis, preprocessing, feature engineering, model training, evaluation and a simple interactive prediction demonstration.

## Dataset

- **Dataset:** India air quality, city-day records (`city_day.csv`)
- **Original records:** 29,531
- **Records after removing rows without an AQI target:** 24,850
- **Target:** `AQI`
- **Input information:** city, pollutant measurements and date-derived year/month/day features.

The `AQI_Bucket` column is excluded because it is derived from AQI and would leak target information into the model.

## Models compared

1. **Linear Regression** — baseline regression model. Numerical features are imputed and scaled; the city feature is imputed and one-hot encoded.
2. **Random Forest Regressor** — tree-ensemble regression model. Numerical features are imputed, and the city feature is one-hot encoded; scaling is not required.

A chronological 80/20 train-test split is used so that later observations are held out for evaluation.

## Model performance

The following metrics were obtained on the project's chronological test set:

| Metric | Linear Regression | Random Forest |
|---|---:|---:|
| MAE | 21.86 | **16.50** |
| MSE | 1,071.63 | **767.87** |
| RMSE | 32.74 | **27.71** |
| R² | 0.8677 | **0.9052** |

**Result:** Random Forest performed better than Linear Regression on this test split. It achieved lower MAE, MSE and RMSE, and a higher R² score.

These results describe this particular dataset and split; they do not guarantee the same performance on new data.

## Exploratory data analysis

The notebook includes visual analysis such as:
- Distribution of AQI values
- Average AQI by city
- Correlation between pollutant measurements and AQI
- Random Forest feature-importance analysis

## Repository contents

```text
Air-Quality-Prediction/
├── Air_Quality_Prediction.ipynb   # Complete analysis and model comparison
├── data/
│   └── city_day.csv               # Dataset used for analysis
├── results/
│   └── air_quality_model_results.csv # Exported model evaluation metrics
└── README.md                      # Project documentation
```

## Run the notebook

1. Clone or download this repository.
2. Open `Air_Quality_Prediction.ipynb` in Google Colab or Jupyter Notebook.
3. If running locally, install the libraries used in the notebook (including pandas, NumPy, Matplotlib, Seaborn and scikit-learn).
4. Make sure the notebook reads the dataset from `data/city_day.csv` when running locally. In Google Colab, upload the CSV or mount the folder and update the path accordingly.
5. Run the notebook cells in order to reproduce the analysis and model evaluation.

## Important note

This is an educational machine learning project using historical observational data. AQI is closely related to pollutant measurements and may be calculated from pollutant concentrations under official AQI rules. Therefore, the model demonstrates statistical estimation from available measurements; it should not be interpreted as evidence of causal relationships or as an official AQI measurement service.

## Tools and technologies

- Python
- Google Colab / Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Git and GitHub

## Author

**Surya Karthika**

- GitHub: [suryakarthika2912](https://github.com/suryakarthika2912)
- LinkedIn: [Surya Karthika](https://www.linkedin.com/in/surya-karthika-487b81377/)

---

*Built as a hands-on machine learning project to practice data preprocessing, exploratory analysis, regression modelling and model evaluation.*
