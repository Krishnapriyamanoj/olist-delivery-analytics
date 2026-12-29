# E-Commerce Delivery Performance and Customer Satisfaction Analysis

![Python](https://img.shields.io/badge/Python-3.13-blue)
![Pandas](https://img.shields.io/badge/Pandas-3.1.2-purple)
![Status](https://img.shields.io/badge/Status-In%20Progress-orange)

## Project Overview

This project analyses historical e-commerce transactions from
Olist, a Brazilian online marketplace, to investigate delivery
performance, operational bottlenecks and customer satisfaction.

The analysis aims to support operational decision-making by
identifying delivery patterns, evaluating seller performance
and investigating the relationship between delivery delays
and customer review scores.

## Business Questions

- What percentage of orders are delivered late?
- Which regions experience the highest delivery delay rates?
- Which stages of the delivery process contribute most to
  long delivery durations?
- Which sellers have the greatest volume of delayed orders?
- How does delivery performance relate to customer satisfaction?
- What operational improvements could reduce delivery delays?

## Dataset

**Source:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

| Attribute | Details |
|---|---|
| Industry | E-commerce |
| Geography | Brazil |
| Time period | 2016–2018 |
| Order records | 99,441 |
| CSV files | 9 |
| Data format | Relational CSV datasets |

The dataset contains information about orders, customers,
sellers, products, payments, reviews and geographical locations.

## Technology Stack

| Technology | Application | Status |
|---|---|---|
| Python | Data processing | Implemented |
| Pandas | Data exploration and validation | Implemented |
| Jupyter Notebook | Interactive analysis | Implemented |
| Git and GitHub | Version control | Implemented |
| NumPy | Numerical operations | Planned |
| MySQL | Relational data analysis | Planned |
| Matplotlib and Seaborn | Data visualisation | Planned |
| SciPy | Statistical analysis | Planned |
| Power BI | Interactive dashboards | Planned |

## Initial Data Quality Findings

The initial assessment identified inconsistencies between
recorded order statuses and delivery timestamps.

| Metric | Count |
|---|---:|
| Total order records | 99,441 |
| Delivered orders | 96,478 |
| Cancelled orders | 625 |
| Completely duplicated records | 0 |
| Missing approval timestamps | 160 |
| Missing carrier handover timestamps | 1,783 |
| Missing customer delivery timestamps | 2,965 |
| Delivered orders missing delivery timestamps | 8 |
| Cancelled orders with recorded delivery timestamps | 6 |
| Preliminary eligible delivery records | 96,470 |

### Analytical Decisions

- Preserve original records for overall order status analysis.
- Apply metric-specific filtering when handling missing values.
- Use delivered orders with complete actual and estimated
  delivery dates for delivery performance calculations.
- Investigate timestamp inconsistencies before calculating
  operational metrics.
- Compare calendar dates when classifying late deliveries.
- Validate table relationships before merging datasets
  to prevent duplicate counting.

## Project Structure

```text
olist-delivery-analytics/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   └── 01_data_understanding.ipynb
├── sql/
├── dashboard/
├── reports/
├── .gitignore
├── README.md
└── requirements.txt
```

Data directories are excluded from version control.
Additional project files will be added as the analysis progresses.

## Notebooks

| Notebook | Description |
|---|---|
| [01 - Data Understanding](notebooks/01_data_understanding.ipynb) | Data exploration, missing value assessment, duplicate checks and delivery status validation |

## Getting Started

The project has been developed using Python 3.13.3 on Windows.

### 1. Clone the repository

```bash
git clone https://github.com/Krishnapriyamanoj/olist-delivery-analytics.git
cd olist-delivery-analytics
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate the environment (Windows CMD)

```cmd
.venv\Scripts\activate.bat
```

### 4. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 5. Prepare the dataset

- Download the dataset from the Kaggle link above.
- Create the `data/raw/` and `data/processed/` directories.
- Extract all nine CSV files directly into `data/raw/`.

### 6. Run the analysis

- Open the project in VS Code.
- Open the notebook inside the `notebooks/` directory.
- Select the project's virtual environment as the Jupyter kernel.
- Ensure the notebook working directory is `notebooks/`.
- Execute all cells sequentially.

## Project Roadmap

- [x] Business problem definition
- [x] Development environment setup
- [x] Data acquisition
- [x] Initial data exploration
- [x] Missing value assessment
- [x] Duplicate and primary key validation
- [x] Delivery status consistency checks
- [ ] Data cleaning and feature engineering
- [ ] Multi-table integration
- [ ] SQL business analysis
- [ ] Statistical analysis
- [ ] Interactive Power BI dashboard
- [ ] Business insights and recommendations

## Limitations

- Missing timestamps may reflect different stages of the
  order lifecycle or incomplete data recording.
- Historical Brazilian e-commerce data may not generalise
  to other markets or current business conditions.
- Observational relationships cannot establish causation.
- Orders containing multiple sellers require careful
  interpretation when evaluating seller performance.
  