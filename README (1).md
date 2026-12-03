# Power BI – Cocktail Sales & Predictive Analytics

An interactive Power BI dashboard analysing cocktail sales performance, purchasing patterns, ingredient consumption, pricing preferences, and future demand. The project demonstrates an end-to-end analytics workflow using Power Query, relational data modelling, DAX, interactive visualisation, HTML/CSS dashboard design, and linear regression forecasting.

---

## Project Overview

This project was developed to explore commercial performance and demand patterns within a cocktail sales dataset. The dashboard transforms sales transactions, drink information, and ingredient recipes into an interactive report that helps users:

- Monitor total sales, quantities sold, and transaction volumes
- Identify popular cocktails and compare product performance
- Examine sales patterns across days, hours, and time-of-day categories
- Explore purchasing preferences across price ranges and drink categories
- Identify commonly used ingredients and their associated recipes
- Investigate individual cocktail performance through detailed visuals
- Forecast future cocktail demand using historical sales patterns
- Support inventory planning, menu development, and promotional decisions

## Power BI Dashboard

<!-- Update the filename below to match the PBIX file uploaded to GitHub. -->
[Download the Power BI dashboard (.pbix)](https://raw.githubusercontent.com/clairengo02/Cocktail-Sales-and-Demand-Forecasting-Power-BI-Dashboard/main/Cocktail%20Sales%20and%20Demand%20Forecasting%20Power%20BI%20Dashboard.pbix)


> Microsoft Power BI Desktop is required to open the PBIX file. The animated landing page uses the HTML Content custom visual.

---

## Dashboard Overview

The report is organised around the following analytical areas. The section names describe the functionality and may be adjusted to match the final report tabs.

### 1. Home Page – Animated Landing Page

The landing page introduces the report through a luxury black-and-gold design inspired by cocktail bars and mixology.

#### Key features

- HTML Content visual driven by a dedicated DAX measure
- HTML and CSS for the layout, typography, and visual styling
- Animated golden particles, glowing effects, and rotating decorative rings
- Fade-in animations for the dashboard title and supporting content
- Navigation menu for accessing analytical report pages
- Standalone Landing Page measure table

<!-- Insert the final landing page screenshot here:
![Animated Landing Page](Cocktail%20Landing%20Page.png)
-->

### 2. Sales Performance Overview

This section provides an overview of sales activity and commercial performance.

#### Key metrics and visuals

- Total Sales
- Quantity Sold
- Sales Records
- Sales trends over time
- Cocktail sales performance by product or category
- Sales patterns by day of week and time of day

<!-- ![Sales Performance Overview](Cocktail%20Sales%20Overview.png) -->

### 3. Customer Purchasing Patterns and Drink Analysis

This section examines observed purchasing behaviour through transaction-level information, drink characteristics, and price ranges.

#### Key metrics and visuals

- Preferred Price Range
- Customer Segment (as defined by transaction-based business rules)
- Variety Type
- Peak Sales Time Range
- Premium Peak Quantity
- Sales distribution by Morning, Noon, Evening, and Night
- Comparison of weekday and weekend purchasing patterns where data is available
- Individual cocktail information and drink thumbnail images

<!-- ![Customer and Drink Analysis](Cocktail%20Drink%20Analysis.png) -->

### 4. Ingredient Analysis

This analytical area explores the relationship between cocktails and their recipe ingredients.

#### Key metrics and visuals

- Most Used Ingredient
- Ingredient usage across cocktail recipes
- Ingredient quantities and units of measure
- Comparison of ingredients across drink selections
- Detailed cocktail recipe information

Ingredient frequency within recipes should be distinguished from estimated ingredient consumption based on sales quantities.

<!-- ![Ingredient Analysis](Cocktail%20Ingredient%20Analysis.png) -->

### 5. Predictive Analytics and Demand Forecasting

This analytical area uses historical sales information to estimate future cocktail demand.

#### Key metrics and visuals

- Historical cocktail sales quantities
- Forecast Demand using linear regression
- Predicted demand over the selected forecast horizon
- Historical and forecast demand trend comparison
- Adjustable prediction period using a forecast-days parameter

<!-- ![Demand Forecast](Cocktail%20Demand%20Forecast.png) -->

### Interactive Filters

The report supports exploration through relevant date, drink, category, and time-based selections, depending on the report page. The forecast-days parameter allows users to change the prediction horizon independently of historical sales analysis.

---

## Key Features

- Multi-page interactive Power BI report
- Animated HTML/CSS landing page and consistent black-and-gold visual theme
- Data cleaning and transformation using Power Query
- Separation of sales transactions, drink information, and recipe ingredients
- Dedicated date dimension for time-based analysis
- Custom ingredient quantity and unit-of-measure extraction
- DAX measures for sales performance, purchasing patterns, and forecasting
- Custom chronological sorting for days of the week
- Time-of-day categorisation for purchasing-pattern analysis
- Drink-level analysis with thumbnail images
- Linear regression forecasting with an adjustable prediction horizon
- Dedicated measure organisation for landing page functionality

---

## Data Preparation

Power Query was used to transform the source data into a structure suitable for sales, ingredient, and predictive analysis.

**Key preparation activities included:**

- Reviewed source columns and prepared a data dictionary describing their analytical purpose.
- Assigned appropriate data types to identifiers, dates, times, prices, and quantitative fields.
- Separated drink information, sales transactions, and recipe ingredients into related tables.
- Expanded list-based ingredient and ingredient-measure values into individual recipe records while preserving the correspondence between each ingredient and its original measurement.
- Retained drink identifiers in the ingredient table to maintain the relationship between ingredients and their associated cocktails.
- Retained original ingredient-measure and instruction information where useful for recipe interpretation.
- Created custom columns to extract numeric ingredient quantities and units of measure from recipe text.
- Standardised measurement categories such as Shot, Oz, mL, cL, Tsp, Tbsp, Dash, and Drop.
- Accounted for descriptive or non-standard measurements, including terms such as “float”, “fill with”, and “fill to top”, rather than treating them as precise numerical quantities.
- Extracted the hour from sales timestamps to support hourly analysis.
- Categorised sales times into Morning, Noon, Evening, and Night.
- Created a dedicated date dimension containing year, quarter, month, year-month, week number, day name, abbreviated day name, day-of-week number, and weekday/weekend classification.
- Created a chronological sort column for abbreviated day names.
- Developed calculated fields and DAX measures required for sales analysis and forecasting.

## Data Model

The model separates information into the following subject areas:

| Table | Purpose |
| --- | --- |
| **Sales** | Transaction dates, times, drink references, and recorded sales prices |
| **Drinks** | Drink identifiers, names, characteristics, recipe information, and thumbnail references |
| **Ingredients** | Drink identifiers, individual ingredients, original measurements, extracted quantities, and units of measure |
| **Dim_Date** | Calendar attributes supporting chronological analysis and filtering |
| **Landing Page** | Standalone table containing the HTML/CSS landing page measure |
| **Forecast / Parameter tables** | Forecast dates and user-selected prediction horizon |

The intended analytical relationships connect drink records to sales and ingredient records through the drink identifier, and sales transactions to the date dimension through the sales date.

```mermaid
erDiagram
    DRINKS ||--o{ SALES : "Drink ID"
    DRINKS ||--o{ INGREDIENTS : "Drink ID"
    DIM_DATE ||--o{ SALES : "Sales date"
```

The diagram represents the core analytical model rather than a verified export of the final Power BI relationships. The Landing Page table remains disconnected because its purpose is visual presentation. Forecast and parameter tables support prediction calculations according to their DAX implementation.

---

## Key Data Insights

The dashboard is designed to support the following analytical findings. Numerical results and product rankings should be added after validating the final unfiltered report; no unverified values are presented here.

### Overall sales performance

Total sales, quantity sold, and sales-record counts provide complementary views of commercial performance. Comparing revenue with quantity helps distinguish high-volume cocktails from higher-priced products that may generate substantial revenue with fewer sales.

### Cocktail popularity and product variety

Drink-level analysis helps identify popular cocktails, compare sales across the menu, and investigate how product variety contributes to commercial performance. Lower sales volumes may warrant further investigation but do not independently establish poor profitability.

### Purchasing patterns by day and time

Hourly and day-of-week analysis enables the identification of peak purchasing periods. Grouping transactions into Morning, Noon, Evening, and Night provides an operational view of when demand occurs.

Weekday and weekend comparisons require sufficient observations for both groups. Missing weekend records should not automatically be interpreted as zero weekend demand.

### Pricing preferences and premium purchases

Price-range analysis helps identify which recorded price bands attract the greatest sales volume. Premium purchase patterns can support investigation of whether higher-priced cocktails sell more frequently during particular periods.

These measures describe observed transactions rather than verified individual customer preferences where customer identifiers are unavailable.

### Ingredient usage and inventory planning

Recipe-level ingredient analysis identifies ingredients that appear across multiple cocktails. Combining recipe quantities with drink sales, after compatible units have been standardised, can support estimates of ingredient consumption and inventory requirements.

Actual inventory usage may differ from recipe-based estimates because of preparation losses, substitutions, wastage, and portion variation.

### Historical demand and future forecasts

The forecasting component uses historical sales quantities to estimate the direction of future demand. The adjustable prediction period enables users to explore different planning horizons.

A linear regression model estimates demand using the relationship between time and historical quantity sold:

$$
\widehat{y}_t = \beta_0 + \beta_1t
$$

Where:

- $\widehat{y}_t$ is predicted demand at time $t$.
- $\beta_0$ is the regression intercept.
- $\beta_1$ is the estimated change in demand per time unit.
- $t$ represents the time index, measured consistently with the historical data.

The forecast is a trend-based estimate rather than a guaranteed future sales outcome. Model accuracy should be evaluated against held-out historical observations before operational use.

---

## Higher- and Lower-Performing Product Profiles

### Potential indicators of stronger product performance

- Higher sales quantities
- Greater contribution to total sales revenue
- Consistent demand across relevant periods
- Strong performance within a defined price range
- Stable or increasing historical demand

### Potential indicators of products requiring further investigation

- Lower sales quantities or revenue contribution
- Declining or irregular demand
- Limited purchasing activity across available time periods
- Complex recipes or ingredients shared by few other drinks
- Low demand relative to the inventory commitment required, where inventory data is available

These indicators provide a starting point for investigation rather than definitive judgments about product profitability. Cost, margin, stock availability, and menu strategy should also be considered.

---

## Recommendations

### 1. Optimise cocktail menu performance

Beverage businesses could monitor high- and low-performing cocktails, compare revenue and quantity contributions, and investigate whether menu placement, pricing, or product availability affects sales.

### 2. Improve ingredient inventory planning

- Prioritise ingredients associated with consistently high-demand cocktails.
- Standardise compatible recipe measurement units before aggregating quantities.
- Compare estimated ingredient requirements with actual stock and consumption records.
- Monitor slow-moving ingredients and potential wastage.

### 3. Align staffing and promotions with demand

Use validated peak sales periods to support staffing and preparation decisions. Explore targeted promotions during quieter periods, while monitoring their effect on demand and revenue.

### 4. Review pricing and premium product opportunities

Compare purchasing volumes across price ranges and investigate opportunities to promote premium cocktails during periods of stronger premium demand. Review gross margins before making pricing changes.

### 5. Incorporate forecasting into operational planning

Use demand forecasts as an additional input for ingredient purchasing and preparation. Refresh the model as new sales records become available and compare predictions with actual outcomes.

### 6. Monitor forecast accuracy and data quality

Review forecast errors, missing dates, unusual transactions, and recipe measurement inconsistencies. Investigate these issues before using the dashboard for operational decisions.

---

## Conclusion

The Cocktail Sales & Predictive Analytics project demonstrates how Power BI can integrate transactional sales data, drink characteristics, and ingredient recipes into a unified commercial analytics report.

The dashboard combines descriptive analysis with predictive modelling to support the investigation of sales performance, purchasing patterns, pricing preferences, ingredient requirements, and future demand. Its animated landing page and consistent black-and-gold design also demonstrate the use of custom visualisation techniques to create a cohesive report experience.

The project provides a foundation for evidence-based menu management, demand planning, and inventory decisions. Its operational value depends on the completeness of the underlying data and the validation of forecasting and business rules.

---

## Data and Analysis Limitations

- The dataset size, date coverage, currency, and original source should be documented once verified.
- Transaction-level purchasing patterns do not necessarily represent individual customer preferences or repeat-customer behaviour.
- Missing dates or weekdays may reflect incomplete data coverage rather than an absence of demand.
- Sales revenue alone does not measure profitability because ingredient costs, labour, and overheads may not be available.
- Recipe measurements may use different units, fractional quantities, ranges, or descriptive instructions.
- Measurements such as dash, drop, float, and fill to top may not have reliable standard volume conversions.
- Recipe-based ingredient requirements may differ from actual consumption and wastage.
- Linear regression assumes a linear trend and may not capture seasonality, promotions, holidays, or sudden demand changes.
- Forecast accuracy has not been independently verified for this README.
- Longer forecast horizons may increase uncertainty, and negative predicted quantities require appropriate handling.
- Custom visual animations and external thumbnail images may render differently depending on Power BI settings and environment.

---

## Future Improvements

- Incorporate ingredient costs and gross-profit margin analysis
- Add stock levels, supplier lead times, and replenishment recommendations
- Standardise compatible ingredient measurements into common base units
- Introduce customer identifiers for repeat-purchase and retention analysis, where available
- Include promotions, holidays, and seasonal demand indicators
- Compare linear regression with seasonal and alternative forecasting models
- Evaluate forecasts using chronological train/test splits and MAE or RMSE
- Add forecast uncertainty intervals and non-negative demand constraints
- Extend drink-level drill-through and recipe-based inventory estimation
- Add dynamic written insights based on selected filters
- Improve accessibility and provide a static fallback for the animated landing page

---

## Tools and Skills Demonstrated

- Microsoft Power BI
- Power Query and M language
- DAX (Data Analysis Expressions)
- Data cleaning and transformation
- Relational data modelling
- Data dictionary development
- Date and time intelligence
- Text parsing and unit-of-measure extraction
- KPI development and business performance analysis
- Interactive dashboard design and data visualisation
- HTML and CSS for custom animated visuals
- Linear regression and predictive analytics
- Demand forecasting and operational planning
- Evidence-based business recommendations

---

## Repository Contents

<!-- Suggested structure: update filenames and include only files actually uploaded. -->

```text
Power-BI-Cocktail-Sales-and-Predictive-Analytics/
├── Power BI Cocktail Sales and Predictive Analytics.pbix
├── Cocktail Landing Page.png
├── Cocktail Sales Overview.png
├── Cocktail Drink Analysis.png
├── Cocktail Ingredient Analysis.png
├── Cocktail Demand Forecast.png
└── README.md
```

## Author

**Bao Nghi Ngo**  
Business Analytics and Information Systems graduate  
Interested in business analysis, data analytics, process improvement, predictive analytics, and dashboard development
