# Supermarket Sales Analysis

### Turning Retail Transaction Data into Meaningful Business Insights

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/Power_BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/Status-In_Progress-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" />
</p>

---

## Overview

**Supermarket Sales Analysis** is an end-to-end data analytics project that explores supermarket transaction data to uncover sales trends, customer purchasing behaviour, product performance, and business patterns.

Using Python, data analysis techniques, and Power BI, this project aims to transform raw transactional data into actionable insights that can support better business decisions.

The project covers the complete analytics workflow — from data cleaning and preprocessing to exploratory data analysis, KPI development, and dashboard visualisation.

## Project Objectives

- Analyse overall supermarket sales performance.
- Identify top-performing product categories.
- Compare sales across different branches and cities.
- Understand customer purchasing behaviour.
- Examine payment method preferences.
- Explore sales patterns across different times and days.
- Analyse gross income and customer ratings.
- Develop meaningful business KPIs and recommendations.

## 📂 Dataset Overview

The project uses a supermarket sales dataset containing **1,000 transaction records**.

| Dataset Attribute | Description |
|:---|:---|
| Domain | Retail / Supermarket |
| Total Records | 1,000 |
| Processed Columns | 23 |
| Raw Format | Excel (.xlsx) |
| Processed Format | CSV (.csv) |
| Analysis Type | Exploratory & Business Analysis |

**Dataset files**

| File | Description |
|:---|:---|
| `supermarkt_sales.xlsx` | Original raw dataset |
| `clean_data.csv` | Cleaned and processed dataset |
| `data_dictionary.csv` | Column descriptions and definitions |

> Dataset attribution and licensing details are documented in [`DATA_SOURCES.md`](DATA_SOURCES.md).

## 🛠️ Tech Stack

| Technology | Application |
|:---|:---|
| Python | Data analysis and preprocessing |
| Pandas | Data manipulation |
| NumPy | Numerical computation |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Jupyter Notebook | Interactive analysis |
| Power BI | Interactive dashboard |
| Git & GitHub | Version control |

## ⚙️ Project Workflow

```text
Raw Dataset
     │
     ▼
Data Inspection
     │
     ▼
Data Cleaning & Preprocessing
     │
     ▼
Exploratory Data Analysis
     │
     ▼
Statistical & Business Analysis
     │
     ▼
KPI Development
     │
     ▼
Power BI Dashboard
     │
     ▼
Business Insights & Recommendations
```

## 🔍 Business Questions

The analysis focuses on answering the following questions:

1. Which product lines generate the highest revenue?
2. Which branch performs best in terms of sales?
3. Which city contributes the most to overall revenue?
4. What are the most preferred payment methods?
5. Which customer type contributes more to sales?
6. How do purchasing patterns differ across genders?
7. What are the busiest shopping hours?
8. How do sales vary across weekdays and months?
9. What patterns can be observed in customer ratings?
10. How does gross income vary across product lines?

## Key Performance Indicators

| KPI | Business Purpose |
|:---|:---|
| Total Sales | Measures overall revenue |
| Total Transactions | Measures transaction volume |
| Units Sold | Measures product quantity sold |
| Average Transaction Value | Measures average spending per transaction |
| Gross Income | Evaluates recorded gross income |
| Average Customer Rating | Measures customer satisfaction scores |

For detailed definitions and calculation notes, see [`KPI_Dictionary.md`](documentation/KPI_Dictionary.md).

## Dashboard

The interactive Power BI dashboard will provide a visual overview of supermarket performance.

**Dashboard Preview**

![Dashboard Preview](dashboard/dashboard_preview.png)

*Dashboard preview will be updated after dashboard development.*

## Repository Structure

```text
Supermarket-Sales-Analysis/
│
├── data/
│   ├── raw/
│   │   └── supermarkt_sales.xlsx
│   │
│   ├── processed/
│   │   └── clean_data.csv
│   │
│   └── data_dictionary.csv
│
├── analysis/
│   ├── data_cleaning.ipynb
│   ├── exploratory_data_analysis.ipynb
│   └── README.md
│
├── dashboard/
│   ├── Supermarket_Sales_Dashboard.pbix
│   ├── dashboard_preview.png
│   └── README.md
│
├── documentation/
│   ├── KPI_Dictionary.md
│   └── Data_Model.md
│
├── reports/
│   ├── figures/
│   └── Project_Report.pdf
│
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── PULL_REQUEST_TEMPLATE.md
│
├── .gitattributes
├── .gitignore
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── DATA_SOURCES.md
├── LICENSE
├── README.md
├── requirements.txt
└── SECURITY.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Supermarket-Sales-Analysis.git
```

### 2. Navigate to the project directory

```bash
cd Supermarket-Sales-Analysis
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the environment

**Windows**
```bash
venv\Scripts\activate
```

**macOS / Linux**
```bash
source venv/bin/activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebooks inside the `analysis/` directory to explore the project.

## Business Insights

Validated findings and recommendations will be added after the analysis is completed.

Areas of investigation include:

- Revenue distribution across product lines.
- Branch and city performance.
- Customer purchasing patterns.
- Payment method distribution.
- Peak shopping hours.
- Customer rating trends.

## Future Enhancements

- [ ] Complete exploratory data analysis.
- [ ] Perform statistical analysis.
- [ ] Develop an interactive Power BI dashboard.
- [ ] Document key business findings.
- [ ] Add dashboard screenshots.
- [ ] Publish the final project report.
- [ ] Include actionable business recommendations.

## Project Documentation

| Document | Description |
|:---|:---|
| [Data Sources](DATA_SOURCES.md) | Dataset attribution and licensing |
| [KPI Dictionary](documentation/KPI_Dictionary.md) | KPI definitions |
| [Contributing](CONTRIBUTING.md) | Contribution guidelines |
| [Code of Conduct](CODE_OF_CONDUCT.md) | Community standards |
| [Security Policy](SECURITY.md) | Security guidelines |
| [Changelog](CHANGELOG.md) | Project updates |

## Limitations

- The analysis is limited to the transactions available in the dataset.
- Observed patterns do not establish causal relationships.
- Findings should not automatically be generalised to all supermarket businesses.
- Dataset redistribution is subject to the original publisher's licence.

## License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for details.

The dataset remains subject to its original licensing and attribution requirements.

---

##  Author

**Priya Yadav**

*Aspiring Data Analyst | Python | SQL | Power BI*

[GitHub](https://github.com/prriyayadav)

---

<p align="center">
  <b>Thank you for exploring this project!</b>
  <br>
  If you find this repository useful, consider giving it a ⭐
</p>
