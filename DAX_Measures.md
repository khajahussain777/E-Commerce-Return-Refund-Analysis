# DAX Measures & Calculations

These are the DAX formulas supplied by the project author. Measure names and formulas are retained as provided.

## 1. KPI Measures

### Total Orders
```dax
Total Orders =
DISTINCTCOUNT(Fact_Orders[Order_ID])
```
Counts distinct order IDs.

### Returned Orders
```dax
Returned Orders =
CALCULATE(
    [Total Orders],
    Fact_Orders[Return_Flag] = "Yes"
)
```
Counts distinct orders in the current filter context where the return flag is `Yes`.

### Refund Amount
```dax
Refund Amount =
CALCULATE(
    SUMX(
        Fact_Orders,
        Fact_Orders[Return_Quantity]
            * Fact_Orders[Unit_Price]
            * (1 - Fact_Orders[Discount_Pct])
            * (1 - Fact_Orders[Refund_Deduction_Pct])
    ),
    Fact_Orders[Return_Flag] = "yes"
)
```
Calculates the returned quantity multiplied by unit price, after discount and refund deduction, for rows filtered by the return flag.

**Validation note:** This formula uses `"yes"` in lowercase, while `Returned Orders` uses `"Yes"`. Confirm the source values and ensure the filter matches the data.

### Return Rate %
```dax
Return Rate % =
DIVIDE(
    [Returned Orders],
    [Total Orders],
    0
)
```
Divides returned orders by total orders, returning zero when the denominator is zero.

### Returned Units
```dax
Returned Units =
SUM(Fact_Orders[Return_Quantity])
```
Sums returned quantities.

## 2. Return-Reason Pareto Measures

### Returned Reason Rank
```dax
Returned Reason Rank =
RANKX(
    ALLSELECTED(Dim_ReturnReason[Return_Reason]),
    [Returned Units],
    ,
    DESC,
    Dense
)
```
Ranks return reasons by returned units in descending order, using dense ranking.

### Cumulative return units
```dax
Cumulative return units =
VAR Currentrank =
    [Returned Reason Rank]
RETURN
SUMX(
    FILTER(
        ALLSELECTED(Dim_ReturnReason[Return_Reason]),
        [Returned Reason Rank] <= Currentrank
    ),
    [Returned Units]
)
```
Adds returned units cumulatively through the current return-reason rank.

### Cumulative Return %
```dax
Cumulative Return % =
DIVIDE(
    [Cumulative return units],
    CALCULATE(
        [Returned Units],
        ALLSELECTED(Dim_ReturnReason[Return_Reason])
    ),
    0
)
```
Calculates cumulative returned units as a share of returned units across the selected return reasons.

## 3. Month-over-Month Measure

### Total Orders MOM%
```dax
Total Orders MOM% =
VAR Prev_Month =
    CALCULATE(
        [Total Orders],
        DATEADD(
            Dim_Date[Date],
            -1,
            MONTH
        )
    )
RETURN
DIVIDE(
    [Total Orders] - Prev_Month,
    Prev_Month,
    0
)
```
Calculates the percentage change in total orders compared with the previous month.

### Total orders mom var
```dax
Total orders mom var =
VAR mom = [Total Orders MOM%]
RETURN
SWITCH(
    TRUE(),
    mom > 0,
        UNICHAR(9650) & " " & FORMAT(mom, "0.00%"),
    mom < 0,
        UNICHAR(9660) & " " & FORMAT(mom, "0.00%"),
    "-0.00%"
)
```
Displays an up or down triangle with the formatted month-over-month percentage.

The author indicated that analogous month-over-month measures exist for Returned Orders, Return Rate, and Refund Amount, but their exact formulas were not supplied here.

## 4. Product Diagnostics Measures

### Avg Return Day
```dax
Avg Return Day =
AVERAGE(Fact_Orders[Return Days])
```
Calculates the average value of return days in the current filter context.

### Top Return Category
```dax
Top Return Category =
VAR TopCategorytable =
    TOPN(
        1,
        VALUES(Dim_Products[Category]),
        [Returned Units],
        DESC
    )
RETURN
CONCATENATEX(
    TopCategorytable,
    Dim_Products[Category],
    ","
)
```
Returns the category with the highest returned-unit measure in the current context.

### Top return reason
```dax
Top return reason =
VAR Topreturnreason =
    TOPN(
        1,
        VALUES(Dim_ReturnReason[Return_Reason]),
        [Returned Units],
        DESC,
        Dim_ReturnReason[Return_Reason],
        ASC
    )
RETURN
CONCATENATEX(
    Topreturnreason,
    Dim_ReturnReason[Return_Reason],
    ","
)
```
Returns the highest-return reason, with an alphabetical secondary sort.

### Average_Discount
```dax
Average_Discount =
DIVIDE(
    SUMX(
        Fact_Orders,
        Fact_Orders[Discount_Pct] * Fact_Orders[Quantity]
    ),
    SUM(Fact_Orders[Quantity]),
    0
)
```
Calculates a quantity-weighted average discount.

### Product Return colour
```dax
Product Return colour =
VAR productreturnrate =
    [Return rate %]
VAR Overallreturnrate =
    CALCULATE(
        [Return rate %],
        REMOVEFILTERS(Dim_Products[Product_Name])
    )
RETURN
    SWITCH(
        TRUE(),
        ISBLANK(productreturnrate), "#A597E1",
        productreturnrate > Overallreturnrate * 1.20, "#593BE0",
        productreturnrate > Overallreturnrate, "#2900DE",
        "#2100B3"
    )
```
Returns a hexadecimal color based on the product return rate relative to the overall return rate after removing the product-name filter.

## DAX Concepts Demonstrated

- Aggregation and distinct counting: `SUM`, `DISTINCTCOUNT`
- Filter context: `CALCULATE`, `ALLSELECTED`, `REMOVEFILTERS`
- Iterator functions: `SUMX`
- Safe division: `DIVIDE`
- Ranking and top-N analysis: `RANKX`, `TOPN`
- Cumulative analysis: `FILTER`, `SUMX`
- Time intelligence: `DATEADD`
- Variables and conditional logic: `VAR`, `SWITCH`, `TRUE`
- Text and formatting: `CONCATENATEX`, `FORMAT`, `UNICHAR`
