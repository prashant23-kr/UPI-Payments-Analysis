# UPI payments in India · April–November 2026

**Which month was busiest for UPI?** October led on total transactions, while November had the highest daily average in this eight-month dataset.

[Download the full project](UPI_Single_Page_Project.zip) · [Open the dashboard preview](UPI_Single_Page.png) · [Prashant Kumar on LinkedIn](https://www.linkedin.com/in/prashant-kumar238)

![Single-page UPI dashboard showing monthly volume, value, average payment and growth](UPI_Single_Page.png)

## Why the calendar matters

| Month | Total transactions | Days | Transactions per day |
|---|---:|---:|---:|
| October | 25.47 billion | 31 | 821.51 million |
| November | 24.72 billion | 30 | 823.83 million |

November's total fell **2.95%**, yet its daily average rose **0.28%**. Monthly totals measure the work processed over a full month. Daily averages make it easier to compare demand across months of different lengths. Estimating peak capacity would require hourly data.

## What the dashboard tracks

- **190.68 billion transactions** worth **₹239.59 lakh crore** over eight months.
- **₹1,256 per payment**, calculated by dividing total value by total volume so that each transaction carries equal weight.
- **763 live banks** in November, up from 713 in April. The card uses the latest selected month because the same bank can appear in several months.

## Explore the analysis

Extract the project ZIP and open the UPI_Project folder.

| File | How to use it |
|---|---|
| Data/NPCI.csv | Inspect the eight monthly observations. Volume is in millions and value is in crore rupees. |
| Excel/Payments.xlsx | Review calculations and charts. |
| SQL/Analysis.sql | Run once in a fresh MySQL 8 database to reproduce the analysis. |
| SQL/UPI.sqlite | Open in SQLite and run the query below. |
| PowerBI/UPI.pbip | Keep the report and semantic model folders together. Open in Power BI Desktop, select Home → Refresh, then filter by month. |
| Reference/ | Review the DAX measures and Power Query steps. |

```sql
SELECT * FROM Metrics ORDER BY Month;
```

## Data and assumptions

The project uses a fixed snapshot attributed to [NPCI UPI Product Statistics](https://www.npci.org.in/product/upi/product-statistics). The Power BI model uses embedded data and does not update automatically when the workbook changes. The image above reconstructs the dashboard from the project data and layout. Desktop rendering remains unverified.

Monthly growth compares each month with the preceding month. April has no growth figure because the dataset starts in April. To calculate average payment in rupees, multiply value in crore by 10 and divide by volume in millions.
