# E-Commerce Return & Refund Analysis

A two-page Power BI dashboard that looks at where an online store loses money to returns, and why.

I built this as a learning project to practise the full Power BI workflow on one dataset: cleaning in Power Query, building a star schema, writing DAX, and turning the result into something a business person could act on.

---

## The problem

Imagine you run an online store. You know returns are happening, but you can't quickly answer the questions that matter:

- Which categories and products are driving returns?
- What are customers actually giving as the reason?
- Does it depend on the sales channel?
- Are heavy discounts attracting purchases that end up coming back?

The goal of this dashboard is to go from "returns happened" to "this is what's causing them, and this is what to look at first."

## The dataset

A raw 2025 e-commerce orders file (practice dataset, not real company data).

| | |
|---|---|
| Period | 1 Jan 2025 – 31 Dec 2025 |
| Raw rows | 4,286 order lines |
| Unique orders | 3,100 |
| Products | 104 |
| Customers | 850 |
| Grain | One row = one product line inside an order |

The file was intentionally messy and had no calculated columns. Refund amount, return days, return rate and so on all had to be built myself.

## What I did

**1. Cleaned the data in Power Query**
- Return flags came in 8 different spellings (`Y`, `yes`, `Returned`, `no`, `Not Returned`...). I standardised them to a single Yes/No.
- Sales channel and payment method had mixed casing (`WEBSITE`, `website`, `Website`) and some inconsistent labels (`COD` vs `Cash on Delivery`).
- Return reasons had the same issue. For example, `Not As Expected` and `Product Not as Expected` are the same thing, so I merged them.
- Fixed data types and trimmed whitespace.

**2. Built a star schema**

One fact table, six dimensions:

`Fact_Orders` connected to `Dim_Date`, `Dim_Products`, `Dim_customers`, `Dim_Channel`, `Dim_Payment_Method` and `Dim_ReturnReason`.

**3. Wrote the DAX measures**

Total Orders, Returned Orders, Return Rate %, Refund Amount, Returned Units, month-over-month change for each KPI, Pareto ranking and cumulative %, Top Return Category / Reason, and a conditional colour measure for the product table. All formulas are in [`dax/DAX_Measures.md`](dax/DAX_Measures.md).

A few I spent the most time on:
- **Refund Amount**: `Return_Quantity × Unit_Price × (1 − Discount) × (1 − Refund Deduction)`, using `SUMX` since it has to be calculated row by row.
- **Pareto cumulative %**: `RANKX` + `ALLSELECTED` so the cumulative line still behaves when slicers are applied.
- **MoM arrows**: `DATEADD` for the previous month, then `UNICHAR` to show ▲ / ▼ under each KPI card.

**4. Designed two report pages**

### Page 1: Executive Summary
Headline KPIs with MoM change, a refund trend over the year, returned units by sales channel, returned units vs total orders by category, and a Return Reason Pareto chart.

<img width="1920" height="1080" alt="Executive_Summary" src="https://github.com/user-attachments/assets/ae3ba46f-4798-44f1-8571-47453b1f2770" />


### Page 2: Product Diagnostics
Top return category and reason, average return days, a subcategory × return reason heatmap, a discount vs return rate scatter plot, and a product-level table sorted by return rate.

<img width="1920" height="1080" alt="Product_Diagnostics" src="https://github.com/user-attachments/assets/a1408b67-7d4d-45bd-8e2f-7deb214adf0e" />


---

## What the data shows

| KPI | Value |
|---|---|
| Total orders | 3,100 |
| Returned orders | 745 |
| Return rate | 24.03% |
| Refund amount | ₹3.82M |
| Returned units | 1,113 |
| Avg days from delivery to return | 14.88 |

Some things that stood out:

- **Roughly 1 in 4 orders came back.** That's high enough that it's worth looking at the causes, not just the total.
- **Return reasons are concentrated.** The top 3 reasons (Product Not As Expected, Wrong Size, Damaged Product) account for about 56% of returned units, and the top 4 reach about 69%.
- **Fashion has the most returned units** (392), and it shows up as the top return category on the diagnostics page.
- **"Wrong Size" clusters in specific subcategories.** The heatmap shows it is strongest in Footwear and Men's Clothing.
- **Discount vs return rate:** the scatter plot is fairly spread out, so I wouldn't claim a strong link between deeper discounts and higher return rates from this data alone.
- **Small-sample warning:** some products at the top of the return-rate table have only 30–45 orders, so those rates can swing a lot. Worth treating as "check this" rather than a firm conclusion.

## Suggestions that follow from this

These are things I would flag to a business team based on the dashboard, not guaranteed fixes:

- **Product Not As Expected**: better product photos and descriptions.
- **Wrong Size**: clearer size guides for footwear and clothing.
- **Damaged Product**: look at packaging and marketplace handling.
- **Quality Issue**: track returns by vendor.
- Start with causes that have both high returned units *and* high refund amount.

## Tools used

- Power BI Desktop
- Power Query (data cleaning)
- DAX (measures)
- Excel (source data)

## Repo contents
```
├── README.md
├── return_refund_analysis.pbix
├── data/
│   └── Ecommerce_Returns_Refunds_Raw_Dataset_2025.xlsx
├── dax/
│   └── DAX_Measures.md
├── presentation/
│   └── Return_Refund_Analysis_Presentation.pptx
└── screenshots/
    ├── executive-summary.png
    └── product-diagnostics.png
```


