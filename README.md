# Customer Analytics & BI Platform | Power BI

An end-to-end Power BI solution that analyses **100K+ e-commerce orders** to answer one business question:
**who are our customers, why don't they come back, and what should we do about it?**

**Tools:** Power BI Desktop · Power Query · DAX · Data Modelling · Power BI Service

---

## Business problem

The Head of Marketing at an online marketplace wants to grow revenue from existing customers.
They need to know which customer segments to target, why customers do not return, and how delivery
performance affects reviews.

## Dataset

[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (Kaggle):
~100,000 real orders from 2016–2018 across customers, orders, order items, payments, reviews, products and sellers.

---

## Key insights

| # | Finding | Recommendation |
|---|---|---|
| 1 | **97% of customers never come back.** Only 3.1% of 96K customers placed a second order. | Send a second-purchase offer within 30 days of the first order. |
| 2 | **Late deliveries halve review scores.** On-time orders average 4.29 stars, late orders 2.27. Late rate spikes to ~20% in Nov 2017 and Feb–Mar 2018. | Add carrier capacity before peak season. |
| 3 | **36% of revenue (R$ 5.53M) sits with "At Risk" customers**: valuable customers who stopped buying. | Run a win-back campaign for this segment first. |
| 4 | **São Paulo drives 37% of revenue** with 8.3-day delivery and 4.17 stars; remote states like RR wait 29 days. | Test a regional warehouse in the North and Northeast. |
| 5 | **+5% repeat rate = R$ 745K extra revenue** (What-If simulation). | Track repeat rate monthly as a core KPI. |

---

## Report pages

| Page | What it shows |
|---|---|
| **Executive Overview** | 6 KPI cards, revenue trend (switchable metric), segments, top 10 categories and states |
| **Customer Segments** | RFM segmentation, revenue by segment, Recency vs Monetary scatter, top 20 customers, What-If simulator |
| **Delivery & Reviews** | Late vs on-time review scores, late-delivery trend, delivery days by state, review distribution |
| **Insights & Recommendations** | Five findings with the action for each |
| **Customer Detail** *(drill-through)* | Full RFM profile and order history for one customer |

### Screenshots

| Executive Overview | Customer Segments |
|---|---|
| ![](Customer_Analytics_Screenshots/Screenshot%202026-12-03%20132841.png) | ![](Customer_Analytics_Screenshots/Screenshot%202026-12-03%20132905.png) |

| Delivery & Reviews | Insights & Recommendations |
|---|---|
| ![](Customer_Analytics_Screenshots/Screenshot%202026-12-03%20132921.png) | ![](Customer_Analytics_Screenshots/Screenshot%202026-12-03%20133014.png) |

| Drill-through: Customer Detail | Report page tooltip |
|---|---|
| ![](Customer_Analytics_Screenshots/Screenshot%202026-12-03%20132937.png) | ![](Customer_Analytics_Screenshots/Screenshot%202026-12-03%20132956.png) |

---

## What I built

### 1. Data preparation (Power Query)
- Loaded and cleaned 8 source tables
- Merged `customer_unique_id` into Orders (the raw `customer_id` changes with every order, so it can't identify repeat customers)
- Built a one-row-per-customer **DimCustomer** table
- Added calculated columns: `order_purchase_date`, `Delivery Days`, `Is Late`, `Line Revenue`, review `Sentiment`
- Translated product categories from Portuguese to English and standardised text and data types

### 2. Data model
- **Star schema**: Orders, OrderItems, Payments and Reviews as facts; DimCustomer, Products, Sellers and a DAX **Date** table as dimensions
- 7 many-to-one relationships, single-direction filtering
- Marked Date table, sorted months correctly

### 3. DAX (25+ measures)
- **Core KPIs:** Total Revenue, Orders, Customers, Avg Order Value, Revenue per Customer
- **Customer:** New / Returning / Repeat Customers, Repeat Rate %, Retention %
- **Satisfaction:** Avg Review Score, % Positive / Negative Reviews, Avg Delivery Days, Late Delivery %
- **Time intelligence:** Revenue PY, YoY %, PM, MoM %, YTD
- **RFM segmentation:** Recency, Frequency, Monetary scores → Champions, High-Value New, Recent, Needs Attention, At Risk, Lost

```dax
Total Revenue =
CALCULATE ( SUM ( OrderItems[Line Revenue] ), Orders[order_status] = "Delivered" )

Repeat Customers =
COUNTROWS ( FILTER ( VALUES ( Orders[customer_unique_id] ), CALCULATE ( [Total Orders] ) > 1 ) )

Late Delivery % =
DIVIDE (
    CALCULATE ( [Total Orders], Orders[Is Late] = "Late" ),
    CALCULATE ( [Total Orders], Orders[Is Late] IN { "Late", "On Time" } )
)
```

### 4. Advanced features
| Feature | How it's used |
|---|---|
| **Drill-through** | Right-click any customer → full profile and order history |
| **Report page tooltip** | Hover a state → mini dashboard of revenue, orders, reviews, delivery days and segments |
| **Field parameter** | One slicer switches the trend chart between Revenue, Orders and Customers |
| **What-If parameter** | Slider simulates the revenue impact of a higher repeat rate |
| **Bookmarks + Reset button** | One click returns the report to its default view |
| **Page navigation** | Website-style menu on every page; landing page set |
| **Row-Level Security** | "SP Manager" role sees only São Paulo data |
| **Performance Analyzer** | Every visual profiled; all load in under 300 ms |

### 5. Publishing
Published to **Power BI Service** (My workspace).

---

## Files

```
├── Customer_Analytics.pbit 
├── README.md
└── Customer_Analytics_Screenshots/   (6 report screenshots)
```

## Author

**Praveena S** · Data Analyst · Chennai
[GitHub](https://github.com/Praveena2712)
