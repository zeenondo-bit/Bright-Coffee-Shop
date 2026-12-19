# Bright Coffee Shop Sales Analysis

Sales analysis for Bright Coffee Shop's three New York stores, to understand which products and times of day drive revenue and to recommend how the new CEO can grow sales and improve product performance.

## Overview
- **Objective:** Identify key sales trends, the products that drive the most value and when the stores perform at their peak, then recommend ways to improve product strategy, operational efficiency and revenue growth.
- **Deadline:** 31 Aug 2026 (BrightLearn Case Study 2)
- **Role:** Junior Data Analyst (end-to-end: planning, cleaning, analysis, dashboards, presentation)

## Data
- **Source:** Bright Coffee Shop sales transactions (CSV)
- **Scope:** 149,116 transactions, 1 Jan to 30 Jun 2023, 3 stores (Hell's Kitchen, Astoria, Lower Manhattan), 80 products in 9 categories
- **Location:** Databricks table `workspace.casestudy_1.bright_coffee_shop_analysis`

## Tools
| Stage | Tool |
|---|---|
| Planning | Miro (process flow), Canva (project timeline) |
| Data cleaning & enrichment | Databricks SQL |
| Analysis | Excel (pivot tables) |
| Visualisation & dashboards | Excel, Power BI, Looker Studio (Data Studio), Lovable |
| Presentation | PowerPoint |
| Version control | GitHub |

## Approach
1. **Plan:** Map the analysis workflow in Miro and set milestones in a Canva timeline
2. **Clean and enrich:** In Databricks SQL, add day name, month name, weekday/weekend flag, time-of-day buckets (rush hour, mid-morning, afternoon, evening, night), spend buckets and a revenue column (unit price × quantity)
3. **Analyse:** Revenue, transactions and units by month, category, product, hour, day and store; average basket value
4. **Visualise:** Build dashboards in Excel, Power BI, Looker Studio and Lovable
5. **Present:** Summarise findings and recommendations for the CEO

## Key Insights
- **Revenue doubled in six months:** $698,812 in total, rising from $81,678 in January to $166,486 in June (+104%). Six months of data can't separate growth from seasonality, so the June run-rate is the better planning base.
- **Two categories carry the business:** Coffee and Tea make up 66.7% of revenue and the top four categories 88.9%. Barista Espresso and Brewed Chai tea alone bring in $168k, about a quarter of sales.
- **Bakery is underused:** only 11.8% of revenue despite heavy morning footfall.
- **It's a morning business:** 45.8% of revenue comes in between 7am and 11am, with the peak at 10am ($88.7k). Only 15.1% comes in after 5pm.
- **The evening problem is footfall, not menu:** Coffee is 42 to 44% of sales in every time slot, so the drop-off is fewer customers, not different choices.
- **Small baskets:** the average transaction is $4.69, so most customers buy one drink.
- **Stores perform alike:** the three stores are within 2.8% of each other on revenue; Lower Manhattan has the highest average basket ($4.81).

## Recommendations
1. **Protect the morning peak:** prioritise staff and stock from 9am to 12pm, when revenue is about $73k per hour, and never run out of Barista Espresso or Brewed Chai tea.
2. **Test a coffee and pastry bundle from 6pm:** a 15% lift in evening sales is worth about $9.8k per half-year (watch for cannibalisation of 3 to 6pm sales).
3. **Order to the top ten products:** ten products each earn over $15k while nine earn under $1.6k. Bundle the tail with a top drink before delisting.
4. **Grow the average basket:** a $2.50 scone on one visit in five lifts the basket to $5.19, about 11% more revenue from the same customers.

## Limitations and next steps
- No cost data, so all figures are revenue, not profit
- Only six months of data, so growth may partly be seasonal
- No customer IDs, so repeat visits and loyalty can't be measured
- Next steps: automate the report (Databricks job feeding Power BI), add cost of goods data, and pilot a loyalty programme around the morning peak

## Repository Structure
```
Bright-Coffee-Shop/
├── README.md
├── 1.Project Description & Raw Data/   # Case study brief and raw transaction data (CSV)
├── 2.Project Planning/                 # Miro process flow, Canva project timeline
├── 3.Data Processing/                  # Databricks SQL code + Excel output
└── 4.Project Presentatio/              # Final presentation + Excel, Power BI, Looker Studio and Lovable dashboards
```

## Author
**Zanele Nondo**, CIMA-qualified Senior Financial Analyst (FP&A) and Data Analyst
