# Retail Sales Data Cleaning

## Project overview

This project transforms a deliberately messy retail sales dataset into a clean, consistent, and analysis-ready dataset. The complete workflow is documented in `Task3_Data_Cleaning.ipynb`, including data-quality checks, cleaning decisions, affected-row counts, validation assertions, and the final before-versus-after summary.

The raw file is never modified. Cleaning is performed on a copy, and the final result is saved as `retail_sales_cleaned.csv`.

## Project files

| File | Description |
|---|---|
| [`Task3_Data_Cleaning.ipynb`](./Task3_Data_Cleaning.ipynb) | Data assessment, cleaning workflow, validation, and cleaning log |
| [`retail_sales_dataset.csv`](./retail_sales_dataset.csv) | Original dataset: 4,310 rows and 21 columns |
| [`retail_sales_cleaned.csv`](./retail_sales_cleaned.csv) | Cleaned dataset: 4,192 rows and 22 columns |
| [`assets/results/dataset_summary.png`](./assets/results/dataset_summary.png) | Row, column, duplicate, and order-ID comparison |
| [`assets/results/missing_values.png`](./assets/results/missing_values.png) | Missing-value comparison |
| [`assets/results/order_status.png`](./assets/results/order_status.png) | Cleaned order-status distribution |

## Dataset fields

The source contains retail order, customer, product, payment, sales, shipping, return, and customer-satisfaction fields. Important fields include:

- `order_id`, `customer_id`, `order_date`
- `age`, `gender`, `region`, `city`
- `product_category`, `product_name`, `quantity`, `unit_price`
- `discount_pct`, `sales_amount`, `profit`
- `shipping_cost`, `days_to_ship`, `payment_method`
- `customer_satisfaction`, `return_flag`, `order_status`

The cleaned file adds `satisfaction_missing`, a Boolean flag that identifies records with no customer-satisfaction rating.

## Cleaning workflow

1. Loaded the raw CSV and profiled missing values, duplicates, data types, ranges, text inconsistencies, and dates.
2. Removed 30 fully empty rows and 80 exact duplicate rows after the blank-row removal.
3. Standardized `gender` to `Male`, `Female`, or `Other`.
4. Converted `order_status` values to consistent Title Case.
5. Parsed three date formats into a single datetime column. Slash-separated dates were interpreted as day/month/year.
6. Removed 8 rows containing the quantity placeholder `999`.
7. Converted impossible `age`, `quantity`, `shipping_cost`, and `days_to_ship` values to missing.
8. Applied IQR-based outlier review:
   - Capped `shipping_cost` to the calculated range of 13.61 to 112.88.
   - Set `days_to_ship` values above 15.5 to missing.
   - Retained other flagged values where they were plausible for the product or business context.
9. Filled `age`, `quantity`, `days_to_ship`, `discount_pct`, and `shipping_cost` with medians.
10. Left `customer_satisfaction` missing and added `satisfaction_missing` so customer opinions were not invented.
11. Corrected text, integer, float, Boolean, datetime, and nullable-integer data types.
12. Ran assertions and reloaded the saved CSV to verify the output.

## Cleaning summary

| Cleaning step | Result |
|---|---:|
| Fully empty rows removed | 30 |
| Exact duplicate rows removed | 80 |
| Gender spellings standardized | 431 values |
| Order-status values standardized | 152 values |
| Date values standardized | 267 values |
| Quantity placeholder `999` rows removed | 8 |
| Missing ratings retained rather than imputed | 345 |
| Final cleaned rows | 4,192 |
| Final cleaned columns | 22 |

## Key results

- The final dataset contains **4,192 rows and 22 columns**.
- All remaining `order_id` values are unique.
- There are no exact duplicate records in the cleaned CSV.
- Standardized gender values are limited to `Male`, `Female`, and `Other`.
- The cleaned `order_date` range is **2020-01-01 to 2024-12-30**.
- Missing customer-satisfaction values remain missing; 345 records are identified with `satisfaction_missing = True`.
- Validation assertions confirm the cleaned IDs, duplicates, ranges, gender categories, Title Case statuses, and data types.

### Dataset summary

![Raw and cleaned dataset summary](assets/results/dataset_summary.png)

The cleaned output has fewer records, one additional analysis column, no exact duplicates, and 4,192 unique order IDs.

### Missing-value treatment

![Missing values before and after cleaning](assets/results/missing_values.png)

Missing values in age, quantity, discount, shipping time, and shipping cost are handled with median imputation. Customer satisfaction is intentionally left missing and flagged separately.

### Cleaned order-status distribution

![Cleaned order-status distribution](assets/results/order_status.png)

The cleaned file contains 2,725 delivered, 610 returned, 346 cancelled, 327 shipped, and 184 pending orders.

These results describe the supplied dataset and the cleaning rules used in this notebook. They should not be treated as universal conclusions about retail data.

## Technologies

- Python
- pandas
- NumPy
- Jupyter Notebook
- Matplotlib

## Run the project

From this project directory, install the required packages:

```bash
python -m pip install pandas numpy matplotlib jupyter
```

Start Jupyter and open the notebook:

```bash
jupyter notebook
```

Run `Task3_Data_Cleaning.ipynb` from top to bottom. The final cell saves `retail_sales_cleaned.csv` in this directory.
