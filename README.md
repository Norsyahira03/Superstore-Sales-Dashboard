# Superstore-Sales-Dashboard
Interactive Excel sales dashboard built with Power Query, Macros, Data Model, and Year-over-Year (YoY) Combo Chart.

![Dashboard Preview](Dashboard%20Preview.png)

## Key Highlights
- **Dynamic KPI Cards:** Tracks Total Orders ('9,800') and Total Sales ('$2,261,536.78') linked via 'GETPIVOTTABLE' so all cards update automatically with slicer selections. Average Days card shows the average delivery days ('4').
- **Seasonality & Monthly Trends:** Line chart highlighting **Sales Over Month** to easily spot peak revenue periods (notably September, November, and December).
- **Year-over-Year (YoY) Growth:** Combo chart comparing **Total Sales** ('2015'–'2018') alongside **% Growth** on a secondary axis, capturing the '2016' dip ('-4.26%'), '2017' surge ('+30.64%'), and '2018' expansion ('+20.30%').
- **Regional & Geographic Breakdown:** Filled U.S. sales map ('$919.91'–'$446,306.46' range) paired with a **Region** donut chart showing exact revenue share ('West 31.40%', 'East 29.60%', 'Central 21.78%', 'South 17.21%').
- **Category & Sub-Category Performance:** Grouped column chart comparing sales across **Furniture**, **Office Supplies**, and **Technology**, spotlighting top performers like **Phones** and **Chairs**.
- **Fulfillment Insights:** **Ship Mode** treemap breaking down order volume by shipping tier (**Standard Class**: '5,859', **Second Class**: '1,902', **First Class**: '1,501', **Same Day**: '538').
- **Interactive Filtering & Automation:** Connected slicers for **Year**, **Region**, **Segment**, and **Category**, plus a one-click **Refresh** button and **Home** button connected to **Cleaning Sheet** powered by Macros.
  
## Tools & Skills Used
- **Microsoft Excel:** PivotTables (including '% Growth' / Show Values As for Year-over-Year comparisons), PivotCharts (Combo Chart, Line, Donut, Treemap, Filled Map, Clustered Column), Slicers, 'GETPIVOTDATA'
- **Power Query (ETL & M Language):** Data cleaning, transformation, and custom column using:
  - 'Date.Year' (extracting order year)
  - 'Date.Month' (extracting numeric month)
  - 'Date.ToText(#date(2026, [Month Num], 1), "MMM")' (generating formatted month labels)
  - 'Duration.Days([Ship Date] - [Order Date])' (calculating delivery days)
- **Excel Data Model (Power Pivot):**Chronological sorting (**Sort by Column**: sorting 'Month' by 'Month Num')
- **VBA / Macros:** Automated refresh/dashboard control button
- **Data Visualization:** Cohesive dark-teal executive layout, custom high-contrast KPI cards, and color-coded visual hierarchy

## How to Explore
1. Download 'Superstore_Sales_Dashboard.xlsx' from this repository.
2. Open it in desktop Excel and use the slicers on the left panel to filter the visuals.

## Dataset & Refresh Note
- **Source:** Superstore Sales Dataset ('train.csv') from [Kaggle](https://www.kaggle.com/datasets/rohitsahoo/sales-forecasting/data) (not uploaded to this repository).
- **Offline Viewing:** Cached visuals and slicers in 'Superstore Sales Dashboard.xlsm' work out of the box.
- **Refreshing Queries:** Because Power Query references a local file path, clicking **Refresh All** will prompt a source error until relinked to your local 'train.csv'.
