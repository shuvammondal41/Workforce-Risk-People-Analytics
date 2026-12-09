# Human Resource Data Analysis

**Workforce Analytics | Employee Attrition | Power BI | Python**

This project explores employee attrition and workforce trends through data cleaning, exploratory analysis and interactive reporting. The aim is to help HR teams understand where employee departures are concentrated and identify areas that may need further investigation.

## Project Overview

Employee attrition can affect workforce stability, recruitment costs and operational continuity. This project brings employee demographics, job roles, compensation and tenure into a single dashboard, making it easier to explore retention-related patterns across departments.

## Dashboard Preview

![HR analytics dashboard showing workforce KPIs and attrition breakdowns](dashboard/a4.png)

Additional views: [Department analysis](dashboard/a1.png) · [Filtered dashboard](dashboard/a2.png)

## Key Findings

The saved Power BI dashboard shows the following results for its processed dataset:

| Metric | Result |
| --- | ---: |
| Total employees | 1,416 |
| Employees with attrition | 229 |
| Overall attrition rate | 16.17% |
| Average employee age | 37 years |
| Average monthly salary | 6.52K |
| Average working years | 7.0 |

- **Age:** Employees aged 26–35 account for 111 of 229 departures (48.5% of recorded attrition).
- **Job role:** Laboratory Technicians and Sales Executives record 60 and 55 departures, respectively.
- **Compensation:** The lowest salary bracket (up to 5K) has the largest number of departures.
- **Tenure:** Employees with one year at the company account for 57 departures, the highest count shown for a single tenure year.

These are descriptive patterns, not evidence that any particular factor causes attrition. Comparing attrition rates within each group, rather than only departure counts, would help assess relative retention risk.

## Tools and Technologies

| Tool | Purpose |
| --- | --- |
| Python | Data preparation and analysis |
| Pandas | Data cleaning, validation and aggregation |
| Jupyter Notebook | Documenting the data preparation workflow |
| Microsoft Power BI | Interactive dashboards and business reporting |
| CSV | Workforce data storage |

## Analysis Workflow

1. **Data exploration:** Inspect the dataset structure, employee attributes, missing values and categorical fields.
2. **Data cleaning:** Remove incomplete records and duplicates where present, and standardise inconsistent business travel labels.
3. **Data aggregation:** Summarise workforce demographics, including employee counts by age and gender.
4. **Dashboard development:** Present six HR KPIs and seven analytical visuals, with department-level filters.
5. **Insight generation:** Explore attrition by age, gender, education, salary, job role and years at the company.

## Repository Structure

```text
Human_Resource_Data_Analysis/
├── dashboard/
│   ├── a1.png
│   ├── a2.png
│   ├── a4.png
│   └── dashboard1.pbix
├── data/
│   └── HR-Employee-Attrition.csv
├── data_cleaning/
│   └── HR_data.ipynb
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/ayan101203/Human_Resource_Data_Analysis.git
cd Human_Resource_Data_Analysis
```

Alternatively, download the repository as a ZIP and extract it.

### 2. Explore the data

Install the Python dependencies imported by the notebook:

```bash
pip install pandas matplotlib seaborn jupyter
jupyter notebook
```

Open `data_cleaning/HR_data.ipynb`. Replace the original machine-specific CSV input and export paths with local paths. When running from the `data_cleaning` directory, the input can be set to:

```python
from pathlib import Path
import pandas as pd

df = pd.read_csv(Path("..") / "data" / "HR-Employee-Attrition.csv")
```

**Important:** The included CSV differs from the dataset used in the saved notebook. Review the data consistency note below before running the full notebook or trying to reproduce the dashboard.

### 3. Explore the dashboard

Open `dashboard/dashboard1.pbix` in Microsoft Power BI Desktop (Windows). Use the department filters to explore workforce metrics and attrition breakdowns. If refreshing the report requires an unavailable source file, update its data source to a compatible local dataset first. Dashboard screenshots are available in the `dashboard/` directory for viewing without Power BI.

## Data Consistency and Reproducibility

The repository contains different versions of the workforce data:

| Source | Records | Details |
| --- | ---: | --- |
| Included CSV | 1,470 | 35 columns; 237 attrition cases; no missing cells or exact duplicate rows detected |
| Saved notebook input | 1,480 | 38 columns, including EmpID, AgeGroup and SalarySlab |
| Saved notebook output / dashboard population | 1,416 | Notebook removes 57 records with missing manager-tenure values and 7 duplicates |

The included CSV has an attrition rate of 16.12%, whereas the saved dashboard reports 16.17%. The exact notebook input and exported cleaned CSV are not included in the repository. The notebook and dashboard therefore cannot be assumed to reproduce the same results directly from the bundled CSV. The saved dashboard figures above are reported separately from the bundled data.

## Future Improvements

- Align the notebook, source dataset and dashboard to a single reproducible data pipeline.
- Replace hard-coded file paths and automate data quality checks.
- Add group-level attrition rates to distinguish large employee groups from groups with higher relative retention risk.
- Document KPI definitions and data transformations to improve transparency and traceability.

## Business Value

This project demonstrates how workforce data can be transformed into accessible business insights using data validation, descriptive analytics and interactive reporting. It provides a practical foundation for identifying potential workforce risks and supporting evidence-informed retention discussions.
