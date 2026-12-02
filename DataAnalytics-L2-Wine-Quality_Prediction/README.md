# Wine Quality Prediction

## Project overview

This project compares three machine-learning classifiers for predicting whether a red wine is **good** from its physicochemical properties. The original quality score is converted into a binary target:

- `1` — good wine: quality score 7 or 8
- `0` — not good wine: quality score 3 through 6

The complete workflow is implemented in `Task2_Wine_Quality_Prediction.ipynb`.

## Project files

| File | Description |
|---|---|
| [`Task2_Wine_Quality_Prediction.ipynb`](./Task2_Wine_Quality_Prediction.ipynb) | Exploratory analysis, feature engineering, model training, evaluation, and conclusions |
| [`winequality-red.csv`](./winequality-red.csv) | UCI red-wine dataset with 1,599 records and 12 columns |
| [`assets/results/quality_distribution.png`](./assets/results/quality_distribution.png) | Distribution of original quality scores |
| [`assets/results/binary_class_distribution.png`](./assets/results/binary_class_distribution.png) | Distribution of the binary target |
| [`assets/results/model_comparison.png`](./assets/results/model_comparison.png) | Comparison of classifier performance |
| [`assets/results/random_forest_confusion_matrix.png`](./assets/results/random_forest_confusion_matrix.png) | Random Forest test-set confusion matrix |
| [`assets/results/feature_importance.png`](./assets/results/feature_importance.png) | Random Forest feature importance |

## Dataset

The dataset contains 1,599 red wines and 11 numerical physicochemical measurements:

- Fixed acidity
- Volatile acidity
- Citric acid
- Residual sugar
- Chlorides
- Free sulfur dioxide
- Total sulfur dioxide
- Density
- pH
- Sulphates
- Alcohol

The final column is `quality`, with scores ranging from 3 to 8. The dataset has no missing values, but contains 240 duplicate rows.

## Methodology

1. Inspect the dataset and confirm its shape, data types, missing values, and duplicates.
2. Explore the original quality-score distribution.
3. Identify class imbalance and explain its effect on model evaluation.
4. Create a binary `good_quality` target:
   - Quality 7-8 is good.
   - Quality 3-6 is not good.
5. Split the data into 80% training and 20% test sets using stratification.
6. Train three classifiers:
   - Random Forest
   - Stochastic Gradient Descent
   - Support Vector Classifier
7. Use `class_weight="balanced"` to account for the minority good-wine class.
8. Scale inputs for SGD and SVC using pipelines with `StandardScaler`.
9. Evaluate accuracy, precision, recall, F1, macro F1, ROC-AUC, and confusion matrices.
10. Repeat the comparison after removing duplicate rows to obtain a less optimistic estimate.

## Key results

The binary target is imbalanced: 1,382 wines are not good, while 217 wines are good.

| Model | Accuracy | Precision (good) | Recall (good) | F1 (good) | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Random Forest | 0.925 | 0.732 | 0.698 | 0.714 | 0.943 |
| SGD | 0.803 | 0.381 | 0.744 | 0.504 | 0.815 |
| SVC | 0.847 | 0.458 | 0.767 | 0.574 | 0.902 |

Random Forest is the recommended model because it provides the strongest overall balance of accuracy, precision, F1, and ROC-AUC. It also provides interpretable feature-importance results.

On the test set, Random Forest has 11 false alarms and 13 missed good wines.

### Original quality distribution

![Distribution of wine quality scores](assets/results/quality_distribution.png)

Quality scores 5 and 6 dominate the dataset, accounting for 82.5% of the 1,599 observations.

### Binary class distribution

![Binary wine quality class distribution](assets/results/binary_class_distribution.png)

Good wines (scores 7-8) represent 217 observations, or 13.6% of the dataset.

### Model comparison

![Wine quality model comparison](assets/results/model_comparison.png)

Random Forest leads across accuracy, good-wine precision, F1, and ROC-AUC. SVC has the highest good-wine recall, but lower precision means it produces more false alarms.

### Random Forest confusion matrix

![Random Forest confusion matrix](assets/results/random_forest_confusion_matrix.png)

The confusion matrix summarizes the Random Forest predictions for the held-out test set.

### Feature importance

![Random Forest feature importance](assets/results/feature_importance.png)

Alcohol, sulphates, and volatile acidity are among the most influential features. Feature importance indicates relative contribution to the forest model and should not be interpreted as a causal effect.

## De-duplicated validation

The raw data contains duplicate observations that can make a random train/test split easier than expected. After removing duplicates, the test-set results are:

| Model | Accuracy | Precision (good) | Recall (good) | F1 (good) | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Random Forest | 0.875 | 0.538 | 0.568 | 0.553 | 0.882 |
| SGD | 0.801 | 0.365 | 0.622 | 0.460 | 0.860 |
| SVC | 0.805 | 0.392 | 0.784 | 0.523 | 0.884 |

Random Forest remains the strongest balanced choice, although performance is lower after duplicate removal.

## Technologies

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- Jupyter Notebook

## Run the project

Install the required packages:

```bash
python -m pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Run Jupyter from this project directory:

```bash
jupyter notebook
```

Open `Task2_Wine_Quality_Prediction.ipynb` and run the cells from top to bottom.

## Recommended next steps

- Use cross-validation instead of a single train/test split.
- Tune model hyperparameters with `GridSearchCV`.
- Adjust the decision threshold to trade precision against recall.
- Compare oversampling or cost-sensitive training strategies.
- Validate the model on an external, de-duplicated wine-quality dataset.
