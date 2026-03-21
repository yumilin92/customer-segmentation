# 🛍️ Customer Segmentation — RFM Analysis & K-Means Clustering

A complete customer segmentation pipeline using real transactional data 
from a UK-based online retailer. Combines RFM scoring with K-Means 
clustering to identify actionable customer segments.

---

## 📓 Notebooks

| Notebook | Description | Status |
|----------|-------------|--------|
| [01 — Customer Segmentation](01_customer_segmentation.ipynb) | RFM analysis + K-Means clustering | ✅ Complete |
| [02 — CLV Prediction](02_clv_prediction.ipynb) | XGBoost model to predict future customer value | ✅ Complete |

---

## 📊 Key Results

| Segment | Customers | Avg Recency | Avg Orders | Avg Revenue |
|---------|-----------|-------------|------------|-------------|
| **Champions** | 1,248 | 18.6 days | 10.0 | £5,461 |
| Loyal | 1,023 | 55.4 days | 3.1 | £1,178 |
| At Risk | 1,182 | 102.5 days | 1.6 | £581 |
| Hibernating | 703 | 207.7 days | 1.1 | £252 |
| Lost | 182 | 287.3 days | 1.0 | £144 |

**Champions (28.8% of customers) generate 76.5% of total revenue** — 
classic Pareto principle confirmed in real retail data.

---

## 🔍 Approach

### RFM Scoring
Each customer scored 1–5 on three dimensions:
- **Recency** — days since last purchase
- **Frequency** — number of unique orders
- **Monetary** — total spend

### K-Means Clustering
- Log transformation to reduce skew in Frequency and Monetary
- StandardScaler normalization
- Optimal K selected using Elbow Method + Silhouette Score (K=3)
- Compared with RFM segmentation to validate findings

---

## 💡 Key Insights

1. **Champions generate 76.5% of revenue** despite being only 28.8% of customers
2. **At Risk segment (1,182 customers)** is the most urgent priority — 
   last purchase over 3 months ago, significant reactivation potential
3. **K-Means and RFM agree** — both identify the same core structure: 
   small high-value group dominates revenue
4. **Wholesale buyers skew data** — max spend £280,206 suggests B2B 
   customers need separate segmentation strategy
5. **Data quality matters** — 25% of rows had no CustomerID 
   and were unusable for customer-level analysis

---

## 🎯 Marketing Recommendations

| Segment | Strategy | Action |
|---------|----------|--------|
| **Champions** | Reward & retain | VIP treatment, loyalty programs, brand ambassadors |
| **Loyal** | Upsell & cross-sell | Premium products, bundle offers, referral programs |
| **At Risk** | Reactivation | Win-back campaigns, personalized discounts |
| **Hibernating** | Light reactivation | Seasonal promotions, new product announcements |
| **Lost** | Minimal effort | One final win-back email, then deprioritize |

---

## 📁 Repository Structure

```
customer-segmentation-rfm/
│
├── data/
│   ├── rfm_segments.csv          # segmented customer data
│   └── clv_predictions.csv       # CLV predictions per customer
│
├── visuals/
│   ├── segment_overview.png      # customer count, revenue, scatter, pie
│   ├── elbow_method.png          # optimal K selection
│   ├── kmeans_vs_rfm.png         # comparison of both approaches
│   ├── clv_model.png             # predicted vs actual + feature importance
│   └── clv_by_segment.png        # CLV distribution by segment
│
├── 01_customer_segmentation.ipynb
├── 02_clv_prediction.ipynb
└── README.md
```

---

## 🛠️ Tech Stack

- **Python 3.12**
- **pandas / numpy** — data manipulation
- **matplotlib / seaborn** — visualization
- **scikit-learn** — K-Means clustering, StandardScaler, Silhouette Score
- **joblib** — model serialization

---

## 📦 Dataset

**Source:** [Kaggle — Customer Segmentation Dataset](https://www.kaggle.com/datasets/yasserh/customer-segmentation-dataset)  
**Original source:** UCI Machine Learning Repository  
**Size:** 541,909 transactions | 4,338 unique customers | 2010–2011  
**Geography:** UK-based retailer with international customers

---

## 🚀 Getting Started

```bash
git clone https://github.com/yumilin92/customer-segmentation-rfm.git
cd customer-segmentation-rfm

pip install pandas numpy matplotlib seaborn scikit-learn openpyxl

jupyter notebook
```

---

## 👤 Author

**Yulia Vovk**  
Economics background + Data Science  
📍 Tokyo, Japan  
🔗 [Kaggle](https://kaggle.com/yuliavovk) | [GitHub](https://github.com/yumilin92)
