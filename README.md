# 📊 GSTroscope — GST Revenue Intelligence & Reconciliation | India

### *Turning India's GST Data into Meaningful Financial Insights.*

![Project](https://img.shields.io/badge/Project-MBA%20Finance-blue)
![Domain](https://img.shields.io/badge/Domain-Financial%20Analytics-success)
![Python](https://img.shields.io/badge/Python-Data%20Analysis-yellow)
![Google Colab](https://img.shields.io/badge/Platform-Google%20Colab-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 🚀 1. Project Overview

**GSTroscope** is an MBA Finance capstone project focused on analysing India's Goods and Services Tax (GST) revenue trends through financial data analytics, data quality assessment and reconciliation techniques.

The project uses monthly GST collection data covering **July 2017 to March 2026** to understand how reported gross GST collections have changed over time, compare domestic and import collections, evaluate financial-year performance and identify differences between reported totals and their components.

Using Python in Google Colab, the project transforms raw financial data into structured analysis, visual insights and reconciliation checks.

The objective is not just to present revenue numbers, but to demonstrate how financial data can be examined, validated and communicated for better financial reporting and decision-making.

## 🎯 2. Business Problem

Monthly GST collection figures provide important information about government revenue. However, reviewing individual monthly figures does not automatically explain:

- How revenue has moved over time.
- Which financial years recorded higher collections.
- How domestic and import collections contribute to the total.
- Whether the reported gross collection agrees with its components.
- Whether the underlying dataset is sufficiently consistent for financial analysis.

**Business question:**

How can monthly GST collection data be transformed into meaningful financial insights while maintaining data quality, source traceability and reconciliation controls?

## 🎯 3. Project Objectives

1. Analyse monthly gross GST collection trends from July 2017 to March 2026.
2. Compare financial-year-wise GST revenue performance.
3. Examine domestic and import collection contributions.
4. Analyse reported tax components such as CGST, SGST, IGST and Compensation Cess.
5. Perform data quality checks on missing values, duplicate records and reporting dates.
6. Calculate month-wise reconciliation differences.
7. Develop charts and financial dashboards for easier interpretation.
8. Recommend practical controls for financial reporting and revenue monitoring.

## 📂 4. Dataset at a Glance

| Dataset Parameter | Project Details |
|---|---|
| Reporting period | July 2017 – March 2026 |
| Monthly observations | 105 |
| Dataset variables | 18 |
| Reporting frequency | Monthly |
| Financial years covered | 9 |
| Monetary unit | ₹ Crore |
| Data format | CSV |
| Analysis environment | Google Colab |

**Dataset structure:** Each row represents one monthly observation. The fields include reporting dates, financial years, tax components, domestic and import collections, gross GST collection and source metadata.

## 📌 5. Verified Data Source & Traceability

The project data collection specification identifies the following primary reference:

**GSTN – 9 Years of GST Statistical Report (2017–2026)**

Official website: https://gstn.org.in/

The data collection process was designed around:
- Monthly reporting from July 2017 to March 2026.
- 105 expected monthly observations.
- 18 specified dataset fields.
- Source name, source page and source URL references.
- Consistent date, financial-year and monetary formats.
- Validation of missing values, duplicates and reconciliation differences.

**Data integrity note:** The dataset's source attribution and individual figures should be checked against the original publication and page references before being treated as independently verified official figures.

## 🛠️ 6. Tools & Technologies

| Tool / Technology | Application |
|---|---|
| Python | Financial data analysis |
| Google Colab | Notebook execution and documentation |
| Pandas | Data cleaning, grouping and aggregation |
| NumPy | Numerical calculations and validation |
| Matplotlib | Financial trend visualisation |
| Seaborn | Statistical visualisation |
| Microsoft Excel / Google Sheets | Data review and supporting calculations |
| NotebookLM | Research and source-based understanding |
| Generative AI | Prompt engineering and analytical assistance |
| GitHub | Project documentation and portfolio management |

## ⚙️ 7. Project Workflow

The project follows a structured financial analytics workflow:

**Phase 1 — Business Understanding**
- Defined the project problem and analytical objectives.
- Identified the key financial indicators.

**Phase 2 — Data Collection**
- Prepared structured data extraction instructions.
- Defined reporting period, dataset fields and source traceability requirements.

**Phase 3 — Data Loading & Exploration**
- Imported the CSV dataset into Google Colab.
- Reviewed rows, columns, data types and descriptive statistics.

**Phase 4 — Data Quality Assessment**
- Checked missing values.
- Identified duplicate records and repeated dates.
- Reviewed date formats and numeric fields.
- Examined valid zero values.

**Phase 5 — Data Preparation**
- Prepared the dataset for analysis.
- Standardised date handling.
- Sorted records chronologically.
- Retained the original reported figures.

**Phase 6 — Financial Analysis**
- Calculated cumulative gross GST collection.
- Analysed monthly averages and median.
- Prepared financial-year summaries.
- Compared domestic and import collections.

**Phase 7 — Visualisation**
- Monthly revenue trend analysis.
- Financial-year comparison.
- Domestic versus import comparison.
- Distribution and statistical screening.

**Phase 8 — Reconciliation**
- Compared gross GST collection with domestic plus import components.
- Calculated monthly differences.
- Identified non-zero reconciliation exceptions.

**Phase 9 — Reporting**
- Interpreted findings.
- Prepared visual outputs.
- Developed recommendations and project documentation.

## 📈 8. Key Financial Findings

The following figures are based on the project's supplied dataset and analytical report.

### Overall Revenue Performance

| Financial Indicator | Result |
|---|---:|
| Total reported gross GST | ₹14,131,771 crore |
| Average monthly collection | ₹134,588.3 crore |
| Median monthly collection | ₹131,526 crore |
| Highest monthly collection | ₹236,716 crore |
| Highest collection month | April 2025 |
| Lowest monthly collection | ₹21,572 crore |
| Lowest collection month | July 2017 |

### Domestic vs Import Collection

| Collection Category | Total Collection | Share |
|---|---:|---:|
| Domestic | ₹10,584,015 crore | 74.9% |
| Imports | ₹3,547,756.1 crore | 25.1% |

Domestic collections represent the larger share of the combined domestic and import component totals in the supplied dataset.

### Financial-Year Performance

- FY 2025–26 recorded the highest financial-year total in the supplied series.
- Reported gross GST collection for FY 2025–26 was approximately **₹2,331,818 crore**.
- FY 2017–18 contains only nine months because the dataset begins in July 2017.

**Important:** FY 2017–18 is a partial financial year. It should not be compared directly with complete 12-month financial years without adjusting for the difference in coverage.

## 🔍 9. Data Quality & Reconciliation Results

Data validation is an important part of this project because financial analysis is only useful when the underlying figures are reviewed properly.

### Data Quality Checks

| Validation Check | Result |
|---|---:|
| Total monthly records | 105 |
| Dataset fields | 18 |
| Missing cells | 1 |
| Exact duplicate rows | 0 |
| Unique monthly dates | 105 |
| Repeated monthly dates | 0 |

One recorded zero value in the Cess_Domestic field was retained as a valid zero rather than treated as missing.

### Reconciliation Method

The project compares reported gross GST collection with the sum of domestic and import collections.

**Formula:**

`Reconciliation Difference = Gross GST Collection − (Gross Domestic + Gross Imports)`

| Reconciliation Indicator | Result |
|---|---:|
| Months tested | 105 |
| Months with zero difference | 56 |
| Months with non-zero difference | 49 |
| Largest positive difference | ₹2 crore |
| Largest negative difference | -₹4 crore |
| Maximum absolute difference | ₹4 crore |
| Net sum of differences | -₹0.10 crore |

**Interpretation:** The differences are small compared with the overall collection totals, but they should remain visible in the reconciliation schedule until verified. They may require investigation of rounding, classification, source transcription or reporting definitions. The current analysis does not establish the cause of these differences.

## 📊 10. Analytical Visualisations

The project includes financial visualisations to communicate the results more clearly:

- 📈 Monthly Gross GST Collection Trend
- 📊 Financial-Year Collection Comparison
- 🧾 Domestic vs Import Collection Analysis
- 📉 Monthly Collection Distribution
- 📦 IQR-Based Statistical Screening
- 🔎 Month-Wise Reconciliation Difference Analysis

These visualisations help identify patterns, compare financial periods and highlight values that may require further review.

## 💡 11. Business Recommendations

Based on the analysis, the following recommendations are proposed:

**1. Introduce Monthly Reconciliation Controls**

Maintain a monthly reconciliation statement showing reported gross GST, domestic collection, import collection and the resulting difference.

**2. Improve Source Traceability**

Maintain original report references, source page numbers, URLs and extraction dates for every important financial figure.

**3. Standardise Financial Reporting**

Use consistent date formats, financial-year labels and monetary units across reporting periods.

**4. Build a GST Monitoring Dashboard**

Include monthly gross collection, financial-year performance, domestic/import composition and reconciliation exceptions.

**5. Establish an Exception Review Process**

Assign responsibility for investigating differences and maintain a record of review status, supporting evidence and closure.

**6. Expand Refund and Net Revenue Analysis**

Include reliable, period-matched refund data in a future version to analyse gross collections, refunds and net GST collections.

## ⚠️ 12. Project Scope & Limitations

- The analysis is descriptive and based on the supplied monthly dataset.
- FY 2017–18 is a partial financial year.
- One missing cell is reported in the project dataset; it should be reviewed before any analysis requiring that field.
- Non-zero domestic/import reconciliation differences require source-level verification.
- Dedicated monthly refund data is not available in the analysed dataset.
- Actual net GST collection has therefore not been calculated.
- The analysis does not establish the causes of changes in GST collections.
- Data quality checks do not independently prove the accuracy of every original source figure.

## 👨‍💻 13. My Individual Contribution

As an MBA Finance student, I contributed to the project through financial research, analytical work and documentation.

My individual work included:

- Understanding the GST revenue reconciliation problem.
- Defining project objectives and financial research questions.
- Preparing structured data collection and validation requirements.
- Reviewing the monthly GST dataset.
- Working with Python and Google Colab for financial data analysis.
- Performing data quality checks and data preparation.
- Analysing monthly and financial-year collection trends.
- Comparing domestic and import collections.
- Performing reconciliation calculations and interpreting differences.
- Developing charts and visual analytical outputs.
- Preparing project findings, recommendations and documentation.

The capstone presentation and prompt engineering log were group deliverables, while the capstone project report was prepared individually.

## 🎓 14. Skills Acquired

### Technical Skills
- Python fundamentals for financial analytics.
- Pandas and NumPy.
- Data cleaning and preprocessing.
- Financial data aggregation.
- Descriptive statistical analysis.
- Data visualisation.
- Data quality assessment.
- Financial reconciliation.
- Google Colab.
- Excel / Google Sheets.
- GitHub documentation.

### Finance & Analytical Skills
- GST revenue analysis.
- Financial-year performance analysis.
- Domestic and import revenue composition.
- Financial reporting controls.
- Reconciliation and exception identification.
- Data interpretation.
- Business problem-solving.
- Research and source evaluation.

### Professional Skills
- Analytical thinking.
- Critical evaluation of financial data.
- Prompt engineering.
- Research documentation.
- Report writing.
- Presentation and communication.

## 📁 15. Repository Structure

```text
GSTroscope/
│
├── README.md
│
├── 01_GST_Revenue_Reconciliation_Colab_Notebook.ipynb
│
├── 02_GST_Capstone_Presentation.pptx
│
├── 03_GST_Prompt_Engineering_Log.docx
│
├── 04_GST_Capstone_Project_Report_Individual.docx
│
└── GSTroscope_Industry_Ready_Project_Portfolio.pdf
```

## 📚 16. Project Resources

| Resource | Link |
|---|---|
| Google Colab Notebook | Available in this repository |
| Capstone Presentation | Available in this repository |
| Prompt Engineering Log | Available in this repository |
| Individual Project Report | Available in this repository |
| Industry-Ready Portfolio PDF | Available in this repository |
| GSTN Website | https://gstn.org.in/ |
| NotebookLM Research | [Add your shareable NotebookLM link] |

## 🏁 17. Final Project Conclusion

GSTroscope demonstrates how financial data analytics can be applied to a real-world public revenue reporting context.

Through 105 monthly observations covering July 2017 to March 2026, the project examines GST collection trends, domestic and import composition, financial-year performance, data quality and reconciliation differences.

The project also demonstrates the importance of not relying only on financial totals or visual trends. A sound financial review must consider data completeness, reporting-period comparability, source traceability and reconciliation controls.

This capstone helped me connect MBA Finance concepts with practical Python-based analytical tools and develop an understanding of how structured financial data can support reporting, monitoring and decision-making.

---

### 👤 Project Profile

**Project:** GSTroscope – GST Revenue Intelligence & Reconciliation  
**Domain:** MBA Finance | Financial Data Analytics | Tax Analytics  
**Analysis Period:** July 2017 – March 2026  
**Tools:** Python | Google Colab | Pandas | NumPy | Matplotlib | Seaborn | Excel | GitHub

### ✨ *Turning Financial Data into Meaningful Insights.*
