## Project Overview
An interactive Power BI dashboard built to analyze motor insurance policies, claim frequency, and payout amounts across regions, areas, vehicle brands, and fuel types. The goal is to help insurance stakeholders identify high-risk segments and optimize risk assessment.

## Dashboard Preview
![Executive Overview Dashboard](executive-overview.png)

## Key Metrics (KPIs)
* **Total Policies:** 678K
* **Total Claims:** 36K
* **Total Claim Amount:** €60.70M
* **Average Claim Amount:** €1.68K
* **Overall Claim Rate:** 5.02%

## Key Business Insights
* **Regional Risk:** The **Centre** region generates the highest total claim payouts (~€20M), followed by **Rhône-Alpes** and **Provence-Alpes-Côte d'Azur**.
* **Area Concentration:** **Area C** accounts for the highest number of claims, with claim volume steadily decreasing across Areas D, E, A, B, and F.
* **Vehicle Brands:** Brands **B12, B1, and B2** make up the vast majority of total insurance claims compared to all other brands.
* **Fuel Type Breakdown:** **Regular fuel** vehicles account for **53.24% (€32.31M)** of total claim payouts, slightly ahead of **Diesel** vehicles at **45.46% (€27.59M)**.

## Tools & Features Used
* **Power Query:** Data cleaning, handling unmatched/unknown fuel entries, and data type formatting.
* **DAX:** Custom calculated measures for Claim Rate %, Average Claim Amount, and dynamic KPI cards.
* **Interactive Design:** Multi-criteria slicers (Region, Area, Vehicle Brand, Fuel Type) with a one-click **Clear all slicers** button.
