<div align="center">

# Superstore Sales Dashboard (Power BI)

### Sales, profit, regions, segments and shipping across the Ocean View sales files, 2016 to 2022

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Prior%20year%20measures-0E7490?style=for-the-badge)
![Sales analytics](https://img.shields.io/badge/Domain-Sales%20Analytics-63A537?style=for-the-badge)

[**Question**](#the-question) &nbsp;•&nbsp; [**Key results**](#key-results) &nbsp;•&nbsp; [**Dashboard**](#the-dashboard) &nbsp;•&nbsp; [**What stands out**](#what-stands-out) &nbsp;•&nbsp; [**Read this first**](#read-this-first-limits-of-the-data)

</div>

## The question

A retailer wants a one-page view of its sales. **Which categories, regions, customer segments and shipping modes earn the money, and how does each compare with the previous year?**

## Key results

| Measure | Dashboard value |
|---|---|
| Sales | **$9.19M** |
| Profit | **$1.15M** (a margin of 12.5%) |
| Quantity sold | 151.49K |
| Orders | 5.01K |
| Categories | Technology $3.34M (36.4%), Furniture $2.97M (32.3%), Office Supplies $2.88M (31.3%) |

These totals add up four files covering 2016 to 2022, and the files overlap. See [the limits below](#read-this-first-limits-of-the-data) before quoting them.

## The dashboard

Headline cards with change on the previous year, monthly sales against prior-year sales, a category donut, and sales against prior year by region, customer segment and ship mode. Year buttons from 2016 to 2022 filter the page.

<div align="center">
<img src="assets/superstore_dashboard.png" alt="Super Store sales dashboard built in Power BI" width="900">
</div>

## What stands out

Recalculated from the files in `data/`. The dashboard's totals, category values and shares match exactly.

| Group | Sales share | Profit margin |
|---|---|---|
| Technology | 36.4% | 17.4% |
| Office Supplies | 31.3% | 17.0% |
| Furniture | 32.3% | **2.5%** |
| West | 31.6% | 14.9% |
| East | 29.5% | 13.5% |
| Central | 21.8% | **7.9%** |
| South | 17.1% | 11.9% |
| Consumer | 50.6% | 11.5% |
| Corporate | 30.7% | 13.0% |
| Home Office | 18.7% | 14.0% |
| Standard Class shipping | 59.1% | 12.1% |

- **Furniture sells as much as Technology but earns almost nothing.** Tables lose money overall (-$70.9K on $0.83M of sales, shown at four-copy scale) and so do Bookcases (-$13.9K).
- **Central is the weak region:** 22% of sales but only a 7.9% margin.
- **Discounts above 20% lose money.** Orders with no discount earned $1.28M and those up to 20% earned $0.40M. Orders discounted 20% to 40% lost $0.14M and those above 40% lost $0.40M.
- **Sales peak late in the year.** September to December (Nov $1.41M, Dec $1.30M, Sep $1.23M) is the strong season; February is the weakest month at $0.24M.
- **Consumers are half of all sales,** with the lowest margin of the three segments.

## Read this first: limits of the data

- **The data is one dataset counted four times.** The 2016 to 2019 file holds the original 9,994 order lines, spread over those four years ($0.48M, $0.47M, $0.61M and $0.73M). The 2020, 2021 and 2022 files each hold all 9,994 lines again, every one of them dated into a single year ($2.30M each). The dashboard's $9.19M is therefore exactly four times the underlying $2.30M, and profit and units are inflated the same way. Shares and margins above are still correct, because every group is inflated equally. Absolute sales, profit and quantity are not.
- **2020 looks like 213% growth, and 2021 and 2022 show exactly zero growth,** because the three years are identical copies. Year-on-year comparisons on the dashboard from 2020 onwards say nothing about the business.
- **The "33.3%" cards are an artefact.** With no year selected, "previous year" covers 2016 to 2021 against 2016 to 2022 in full. Sales of $9.19M against $6.89M gives 33.3%. The same figure appears on sales, profit and quantity because the repeated years are identical.
- **Orders show 5.01K** because the order numbers repeat across years and are counted once.
- **Order numbers carry the wrong year.** Order IDs such as `CA-2018-152156` appear on orders dated 2016 to 2022, so the dates were assigned afterwards.
- Region, segment and ship mode charts compare sales with the same prior year, so they inherit all of the above.
- Four exact duplicate rows exist in the combined files, which is too few to matter.

**What would fix it:** load only the 2016 to 2019 file, or one copy of the data, and re-run the year-on-year measures. Sales of about $2.30M and profit of about $0.29M would then be the true totals.

## Files

| File | Purpose |
|---|---|
| `reports/Superstore_Sales_Analysis_Presentation.pptx` | Presentation (PowerPoint) |
| `reports/Superstore_Sales_Analysis_Report.docx` | Written report (Word) |
| `Superstore_Sales_Report.pdf` | PDF export of the Power BI dashboard |
| `data/` | The four Ocean View sales workbooks: 2016 to 2019, 2020, 2021 and 2022 |
| `assets/superstore_dashboard.png` | Image of the dashboard used above |

The `.pbix` file is not included here because it was not supplied.

## Author

**Ogheneughwe Godwin AKISE**, Data Scientist

[LinkedIn](https://www.linkedin.com/in/ogheneughwe-akise) · [GitHub](https://github.com/Ogheneughwe) · [X](https://x.com/ogheneughwe)
