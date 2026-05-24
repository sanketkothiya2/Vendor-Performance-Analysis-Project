# Vendor Performance Analysis Project

This project is a company-style vendor analysis workflow built around sales, purchases, purchase prices, and vendor invoice data. It combines Python, SQL, exploratory data analysis, statistical testing, and Power BI to evaluate vendor performance, profitability, inventory turnover, and purchasing efficiency.

## Business Goal

The main objective is to understand which vendors and brands drive sales and profit, where inventory is moving slowly, and how bulk purchasing affects unit cost and overall margin. The final output is meant to support pricing, purchasing, and inventory decisions.

## Project Workflow

1. Load raw CSV files into a local SQLite database.
2. Build a vendor-level summary table by joining purchases, sales, purchase prices, and vendor invoice data.
3. Clean and enrich the summary data with KPIs such as gross profit, profit margin, stock turnover, and sales-to-purchase ratio.
4. Explore the data in Jupyter notebooks using charts, outlier checks, correlations, confidence intervals, and hypothesis testing.
5. Present the findings in Power BI and in the final written report.

## Folder Overview

- `data/` - raw CSV inputs used by the Python scripts.
- `Vendor Analysis Project/ingestion_db.py` - loads the CSV files into `inventory.db`.
- `Vendor Analysis Project/get_vendor_summary.py` - creates and cleans the vendor summary table.
- `Vendor Analysis Project/Exploratory Data Analysis.ipynb` - EDA notebook.
- `Vendor Analysis Project/Vendor Performance Analysis.ipynb` - analysis notebook.
- `Vendor Analysis Project/vendor_sales_summary.csv` - prepared summary output.
- `Vendor Analysis Project/vendor_performance.pbix` - Power BI dashboard file.
- `Vendor Analysis Project/Vendor Performance Report.pdf` - final report.

## Key Outputs

- Vendor-level sales and purchase summary table.
- Profitability and inventory KPIs.
- Statistical comparison of vendor performance.
- Power BI dashboard for business review.
- Final report with recommendations.

## How To Run The Python Pipeline

1. Install the needed packages such as `pandas` and `sqlalchemy`.
2. Run `Vendor Analysis Project/ingestion_db.py` to load the CSV files into SQLite.
3. Run `Vendor Analysis Project/get_vendor_summary.py` to build and clean the vendor summary table.
4. Open the notebooks in Jupyter to continue analysis and visualization.

## Notes

- The text files `project guideline.txt` and `youtube summary.txt` are reference notes and are intentionally excluded from version control.
- The scripts create local runtime artifacts such as `inventory.db` and log files under `logs/`.