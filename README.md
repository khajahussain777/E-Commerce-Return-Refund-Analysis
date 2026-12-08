# 📊 E-Commerce Return & Refund Analysis

**Power BI Dashboard | Excel | DAX**

An interactive Power BI project focused on analyzing e-commerce orders, product returns, refund amounts, and return reasons. This project explores return trends and product-level performance to understand where returns are happening and what factors may be associated with them.

---

## 📌 Project Overview

I developed this dashboard using an e-commerce dataset for 2025. The report provides an overview of order performance, return rates, refund amounts, and product return patterns.

The main purpose of this analysis is to identify frequently returned products, understand common return reasons, compare sales channels, and explore the relationship between discounts and product returns.

## 🎯 Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Orders | 3,100 |
| Returned Orders | 745 |
| Return Rate | 24.03% |
| Refund Amount | 3.82M |
| Returned Units | 1,113 |
| Average Return Days | 14.88 |

## 📈 Dashboard Preview

### 1. Executive Summary

Provides an overall view of return and refund performance.

**Key visuals:**
- Total Orders, Returned Orders, Return Rate and Refund Amount
- Monthly Refund Amount Trend
- Returned Units by Sales Channel
- Returned Units and Total Orders by Category
- Return Reason Pareto Analysis

![Executive Summary](Screenshots/Executive_Summary.png)

### 2. Product Diagnostics

Focuses on product-level return performance and possible return patterns.

**Key visuals:**
- Top Return Category and Top Return Reason
- Average Return Days
- Average Discount vs Return Rate
- Return Reason Analysis by Product Subcategory
- Product-level Return Analysis

![Product Diagnostics](Screenshots/Product_Diagnostics.png)

## 🔍 Key Findings

Based on the dashboard analysis:

- **Fashion** is the top return category.
- **Product Not As Expected** is the most common return reason.
- The overall return rate is **24.03%**.
- A total of **1,113 units** were returned.
- The average return time is **14.88 days**.
- The return reason Pareto analysis highlights the reasons contributing most to returned units.

## 🛠️ Tools & Technologies

| Tool | Usage |
|---|---|
| Microsoft Excel | Dataset |
| Power BI | Dashboard development and visualization |
| DAX | Measures, KPIs and calculations |

## 🧮 DAX & Analysis

Created DAX measures for:

- Total Orders and Returned Orders
- Return Rate and Returned Units
- Refund Amount
- Month-over-Month Growth
- Cumulative Return Percentage
- Return Reason Ranking
- Top Return Category and Top Return Reason
- Average Discount
- Product Return Rate Conditional Formatting

For the complete formulas and explanations, see **[DAX Measures](DAX_Measures.md)**.

## 📂 Project Files

| File | Description |
|---|---|
| `return_refund_analysis.pbix` | Power BI dashboard |
| Excel dataset | Source data |
| `DAX_Measures.md` | DAX calculations |
| `Return_Refund_Analysis_Presentation.pptx` | Project presentation |

## 💡 What I Learned

Working on this project helped me improve my understanding of DAX, data modeling, KPI development, time-intelligence calculations, and interactive dashboard design.

It also gave me practical experience in analyzing business problems and presenting findings through data visualization.

---

**Thanks for checking out my project!**
