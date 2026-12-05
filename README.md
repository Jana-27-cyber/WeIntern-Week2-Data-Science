# WeIntern Data Science Internship: Week 2 Assignment

**Author:** Janarthanan M
**Dataset:** [E-Commerce Data (Online Retail)](https://www.kaggle.com/datasets/carrie1/ecommerce-data) from Kaggle, file `data.csv`
(UK online gift shop transactions, 01 Dec 2010 to 09 Dec 2011, about 5.4 lakh order lines)

One dataset is used for all three tasks. The output of each task is the input of the next one.

| Task | Notebook | Input | Main outputs |
|---|---|---|---|
| 1. Data Cleaning | `Task1_Data_Cleaning.ipynb` | `data.csv` (raw) | `cleaned_online_retail.csv`, `data_cleaning_report.md`, `country_code_mapping.csv` |
| 2. Exploratory Data Analysis | `Task2_EDA.ipynb` | `cleaned_online_retail.csv` | 9 labelled charts, 5 insights, conclusions, PDF export |
| 3. Sales Prediction Model | `Task3_Sales_Prediction.ipynb` | `cleaned_online_retail.csv` | `model_comparison.csv`, `daily_sales_with_features.csv`, `final_sales_model.joblib` |

## How to run (Google Colab)
1. Go to [colab.research.google.com](https://colab.research.google.com), sign in, and choose **Upload notebook**.
2. Open the notebooks **in order: Task 1, then Task 2, then Task 3**.
3. In the Colab left panel, click the folder icon, then the upload icon, and upload the file the notebook needs (see the "Input" column above).
   Task 1 needs the raw `data.csv`. Tasks 2 and 3 need `cleaned_online_retail.csv` (created by Task 1).
4. Click **Runtime, then Run all**. Wait until the last cell finishes.
5. To save the notebook with its outputs: **Commands, then "Download .ipynb"**.
   To make the PDF: press **Ctrl + P**, choose **Save as PDF**.

No extra installation is needed: Colab already has `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn` and `joblib`.
Run locally with Python 3.9+ and `pip install pandas numpy matplotlib seaborn scikit-learn joblib jupyter` if you prefer.

## Task summaries
### Task 1: Data Cleaning
Missing `Description` rows dropped, missing `CustomerID` labelled `Guest`, exact duplicates removed, columns renamed to snake_case,
dates converted to datetime, cancelled and invalid rows (quantity or price not positive, non-product codes such as postage) removed,
outliers capped with the IQR rule, `country` label-encoded, new column `total_sales = quantity x unit_price`.
The notebook ends with a validation step, a step-by-step row count, a before/after comparison table and a cleaning report.

### Task 2: EDA
Descriptive statistics, histograms with KDE, correlation heatmap, box plots, line charts (monthly and hourly trends), bar charts (country, product, weekday), scatter plot.
The insights section is calculated from the data by code. Main findings: the UK gives about 86% of sales; sales peak in November; about 76% of sales happen between 10:00 and 15:59; there are no Saturday sales; cheap items sell in larger quantities.

### Task 3: Sales Prediction
Daily sales are predicted from date features, lag features and rolling averages (calculated only from past days, so there is no data leakage).
Models: Linear Regression (baseline), Random Forest, Gradient Boosting, compared with RMSE, MAE and R-squared, plus a naive "yesterday" baseline.
The best tree model is tuned with `GridSearchCV` (5-fold cross-validation on training data only).
The notebook also reports a time-based check and a stability check over 5 random splits, and states the limitations honestly.

## Notes
- All results are repeatable: random seeds are fixed (`random_state=42`).
- All code has comments, and each step has a short explanation in the notebook.
- Only one year of data is available, so the Christmas-season forecast is a known limitation (explained in Task 3).
