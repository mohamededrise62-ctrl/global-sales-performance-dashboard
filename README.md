# Sales Analysis Power BI Dashboard

An interactive Power BI report designed to analyze multi-year sales performance across product categories and geographical regions.

---

## 📊 Dashboard screen shot
<img width="1431" height="795" alt="Untitled" src="https://github.com/user-attachments/assets/2275cbcf-6ec7-4102-8d47-4add302cd1f0" />




---


## 📊 Overview

This project provides high-level business intelligence insights into overall sales revenue, growth trends over time, top-performing product categories, and regional sales distribution.

### Key Visuals Included:
* **Total Sales by Category**: Bar chart showing total revenue breakdown (Bikes, Components, Clothing, Accessories).
* **Sum of Sales Amount by Year**: Line chart illustrating revenue trajectory across key years ($12M in 2017 to peak $43M in 2019).
* **Sum of Sales Amount by State-Province**: Geographical map mapping revenue clusters across North America, Europe, and Australia.

---

## 🗃️ Data Model & Schema

The report utilizes a star schema data model consisting of the following tables:

| Table Name | Type | Description |
| :--- | :--- | :--- |
| `FactSales` | **Fact** | Contains sales transactions, quantities, and monetary values. |
| `DimCustomers` | **Dimension** | Demographic and attribute details for customers. |
| `DimDate` | **Dimension** | Master date table for time-intelligence capabilities. |
| `DimProducts` | **Dimension** | Details regarding products, sub-categories, and main categories. |

---

## 🚀 Key Insights & Highlights

* **Top Revenue Generator**: **Bikes** dominate total revenue by a substantial margin ($95M), followed by **Components** ($12M), **Clothing** ($2M), and **Accessories** ($1M).
* **Peak Revenue Year**: Sales peaked significantly in **2019** at **$43M**, rising steadily from $12M in 2017 and $31M in 2018.
* **Geographic Distribution**: Key sales hubs are heavily concentrated in North America, Western Europe, and coastal Australia.

---

## 🛠️ Requirements & Installation

To view or edit this project locally:

1. Download and install **[Power BI Desktop](https://powerbi.microsoft.com/desktop/)**.
2. Clone this repository:
   ```bash
   git clone [https://github.com/your-username/sales-dashboard-powerbi.git](https://github.com/your-username/sales-dashboard-powerbi.git)
