# Electronics Retail Dashboard

📊 **Herramientas:** Power BI  
📂 **Datos:** dataset de ventas minoristas e artículos de electrónica (anónimo)

## Context
This project simulates a real-world sales scenario for a U.S.-based electronics retail company operating multiple physical stores between 2023 and 2025.

## Goals
Design a visual and interactive tool that allows business stakeholders to:
- Track monthly revenue and unit trends 
- Identify top-performing stores, products, and customers
- Spot opportunities to improve operations and marketing

## Dara model
A star schema model was used, with one fact table (F_Sales_Data) and four dimension tables (Dim_Product, Dim_Shop, Dim_Customer, Dim_Date). DAX measures 
were created within relevant tables and renamed consistently to reflect business logic. The model was optimized by hiding technical fields and organizing 
the field panel for easier navigation.

## Data Sources
The dataset was custom-built to reflect realistic retail sales data, including order details (Revenue, Units, Order Status, etc.), product catalog, store locations,
customer profiles, and a custom date table for time intelligence.


## Key Metrics and Analysis (Dashboard screenshots)
The dashboard includes multiple visualizations focused on revenue, units sold, customer behavior, and store performance:

01. Total units sold and total revenue by quarter : to monitor business growth across time. 
02. Total revenue by state: to identify top-performing regions. 
03. Total revenue by payment method: to analyze customer preferences.
04. Total average order value: as a high-level profitability indicator.
05. Average order value by quarter: to track AOV trends over time.
06. Total revenue by shop: to compare store performance.
07. Total revenue by order status: to assess operational efficiency.
08. Average order value by shop: to identify high-value locations.
09. Total units sold by product: to highlight best-selling items. 
10. Matrix of city-product combinations: to find popular purchase patterns.
11. Top customers table: ranked by total spending and purchase volume.
12. Sales overview
13. Deep dive
14. Drill-through page

> Cada número corresponde a la captura que se encuentra en la carpeta `capturas/`.

## Archivos
- Capturas: `capturas/captura1.png`, …, `capturas/captura14.png`  
- Dashboard Power BI: `Electronics_Retail_Dashboard.pbix`
