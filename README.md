# E-Commerce Delivery Performance Analytics

## Project Overview

This project investigates delivery performance and customer
satisfaction using historical e-commerce data from Olist,
a Brazilian e-commerce marketplace.

The objective is to identify delivery delays, investigate
operational bottlenecks and provide data-driven business
recommendations.

## Business Objectives

- Evaluate delivery performance and late delivery rates.
- Identify regional and seller-level delivery patterns.
- Investigate the relationship between delivery delays
  and customer satisfaction.
- Develop an interactive Power BI dashboard.
- Provide actionable business recommendations.

## Dataset

Brazilian E-Commerce Public Dataset by Olist.

- Source: [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- Period: 2016–2018
- Order records: 99,441
- Number of datasets: 9

## Technology Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- MySQL
- Power BI
- Git and GitHub

## Initial Data Quality Findings

- Identified 2,965 missing customer delivery timestamps.
- Identified 8 delivered orders without recorded delivery dates.
- Identified 6 cancelled orders with recorded delivery dates.
- Identified 96,470 delivered orders with complete actual
  and estimated delivery timestamps.
- No completely duplicated order records were found.

## Project Structure

```text
olist-delivery-analytics/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
├── sql/
├── dashboard/
├── reports/
├── requirements.txt
└── README.md
```

## Getting Started

1. Download the dataset from Kaggle.
2. Extract the CSV files into `data/raw/`.
3. Create a Python virtual environment.
4. Install the dependencies.

```bash
python -m pip install -r requirements.txt
```

5. Open `notebooks/01_data_understanding.ipynb`
   and select the virtual environment as the Jupyter kernel.

## Project Status

- [x] Business problem definition
- [x] Data understanding
- [x] Initial data quality assessment
- [ ] Data cleaning and feature engineering
- [ ] SQL analysis
- [ ] Statistical analysis
- [ ] Power BI dashboard
- [ ] Business recommendations