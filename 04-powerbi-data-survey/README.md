# Data Professional Survey Dashboard (Power BI)

A Power BI dashboard that explores a survey of 630 data professionals: what they earn by job title, which programming languages they prefer, how hard it was to break into the field, and how happy they are with their salary and work/life balance.

![Data Professional Survey Dashboard](dashboard.png)

## Project Overview

| | |
|---|---|
| **Tool** | Power BI Desktop |
| **Dataset** | Data professional survey from Alex the Analyst's Data Analyst Bootcamp |
| **Survey takers** | 630 (average age 29.9) |
| **Power BI skills used** | Data cleaning, calculated columns, bar and column charts, treemap, gauges, cards, chart formatting |
| **File** | [Data Professional Survey Project.pbix](Data%20Professional%20Survey%20Project.pbix) (open it with Power BI Desktop, which is free) |

## Business Questions

1. Which job titles earn the most?
2. Which programming language do data professionals prefer?
3. How hard is it to break into data?
4. How happy are data professionals with their salary and their work/life balance?

## What I Did

1. **Prepared the salary data.** The survey asked for salary ranges (for example, "41k-65k"), so I used the middle of each range as an average salary, in thousands of USD.
2. **Built the dashboard:** a treemap of countries, bar charts for salary and difficulty, a column chart for programming languages, two gauges for happiness, and two cards for totals.
3. **Improved the original tutorial version:**
   - Used one color per chart where the colors repeated the axis labels, and removed those legends.
   - Removed the stacked job-title split from the programming chart so each language is one clear bar.
   - Replaced the donut chart with a sorted bar chart, so the five difficulty levels are easy to compare.
   - Added data labels and labeled the salary unit.
   - Rewrote every title to state the finding.

## Key Findings

- **Salary:** Data Scientists earn the most, about $94K on average. Data Engineers ($65K) and Data Architects ($64K) follow, while Data Analysts average about $55K.
- **Programming language:** Python is the clear favorite, chosen by 420 of 630 survey takers (67%). R is a distant second (101).
- **Breaking into data:** 43% found it neither easy nor difficult, 32% found it difficult or very difficult, and 26% found it easy or very easy.
- **Happiness:** survey takers rate their work/life balance 5.7 out of 10, but their salary only 4.3 out of 10.

## Limitations

- Salaries were collected as ranges, so the averages are estimates based on the middle of each range.
- The survey is a voluntary online survey, so it may not represent all data professionals.

## Files

```
04-powerbi-data-survey/
├── README.md
├── Data Professional Survey Project.pbix
└── dashboard.png
```

## What I Learned

- Checking the raw data to confirm a unit (thousands of USD) before writing it on a chart.
- Choosing a bar chart over a donut chart when categories need to be compared.
