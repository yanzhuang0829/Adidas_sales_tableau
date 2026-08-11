# Adidas US Sales Analysis — Tableau Dashboard

Interactive Tableau dashboard exploring Adidas' US sales performance across regions, retailers, sales channels, and product categories, using the public [Adidas US Sales Datasets](https://www.kaggle.com/datasets/heemalichaudhari/adidas-sales-dataset) (Jan 2020 – Dec 2021).

## Key findings

- **2021 was a breakout year.** Total sales roughly tripled from 2020 to 2021, with monthly totals climbing from ~$10–25M throughout 2020 to a consistent $40–78M per month by mid-to-late 2021.
- **Online sales exploded.** In 2020, sales were dominated by Outlet stores with almost no online presence. By 2021, Online became a major channel on par with In-store, especially from Q2 onward — a clear shift in how Adidas products were reaching customers.
- **The West region leads on both volume and profitability.** West posts the highest total sales of any region (~$260M combined across retailers) and the largest share of operating profit, driven overwhelmingly by California ($60.2M in sales alone — more than double the next-highest Western state).
- **Retailer mix is highly region-specific.** West Gear dominates sales in the West region, Sports Direct leads in the South, and Foot Locker is the strongest retailer in the Northeast and Midwest — suggesting regional retail partnerships rather than a uniform national strategy.
- **A handful of states drive outsized profit margins.** New York, Florida, Texas, and California post the highest operating profit as a % of total, each contributing between 5–7% individually, while many Midwest and interior states sit below 1%.
- **Sales are seasonal.** Units sold and revenue both peak in Q3 (July–August) and again in Q4 (December), consistent with back-to-school and holiday shopping cycles.

## Integrated marketing takeaway

2021's growth wasn't just bigger than 2020 — it was structurally different, and that shift points to a clear marketing strategy:

- **Insight:** Growth was driven almost entirely by the shift to e-commerce, concentrated in the West (led by California) and a handful of high-margin states (NY, FL, TX, CA), and delivered through region-specific retail partners rather than a uniform national mix.
- **Implication:** A flat, one-size-fits-all national campaign would misallocate spend — the growth, and the highest-margin dollars, are concentrated in specific channels, regions, and retail relationships.
- **Recommendation:** Reallocate media and co-marketing spend toward digital channels, prioritize West Coast and high-margin state markets for targeted investment, lean into regional retail partnerships (West Gear in the West, Sports Direct in the South, Foot Locker in the Northeast/Midwest), and time major campaign pushes to the Q3 back-to-school and Q4 holiday peaks where demand already surges.

## Dashboard views

| Screenshot | Description |
|---|---|
| `01_operation_profit_treemap.png` | Operating profit broken down by region and sales method (In-store / Online / Outlet) |
| `02_total_sales_by_sale_methods.png` | Monthly total sales by sales method, 2020 vs. 2021 |
| `03_operating_profit_map_states.png` | Operating profit as % of total, by US state, filterable by product category and region |
| `04_total_sales_map_west.png` | Total sales by state within the West region |
| `05_sales_by_retailer.png` | Units sold by retailer, broken out by region |
| `06_total_sales_by_region.png` | Total sales by region, broken out by retailer |
| `07_units_sold_2yr.png` | Monthly units sold over the full 2020–2021 period, by region |
| `08_total_sales_2yr.png` | Monthly total sales over the full 2020–2021 period, by region, with value labels |

## Screenshots

![Operating profit treemap](01_operation_profit_treemap.png)
![Total sales by sale methods](02_total_sales_by_sale_methods.png)
![Operating profit map by state](03_operating_profit_map_states.png)
![Total sales map, West region](04_total_sales_map_west.png)
![Sales by retailer](05_sales_by_retailer.png)
![Total sales by region](06_total_sales_by_region.png)
![Units sold over 2 years](07_units_sold_2yr.png)
![Total sales over 2 years](08_total_sales_2yr.png)

## Tech stack

Tableau Desktop — dashboard build (interactive filters on region, product category, and retailer)
