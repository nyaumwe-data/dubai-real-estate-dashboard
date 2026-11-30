# Dubai Apartment Prices 2018–2023: Power BI Dashboard

A Power BI dashboard built on official Dubai Land Department (DLD) sales transactions. It shows how residential apartment prices moved from 2018 to early 2023, and how off-plan apartments compare with ready (existing) ones.

![Dashboard overview](images/page1-overview.png)

## Key findings

- **Prices fell, then boomed.** Median apartment price per m² fell from 2018 to a low in mid/late 2020, then rose sharply through 2022.
- **+46.5% in two years.** The median price per m² rose 46.5% from 2020 to 2022.
- **Off-plan sells at a big premium.** Off-plan apartments sold for about AED 14,000 per m² vs about AED 10,500 for ready ones in 2018.
- **The gap widened in the boom.** At the late-2022 peak it was about AED 20,500 vs AED 12,000 per m².
- **Typical deal size:** the median apartment sale was about AED 1.03M across 183,455 sales.

## The data

- **Source:** [Dubai Real Estate Transactions Dataset](https://www.kaggle.com/datasets/alexefimik/dubai-real-estate-transactions-dataset) on Kaggle (Dubai Land Department data).
- **Size:** one CSV of about 637 MB. It is **not included in this repo** because GitHub limits files to 100 MB. Download it from Kaggle to rebuild the report.
- **Period used:** 1 January 2018 to 17 March 2023. **2023 is partial (January–March only).**
- **Rows used:** 286,400 sales transactions; the dashboard page focuses on 183,455 residential apartment ("Unit") sales.

## How I cleaned it (Power Query)

1. Kept 15 English-language columns out of the original set (for example `instance_date`, `procedure_name_en`, `property_type_en`, `reg_type_en`, `area_name_en`, `procedure_area`, `actual_worth`, `meter_sale_price`).
2. Kept only **Sales** transactions (removed mortgages and gifts).
3. Kept transactions dated from **1 January 2018**.
4. Filtered the main page to **residential apartments** (property type "Unit", usage "Residential").
5. Set correct data types for dates, prices and areas.

## Measures (DAX)

| Measure | What it shows |
|---|---|
| Sales Count | Number of sale transactions |
| Total Value (AED) | Sum of sale prices |
| Median Price (AED) | Median sale price (less affected by luxury outliers than the average) |
| Median Price per m² | Median of the price per square metre |
| Price Growth 2020–2022 | % change in median price per m² from 2020 to 2022 |
| Median Price Label | Formats the median as text, e.g. "AED 1.03M" |

I used medians rather than averages because a few very expensive deals would pull an average up.

## Dashboard

**Page 1: Market overview**

- KPI cards: number of sales, median price, price growth 2020–2022
- Line chart: median AED per m² by quarter, split into off-plan and ready apartments

## How to open it

1. Install [Power BI Desktop](https://www.microsoft.com/power-bi/desktop) (free, Windows).
2. Download the CSV from Kaggle (link above).
3. Clone or download this repo.
4. Open `dubai_real_estate.pbip`.
5. If Power BI cannot find the data, go to **Transform data → Data source settings** and point it to where you saved the CSV.

## Repo contents

- `dubai_real_estate.pbip` – the project file (open this)
- `dubai_real_estate.Report/` – report pages and visuals
- `dubai_real_estate.SemanticModel/` – data model, Power Query steps and DAX measures
- `images/` – screenshots used in this README

## Next steps

- Top 10 areas by price growth (areas with at least 300 sales)
- Price premium for apartments near a metro station

## Tools

Power BI Desktop · Power Query · DAX

## About me

I'm Nigel Nyaumwe, a final-year Management Information Systems student at Haliç University, Istanbul (graduating June 2027). I'm building a portfolio in Power BI, SQL and Python and looking for data analyst / BI opportunities in the UAE.

GitHub: [nyaumwe-data](https://github.com/nyaumwe-data) · Email: [nigelntn@outlook.com](mailto:nigelntn@outlook.com)
