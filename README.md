# Data Analytics Portfolio

Hi, I'm **Kelvin Barcelona (Kelvs)**, a Computer Science graduate (June 2026) building a career as a data analyst. This repository holds my projects, with the code, the data, and the findings for each one.

## Skills

| Area | Tools |
|---|---|
| **Databases and SQL** | MySQL: CTEs, window functions, joins, subqueries, data cleaning |
| **Spreadsheets** | Excel: pivot tables, pivot charts, slicers, dashboards |
| **Visualization** | Tableau, Power BI |
| **Programming** | Python (currently learning: pandas for cleaning and exploration) |

## Projects

### 1. World Layoffs: Data Cleaning & Exploratory Analysis (SQL)

Cleaned a raw layoffs dataset and explored which companies, industries, countries, and time periods were hit hardest between 2020 and 2023.

- Cleaned 2,361 raw rows into 1,995: removed duplicates, standardized text and dates, and filled missing values with a self join.
- Found that 2022 had the highest yearly total (160,661 layoffs), while 2023 reached 125,677 in only about two months.
- Skills: staging tables, CTEs, window functions (`ROW_NUMBER`, `DENSE_RANK`, rolling `SUM`), aggregation.

**[View the project](01-sql-layoffs-cleaning)**

### 2. Bike Sales Dashboard (Excel)

An interactive dashboard that explores which customer traits are linked to buying a bike, built from 1,000 customer records.

- 48.1% of customers bought a bike overall. Pacific customers buy the most (58.9%) and North America the least (43.3%).
- Customers with a 2 to 5 mile commute are the most likely to buy (58.6%), and those with a 10+ mile commute the least likely (29.7%).
- Skills: data cleaning, pivot tables, pivot charts, slicers, "% of Row Total" calculations.

![Bike Sales Dashboard](02-excel-bike-sales/dashboard.png)

**[View the project](02-excel-bike-sales)**

### 3. Seattle Airbnb Dashboard (Tableau)

An interactive dashboard on how Seattle Airbnb prices change with bedrooms and location.

- Average price rises with every extra bedroom, from $96 (1 bedroom) to $585 (6 bedrooms).
- About 70% of listings have 1 bedroom, and average price by zipcode ranges from $65 to $207.
- Skills: joining tables, maps, line and bar charts, dashboard filters.

![Seattle Airbnb Dashboard](03-tableau-seattle-airbnb/dashboard.png)

**[View the project](03-tableau-seattle-airbnb)** · **[Open the interactive dashboard](https://public.tableau.com/app/profile/kelvin.barcelona/viz/SeattleAirbnbDashboard_17975323341260/Dashboard1)**

### 4. Data Professional Survey Dashboard (Power BI)

A dashboard on a survey of 630 data professionals: pay by job title, favorite languages, and job satisfaction.

- Data Scientists earn the most (about $94K average), and Python is the favorite language of 67% of survey takers.
- Survey takers rate their work/life balance 5.7 out of 10, but their salary only 4.3 out of 10.
- Skills: data cleaning, calculated columns, bar charts, gauges, cards, chart formatting.

![Data Professional Survey Dashboard](04-powerbi-data-survey/dashboard.png)

**[View the project](04-powerbi-data-survey)**

## Coming Soon

- **Python data cleaning and exploration project** (pandas)

## Contact

- Email: [kelvsbarcelona16it@gmail.com](mailto:kelvsbarcelona16it@gmail.com)
- LinkedIn: [Kelvin Barcelona](https://www.linkedin.com/in/kelvin-barcelona-658a8b2b5)
- GitHub: [KelvinBarcelona](https://github.com/KelvinBarcelona)
