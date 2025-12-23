# Sales Analytics - DAX-Power BI
<img width="1341" height="695" alt="Screenshot 2025-12-23 125301" src="https://github.com/user-attachments/assets/b3814a57-c252-45be-966a-b95384f2fc37" />



## Data Used

**Data** - Sales Data with over 7906 rows of Shipment, Dimension data of 25 products and Calender year of 2023 to 2024

**Data Cleaning & Analysis** - Power Query and DAX

**Data Visualization** - PowerBI


## Requirements

- Top-Line Revenue: What is the total monetary value ($) of all chocolate products sold during the selected timeframe?
- Total Volume: How many total boxes of chocolate were moved across all markets?
- Efficiency: What is the average sales amount generated per box sold?
- Geographic Performance: Which countries (e.g., UK, USA, India) are our primary drivers of volume, and which are lagging?
- Market Share: How is our sales volume distributed across our global markets (UK, USA, India, Canada, New Zealand, Australia)?
- Market Comparison: Is there a significant gap in sales volume between our established Western markets and newer regions like Australia?
- Sales Leaderboard: Who are the top 5 sales representatives by volume (boxes sold)?
- Individual Contribution: How does the performance of high-volume reps like Brien Boise compare to the rest of the sales team?
- Performance Parity: What is the performance gap between the highest-performing and lowest-performing sales agents?
- Product Catalog: What is the complete list of products currently being sold (e.g., 70% Dark Bites, Choco Coated Almonds, etc.)?
- Category Focus: Which specific chocolate categories or varieties are contributing the most to our total box count?
- Time Selection: Can stakeholders filter the entire dashboard to see performance for a specific year, quarter, or month (e.g., Jan 2023 to Sept 2024)?
- Product Filtering: Can we dynamically drill down into the performance metrics of a specific individual product like "Eclairs"?

## Summary of Findings

**1. Core Revenue & Volume Metrics**

- Top-Line Revenue: The total sales amount recorded is $27.99 Million.
- Total Volume: A total of 2 Million boxes have been sold across all markets.
- Efficiency: The average sales amount generated per box is approximately **$14.00** ($27.99M / 2M boxes).

**2. Regional & Market Distribution**

- Geographic Performance: The UK is the primary driver of volume (approx. 531K boxes), followed by the USA (378K). Australia is currently the lagging market with the lowest volume (239K boxes).
- Market Share: Volume is distributed across six countries. The UK holds the largest share, while Canada, New Zealand, and Australia form a "lower-tier" group with similar volume levels.
-Market Comparison: Yes, there is a significant gap. The UK market moves more than double the volume of the Australian market (531K vs 239K).

**3. Sales Force & Team Performance**

- Sales Leaderboard: The top 5 representatives by volume are:
Brien Boise (~153K boxes)
Madelene Upcott (~152K boxes)
Dotty Strutley (~150K boxes)
Husein Greet (~133K boxes)
Gunar Cockshoot (~127K boxes)
- Individual Contribution: Brien Boise leads the pack, but the top three (Boise, Upcott, and Strutley) are very closely matched, performing significantly higher than the mid-to-low tier staff.
-Performance Parity: There is a massive performance gap; the top agent (Boise) sold roughly 7.5 times more than the lowest agent (Mallorie Waber at ~20K boxes).

**4. Product Analysis**

- Product Catalog: The catalog includes a wide variety of items such as 50% to 99% Dark Bites/Bars, 70% to 85% Dark Bars, Almond Choco, Choco Coated Almonds, Eclairs, Milk Bars, and Mint Chip Choco.
- Category Focus: High-percentage "Dark" chocolate (Bites and Bars) appears to be a major focus of the product list, alongside core items like Eclairs and Almond Choco.

**5. Temporal & Interactive Requirements**

- Time Selection: Yes, the dashboard includes a "Date" slider currently set from January 2, 2023, to September 30, 2024, allowing stakeholders to filter by year, quarter, or month.
- Product Filtering: Yes, there is a comprehensive Product Slicer on the right side that allows users to drill down into the metrics for specific products like "Eclairs" or "85% Dark Bars."
