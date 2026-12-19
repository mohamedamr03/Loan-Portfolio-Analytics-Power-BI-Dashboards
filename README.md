# Loan Portfolio Analytics Dashboards (Power BI)

Two Power BI reports built during a Risk / MIS internship to help Collections and Risk managers monitor portfolio health.

> **Data note:** all data in this repository is **synthetic**. It was generated to mirror the structure and general behavior of a real loan portfolio. No company data, customer data, names or real figures are included.

## 1. Auto Loans: Was/Is Bucket Migration (Roll-Rate) Analysis
Compares two month-end snapshots of the same accounts and shows how each delinquency bucket (0 to 12) moved: normalized, rolled back, stabilized, or rolled forward, by number of accounts and by outstanding amount (ENR).

Pages: All Accounts / All Amounts, Programs (20% to 60% down payment), New Policy cohort (booked from March 2026), Car Condition (new vs used), Employment (employed vs self-employed).

![Auto Loans - Page 1](screenshots/Auto%20loans/Auto%20loans-1.png)

![Auto Loans - Page 2](screenshots/Auto%20loans/Auto%20loans-2.png)

![Auto Loans - Page 3](screenshots/Auto%20loans/Auto%20loans-3.png)

![Auto Loans - Page 4](screenshots/Auto%20loans/Auto%20loans-4.png)

![Auto Loans - Page 5](screenshots/Auto%20loans/Auto%20loans-5.png)

![Auto Loans - Page 6](screenshots/Auto%20loans/Auto%20loans-6.png)

![Auto Loans - Page 7](screenshots/Auto%20loans/Auto%20loans-7.png)

![Auto Loans - Page 8](screenshots/Auto%20loans/Auto%20loans-8.png)

## 2. Consumer Loans: Delinquency and Collections
Daily 30+ and 90+ delinquency trend with latest vs previous vs two-months-ago comparison, and month-to-date collections progress.

![Consumer Loans - Delinquency Analysis](screenshots/Consumer%20loans/Consumer%20loans-1.png)

![Consumer Loans - Collections Progress](screenshots/Consumer%20loans/Consumer%20loans-2.png)

## Techniques
- Power Query: Excel ingestion, typing, inner join of the Was and Is snapshots
- DAX: roll-rate measures, dynamic matrix columns (`GENERATESERIES`, `TREATAS`, `REMOVEFILTERS`), date-aware comparison measures, calculated columns (score bands, policy flag)
- Refresh-ready design: swap the Excel sources and hit Refresh. Dates, comparisons and migration matrices update automatically.
- Data modelling and cleaning in Excel; KPI-focused report design

## Repository layout
```
data/          synthetic Excel sources (is.xlsx, was.xlsx, Dashboard Data.xlsx)
screenshots/   one image per report page
pbix/          the two reports (connected to the synthetic data)
```

## Open it yourself
1. Open a `.pbix` in Power BI Desktop.
2. Home > Transform data > Data source settings > Change Source, and point each source to the matching file in `data/`.
3. Refresh.

---
Built by Mohamed Amr | [LinkedIn](https://linkedin.com/in/mohamed-amr-785399230)
