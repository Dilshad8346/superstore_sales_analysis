# 🛍️ Superstore Sales Analysis

An end-to-end exploratory data analysis of a US retail store's sales, covering **9,800 orders from 2015–2018**. The project cleans messy real-world data, uncovers what drives revenue, and turns each finding into a concrete business recommendation.

**Tools:** Python · pandas · matplotlib · seaborn · Jupyter

---

## 📌 Key Insights

1. **Sales grew ~50% over 4 years** ($480K → $722K) — but growth was uneven, with a 4% dip in 2016 before recovering.
2. **Q4 dominates:** September–December alone account for **42% of annual sales**, peaking in **November**. February is the slowest month.
3. **The Consumer segment is ~51% of all revenue** — larger than Corporate and Home Office combined.
4. **West + East regions drive 61% of sales.** The **South lags at just 17%** — the clearest growth opportunity.
5. **Technology leads categories**, while **Phones and Chairs** are the top sub-categories. **Fasteners** generate only ~$3K total (near-dead inventory).
6. **Revenue is broad-based** — the top 10 customers are only **7%** of total sales, so the business isn't dependent on a few big accounts.

---

## 📊 Sample Visualizations

**Monthly sales trend (2015–2018)**

![Monthly Trend](images/monthly_trend.png)

**Seasonality — sales by month (Q4 highlighted)**

![Seasonality](images/seasonality.png)

**Sales by category**

![Category](images/category.png)

*(Full set of 9 charts is inside the notebook.)*

---

## 🗂️ Dataset

- **Source:** Superstore Sales dataset (US retail)
- **Size:** 9,800 orders · 18 useful columns · 793 customers
- **Period:** January 2015 – December 2018

**Data cleaning performed:**
- Removed junk columns (`Mean`, `Median`, `Std Deviation`) — these were summary stats pasted into every row.
- Parsed `DD/MM/YYYY` dates correctly.
- **Flagged a data quality issue:** ~17% of ship dates fall *before* the order date (corrupt). Order Date was used for all time-based analysis; delivery-time analysis was excluded.

> ⚠️ **Scope note:** This dataset contains only *Sales* — no Profit, Quantity, or Discount. So this is a **revenue analysis**, not a profitability analysis.

---

## ▶️ How to Run

```bash
# 1. Clone the repo
git clone https://github.com/<your-username>/superstore-sales-analysis.git
cd superstore-sales-analysis

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook Superstore_Sales_Analysis.ipynb
```

Or open `Superstore_Sales_Analysis.ipynb` directly in **Google Colab** — no install needed.

---

## 📁 Project Structure

```
superstore-sales-analysis/
├── Superstore_Sales_Analysis.ipynb   # main analysis notebook
├── superstore_sales.csv              # dataset
├── images/                           # charts used in this README
├── requirements.txt
└── README.md
```

---

## 🚀 Future Work (v2)

- **Profitability & margin analysis** (with a Profit column) — find products that sell well but lose money.
- **Customer lifetime value & churn** — who comes back, who doesn't.
- **Discount impact** on both sales volume and margin.

---

## 👤 Author

**Dilshad Hussain** — aspiring Data Analyst (Python · SQL · Excel · Power BI)
