# 🛒 E-Commerce Orders — Exploratory Data Analysis (EDA)

> **DecodeLabs Industrial Training Kit · Batch 2026 · Data Analytics — Project 2**
> Turning a table of 1,200 orders into insights on revenue, fulfilment risk, customer retention and time trends.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Pandas](https://img.shields.io/badge/pandas-2.x-150458)
![Seaborn](https://img.shields.io/badge/seaborn-0.13-4C72B0)
![Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626)
![License](https://img.shields.io/badge/License-MIT-green)

![E-Commerce Dashboard](images/ecommerce_dashboard.png)

---

## 📌 Table of Contents
1. [Problem Statement](#-problem-statement)
2. [Project Requirements Covered](#-project-requirements-covered)
3. [Dataset](#-dataset)
4. [Methodology](#-methodology)
5. [Key Findings](#-key-findings)
6. [Visual Evidence](#-visual-evidence)
7. [Recommendations](#-recommendations)
8. [Repository Structure](#-repository-structure)
9. [How to Run](#-how-to-run)
10. [Limitations](#-limitations)
11. [Tech Stack](#-tech-stack)

---

## 🎯 Problem Statement
Before building dashboards or predictive models, an analyst must interrogate the data. This project performs a full **Exploratory Data Analysis** on an e-commerce order dataset to answer:

- How is revenue distributed across products, channels, payment methods and time?
- Where is the business losing money (cancellations, returns, pending orders)?
- Are customers coming back?
- Are there outliers or data-quality problems that could distort decisions?

## ✅ Project Requirements Covered
Mapped to the DecodeLabs Project 2 brief:

| Requirement | Where it is done in the notebook |
|---|---|
| Calculate basic statistics (mean, median, count) | §1.5 Statistical Summary, §4 Univariate Analysis |
| Identify trends | §7 Time-Based Trend Analysis (monthly, quarterly, yearly, weekday) |
| Identify outliers | §8 Outlier Detection (IQR method + box plots) |
| Summarise key observations | 📌 *Observations* box after every chart, §10 Insights, §11 Dashboard |
| Correlation analysis (suggested in brief) | §9 Pearson & Spearman matrices |
| "So what?" business translation & executive summary | §10 Insights & Recommendations |

## 📂 Dataset
**File:** [`data/cleaned_dataset.xlsx`](data/cleaned_dataset.xlsx) (sheet `Cleaned_Data`) — **1,200 rows × 14 columns**, 1 Jan 2023 → 30 Jun 2025 (30 months).

| Column | Description |
|---|---|
| `OrderID` | Unique order identifier |
| `Date` | Order date |
| `CustomerID` | Customer identifier |
| `Product` | Chair, Desk, Laptop, Monitor, Phone, Printer, Tablet (used as the product category) |
| `Quantity` | Units purchased (1–5) |
| `UnitPrice` | Price per unit ($11.39 – $699.93) |
| `ShippingAddress` | Delivery address |
| `PaymentMethod` | How the customer paid |
| `OrderStatus` | Delivered, Shipped, Pending, Returned, Cancelled |
| `TrackingNumber` | Shipment tracking code |
| `ItemsInCart` | Items in cart at checkout (1–10) |
| `CouponCode` | Coupon applied (or `No Coupon`) |
| `ReferralSource` | Marketing channel that brought the customer |
| `TotalPrice` | `Quantity × UnitPrice` |

The file is an already-cleaned export; no missing values or duplicates were found.

## 🔬 Methodology
Following the **Input → Process → Output** framework from the training kit:

1. **Overview** – shape, dtypes, column dictionary, descriptive statistics.
2. **Validation & feature engineering** – business-rule checks (dates, quantity/price > 0, `TotalPrice = Quantity × UnitPrice`, quantity ≤ items in cart); new features: `Year`, `Quarter`, `Month`, `DayOfWeek`, `IsWeekend`, `IsRealised`, `NetRevenue`, `OrderSize` (quartile bands).
3. **Missing & duplicate checks** – missing-value map, duplicate rows / order IDs / tracking numbers, repeat-customer analysis.
4. **Univariate analysis** – histograms, boxplots and frequency counts.
5. **Bivariate / multivariate analysis** – quantity vs price vs order value, product × status, payment × status, coupon and referral impact.
6. **Categorical vs numerical** – order value by category, violin plots.
7. **Time trends** – monthly, quarterly, yearly, weekday and seasonality heatmap.
8. **Outliers** – IQR method (values beyond 1.5 × IQR from Q1/Q3). Outliers were verified as genuine (quantity × price), so none were removed.
9. **Correlation** – Pearson and Spearman.
10. **Insights, recommendations and a one-page dashboard.**

## 📊 Key Findings

### 💰 Revenue & Sales
- **$1,264,762** total revenue from **1,200 orders**; average order value **$1,053.97** (median $823.62 — right-skewed, skew 0.89).
- **Chair** ($195,620, 15.5%), **Printer** ($195,613) and **Laptop** together deliver **46.1%** of revenue; **Phone** is weakest ($151,722, 12.0%). Revenue is well spread across all 7 products.
- The **top 25% of orders ("Premium", > $1,578) generate 53.5% of revenue**; the smallest quarter contributes only 5.1%.
- Average order value climbs from **$352 (1 unit)** to **$1,751 (5 units)**.

### 🚚 Fulfilment Risk
- Only **19.2%** of orders are *Delivered*; **41.4%** are *Cancelled or Returned*, with **$519,674 (41.1%)** of revenue sitting in those orders.
- **19.8%** of orders (**$256,328**) are still *Pending*.
- Status mix is similar across products (Cancelled+Returned ranges 39.4% for Desk to 43.6% for Monitor), so the issue looks **systemic, not product-specific**.
- *Gift Card* payments have the highest Cancelled+Returned share (44.3%); *Online* the lowest (35.3%).

### 👥 Customers & Marketing
- **1,189 unique customers**, but only **11 (0.9%)** ordered more than once — retention is very low.
- Top 10 customers contribute just 2.8% of revenue, so revenue is **not dependent on a few buyers**.
- **Instagram** is the top channel ($275,285); **Referral** the smallest ($226,816).
- Coupons barely change basket value (**$35** gap between best and worst coupon).

### 📅 Time Trends
- Peak month: **June 2024** ($68,069); weakest: **April 2023** ($27,752). Average month: $42,159 (std $10,357).
- The latest six months average **19.1% less** revenue than the first six months.
- **Sunday** is the strongest weekday, **Wednesday** the weakest. Seasonality is a weak signal with only ~2.5 years of data.

### 🚨 Outliers & Correlation
- `TotalPrice` has **8 outliers (0.67%)**, upper IQR bound $3,330; largest order is **ORD200789** ($3,456.40, 5 × Tablet). 4 of the top 10 orders were Cancelled/Returned.
- `Quantity`, `UnitPrice` and `ItemsInCart` have **0 outliers**.
- `TotalPrice` correlates with `UnitPrice` (r = 0.72) and `Quantity` (r = 0.62) — expected by construction. `Quantity` and `UnitPrice` are independent (r = 0.01). Correlation ≠ causation.

## 🖼 Visual Evidence

| | |
|---|---|
| ![Monthly trend](images/11_monthly_trend.png) | ![Revenue by product](images/06_revenue_by_product.png) |
| **Monthly revenue & order volume** | **Revenue by product** |
| ![Status by product](images/07_status_by_product.png) | ![Correlation](images/15_correlation_matrices.png) |
| **Order status mix by product** | **Pearson & Spearman correlation** |
| ![Outliers](images/14_outlier_boxplots.png) | ![Seasonality](images/13_seasonality_weekday.png) |
| **Outlier box plots** | **Seasonality & weekday pattern** |

All 16 figures are in [`images/`](images/).

## 💡 Recommendations

| Priority | Area | Recommendation | Evidence |
|---|---|---|---|
| 🔴 High | Fulfilment | Investigate root causes of cancellations/returns and clear the Pending backlog | 41.4% Cancelled/Returned; 19.8% Pending |
| 🔴 High | Retention | Post-purchase email / loyalty campaigns to convert one-time buyers | Only 0.9% repeat customers |
| 🟠 Medium | Product mix | Promote and bundle Chair / Printer; review pricing or promotion for Phone | Revenue share 12.0% – 15.5% |
| 🟠 Medium | Marketing | Shift budget toward Instagram; test improvements on Referral | $226,816 – $275,285 per channel |
| 🟠 Medium | Basket size | Upsell / quantity discounts to raise units per order | AOV $352 (1 unit) → $1,751 (5 units) |
| 🟢 Low | Timing | Schedule campaigns around Sundays and strong months | Weekday and monthly patterns |

## 🗂 Repository Structure
```
ecommerce-eda-decodelabs/
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
├── data/
│   └── cleaned_dataset.xlsx        # Input dataset (sheet: Cleaned_Data)
├── notebooks/
│   └── EDA_Ecommerce_Dashboard.ipynb   # Full EDA, 11 sections, outputs included
└── images/                          # 16 exported charts used in this README
```

## ▶️ How to Run
```bash
# 1. Clone
git clone https://github.com/<your-username>/ecommerce-eda-decodelabs.git
cd ecommerce-eda-decodelabs

# 2. (Optional) virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch the notebook (run from the notebooks/ folder)
cd notebooks
jupyter lab EDA_Ecommerce_Dashboard.ipynb
```
The notebook reads `../data/cleaned_dataset.xlsx` and re-saves the dashboard to `../images/16_ecommerce_dashboard.png` when run.

## ⚠️ Limitations
- The dataset has **no cost, margin or customer-registration data**, so profit and customer lifetime value cannot be assessed.
- 2025 covers only 6 months, so yearly totals are not comparable; monthly averages are used instead.
- Seasonality conclusions are tentative with ~2.5 years of data.
- `Product` is used as the category because there is no separate category column.
- The *reasons* behind cancellations and returns cannot be determined from this data; that needs operational data.

## 🧰 Tech Stack
Python · pandas · NumPy · Matplotlib · Seaborn · openpyxl · Jupyter

## 🙌 Acknowledgements
Completed as **Project 2: Exploratory Data Analysis** of the DecodeLabs Industrial Training Kit (Batch 2026).

## 👤 Author
**sahil misal** · [LinkedIn]([https://www.linkedin.com/in/sahilmisal/]) · [GitHub]([https://github.com/sahilmisal091])
