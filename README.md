Global Fuel Prices (2020–2026)

A simple dataset and SQL analysis collection tracking global fuel prices alongside economic factors such as region, income level, subsidies, taxes, and Brent crude prices.

Project Structure
The archive (Global-fuel-prices-2020-2026-main 2.zip) contains the following files:
• Global-fuel-prices-2020-2026-main/ — Root project directory
• README.md — Project overview file
• global_fuel_prices_2020_2026.csv — Main dataset (~1.84 MB) containing historical fuel price records
• insights.sql — SQL queries for analyzing pricing trends and economic relationships

Dataset & Schema Overview
Based on insights.sql, the analysis queries reference a table (global_fuel_tb) populated from global_fuel_prices_2020_2026.csv with fields including:
• country and region
• date
• petrol_usD_litre and diesel_usd_litre
• brent_crude_usd_litre
• income_level, subsidy_level, and tax_percentage 

Included SQL Analyses (insights.sql)
The SQL script covers several analytical angles:
• Country & Regional Averages: Average petrol and diesel prices (in USD per litre) by country and region
• Income & Extremes: Petrol prices grouped by income level, top 5 most expensive and top 10 cheapest countries (with subsidy and income context), high-income countries with low petrol prices, and low-income countries with high petrol prices
• Yearly Trends & Brent Crude: Annual average petrol prices compared against Brent crude prices (USD per litre)
• Subsidies & Taxes: How high/very high subsidy levels and tax percentages relate to petrol prices 
