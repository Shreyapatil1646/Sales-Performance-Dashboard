# Sales Performance Dashboard

## Project Overview
This project demonstrates a **Sales Performance Dashboard** built using **Power BI**. It provides insights into sales data across different regions, products, and salespersons, 
helping organizations track performance and make data-driven decisions.

---

## Dataset
The project uses the file **`SalesData.xlsx`**, which contains the following columns:

| Column       | Description                                     |
| ------------ | ------------------------------------------------|
| Order ID     | Unique identifier for each sales order          |
| Date         | Order date                                      |
| Region       | Sales region (East, West, North, South)         |
| Product      | Product sold                                    |
| Category     | Product category (Electronics, Furniture, etc.) |
| Salesperson  | Name of the salesperson                         |
| Units Sold   | Number of units sold                            |
| Unit Price   | Price per unit                                  |
| Total Sales  | Total sales amount for the order                |



---

## Power BI Dashboard
The **`SalesPerformanceDashboard.pbix`** file contains the following visuals:

### Cards
- Total Sales  
- Total Units Sold  
- Average Sales  

### Charts
- **Bar Chart:** Sales by Region  
- **Pie Chart:** Sales by Category  
- **Line Chart:** Monthly Sales Trend  

### Table
- Sales by Salesperson  

### Slicers
- Filter by Region  
- Filter by Category  

---

## Steps to Recreate Dashboard
1. Open **Power BI Desktop**.  
2. Import **`SalesData.xlsx`** dataset.  
3. Create measures for:
   - **Total Sales** = `SUM([Total Sales])`  
   - **Total Units Sold** = `SUM([Units Sold])`  
   - **Average Sales** = `AVERAGE([Total Sales])`  
4. Add visualizations as described above.  
5. Apply **slicers** for interactive filtering by Region and Category.  
6. Format visuals for readability and professional appearance.  

---

## Insights
- Identify top-performing regions and salespersons.  
- Understand which product categories generate the most revenue.  
- Track sales trends month-over-month.  
- Use the dashboard for forecasting and strategic planning.  

---

## Tools Used
- **Power BI Desktop** (dashboard creation)  
- **Microsoft Excel** (dataset preparation)  

---
