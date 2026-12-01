# Olist E-Commerce Analysis

This project uses the Olist dataset to analyze delivery performance and customer review scores. Marketplace sales analysis is planned.

**Project status**

| Area | Status |
| --- | --- |
| Delivery performance | Complete |
| Low ratings by product category | Complete |
| Delivery timing and customer reviews | Complete |
| Marketplace sales | Planned. Analyze monthly item sales and sales by product category. |

## Delivery Performance Analysis (Power BI)

- **Delivery Overview:** Of 96,470 eligible delivered orders (orders with populated delivery and estimated delivery dates), 6,534 (6.77%) arrived late. March 2018 had the highest late rate among months with at least 100 eligible orders, at 18.96%.
- **Delivery Exploration:** Late orders rose from 926 in February to 1,328 in March 2018. Minas Gerais and São Paulo accounted for 196 of the 402 net additional late orders (48.8%).
- **Minas Gerais Deep Dive:** Minas Gerais was selected because it contributed the largest increase in late orders: 109, or 27.1% of the overall net increase. Furthermore, orders with the same 21- or 22-day delivery estimate were late more often in March than in February. The carrier-to-delivery P90 rose by about 7 days for the 21-day delivery estimate group and 10 days for the 22-day group. This points to transit after carrier handoff as a recommended stage to investigate.

*Note: Carrier-to-delivery P90 is the time within which approximately 90% of orders with valid carrier and delivery timestamps reached the customer after carrier handoff.*

[Download the Power BI report](./Olist%20E-Commerce%20Analysis.pbix)

### Delivery Exploration

![Late orders by state, February to March 2018](screenshots/delivery-exploration.png)

| State | February late orders | March late orders | Increase | Share of overall net increase |
| --- | ---: | ---: | ---: | ---: |
| Minas Gerais (MG) | 66 | 175 | 109 | 27.1% |
| São Paulo (SP) | 193 | 280 | 87 | 21.6% |
| **MG and SP combined** | **259** | **455** | **196** | **48.8%** |

Each percentage above was calculated by dividing the state’s increase in late orders by the overall net increase of 402 across all states.

### Minas Gerais Deep Dive

![Minas Gerais late orders analysis](screenshots/minas-gerais-deep-dive.png)

Across eligible MG orders, median carrier-to-delivery time was similar in February and March (10.82 versus 10.97 days), while carrier-to-delivery P90 increased from 20.91 to 24.98 days. The median estimated delivery window shortened from 26 to 22 days.

Comparing orders within the same estimated delivery windows:

| Estimated window | February eligible orders | March eligible orders | February late rate | March late rate | February carrier-to-delivery P90 | March carrier-to-delivery P90 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 21 days | 48 | 91 | 12.50% | 32.97% | 20.31 days | 27.25 days |
| 22 days | 55 | 126 | 7.27% | 26.19% | 16.90 days | 26.91 days |

Both groups had higher late rates and longer carrier-to-delivery P90 in March.

## Recommendation

Investigate what changed in Minas Gerais deliveries between February and March 2018, focusing on the time from carrier handoff to customer delivery. Prioritize orders with 21- and 22-day delivery estimates, where both late rates and carrier-to-delivery P90 increased.

## Excel Validation

Of the **96,470 delivered orders with a recorded actual delivery date and an estimated delivery date**, **6,534 (6.77%)** arrived after their estimated date. The remaining **89,936 (93.23%)** arrived on or before it.

| Delivery timing | Orders | Share of eligible orders |
| --- | ---: | ---: |
| Before the estimated date | 88,644 | 91.89% |
| On the estimated date | 1,292 | 1.34% |
| After the estimated date | 6,534 | 6.77% |
| **Total eligible** | **96,470** | **100.00%** |

[Download the original analysis workbook](https://raw.githubusercontent.com/iriskillah/olist-ecommerce-analysis/main/analysis/Orders%20dataset%20with%20analysis.xlsx). Start with the **Findings** and **Analysis** tabs, then see **Assumptions** and **Data Quality Notes** for the decisions behind the numbers.

## How I measured delivery timeliness

1. Checked the grain of the orders table. It contains 99,441 rows with unique, populated order IDs.
2. Limited the comparison to orders marked delivered with both actual and estimated delivery dates. Eight of 96,478 delivered orders lacked an actual delivery date and were excluded from the rate.
3. Subtracted the estimated calendar date from the actual calendar date. Delivery on the estimated date counts as on time. Estimated timestamps were recorded at midnight, so I used calendar dates as a project assumption.
4. Kept delivery eligibility separate from duration eligibility. A missing carrier date does not exclude an otherwise eligible order from the late rate, but it does exclude that order from carrier-to-delivery duration calculations.
5. Investigated the largest variances and retained the flagged records. Across the eligible orders, 52 (0.05%) arrived more than 90 days before or after the estimate.

## Low Ratings by Product Category

**Which product categories had the highest share of low-rated orders?** Of the 95,671 eligible reviewed orders, 13,254 (13.85%) received only 1- or 2-star reviews. I ranked the 51 of 73 categories with at least 100 eligible reviewed orders. Without that minimum, a category with one low-rated order out of two would have ranked first at 50%.

| Highest-ranked categories | Eligible reviewed orders | Low-rated orders | Low-rating rate |
| --- | ---: | ---: | ---: |
| Men’s clothing | 110 | 28 | 25.45% |
| Office furniture | 1,246 | 278 | 22.31% |
| Audio | 341 | 73 | 21.41% |

Men’s clothing ranked first by rate. Office furniture had nearly ten times as many low-rated orders, making its customer comments a good starting point for investigating recurring issues.

**How I counted orders.** Each order counted once and qualified only if every item belonged to the same known category. I classified an order as low-rated when all its review scores were 1 or 2, and non-low when all were 3–5. I excluded orders with scores in both groups. The overall rate includes all 73 categories. The 100-order minimum applies only to the ranking.

![Customer ratings by product category in Power BI, with overall metrics and ranked category rates](screenshots/customer-ratings-by-category.png)

## Delivery Timing and Customer Reviews

**Were late deliveries more likely to receive low ratings?** Among orders with eligible reviews, **62.41%** of late deliveries received only 1- or 2-star reviews, compared with **9.23%** of on-time deliveries. The difference was **53.18 percentage points**.

| Delivery timing | Eligible deliveries | Rated orders | Review coverage | Low-rated orders | Low-rating rate |
| --- | ---: | ---: | ---: | ---: | ---: |
| Late | 6,534 | 6,371 | 97.51% | 3,976 | 62.41% |
| On time | 89,936 | 89,367 | 99.37% | 8,248 | 9.23% |

![Power BI chart comparing low-rating rates for late deliveries (62.41%) and on-time deliveries (9.23%)](screenshots/delivery-timing-and-customer-reviews.png)

**Where to investigate.** Of the 12,224 low-rated orders, 8,248 arrived on time. Compare comments on low-rated orders from both groups to see how often customers mention delays and which other complaints recur.

**How I counted orders.** I matched reviews to the 96,470 eligible deliveries by `order_id`, including orders with items from multiple categories. An order counted as on time if it arrived on or before its estimated date. I counted each order once. An order qualified as rated when its review scores were all 1–2 or all 3–5. Orders with no review or scores in both ranges stayed in the delivery total. Review coverage is rated orders divided by eligible deliveries. The low-rating rate is low-rated orders divided by rated orders within each timing group.

## Data source

The Delivery Analysis uses the orders and customers tables. The delivery timing and reviews comparison uses orders and order reviews. The category ratings analysis uses order reviews, order items, and products from [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). The source dataset is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
