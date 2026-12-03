# Global Sales Performance Analysis

Multi-channel sales data integration, cleaning, and exploratory analysis across 1,330 online and retail orders ($1.70B total revenue, $501.4M total profit) to evaluate product category profitability, regional revenue distribution, sales channel contribution, and delivery logistics efficiency.

🔗 Link: [Google Colab Notebook](https://colab.research.google.com/drive/1jX05MaStv29D-oLavC1ZSJ8aMkM6xGhY?usp=sharing)

---

### 🛠 Tech Stack & Methodology
* **Python (`pandas`, `numpy`):** Merged three relational CSV datasets (`events.csv`, `countries.csv`, `products.csv`), handled missing values and date formatting, engineered unit economics and shipping duration features (`Revenue`, `Total Profit`, `Unit Economics`, `Shipping_days`), and validated order integrity.
* **Data Visualization (`matplotlib`, `seaborn`, `plotly`):** Built dual-axis category profitability charts, choropleth global sales maps, regional profit breakdowns, channel contribution donuts, and OLS regression scatter plots for shipping time vs. profit.

---

### 📊 Key Findings
* **European dominance and high-margin categories drive profitability:** Europe accounts for the majority of revenue—led by Southern Europe ($195.9M) and Ukraine ($53.3M)—while "Cosmetics" ($92.7M), "Office Supplies" ($78.0M), and "Household" ($73.0M) generate the highest profit alongside a 29.5% overall profit margin, balanced evenly between Offline ($253.5M) and Online ($248.0M) channels, though shipping times show high variability (mean 24.8 days, max 50 days) with no correlation to order profit ($R^2 = 0.0036$).

---

### 💡 Business Recommendations
* **Standardize logistics SLAs and scale high-margin European models:** Audit and replicate Croatia's (18 days) and Northern Europe's (22 days) fulfillment workflows to eliminate 50-day delivery outliers, prioritize high-margin categories ("Clothes", "Cosmetics", "Household"), and test scaling the European operational model into underpenetrated Americas and Asian markets.

---

### 📁 Repository Structure
```text
global-sales-performance-analysis/
├── README.md                         # Project overview, methodology, findings & recommendations
└── global_sales_performance_.ipynb    # Multi-table merging, feature engineering & Plotly/Seaborn visualizations
