# Coffee Shop Sales Analysis
This data analytics project optimizes weekly pastry, coffee bean ordering across 3 NYC coffee shop locations using Python, SQL Server, and Power BI. Uncovers a $46.1K waste; stockout opportunity and delivers a dynamic par-level ordering dashboard to cut losses by ≥15% without hurting customer satisfaction.

### Data Sources 
Sales Data: The primary dataset used is the coffee-shop-sales-revenue.csv file, containing detailed information about each sale made by the company.

### Tools
- Jupyter Notebook and Visual Studio Code - Data cleaning
  - [Download Here](https://jupyter.org/try)
  - [Download Here](https://code.visualstudio.com/download)
- Visual Studio Code - Data Analysis
- PowerBI - Creating reports
  - [Download Here](https://app.powerbi.com/home)

### Data Cleaning
In the initial preparation phase, we performed the following tasks:
1. Data loading and inpection.
2. Checking for data redundancy, including, checking for nulls/missing values, duplication, checking if each column name and variable type adhere to the standard of the language used.
3. Data cleaning and formatting.

### Exploratory Data Analysis

EDA involved exploring the data to answer key questions, such as:

1. Which of the 3 store locations has the highest food waste rate (%) and unmet demand (stockouts) for Bakery pastries and Coffee beans?
2. On which days of the week are we over-ordering (high waste) vs under-ordering (high stockouts) across Bakery and Coffee beans?
3. How much revenue is lost to out-of-stock unmet demand and wasted inventory by store and category?
4. What are the exact target reductions in wasted units and stockout units needed at each store to hit our 15% optimization goal?
5. Which specific Bakery and Coffee bean products drives the highest sales volume and revenue so we prioritize them in weekly orders?
6. At what hours of the day do Bakery pastries and Coffee beans sell fastest (to guide morning bake/prep schedules)?
7. On how many days did each store experience waste (>0) vs. stockouts (>0)?
8. Based on historical daily demand, what should the adjusted ordering quantity be per store, category, and day of week?

### Data Analysis

Includes some interesting code features worked with 

```sql
SELECT 
    store_location,
    product_category,
    SUM(units_ordered) AS total_ordered,
    SUM(units_sold) AS total_sold,
    SUM(units_wasted) AS total_wasted,
    SUM(unmet_demand) AS total_stockouts,
    ROUND(SUM(units_wasted) * 100.0 / NULLIF(SUM(units_ordered), 0), 2) AS waste_rate_pct,
    ROUND(SUM(unmet_demand) * 100.0 / NULLIF(SUM(units_sold + unmet_demand), 0), 2) AS stockout_rate_pct
FROM inventory_logs
GROUP BY store_location, product_category
ORDER BY waste_rate_pct DESC;
```
### Results 
- Across all three locations, Bakery pastries accounted for roughly 90% of total unit waste, compared to wasted units for Coffee beans.
- The chain averaged an 18.9% overall waste rate alongside a 12.7% stockout rate, showing that all three stores suffer from simultaneous over-ordering and under-ordering.

### Recommendations

Based on the analysis, we recommend the following actions: 
- Apply category-specific ordering controls—enforcing tight daily par caps on 1-day shelf-life Bakery items while maintaining steadier weekly reorder buffers for longer-shelf-life Coffee beans.
- Enforce store-level waste ceilings set at 85% of baseline waste at ≥15% reduction target to recover lost inventory margin across every location

### Limitations

The analysis limitations are summarized as follows:

- Category-level aggregation tracks waste and stockouts broadly across Bakery and Coffee beans rather than individual SKUs, masking which specific pastries drive daily over-ordering versus stockouts.
- Unit-based rates treat lower-priced pastries and higher-priced coffee beans equally while relying on retail price estimates instead of true wholesale Cost of Goods Sold.

```sql
SELECT 
    store_location,
    product_category,
    COUNT(*) AS total_operating_days,
    SUM(CASE WHEN units_wasted > 0 THEN 1 ELSE 0 END) AS days_with_waste,
    SUM(CASE WHEN unmet_demand > 0 THEN 1 ELSE 0 END) AS days_with_stockouts
FROM inventory_logs
GROUP BY store_location, product_category
ORDER BY store_location, product_category;
```
### Results 
- Out of 181 operating days per location, the Bakery experienced leftover waste on roughly 56%–59% of days and suffered stockouts on roughly 39%–43% of days.
- Static ordering causes stores to swing repeatedly between over-ordering on slower weekdays and running out on busy days.

### Recommendations
Based on the analysis, we recommend the following actions:
- Replace flat weekly orders with a dynamic day-of-week ordering formula so daily order quantities flex with true weekday demand patterns.
- Use the built-in 5% demand buffer and weekly Power BI Stockout Days tracking as guardrails to ensure waste reductions never increase stockout days or lower customer satisfaction.

### Limitations

The analysis limitations are summarized as follows:
- Binary day counts treat a minor 1-unit leftover or missed sale identically to a major 25-unit shortage, masking the severity of daily disruptions.
- Daily log counts do not capture the exact hour a stockout occurred, making it unclear whether shelves emptied during the peak morning rush or right before closing.

### References 

1. Alex The Analyst
   - [View Here](https://youtu.be/cnjhHZNJEDk?si=4f2kq1GFrmNZNbls)
2. Amlan Mohanty
   - [View Here](https://youtu.be/5PrZvPeUw60?si=qrZGqALg2bVWXv_2)
3. Carlos Coronel, Craig Blewett, Steven Morris, Keeley Crockett, Database Systems: Design, Implementation, & Management, 2020.
   - [View Here](https://www.vitalsource.com/za/products/database-principles-south-african-edition-carlos-coronel-steven-morris-v9781473768062)

