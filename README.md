# Amazon D2C Sales Performance Dashboard

An Excel dashboard built on 4 months (Oct-25 to Jan-26) of Amazon India sales data for a home decor D2C brand. The goal was to take raw marketplace data, clean it, and turn it into something a non-technical founder can open and understand in a couple of minutes.

> The original data belongs to the brand, so it is not shared here. This repo has the dashboard screenshots and a write-up of the approach and findings.

## Dashboard

![Dashboard overview](dashboard_overview.png)

![Detailed view](dashboard_details.png)

## What I worked with

- **Sales data:** 14.6K rows, one row per product (ASIN) per city per month, with gross and net sales/units, page views (indexed glance views) and location
- **SKU master:** 442 rows mapping each ASIN to the brand's internal category and parent product group

## Steps

**1. Data preparation**
- Removed the report title row and kept an untouched copy of the raw data
- Joined sales data with the SKU master on ASIN using `XLOOKUP` to bring in internal Category and Parent
- Cleaned hidden trailing spaces in category names with `TRIM`
- Added derived columns: Month-Year (`DATE` + `mmm-yy` format), return rate, and average selling price (with divide-by-zero handled)

**2. Dashboard**
- Pivot tables and pivot charts for monthly trends, category and parent performance, top/bottom 10 ASINs, and top 10 states and cities
- A traffic vs sales view for the latest month, using a Power Pivot measure for conversion (units per 1,000 page views) with red/green conditional formatting
- Slicers for Category and Parent, and a timeline for Month, connected so the monthly trend charts keep showing all months

**3. Insights**
Seven findings, each written as observation, why it matters, and what I'd do about it.

![Insights](insights.png)

## Key findings

- One product family (Kamdhenu Cow) grew about 4x from Oct to Jan and is now the top seller
- The most-viewed listing converts at 13 units per 1,000 views against an average of 22, so a lot of traffic isn't turning into orders
- Photo Frames and Silver Items make up 98% of sales; Silver Items earn 41% of revenue from only 23% of units
- 18% of ordered units were returned or cancelled, with a few listings above 30%
- Karnataka gets a much bigger share of views than of sales, while West Bengal and Kerala do the opposite

## Tools

Excel: Pivot Tables, Pivot Charts, XLOOKUP, Power Pivot (DAX measure), Slicers, Timeline, Conditional Formatting
