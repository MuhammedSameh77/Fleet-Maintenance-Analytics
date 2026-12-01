# Fleet Maintenance Analytics

Analysis of fleet maintenance spending and high-cost repair patterns, using a Power BI dashboard and a machine learning classification model.

## Business Problem

Maintenance expenses directly affect the operating costs of a commercial truck fleet. Management wants to know:

> **Where is the company spending the most on maintenance, and which repair cases deserve closer attention?**

This project investigates spending across trucks and repair activities, identifies the patterns that contribute most to recorded maintenance costs, and flags repair cases that may need further review.

## Objectives

- Identify the trucks, repair categories and time periods that drive maintenance spending.
- Clean and standardize repair data (truck identifiers, categories, free-text descriptions).
- Build an interactive Power BI dashboard for management.
- Train a model that classifies repair records as **lower-cost** or **high-cost**, using a percentile-based threshold.
- Provide practical recommendations and be clear about the limits of the data.

## Data

| Source | Role | Notes |
|---|---|---|
| `maintenancepo-truck.xlsx` (`repairs`) | **Primary** | 1,854 repair transactions, 208 trucks, May 2024 – May 2025 |
| `truck-finance.xlsx` | Truck attributes (year, model, ownership) | Joined by truck identifier |
| Mileage data (daily or weekly) | Usage context, e.g. cost per mile | *Choice to be finalized* |

The source files are in `data/raw/`.

**Known data challenges**
- Repair costs are highly skewed (median about $431, maximum about $28,858).
- 585 records (about a third) are labeled "Uncategorized" and carry a large share of total spending; free-text descriptions are inconsistent.
- Truck identifiers appear in different formats across sources (e.g. `Truck 0002` vs `SPOT-Truck 0002`) and must be standardized before joining.
- Findings describe only the trucks present in the repair data.

## Methodology

1. **Data preparation:** standardize truck IDs, parse dates, clean categories and descriptions, handle missing and duplicate values.
2. **Exploratory analysis:** cost distribution, spending by truck, category and time, outlier review.
3. **Dashboard:** KPIs, spending breakdowns and filters in Power BI.
4. **Modeling:**
   - Define "high-cost" with a percentile threshold (*to be finalized and justified*).
   - Exclude fields that leak the target (e.g. `company_covered`, which closely mirrors `amount`).
   - Train and compare classification models, evaluated with precision, recall and F1.
5. **Recommendations:** areas for further investigation, with assumptions stated.

## Project Structure

```
Fleet-Maintenance-Analytics/
├── data/
│   ├── raw/          # Original source files
│   └── processed/    # Cleaned data
├── notebooks/        # Cleaning, EDA and modeling notebooks
├── dashboard/        # Power BI file and screenshots
├── reports/          # Findings and recommendations
├── requirements.txt
└── README.md
```

## Tools & Technologies

- **Python:** pandas, NumPy, scikit-learn, matplotlib, seaborn
- **Power BI:** interactive dashboard
- **Jupyter Notebooks** in VS Code

## Key Findings

*To be added after the analysis is complete.*

## Important Notes

- A **high-cost** classification does not mean a repair was unnecessary, fraudulent or incorrect. It marks cases that may deserve a closer look.
- Model output is decision support, not proof.
- Results apply only to trucks present in the repair data.

## Getting Started

```bash
git clone https://github.com/MuhammedSameh77/Fleet-Maintenance-Analytics.git
cd Fleet-Maintenance-Analytics
pip install -r requirements.txt
```

## Team

- Muhammed Sameh
- Hager Gomaa
- Adma Mohamed
- Ahmed Nabil