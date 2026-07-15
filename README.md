# Customer ETL Pipeline

## Project Overview

This project demonstrates an end-to-end Customer Data ETL (Extract, Transform, Load) pipeline using Python and Pandas.

The project extracts data from multiple datasets, performs data cleaning and transformation, integrates customer, order, and product information, generates business insights, and exports a final analytical dataset ready for reporting and dashboard creation.

---

## Project Objectives

- Extract customer, order, and product datasets
- Clean missing and inconsistent data
- Merge multiple datasets into one analytical dataset
- Perform business KPI analysis
- Generate visualizations for business insights
- Export the final processed dataset

---

## Technologies Used

- Python
- Pandas
- Matplotlib
- Jupyter Notebook
- Git
- GitHub

---

## Project Structure

```
Customer-ETL-Pipeline
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── customer_etl_pipeline.ipynb
│
├── scripts/
│   ├── extract.py
│   └── generate_data.py
│
├── main.py
├── requirements.txt
├── .gitignore
└── README.md
```

---

## ETL Workflow

### Extract

- Loaded customer, orders, order items, and product datasets.

### Transform

- Removed duplicate records
- Handled missing values
- Converted date columns into datetime format
- Calculated delivery days
- Merged multiple datasets
- Created business-ready analytical dataset

### Load

- Exported cleaned dataset to:

```
data/processed/final_dataset.csv
```

---

## Business Analysis

The project includes:

- Monthly Sales Revenue Trend
- Top Product Categories by Revenue
- Top States by Revenue
- Top Cities by Revenue
- Order Status Distribution
- Delivery Time Analysis

---

## Key Business Insights

- Beauty & Health generated the highest revenue among all product categories.
- São Paulo contributed the largest share of total sales.
- Most customer orders were successfully delivered.
- Average order value was approximately **137.75**.
- Average delivery time was approximately **12 days**.

---

## Output

The final processed dataset is available at:

```
data/processed/final_dataset.csv
```

---

## Future Improvements

- Build an interactive Power BI dashboard.
- Automate the ETL pipeline.
- Deploy the pipeline using cloud services.
- Schedule automated data refreshes.

---

## Author

**WebHubio**

GitHub:
https://github.com/WebHubio22222222222222222222222222222222222222222222222222222222222222222222222222222222222222222222222222222 
