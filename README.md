
# Customer cohorts, RFM segments and lifetime value for an online retailer

About 24% of this shop's identifiable customers bring in roughly 68% of the revenue that can be linked to a customer. This project looks at who those customers are, how many new customers come back, and what the next year might be worth.

## The question

Which customers matter most to an online shop, how long do new customers keep coming back, and where would a marketing budget do the most good?

## The data

I used the Online Retail II dataset from the UCI Machine Learning Repository: about 1.07 million order lines from a UK online gift shop, from December 2009 to December 2011. Please see the dataset page for its license and terms. The data is not in this repo, so you need to download it yourself (see "Run it yourself" below).

Many of the shop's customers are probably wholesale buyers rather than ordinary shoppers. That matters for some of the results.

## What I did

**Cleaning (notebook 01).** I removed 34,335 exact duplicate rows, kept cancelled invoices in a separate returns table, and removed rows that are not real products (postage, fees, manual adjustments, gift vouchers, test items, and stock adjustments with negative quantities or zero prices). About 23% of the raw rows have no Customer ID, so they are left out of the customer-level work. After cleaning I had 5,852 customers with an ID and about £19.6 million of product sales. Roughly 13% of that revenue has no Customer ID.

**Cohort retention (notebook 02).** I grouped customers by the month of their first purchase and, with SQL in DuckDB, counted how many of each group bought again in the following months.

**RFM segments (notebook 03).** For every customer I looked at how recently they bought, how often, and how much they spent, then sorted them into six groups.

**Lifetime value (notebook 04).** I used two models from the lifetimes library: BG/NBD, which predicts how often a customer will buy, and Gamma-Gamma, which predicts how much they spend each time. I tested both on a period the models had never seen.

**Dashboard data (notebook 05).** This notebook exports the small tables I used for the Power BI dashboard.

## What I found

![Cohort retention heatmap](reports/cohort_retention_heatmap.png)

Of the customers who first bought in December 2009, 35% bought again a month later. For the next five cohorts the figure was between about 16% and 24%. The December 2009 number is probably too high, because that group includes customers who were already buying before the data starts.

![Share of customers vs share of revenue](reports/rfm_segment_shares.png)

Revenue depends heavily on a few customers. The Champions group is 23.8% of customers and brings in 68.5% of the revenue from customers with an ID. The Lost group is the biggest (27.9% of customers) but adds only 4% of revenue. The At Risk group (711 customers) used to buy about five or six times and spent around £2,150 each, but their last order was about a year ago.

![Model vs baseline](reports/clv_holdout_check.png)

To test the purchase model, I trained it only on orders up to 9 June 2011 and asked it to predict the next 183 days. It predicted 7,664 purchases and the real number was 7,781. A simple baseline that assumes each customer keeps buying at their past rate predicted 8,067. For single customers the model was only slightly better than the baseline (average error 1.05 purchases against 1.08), but it was clearly better when customers were grouped by past behaviour.

I tested the spending model the same way. It predicted £436 per purchase day against a real £431, and the baseline predicted £409. For single customers the baseline was slightly better, with a typical error of £84 against £89.

![Predicted 12-month CLV by segment](reports/clv_by_segment.png)

The 12-month value estimate is about £7.2 million for the 4,179 customers who bought again at least once. Champions make up roughly 70% of it. The At Risk group looks very different once the model looks ahead: about £435 per customer over the next year, because they have been quiet for so long.

## What I would try

These are ideas to test, not results. The data cannot say whether a discount would bring anyone back.

- Look after the Champions, since they carry most of the revenue.
- Test a small win-back message with At Risk customers before spending on a big campaign.
- Encourage a second purchase from New or Promising customers.
- Spend little on the Lost group.

## Limits

- Two years of data is short for predicting a full year ahead.
- Revenue is gross sales; returns are not subtracted.
- A few very large accounts push up spending averages, so I capped spend at the 99th percentile (about £2,174 per purchase day  in the final model) before fitting the spending model.
- Only customers who bought at least twice get a lifetime value (4,179 of 5,852), so segment averages are not like-for-like.
- The segment rules are simple choices I made. Other thresholds would change the group sizes.
- The spending model assumes that how often someone buys says nothing about how much they spend. In this data that holds only roughly.

## Run it yourself

1. Download Online Retail II from the UCI repository and save the Excel file as `data/raw/online_retail_II.xlsx`.
2. Create an environment and install the packages (I used Python 3.14):

```
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

3. Run the notebooks in order, from 01 to 05, with "Run All" in each. Every notebook saves files in `data/processed` that the next ones read.

## Repo layout

```
notebooks/        01 cleaning, 02 cohort retention (SQL), 03 RFM, 04 lifetime value, 05 dashboard export
reports/          charts used above
data/             raw and processed data (not in the repo)
requirements.txt
```

Tools: Python (pandas, lifetimes, matplotlib, seaborn), SQL (DuckDB), Power BI.