# gdp-life-expectancy-powerbi

A Power BI dashboard comparing GDP, GDP growth, and life expectancy trends across 200+ countries and regions, built from World Bank-style historical data.

## Overview

This project visualizes economic and health indicators side by side to explore how countries' economic output and life expectancy have evolved over time.

- GDP and GDP growth: 1960–present
- Life expectancy: 1800–present (varies by country)

## Data

The report is built on two tables:

| Table | Rows | Columns |
|---|---|---|
| `gdp_data` | 10,941 | `Country`, `Code`, `Year`, `GDP-Growth`, `GDP-Per-Capita`, `GDP` |
| `life_expectancy_years` | 40,437 | `country`, `year`, `life expantancy` |

**Notes:**
- `gdp_data` includes both individual countries and aggregate regions/income groups (e.g. "World", "OECD members", "Euro area").
- Some early-year rows have `GDP` and `GDP-Per-Capita` as null even when `GDP-Growth` is populated.
- The `life expantancy` column name contains a typo carried over from the source data.

## Report contents

**Page 1** includes four visuals:
- Column chart — GDP by year, split by country
- Slicer — filter by country
- Column chart — GDP growth by year, split by country
- Column chart — life expectancy by year, split by country

## Requirements

- Power BI Desktop (2024.06 or later recommended)

## Getting started

1. Clone this repository.
2. Open `Mini_PBI_Project.pbix` in Power BI Desktop.
3. Use the country slicer to filter the visuals.

## License

Add a license of your choice (e.g. MIT) if you plan to share this publicly.
