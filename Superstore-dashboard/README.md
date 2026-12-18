# Superstore Malaysia: Sales, Forecasting and Profitability Dashboard (Power BI)

A Power BI project for the Sales & Marketing department of Superstore, covering sales in Malaysia from 2014 to 2017. It was built for the course Big Data Analytics

## Objectives

- Build an interactive, multi-page dashboard for decision-making.
- Forecast sales and profit for one year (yearly view) and six months (monthly view).
- Find states with high sales but poor or negative profit, and propose solutions.
- Communicate the findings clearly to management.

## Dashboard Pages

| Page | Content |
|---|---|
| Sales Overview | Total sales, profit and quantity cards; sales by region and state (donut charts, map); table view |
| Annual Sales Trend | Sales and profit trend from 2014 to 2017 by sub-category, with date and sub-category slicers |
| Category Performance | Yearly sales of each category across states, with state and date slicers |
| Customer Analytics | Customers by category and by segment (customer type) |
| Sales by State and Region | Sales and profit records for each state and region |
| Hidden Issues | Profit margin by state; top and bottom performers; proposed strategies |
| Forecasting | 2018 forecast and six-month forecast for sales and profit, with upper and lower bounds |
| Recommendation | Management actions based on state profit margins |

## Dashboard Preview

![Sales Overview](screenshots/Superstore_Dashboard-images-1.png)
![Sales Overview](screenshots/Superstore_Dashboard-images-2.png)
![Category Performance](screenshots/Superstore_Dashboard-images-3.png)
![Sales by State and Region](screenshots/Superstore_Dashboard-images-4.png)
![Annual Sales Trend](screenshots/Superstore_Dashboard-images-5.png)
![Customer Analytics](screenshots/Superstore_Dashboard-images-6.png)
![Forecasting](screenshots/Superstore_Dashboard-images-8.png)
![Hidden Issues](screenshots/Superstore_Dashboard-images-9.png)
![Recommendation](screenshots/Superstore_Dashboard-images-10.png)


## Key Findings

**Profitability by state**
- The top three states by profit margin are Negeri Sembilan (22.66%), Sarawak (21.49%) and Perlis (21.27%).
- Perak has high sales but a negative margin (-15.23%).
- Selangor has high sales (RM 78,735) but a margin of only 0.56%.

**Forecasting (2018)**
- Both sales and profit show an upward, almost linear trend.
- The six-month sales forecast has a wide gap between the upper and lower bounds, which means higher risk and higher return.
- The six-month profit forecast has a narrow gap, which means lower risk and lower return.

## Recommendations

1. **Review low-margin states.** Perak, Selangor and Johor bring in large sales but very low or negative returns. Review pricing, discounts and product mix. Add profit margin to manager KPIs instead of rewarding sales volume only.
2. **Copy the success model.** Study the practices in Negeri Sembilan, Sarawak and Perlis, then document them as a standard guide for weaker states.
3. **Grow Terengganu.** It has RM 87,693.71 in sales and a 10.31% margin, so it appears well managed but underpenetrated.

## Tools

- Microsoft Power BI Desktop
- Power Query (data cleaning and transformation)
- DAX (measures)
- Power BI forecasting (with upper and lower bounds)

## Repository Structure

```
.
├── Superstore_Dashboard.pbix
├── README.md
└── screenshots/
```

## Author

Muhammad Shaffi

## Note

This project was created for academic purposes.
