# Customer Segmentation: RFM, K-Means and CLV

Which customers of an online retailer are worth the most, which are drifting away, and how much will each spend next? This project segments 4,338 customers with RFM scores, checks the segments against K-Means clustering, and trains a model that predicts six-month customer value.

## Data

[Online Retail](https://www.kaggle.com/datasets/yasserh/customer-segmentation-dataset) (Kaggle mirror of the UCI Machine Learning Repository dataset). A UK-based online retailer with international customers, 541,909 invoice lines from 2010-12-01 to 2011-12-09.

After cleaning, 397,884 lines and 4,338 customers remain. The biggest loss is 135,080 lines (25%) with no `CustomerID`, which cannot be attributed to anyone. Cancellations (8,905 lines) and non-positive prices (40) are also removed.

## Approach

**Notebook 01, segmentation.** Recency, Frequency and Monetary per customer, scored 1 to 5 by quintile and summed into five segments (Champions, Loyal, At Risk, Hibernating, Lost). RFM is easy to explain to a marketing team, but its cut-offs are hand-picked, so I also ran K-Means on log-transformed, standardised R, F and M. The elbow and silhouette both point to K=3 (silhouette 0.416, with K=2 close at 0.406).

**Notebook 02, CLV.** Features from December 2010 to May 2011 predict spend from June to December 2011. XGBoost regressor on log spend, trained on the 1,927 customers who bought in both periods, with an 80/20 split.

## Results

**RFM segments**

| Segment | Customers | Avg recency | Avg orders | Avg spend |
|---|---|---|---|---|
| Champions | 1,248 | 18.6 days | 10.0 | £5,461 |
| Loyal | 1,023 | 55.4 days | 3.1 | £1,178 |
| At Risk | 1,182 | 102.5 days | 1.6 | £581 |
| Hibernating | 703 | 207.7 days | 1.1 | £252 |
| Lost | 182 | 287.3 days | 1.0 | £144 |

Champions are 28.8% of customers and 76.5% of revenue. At Risk is the largest group to win back: 1,182 customers whose last order was about 100 days ago on average.

![Segment overview](visuals/segment_overview.png)

**K-Means vs RFM.** The K-Means High Value cluster (1,325 customers, £5,488 average spend) closely matches Champions. Below that, K-Means has one Mid Value cluster where RFM separates Loyal from At Risk, and RFM's split is the one a campaign can use. I used RFM for the recommendations and K-Means as a check.

![K-Means vs RFM](visuals/kmeans_vs_rfm.png)

**CLV model (test set, 386 customers)**

| R² | MAE | RMSE |
|---|---|---|
| 0.485 | £1,091 | £3,055 |

Past spend is the dominant feature (about half of the importance). Errors are concentrated in a few large accounts: RMSE is nearly three times MAE, and the biggest target-period spend is £195,015.

![CLV model](visuals/clv_model.png)

**Suggested actions by segment** (not tested)

| Segment | Strategy | Action |
|---|---|---|
| Champions | Reward and retain | VIP treatment, loyalty programme, referrals |
| Loyal | Upsell and cross-sell | Premium products, bundles |
| At Risk | Reactivation | Win-back campaign, personalised discounts |
| Hibernating | Light reactivation | Seasonal promotions, new product announcements |
| Lost | Minimal effort | One final win-back email, then deprioritise |

## Limitations and next steps

- Wholesale buyers (up to £280,206 spend and 209 orders in a year) are mixed with retail customers. They inflate the Champions averages and dominate the CLV error. They should be split out and modelled separately.
- RFM cut-offs and equal weighting of R, F and M are judgement calls, not fitted.
- The CLV model only covers customers who came back in the second period, so it predicts spend given a return, not churn. A purchase-probability model (or BG/NBD with Gamma-Gamma) would complete it.
- The CLV-by-segment comparison uses RFM segments built on the full year, including the target period, so it leaks the target. Segments should be recomputed on the feature period only.
- No naive baseline (next six months = last six months) has been compared yet.

## How to run

Download `Online_Retail.xlsx` from Kaggle into `data/` (not committed). Run notebook 01 first; it writes `data/rfm_segments.csv`, which notebook 02 reads.

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost openpyxl jupyter
jupyter notebook
```

Python 3.12.

## Repository structure

```
01_customer_segmentation.ipynb   cleaning, RFM, K-Means, segment actions
02_clv_prediction.ipynb          six-month CLV model with XGBoost
visuals/                         charts saved by the notebooks
data/                            input and outputs, not committed
```

## Author

Yulia Vovk · Tokyo · [Kaggle](https://kaggle.com/yuliavovk) · [GitHub](https://github.com/yumilin92)
