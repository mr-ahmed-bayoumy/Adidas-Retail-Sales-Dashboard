<div align="center">

<!-- 📸 حط هنا صورة الكفر: Adidas Retail Sales Dashboard Cover.webp -->


# 👟 Adidas Retail Sales Performance Dashboard (Power BI)

[![Microsoft Excel](https://img.shields.io/badge/Data%20Analysis-Excel-217346?logo=microsoftexcel&logoColor=white)](https://www.microsoft.com/microsoft-365/excel)
[![Power BI](https://img.shields.io/badge/Dashboard-Power%20BI-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)

**Track • Analyze • Drive Growth**

An interactive multi-page **Power BI** dashboard analyzing retail sales performance, product profitability after discounts, employee sales contribution, and customer distribution across key cities and branches.

<img width="1672" height="941" alt="Adidas Retail Sales Dashboard Cover" src="https://github.com/user-attachments/assets/e4893e5d-2611-46e8-a037-88a3d747f91c" />

</div>

## 📌 Project Overview

This project transforms retail sales data for **Adidas** into a clean, monochrome-styled executive dashboard built in **Microsoft Power BI**. It gives stakeholders an instant view of gross vs. discounted revenue, year-over-year target tracking, daily and weekday demand patterns, and drill-down tables for products, employees, and customers.

### Business Questions Answered
- How are total sales tracking against the annual target and previous year?
- Which product categories, sub-categories, and cities drive the highest revenue?
- How do discounts impact total net sales revenue?
- Which sales employees lead overall revenue, and how does that compare to tenure and branch?
- What do daily and weekday sales trends look like across the month?

## 📊 Key Metrics Snapshot

| Metric | Value | Notes |
| --- | ---: | --- |
| **Total Sales (Gross)** | **$101,220** | Displayed as `$101K` on KPI card |
| **Sales After Discount** | **$86,219.5** | Displayed as `$86K` on KPI card |
| **Total Discount Impact** | **$15,000.5** | ~14.8% effective overall difference |
| **Last vs. Previous Year** | **$51K** | Target: **$50K** (**+0.63%**) |
| **Products** | **10** | Across 3 categories & 10 sub-categories |
| **Customers** | **50** | Across 7 cities |
| **Branches** | **3** | Cairo, Alexandria, Giza |
| **Salespersons** | **5** | Sales Rep, Senior Sales, Sales Manager |

## 🖼️ Dashboard Pages

### 1. Sales Performance (Overview)
Main executive summary featuring 7 KPI cards, a left navigation rail, and 6 interactive visuals:
- **Sales by Week Day** (Area Chart) — highlights peak trading days (Monday & Sunday leading around `$18K`).
- **Sales by Employee** (Horizontal Bar Chart) — ranks top performers from Rana Lotfy (`$23K`) to Hany Zaki (`$14K`).
- **Sales Over Time** (Line Chart) — tracks daily revenue across days 1–31, with notable spikes around day 15 and day 30.
- **Sales by Category and Product** (Clustered Column Chart) — compares individual products within Footwear, Apparel, and Accessories.
- **Sales by Category** (Donut Chart) — Footwear (`$36K`), Apparel (`$33K`), and Accessories (`$32K`).
- **Sales by City** (Column Chart) — Cairo leads (`$25K`), followed by Alexandria (`$16K`) and Dubai (`$15K`).

<!-- 📸 حط هنا سكرين شوت الصفحة الرئيسية: 1.JPG -->
<p align="center">
 <img width="990" height="557" alt="1" src="https://github.com/user-attachments/assets/26f26604-af65-44c9-afd1-30da6f6146f5" />
</p>

### 2. Products Details
Granular product performance table paired with interactive **Category**, **Sub-Category**, and **Product** slicers plus quick tab navigation (`Products` | `Employees` | `Customers`):
- **Categories:** Accessories, Apparel, Footwear
- **Sub-Categories:** Bags, Classic, Headwear, Jackets, Pants, Running, Sneakers, Socks, Sweaters, Tops
- **Products:** Backpack, Cap, Hoodie, Sports Socks, Stan Smith, Superstar Shoes, Track Pants, Training Jacket, T-Shirt, Ultraboost
- Tracks `UnitPrice`, `Sum of Sales`, `Discount %`, and `Sum of Sales After Discount` totaling **$101,220** gross / **$86,219.5** net.

<!-- 📸 حط هنا سكرين شوت صفحة المنتجات: 2.JPG -->
<p align="center">
<img width="852" height="538" alt="2" src="https://github.com/user-attachments/assets/0fcb1b28-2a10-4681-a989-a6a2c683e6c7" />
</p>

### 3. Employees
Directory and tenure view covering all 5 salespersons across the 3 branches:

| ID | Name | Position | Branch | Year Joined | Experience (Yrs) | Sales |
| --- | --- | --- | --- | :---: | :---: | ---: |
| E005 | Rana Lotfy | Sales Manager | Alexandria | 2019 | 7 | $23K |
| E002 | Youssef Khaled | Sales Rep | Giza | 2022 | 4 | $23K |
| E001 | Mona Ibrahim | Sales Rep | Cairo | 2021 | 5 | $22K |
| E004 | Alaa Said | Sales Rep | Giza | 2023 | 3 | $18K |
| E003 | Hany Zaki | Senior Sales | Cairo | 2020 | 6 | $14K |

<!-- 📸 حط هنا سكرين شوت صفحة الموظفين: 3.JPG -->
<p align="center">
<img width="1103" height="349" alt="3" src="https://github.com/user-attachments/assets/4ac5cc5d-95fe-4aaa-b992-f987489b40e7" />
</p>

### 4. Customers
Customer directory displaying `CustomerID`, `FirstName`, `LastName`, `Gender`, and `City` for all 50 customers across Cairo, Alexandria, Giza, Dubai, Jeddah, Riyadh, and London.

<!-- 📸 حط هنا سكرين شوت صفحة العملاء: 4.JPG -->
<p align="center">
<img width="570" height="547" alt="4" src="https://github.com/user-attachments/assets/1aa7fd29-e555-45f3-b2ed-465da282447c" />
</p>

## 💡 Key Insights & Takeaways
- **Balanced Category Mix:** Revenue is evenly distributed across Footwear (`$36K`), Apparel (`$33K`), and Accessories (`$32K`), reducing dependency on a single product line.
- **Cairo Leads City Revenue:** Cairo contributes `$25K` (~25% of total sales), followed by Alexandria (`$16K`), Dubai (`$15K`), Jeddah (`$14K`), London (`$14K`), Riyadh (`$10K`), and Giza (`$6K`).
- **Strong Performance Regardless of Tenure:** Both Rana Lotfy (7 yrs experience, Sales Manager) and Youssef Khaled (4 yrs, Sales Rep) share the top sales mark (`$23K`), suggesting high-potential coaching opportunities across the team.
- **Target Achievement:** Current period YoY tracking (`$51K`) edges above the `$50K` target by **+0.63%**.
- **Data Quality Note:** Because this uses a sample/retail training dataset, certain customer `Gender` labels do not align with conventional first names—worth auditing in production data pipelines before demographic segmentation.

## 🗂️ Repository Structure

```text
adidas-sales-powerbi-dashboard/
├── assets/
│   ├── Adidas Retail Sales Dashboard Cover.webp
│   ├── 1.JPG
│   ├── 2.JPG
│   ├── 3.JPG
│   └── 4.JPG
├── dashboard/
│   └── Adidas_Sales_Dashboard.pbix      # Add your .pbix file here
├── data/
│   └── adidas_sales_data.xlsx           # Optional: Add dataset if shareable
└── README.md
```

## 🛠️ Tools & Skills Applied
- **Microsoft Power BI Desktop** — Multi-page report design, custom monochrome Adidas theme, page navigation buttons & slicers
- **Data Modeling & DAX** — KPI calculations, gross vs. discounted sales, target variance (`+0.63%`)
- **Data Visualization** — Area, bar, column, line, donut charts, and formatted detail matrices
- **UI/UX Design** — Clean sidebar navigation icon rail and consistent brand aesthetic

## 🚀 How to View Locally
1. Clone this repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/adidas-sales-powerbi-dashboard.git
   ```
2. Open the `.pbix` file in `dashboard/` using **Microsoft Power BI Desktop** (latest version recommended).
3. Use the left icon rail or top pill buttons (`Products`, `Employees`, `Customers`) and slicers to explore the report.

---
## Author
* **Ahmed Bayoumy** — Data Analyst | Power BI Developer
* [LinkedIn Profile](https://www.linkedin.com/in/ahmed-mahmoud-bayoumy) | [GitHub Portfolio](https://github.com/mr-ahmed-bayoumy)

<div align="center">
<sub>If you found this project useful, feel free to give it a ⭐!</sub>
</div>
