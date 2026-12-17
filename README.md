# Manufacturing Line Productivity, Downtime and Operational Efficiency Analysis

**AnalystLab Africa | Experience Lab Internship Programme | Week 8 (Track 1: Data Analytics)**

An analysis of a soda bottling production line, covering production efficiency, downtime causes, operator performance and product performance. The results are presented in a four-page interactive Power BI dashboard.

**Author:** Stephanie Georgewill Alaye

---

## Business Problem

The soda bottling company wants to understand how efficiently its production line runs and which factors cause the most delay. Management asked:

1. How efficient is the line compared with the minimum expected production time?
2. Which downtime factors contribute most to delays?
3. Do operators differ in performance?
4. Are particular operators associated with specific operator-related errors?
5. Which products experience the greatest delays against their minimum batch time?
6. What operational improvements can be recommended?

## Dataset

Source: `Manufacturing_Line_Productivity.xlsx` (provided by AnalystLab Africa), with four tables:

| Table | Description |
|---|---|
| Line productivity | Batch, product, operator, date, start and end time |
| Products | Product ID, flavour, size and minimum batch time |
| Downtime factors | Factor ID, description and whether it is operator-related |
| Line downtime | Downtime minutes per batch, with factors spread across columns |

Scope: 38 batches, 4 operators, 6 products and 12 downtime factors, covering 29 August to 3 September 2024.

## Tools Used

- Python (pandas, openpyxl) in Jupyter Notebook for cleaning and transformation
- Power BI and DAX for the dashboard
- Excel for the source and cleaned data

## Method

1. **Import and inspect** all four tables.
2. **Quality checks:** missing values, duplicates, and matching Batch, Product and Factor IDs. No duplicates or unmatched IDs were found.
3. **Elapsed time:** calculated actual batch duration in minutes, adding a day for batches that cross midnight.
4. **Unpivot** the wide Line downtime table into one row per batch and downtime factor. Blank cells were treated as no downtime recorded.
5. **Join** the tables and calculate:
   - Excess time = actual duration minus minimum batch time
   - Efficiency % = total minimum time ÷ total actual time × 100
6. **Reconcile** excess time with recorded downtime for every batch.
7. **Summarise** by product, operator and downtime factor, then model and visualise in Power BI.

## Key Findings

- **Overall efficiency is 64.02%:** 3,858 actual minutes against 2,470 minimum minutes, leaving 1,388 excess minutes.
- Recorded downtime is also 1,388 minutes and matches excess time for all 38 batches.
- **Top causes:** machine adjustment (332 min, 23.9%), machine failure (254 min, 18.3%) and inventory shortage (225 min, 16.2%) together make up 58.4% of downtime.
- **Operator-related factors** account for 776 minutes (55.9%).
- **21 of 38 batches** ran at 1.5 times their minimum time or longer (a threshold chosen for this analysis).
- **Operators:** efficiency ranges from 60.9% (Mac) to 66.8% (Charlie). Batch counts and product mix differ, so this is not a ranking. Mac accounts for 130 of the 160 minutes lost to batch changes.
- **Products:** RB-600 (61.9%) and CO-2L (63.9%) are below overall efficiency. OR-600 is lowest (44.4%) but has only one batch.

## Recommendations

- Standardise machine settings per product and record the reason for each adjustment, starting with RB-600 and CO-2L.
- Introduce preventive maintenance checks and review machine failures.
- Confirm materials are staged before each batch starts to reduce inventory shortages.
- Use a shared batch changeover checklist across all operators.

## Dashboard Pages

1. **Production Overview:** batches, actual and standard time, efficiency and downtime KPIs.
2. **Downtime Analysis:** downtime by cause, contribution percentages and distribution by product.
3. **Operator Performance:** batches, efficiency and excess time by operator, and operator-related downtime.
4. **Product Performance:** volume, actual vs minimum time, efficiency and downtime by product.

<!-- Add screenshots here once exported, for example: -->
<!-- ![Production Overview](screenshots/page1_overview.png) -->

## Repository Structure

```
├── data/
│   ├── Manufacturing_Line_Productivity.xlsx   # source data
│   └── week8_clean.xlsx                       # cleaned and transformed tables
├── notebook/
│   └── week8_analysis.ipynb                   # Python cleaning and analysis
├── dashboard/
│   ├── Manufacturing_Productivity.pbix        # Power BI file
│   └── dashboard.pdf                          # PDF export
├── screenshots/
└── README.md
```

Adjust file names to match your repository.

## How to Reproduce

1. Place `Manufacturing_Line_Productivity.xlsx` in a folder and set `FOLDER` at the top of the notebook script to that path.
2. Install dependencies: `pip install pandas openpyxl`
3. Run the notebook. It prints the checks and summaries and saves `week8_clean.xlsx`.
4. Open the `.pbix` file in Power BI Desktop, or load `week8_clean.xlsx` into a new report.

## Limitations

- The dataset is small (38 batches over about a week), so the findings do not show long-term performance.
- Operators handled different numbers of batches and products, so differences between them are indicative, not conclusive.
- Blank downtime values were assumed to mean no downtime recorded. The exact match between excess time and downtime supports this.
- Batch 422148 crosses midnight and is dated 3 September, although it follows a batch ending on 2 September. The source date was kept.
- OR-600 has a single batch, so its efficiency is not a reliable conclusion.

## Acknowledgement

Project completed as part of the AnalystLab Africa Experience Lab Internship Programme.
