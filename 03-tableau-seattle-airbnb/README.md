# Seattle Airbnb Dashboard (Tableau)

An interactive Tableau dashboard that explores how Airbnb listing prices in Seattle change with the number of bedrooms and the location (zipcode), plus how the total listed price moved across 2016.

**[View the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/kelvin.barcelona/viz/SeattleAirbnbDashboard_17975323341260/Dashboard1)**

![Seattle Airbnb Dashboard](dashboard.png)

## Project Overview

| | |
|---|---|
| **Tool** | Tableau Public |
| **Dataset** | Seattle Airbnb data (Listings and Calendar tables) from Alex the Analyst's Data Analyst Bootcamp |
| **Listings analyzed** | 2,580 listings with 1 to 6 bedrooms |
| **Tableau skills used** | Joining tables, bar charts, filled map, line chart, distinct counts, dashboard layout, using a chart as a filter |

## Business Questions

1. How does the average price change with the number of bedrooms?
2. How are listings spread across bedroom counts?
3. Which zipcodes are the most and least expensive?
4. How did the total listed price change across 2016?

## What I Did

1. **Connected two tables**, Listings and Calendar, so price per night could be analyzed by listing and by date.
2. **Built five charts:** average price by bedrooms, number of listings by bedrooms, a price map by zipcode, average price by zipcode, and total listed price by week.
3. **Improved the original tutorial version:**
   - Renamed every sheet so each one says what it shows.
   - Removed the multi-color zipcode legend and used one color for the bar chart.
   - Colored the map by average price, so darker areas are more expensive.
   - Renamed the "Revenue" chart, because it adds up listed prices, not confirmed bookings.
   - Rewrote every title to state the finding.
4. **Made it interactive:** clicking a bar in the bedrooms chart filters the other charts to that bedroom count.

## Key Findings

- **Bedrooms:** average price rises with every extra bedroom, from $96 for 1 bedroom to $585 for 6 bedrooms.
- **Listing mix:** about 70% of listings have 1 bedroom (1,811 of 2,580). Only 25 listings have 5 or 6 bedrooms.
- **Location:** average price ranges from $65 in zipcode 98125 to $207 in zipcode 98134.
- **Over time:** the total listed price climbed quickly in early 2016, then leveled off for most of the year.

## Limitations

- The weekly chart sums the listed price per night from the Calendar table. It shows listed prices, not actual revenue from bookings.
- Averages for 5 and 6 bedrooms are based on very few listings (20 and 5), so one expensive listing can move them a lot.
- The dashboard leaves out listings with no bedroom value.

## How to Use the Dashboard

1. Open the [Tableau Public link](https://public.tableau.com/app/profile/kelvin.barcelona/viz/SeattleAirbnbDashboard_17975323341260/Dashboard1).
2. Click a bar in the bedrooms chart to filter the other charts.
3. Click the same bar again to show all listings.
4. Hover over a zipcode on the map or a bar to see its exact value.

## Files

```
03-tableau-seattle-airbnb/
├── README.md
└── dashboard.png
```

## What I Learned

- Writing chart titles that state the finding instead of only naming the topic.
- Checking what a measure actually adds up before giving it a name like "revenue".
