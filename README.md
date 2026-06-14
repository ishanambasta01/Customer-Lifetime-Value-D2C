# Customer Lifetime Value & Retention Analysis

A behavioral analysis of a UK-based online retailer's transaction history, built to estimate how much each customer is worth going forward, identify which customers are likely to stop buying, and translate those numbers into specific retention and revenue actions.

## Data Source

This project uses the **Online Retail II** dataset from the UCI Machine Learning Repository:
[https://archive.ics.uci.edu/dataset/502/online+retail+ii](https://archive.ics.uci.edu/dataset/502/online+retail+ii)

- 1,067,371 transaction-level rows across two financial years (December 2009 – December 2011)
- A UK-based online retailer selling mostly gift and homeware items
- Includes invoice numbers, product codes and descriptions, quantities, prices, customer IDs, country, and timestamps
- Returns are included as negative-quantity line items, which makes net revenue and net customer value calculable directly from the raw file

## Objective

The dataset on its own answers "what was sold." The goal of this project was to answer questions a retention or category team would actually ask:

- Which customers are worth the most going forward, not just historically?
- How much revenue is concentrated in a small group of customers?
- Which previously valuable customers look like they've stopped buying?
- How much of the customer base never returns after a first purchase?

## Approach

1. **Data cleaning** — removed transactions without a customer ID (guest checkouts, ~23% of rows, which can't be tied to a lifetime value), excluded non-product line items (postage, manual adjustments, bank charges), and removed zero-revenue lines.
2. **Exploratory analysis** — examined revenue concentration by country and product, monthly seasonality, return rates, and the overall shape of customer spend (a small number of very large accounts alongside a long tail of small ones).
3. **Feature engineering (RFM-T)** — converted raw transactions into four customer-level metrics: frequency (repeat purchases), recency (time since last purchase), tenure (time since first purchase), and average order value.
4. **Predictive modeling** — fit a BG/NBD model to estimate the probability a customer is still active and how many future purchases to expect, and a Gamma-Gamma model to estimate spend per transaction. Combined, these produce a predicted 12-month value per customer.
5. **Model validation** — held out the final ~6 months of data, trained on the rest, and checked predicted vs. actual purchase counts for that period before trusting the full-data model.
6. **Segmentation** — grouped customers into Champions, Loyal, At Risk, Churned, and One-Time Buyers based on predicted value and activity probability.
7. **Churn risk identification** — flagged customers with high historical spend but a low probability of still being active, as a prioritized win-back list.

## Key Findings

| Metric | Value |
|---|---|
| Net revenue (2 years, after returns) | £16.7M |
| Return rate (by value) | 4.1% |
| Usable customers | 5,894 |
| Predicted 12-month value (existing customers) | £7.7M |
| Customers never making a second purchase | 25.8% |
| Model error on holdout transactions | ~1.2 transactions/customer |

**Revenue concentration.** The top 10% of customers by predicted value ("Champions") account for roughly 64% of forecasted 12-month revenue. The next 40% ("Loyal") add another 34%. The remaining half of the base contributes under 3% combined.

**Geographic concentration.** Just under 92% of transaction volume comes from the UK, with Germany, France, and EIRE making up most of the remainder.

**Seasonality.** Revenue peaks in November each year and drops sharply in December, consistent with a gift-led product range.

**At-risk high-value customers.** 264 customers with substantial purchase histories (combined historical value of roughly £745K) now have a less than 50% probability of being active, based on how long it's been since their last order relative to their usual buying pattern.

**First-purchase drop-off.** A quarter of all customers never return after their first order — the largest single gap between acquisition and retention in the dataset.

## Segmentation Summary

| Segment | % of Customers | % of Predicted 12-Month Revenue |
|---|---|---|
| Champion | 10.0% | 63.7% |
| Loyal | 39.9% | 33.8% |
| At Risk | 18.3% | 2.3% |
| Churned | 6.1% | 0.3% |
| One-Time Buyer | 25.8% | 0.0% |

## Business Recommendations

- **Protect the top decile.** Champions drive nearly two-thirds of forecasted revenue from a tenth of the customer base — service levels, account management, and loyalty offers for this group have a disproportionate effect on overall revenue.
- **Prioritize win-back for the at-risk high-value group.** The 264 flagged customers represent a known, quantifiable revenue pool rather than a cold list — outreach can be ranked directly by historical spend and inactivity probability.
- **Address the first-purchase-to-second-purchase gap.** With a quarter of customers never returning, even a modest improvement in post-purchase follow-up or second-order incentives would move a meaningful number of customers into the repeat-buyer pool, where average predicted value is substantially higher.
- **Plan around seasonality.** The consistent November peak and December drop-off suggest inventory, staffing, and campaign timing should be built around this cycle rather than treated as noise.

## Methodology Notes & Limitations

- Predictions are based on **existing customers only** — no allowance is made for new customer acquisition.
- The BG/NBD model's individual-level predictions carry meaningful error (validated MAE ~1.2 transactions); the model is more reliable for ranking and segmenting customers than for committing to a specific number for any one account.
- The Gamma-Gamma model assumes purchase frequency and average order value are roughly independent. In this dataset they show a mild positive correlation (0.19), which is a known limitation worth factoring into how precisely the £ figures should be read.
- One-time buyers (frequency = 0) have no repeat-purchase signal and are assigned a predicted value floor of £0 rather than a model-derived estimate.

## Tech Stack

- Python (pandas, numpy)
- `lifetimes` (BG/NBD and Gamma-Gamma models)
- matplotlib, seaborn for visualization

## Repository Structure

```
.
├── customer_lifetime_value_analysis.ipynb   # Full analysis notebook
├── README.md
└── data/
    └── online_retail_II.xlsx                # Source data (UCI repository)
```

## How to Run

1. Download `online_retail_II.xlsx` from the UCI link above and place it in `data/`.
2. Open `customer_lifetime_value_analysis.ipynb` in Jupyter or Google Colab.
3. Run all cells in order — each section is documented with the question it's answering before the corresponding code.
