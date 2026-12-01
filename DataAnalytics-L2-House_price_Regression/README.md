# House Price Prediction using Linear Regression

This project builds and evaluates a regression model that predicts house prices using property characteristics. The complete exploratory data analysis, preprocessing, training, evaluation, and interpretation are documented in [`Task1_house_price_regression.ipynb`](Task1_house_price_regression.ipynb).

## Project Overview

- **Task:** Predict the `SalePrice` of houses
- **Dataset:** 300 houses with 10 original columns
- **Final modeling features:** 8 usable property features
- **Primary model:** Linear Regression
- **Additional models:** Ridge Regression and Lasso Regression
- **Tools:** Python, pandas, NumPy, scikit-learn, Matplotlib, and seaborn

## Dataset

The dataset is stored in [`house_prices_practice.csv`](house_prices_practice.csv).

| Feature | Description |
|---|---|
| `OverallQual` | Overall quality rating |
| `GrLivArea` | Above-ground living area |
| `GarageCars` | Garage capacity |
| `TotalBsmtSF` | Total basement area |
| `FullBath` | Number of full bathrooms |
| `BedroomAbvGr` | Bedrooms above ground |
| `LotArea` | Lot size |
| `HouseAge` | `2026 - YearBuilt` |
| `SalePrice` | Target house price |

The original dataset contains no missing values or duplicate rows. `Id` was removed because it is only a row identifier, and `YearBuilt` was converted into `HouseAge`.

## Workflow

1. Loaded and explored the dataset.
2. Checked data types, missing values, duplicates, and summary statistics.
3. Visualized the distribution of `SalePrice`.
4. Removed `Id` and converted `YearBuilt` to `HouseAge`.
5. Applied missing-value handling and prepared categorical columns for encoding.
6. Analyzed feature correlations.
7. Split the data into 80% training and 20% testing sets.
8. Trained and evaluated Linear, Ridge, and Lasso Regression models.
9. Analyzed residuals and feature coefficients.

## Model Results

The Linear Regression model was trained on 240 houses and tested on 60 unseen houses.

| Model | MSE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 156,386,511 | $12,505 | 0.9724 |
| Ridge Regression | 156,170,600 | $12,497 | 0.9725 |
| Lasso Regression | 155,849,512 | $12,484 | 0.9725 |

### Linear Regression Performance

- **Mean Squared Error:** 156,386,511
- **Root Mean Squared Error:** $12,505
- **Test R²:** 0.9724
- **Training R²:** 0.9790
- **Average house price:** $252,263
- **Typical error:** approximately 5.0% of the average price

The training and test R² values are close, indicating that the model does not significantly overfit. Ridge and Lasso produce nearly identical results, so ordinary Linear Regression is sufficient for this dataset.

## Results Screenshots

### Sale Price Distribution

The target distribution is relatively symmetric, with no transformation required.

![Sale price distribution](screenshots/sale_price_distribution.png)

### Correlation Heatmap

Living area has the strongest positive correlation with sale price.

![Correlation heatmap](screenshots/correlation_heatmap.png)

### Actual vs Predicted Prices

Most predictions fall close to the perfect-prediction diagonal.

![Actual vs predicted house prices](screenshots/actual_vs_predicted.png)

### Residual Analysis

The residuals are distributed around zero without a strong pattern, supporting the use of a linear model.

![Residual analysis](screenshots/residual_analysis.png)

### Feature Impact

Living area, overall quality, and garage capacity have the largest positive effects on predicted price. House age has the largest negative effect.

![Feature impact](screenshots/feature_importance.png)

## Key Findings

- `GrLivArea` is the strongest predictor and adds an estimated $55 per additional square foot.
- `OverallQual` adds approximately $11.9k per quality point.
- `GarageCars` adds approximately $19.1k per additional garage space.
- `HouseAge` decreases predicted price by approximately $746 per year.
- `LotArea` and `BedroomAbvGr` have weak marginal effects once the other features are included.
- The model explains approximately 97% of the price variation in the test set.

## Project Structure

```text
DataAnalytics-L2-House_price_Regression/
|-- README.md
|-- Task1_house_price_regression.ipynb
|-- house_prices_practice.csv
`-- screenshots/
    |-- sale_price_distribution.png
    |-- correlation_heatmap.png
    |-- actual_vs_predicted.png
    |-- residual_analysis.png
    `-- feature_importance.png
```

## Setup and Usage

### 1. Create and activate a virtual environment

```bash
python -m venv .venv
.venv\Scripts\activate
```

### 2. Install dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### 3. Run the notebook

From this project directory:

```bash
jupyter notebook Task1_house_price_regression.ipynb
```

Alternatively, open the notebook directly in VS Code and run all cells.

## Limitations

- The dataset contains only 300 rows.
- Location and property-condition variables are unavailable.
- The synthetic pattern is unusually clean, so real-world housing data may produce lower R² and higher error.
- `LotArea` and `BedroomAbvGr` provide little additional value in this dataset.
