# Superstore Sales Dashboard

A comprehensive Power BI dashboard analyzing retail sales performance and business metrics from a Superstore dataset.

## 📊 Project Overview

This project contains a Power BI dashboard (`Superstore Dashboard.pbix`) that visualizes sales data from a retail superstore. The dashboard provides insights into sales trends, customer segments, product performance, and regional analysis.

## 📁 Project Structure

```
Superstore-Sales-Dashboard-PowerBI/
├── Superstore Dashboard.pbix    # Main Power BI dashboard file
├── dataset.csv                   # Sales dataset (source data)
└── README.md                     # This file
```

## 📈 Dataset Description

The `dataset.csv` file contains transactional sales data with the following columns:

### Core Information
- **Row ID**: Unique identifier for each transaction
- **Order ID**: Order reference number
- **Order Date**: Date when the order was placed
- **Ship Date**: Date when the order was shipped
- **Ship Mode**: Shipping method (Standard Class, Second Class, etc.)

### Customer Information
- **Customer ID**: Unique customer identifier
- **Customer Name**: Name of the customer
- **Segment**: Customer segment (Consumer, Corporate, Home Office)

### Geographic Information
- **Country**: Country of purchase (United States)
- **State**: State of purchase
- **City**: City of purchase
- **Postal Code**: Postal code
- **Region**: Sales region (South, West, Central, East)

### Product Information
- **Product ID**: Unique product identifier
- **Category**: Product category (Furniture, Office Supplies, Technology)
- **Sub-Category**: Detailed product subcategory
- **Product Name**: Name of the product

### Sales Metrics
- **Sales**: Revenue from the transaction
- **Quantity**: Number of units sold
- **Discount**: Discount applied to the transaction
- **Profit**: Profit from the transaction

## 📅 Data Period

The dataset covers sales transactions from **2014 to 2017**.

## 🎯 Key Features

- **Sales Analysis**: Track revenue trends and performance over time
- **Customer Segmentation**: Analyze purchasing patterns by customer type
- **Geographic Insights**: View performance by region and state
- **Product Performance**: Compare sales and profitability across categories
- **Profitability Analysis**: Identify profitable products and discounting impact

## 🛠️ Technologies Used

- **Power BI**: Business intelligence and data visualization
- **CSV**: Data storage format

## 📊 Key Metrics & KPIs

The dashboard tracks critical business performance indicators:

### Revenue & Profitability
- **Total Sales**: Cumulative revenue across all transactions
- **Total Profit**: Net profit earned from all sales
- **Profit Margin**: Profit as a percentage of sales
- **Average Order Value**: Mean revenue per transaction

### Product Performance
- **Sales by Category**: Revenue breakdown by Furniture, Office Supplies, Technology
- **Sales by Sub-Category**: Detailed product line performance
- **Quantity Sold**: Total units sold per product/category
- **Top Products**: Best-performing products by sales and profit

### Customer Insights
- **Customer Count**: Total number of unique customers
- **Sales by Segment**: Revenue from Consumer, Corporate, and Home Office segments
- **Customer Lifetime Value**: Revenue and profit per customer segment
- **Segment Profitability**: Profit margins by customer type

### Geographic Performance
- **Sales by Region**: Revenue distribution across South, West, Central, East
- **Sales by State**: State-level performance metrics
- **Regional Profit**: Profitability by geographic area
- **Regional Market Share**: Percentage contribution to total sales



### Operational Metrics
- **Discount Impact**: Correlation between discounts and profitability
- **Shipping Mode Performance**: Sales and profit by shipping method
- **Order Fulfillment**: Analysis of order and ship dates
- **Return Rate**: Impact of discounts on profitability

### Time-Based Analysis
- **Sales Trend**: Revenue performance over months/quarters/years
- **Seasonality**: Identification of peak and low sales periods
- **Year-over-Year Growth**: Comparison of performance across years
- **Monthly/Quarterly KPIs**: Performance metrics by time period

## 📊 Dashboard Overview

The Power BI dashboard includes 4 comprehensive dashboards:

### 1️⃣ Sales Overview Dashboard

![Superstore Sales Dashboard - Shows Region Wise Sales Map, Sales Trend Chart 2014-2017, Category Wise Sales, and Key Performance Indicators](dashboard-screenshot.png)

**Dashboard Features:**
- **Region Wise Sales Map**: Interactive geographic visualization showing sales distribution across North American regions with bubble markers
- **Sales Trend Chart**: Line chart displaying consistent sales growth from 2014 to 2017 (100K → 250K)
- **Category Wise Sales**: Horizontal bar chart comparing revenue:
  - Technology (Highest)
  - Furniture (Mid-range)
  - Office Supplies (Comparable)
- **Key Performance Indicators**:
  - Total Profit: 91.52K
  - Total Orders: 3K
  - Profit Margin: 13.48%
  - Total Sales: 678.78K
- **Interactive Filters**: Region (Central, East, South, West), Segment, Category selection

---

### 2️⃣ Profit Analysis Dashboard

![Profit Analysis Dashboard - Shows Total Profit by Category, Discount vs Profit analysis, Profit trends by year, and Loss Making Products](dashboard-profit.png)

**Key Insights:**
- **Total Profit by Category**: 
  - Technology: ~150K (Highest profitability)
  - Office Supplies: ~120K
  - Furniture: ~20K (Lowest)
  
- **Discount vs Profit Analysis**: Scatter plot showing relationship between discount levels (0-2000) and profit margins (0.2M-0.3M), identifying optimal discount strategies

- **Total Profit by Year**: Trend line showing profit growth from 2014 (~50K) to 2017 (~95K)

- **Loss Making Products**: Table identifying unprofitable items:
  - Bookcases: -3,472.56K loss
  - Supplies: -1,189.10K loss
  - Tables: -17,725.48K loss
  - **Total Loss**: -22,387.14K

---

### 3️⃣ Customer & Region Dashboard

![Customer & Region Dashboard - Shows Top States, Segment Wise Sales pie chart, and Region Wise Profit distribution](dashboard-customer-region.png)

**Analysis Breakdown:**
- **Top States** (Horizontal bar chart):
  - California: Highest sales (~0.4M)
  - New York: Second highest (~0.2M)
  - Texas, Washington, Pennsylvania, Florida, Illinois, Ohio, Michigan, Virginia, North Carolina, Indiana, Georgia, Kentucky, New Jersey, Arizona, Wisconsin, Colorado, Tennessee, Minnesota, Massachusetts, Delaware, Maryland, Rhode Island

- **Segment Wise Sales** (Pie chart):
  - Consumer: 1.16M (50.56%) - Largest segment
  - Corporate: 0.71M (30.74%)
  - Home Office: 0.43M (18.7%)

- **Region Wise Profit** (Donut chart):
  - West: 108.42K (37.86%) - Highest profit region
  - East: 91.52K (31.96%)
  - South: 46.75K (16.32%)
  - Central: 39.71K (13.86%)

---

### 4️⃣ Product Performance Dashboard

![Product Performance Dashboard - Shows Top Products table, Ship Mode Analysis, and Sub Category Performance](dashboard-product.png)

**Detailed Product Analytics:**

- **Top Products** (Data table):
  - Canon imageCLASS 2200 Advanced Copier: $25,199.93 profit
  - Fellowes PB500 Electric Punch Plastic Comb Binding: $7,753.04 profit
  - Machine with Manual Bind: -$1,911.08 loss (Top loss-maker)
  - Cisco TelePresence System EX90 Videoconferencing: $2,638.4
  - HON 5400 Series Task Chairs: $0.00 (Break-even)
  - GBC DocuBind TL300 Electric Binding System: $2,233.51
  - GBC Ibmabater 500 Manual Pro Click Binding System: $760.98
  - Hewlett Packard LaserJet 3310 Copier: $6,983.88
  - HP DesignJet T520 Inkjet Large Format Printer: $4,094.98

- **Ship Mode Analysis** (Horizontal bar chart):
  - Standard Class: ~1.0M (Dominant)
  - Second Class: ~0.5M
  - First Class: ~0.4M
  - Same Day: ~0.1M (Lowest)

- **Sub-Category Performance** (Treemap visualization):
  - Size-based representation of all sub-categories:
    - **Phones** (Largest - Blue)
    - **Chairs** (Large - Teal/Green)
    - **Storage** (Large - Purple/Magenta)
    - **Tables** (Pink/Red)
    - **Binders** (Sky Blue)
    - **Machines** (Yellow)
    - **Accessories, Bookcases, Furnishings, Paper, Copiers, Appliances, Supplies** (Various colors)

---

## 🚀 How to Use

1. Open `Superstore Dashboard.pbix` in Power BI Desktop
2. The dashboard automatically connects to the `dataset.csv` file
3. Navigate between the 4 dashboards using tabs:
   - Sales Overview
   - Profit Analysis
   - Customer & Region
   - Product Performance
4. Use interactive filters to drill down into specific:
   - Regions (Central, East, South, West)
   - Customer Segments (Consumer, Corporate, Home Office)
   - Product Categories and Sub-categories
   - Time periods (Years, Months)
5. Hover over charts for detailed tooltips and data points
6. Click on chart elements to cross-filter other visualizations

## 💡 Analysis Insights

This dashboard can help answer key business questions:
- Which product categories are most profitable?
- How do different customer segments behave?
- What is the impact of discounts on profitability?
- Which regions show the strongest performance?
- What are the seasonal trends in sales?

## 📝 Notes

- Ensure both files (`Superstore Dashboard.pbix` and `dataset.csv`) are in the same directory
- Power BI must be installed to open and edit the dashboard file
- The dataset contains 21 years of consolidated sales data for analysis

## 📧 Contact & Support

For questions or additional analysis, review the Power BI dashboard documentation or modify the visualizations as needed.

---
