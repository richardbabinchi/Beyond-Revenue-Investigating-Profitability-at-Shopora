# Beyond Revenue: Investigating Profitability at Shopora
Shopora was generating sales, but its margins were under pressure. I used Power BI to examine two years of orders, discounts, returns and customer data. The analysis revealed falling revenue, loss-making products and delivery gaps, informing recommendations on pricing, product costs and operations.

## Project at a Glance

| Metric | Finding |
|---|---|
| Analysis period | 2024–2025 |
| Net revenue change in 2025 | -9.45% |
| Estimated contribution margin | 13.43% |
| On-time delivery rate | 60.47% |
| Largest loss-making subcategory | Laptops |

**Business focus:** Understanding why revenue and profitability declined, identifying loss-making products, and recommending areas for operational improvement.

### Quick Navigation

- [Executive Dashboard](#executive-dashboard)
- [Key Findings](#key-findings)
- [Data Cleaning and Modelling](#data-cleaning-and-analytical-approach)
- [DAX Calculations](#selected-dax-measures)
- [Business Recommendations](#business-recommendations)
- [Download Project Files](#project-files)

---


## Executive Dashboard
![Shopora Executive Dashboard](Shopora_Portfolio_Executive_Dashboard_Fixed%20%282%29.png)


## Business Problem

Shopora was generating substantial sales, but profitability was declining. The business needed to understand which products were reducing earnings, whether discounts and returns were affecting margins, and where delivery performance needed improvement.

My objective was to investigate these issues using transaction and customer data from 2024 to 2025, then recommend practical areas for management to review.

## Key Findings

### 1. Revenue declined by 9.45%
Net revenue fell in 2025 compared with 2024, while estimated contribution declined more sharply. This raised concerns about the business's ability to maintain profitability.

### 2. Laptops were a major source of losses
The Laptops subcategory recorded an estimated negative contribution of 39.7K, making product pricing, costs and returns priorities for investigation.
![Loss-making subcategories](shopora-loss-making-subcategories.png)


### 3. Delivery performance needed attention
Only 60.47% of assessed deliveries arrived on time. This identified an opportunity to investigate regional delivery delays and improve service reliability.
![Delivery performance and subsequent purchasing](shopora-delivery-and-repeat-purchase.png)


### 4. Premium customers contributed the most
Premium customers generated the highest estimated contribution per purchasing customer, at 105.16, compared with 23.63 for New and 16.66 for Returning customers.
![Customer segment performance](shopora-customer-segment-performance.png)


## Tools Used

- Power BI: Data modelling and interactive dashboards
- Power Query: Data cleaning and transformation
- DAX: Financial and operational KPI calculations
- Excel: Source dataset and data validation

> **Methodology note:** Contribution figures are estimates based on the available cost and return data. The source transaction currency was not confirmed; Power BI uses GBP formatting for display.


## Data Cleaning and Analytical Approach

I started by reviewing the raw Shopora dataset to identify issues that could affect the accuracy of the analysis.

### 1. Data Cleaning | Power Query
- Checked and removed confirmed duplicate records.
- Standardised inconsistent customer segments and regional labels.
- Cleaned payment method variations, including PayPal, Card and Bank Transfer.
- Checked missing values and corrected data types.
- Flagged invalid delivery dates and incomplete return information.
- Investigated conflicting customer records before finalising the data.

### 2. Data Modelling | Power BI
- Built relationships between Customers, Orders, Order_Items and Products.
- Created a Calendar table for monthly and yearly comparisons.
- Checked table relationships to ensure calculations responded correctly to report filters.
  
### Shopora Data Model

I structured the data around five reporting tables: Customers, Orders, Order_Items, Products and Calendar.

This logical model illustrates how customer and product information connects to transactions, supporting revenue, profitability, delivery and customer behaviour analysis.

![Shopora Logical Data Model](shopora-logical-data-model.svg)

*Simplified relationship diagram. Actual relationship cardinality and filter direction should be verified in Power BI Desktop.*


### 3. DAX and KPI Development
Created measures to analyse:
- Net Revenue and Estimated Contribution
- Discounts, Refunds and Product Costs
- Contribution Margin
- On-Time Delivery Rate
- 30-Day Subsequent Purchase Rate
- Customer Segment and Product Performance.
  
### DAX Measures and Calculation Logic

**Net Revenue**

```dax
Net Revenue =
    [Sales After Discount] - [Refund Amount]
```

I used this measure to analyse revenue after accounting for discounts and refunds, rather than relying solely on gross sales.

**Estimated Profit**

```dax
Estimated Profit =
    [Net Revenue] -
    [COGS] -
    [Allocated Shipping Cost]
```

I developed this measure to estimate the contribution remaining after product costs and allocated shipping expenses.

This calculation supported comparisons across product categories, customer segments and reporting periods.

**Calculation Validation**

The financial measures require checks to ensure that:

- Discounts and refunds are not deducted twice.
- COGS is calculated consistently across order items.
- Shipping costs are allocated without duplication.
- Product-level calculations reconcile with overall totals.
- The resulting contribution is not misrepresented as audited net profit.

**Important:** Estimated Profit is a contribution measure based on the costs included in the model. It should not be interpreted as full accounting net profit.


### Selected DAX Measures

The report uses DAX measures to calculate revenue, product costs, estimated contribution and shipping expenses.

#### 1. Net Revenue

```dax
Net Revenue =
    [Sales After Discount] - [Refund Amount]
```

This measure calculates sales revenue remaining after discounts and refunds, supporting comparisons across reporting periods, products and customer segments.

#### 2. Cost of Goods Sold (COGS)

```dax
COGS =
CALCULATE(
    SUMX(
        FILTER(
            Order_Items,
            Order_Items[Returned] = "No"
        ),
        Order_Items[Quantity] *
        RELATED(Products[Unit_Cost])
    ),
    Orders[Order_Status] = "Delivered"
)
```

I used SUMX to calculate item-level costs, RELATED to retrieve product unit costs, and CALCULATE to restrict the measure to delivered orders. Returned items are excluded from this cost calculation.

#### 3. Estimated Profit

```dax
Estimated Profit =
    [Net Revenue] -
    [COGS] -
    [Allocated Shipping Cost]
```

This measure estimates the contribution remaining after product costs and allocated shipping expenses.

#### 4. Shipping Cost Allocation

I developed an allocation measure that distributes each delivered order's shipping cost across its order items, using their proportion of discounted sales.

The calculation uses SUMX, FILTER, ALL, RELATED, variables and DIVIDE. For orders with zero discounted sales, it falls back to an equal allocation across order lines.

This approach enables shipping costs to be included in product-level profitability analysis without assigning the full order shipping charge to every item.

**Calculation scope:** Estimated Profit is a model-based contribution measure, not audited accounting net profit. The calculations reflect the available transaction data and the model's treatment of returns, delivery status and shipping.


### 4. Analysis and Visualisation
Developed interactive Power BI dashboards to investigate revenue trends, product profitability, returns, delivery performance and customer behaviour.

I validated financial calculations, investigated discrepancies in shipping cost allocation and documented assumptions that could affect the results.


## Business Recommendations

Based on my analysis, I identified five areas Shopora should prioritise:

**1. Review loss-making products**

The Laptops subcategory recorded an estimated loss of 39.7K. I recommend investigating SKU-1009's selling price, supplier costs, discounts and returns before deciding whether to reprice or discontinue it.

**2. Reassess discounting**

Revenue declined by 9.45% in 2025, while estimated contribution fell more sharply. Shopora should compare discounted and non-discounted sales to understand whether promotions generate sufficient additional value.

**3. Improve delivery reliability**

Only 60.47% of assessed deliveries arrived on time. Management should investigate delays by region and review courier performance to identify opportunities for improvement.

**4. Focus on profitable customer retention**

Premium customers generated the highest estimated contribution per purchasing customer. Shopora should investigate which purchasing behaviours distinguish this segment and whether similar customers can be retained profitably.

**5. Strengthen returns reporting**

Missing return statuses limit the reliability of refund and profitability analysis. Shopora should reconcile order records with refund transactions and warehouse returns to improve reporting accuracy.



## Project Files

Explore the completed analysis:

- [Power BI Dashboard (.pbix)](capstone%20pro.pbix)
- [Power BI Report (.pdf)](capstone%20pro.pdf)
- [Business Analysis Presentation (.pptx)](Shopora_Capstone_Project.pptx)

## Project Conclusion

This project helped me investigate why strong sales do not always translate into healthy margins.

Using Power BI, I traced declining profitability to areas requiring closer attention, including product costs, discounting and returns. I also examined customer segments and delivery performance to understand where Shopora could improve its operations.

One of the most important parts of the project was validating the calculations. I identified a shipping-cost allocation issue that distorted category profitability and corrected it before finalising the analysis.

The project strengthened my practical experience in data cleaning, relational modelling, DAX and business reporting. It also reinforced the importance of checking assumptions before making recommendations.

## Tools and Technologies

**Power BI | Power Query | DAX | Excel | Data Modelling | Data Visualisation**
