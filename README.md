# Bio-One Data Analytics Capstone

**Python | pandas | Jupyter Notebook | Exploratory Data Analysis | Business Analytics**

## About the Project

This project was completed as part of my Data Analytics program at Fanshawe College through a Riipen capstone collaboration with **Bio-One of Oceanside & South OC**.

Bio-One had several years of information about customer inquiries, estimates, completed jobs, revenue, and profitability. The challenge was turning those records into a clearer picture of business performance. Our team focused on understanding which opportunities became completed work, where potential sales were being missed, and whether average job values were changing over time.

The analysis covered records from **2022 through October 2026**. The team used the findings to support a business report, a Power BI dashboard, and a presentation with practical recommendations.

## My Role

My main responsibility was **Python coding and data analysis**. I worked on:

- Combining yearly worksheets into one dataset and preparing it for analysis.
- Cleaning column names and text fields, handling missing values, removing duplicates, and standardizing service and lead-source categories.
- Using pandas and Jupyter Notebook to explore the data and calculate business metrics.
- Building analyses and charts for completion rates, lead sources, rejected estimates, pricing trends, revenue, and profitability.
- Reviewing outputs for accuracy, including correcting a DataFrame export issue and updating affected results.

This was a **team project**. The final report, dashboard, and presentation reflect the team's combined work; my individual focus was the coding and analytical workflow.

## Skills and Tools

| Skill or tool | How I used it | Project files |
|---|---|---|
| **Python and pandas** | Data cleaning, transformation, grouping, and KPI calculations | [Cleaning notebook](notebooks/01_data_cleaning.ipynb), [Analysis notebook](notebooks/03_business_analysis.ipynb) |
| **Jupyter Notebook** | Organized and documented the workflow | [All notebooks](notebooks/) |
| **Data preparation / ETL** | Merged annual worksheets, standardized categories, checked missing values and duplicates | [Cleaning notebook](notebooks/01_data_cleaning.ipynb) |
| **Exploratory data analysis** | Examined distributions and identified data-quality issues | [EDA notebook](notebooks/02_exploratory_analysis.ipynb) |
| **Matplotlib / visualization** | Created charts to explain trends and comparisons | [Business analysis notebook](notebooks/03_business_analysis.ipynb) |
| **Business communication** | Connected analysis to decisions about sales opportunities and profitability | [Final report](reports/BioOne_Final_Report.pdf) |

The team also developed a **Power BI dashboard** as part of the capstone. I am not presenting its development as my individual contribution.

## Project Highlights

The following results are based on the historical records analyzed, not on a live business system:

- **Completion:** 1,105 of 2,021 records were marked completed, an overall record completion rate of **54.68%**. This is not a verified quote-to-job conversion rate because the denominator includes all records.
- **Lead sources:** Referral records had a **77.94%** completion rate, compared with **43.94%** for Google. Google generated more records, but referrals converted more often.
- **Rejected estimates:** The dataset contained approximately **$900,949 in estimated value** associated with rejected opportunities. This is potential opportunity value, not guaranteed lost revenue.
- **Service opportunities:** Hoarding and Mold & Water together accounted for about **68% of rejected estimate value**, making them useful areas to review for follow-up improvements.
- **Job value:** Average completed-job revenue declined from approximately **$2,518 in 2024** to **$1,938 in 2025**. This raised questions about pricing, job size, and service mix.

These findings supported recommendations to improve follow-up on high-value estimates, strengthen referral relationships, review lead-source effectiveness, and monitor average job value alongside job volume.

## Repository Guide

```text
bio-one-data-analytics-capstone/
├── README.md
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_exploratory_analysis.ipynb
│   └── 03_business_analysis.ipynb
├── reports/
│   └── BioOne_Final_Report.pdf
└── data/
    └── README.md
```

1. Start with [data cleaning](notebooks/01_data_cleaning.ipynb) to see how the records were prepared.
2. Continue to [exploratory analysis](notebooks/02_exploratory_analysis.ipynb) for initial checks and patterns.
3. Open the [business analysis](notebooks/03_business_analysis.ipynb) for the main calculations and visualizations.
4. Read the [final report](reports/BioOne_Final_Report.pdf) for the business story, findings, and recommendations.
5. See the [data availability note](data/README.md) for privacy information.

## Data Privacy and Reproducibility

The original client dataset is **not included** because it contains confidential customer, operational, and financial information. The notebooks are shared as examples of the code and approach, with saved outputs removed. They cannot reproduce the reported results without authorized access to the source data.

The report and code are included with permission. Any figures should be interpreted as historical analysis, and **2026 is a partial year**. No synthetic dataset is presented as actual Bio-One data.

---

*Portfolio project by Bruno Lopes | Fanshawe College, Data Analytics*
