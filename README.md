# 🍬 Nassau Candy — Business Performance Dashboard

An end-to-end data analysis project covering data cleaning, exploratory data analysis (EDA), business insight generation, and an interactive **Power BI dashboard** for a fictional confectionery distributor, Nassau Candy.

The project moves through the full analytics pipeline: raw transactional data → cleaning & validation in Python → EDA & business analysis → a polished, multi-page Power BI dashboard for stakeholder reporting.

---

## 📊 Dashboard Preview

### Overview
![Overview page](images/overview.png)

### Products
![Products page](images/products.png)

### Geography
![Geography page](images/geography.png)

### Insights
![Insights page](images/insights.png)

---

## 🧭 Project Workflow

```
Raw Data (CSV)
      │
      ▼
Data Cleaning & Validation  (Python / Pandas)
      │
      ▼
Exploratory Data Analysis   (Seaborn / Matplotlib)
      │
      ▼
Business Analysis & Insights (Pareto, quantile screening, division/product breakdowns)
      │
      ▼
Power BI Dashboard  (DAX measures, drill-through, cross-filtering)
```

---

## 🗂️ Dataset

| Attribute | Detail |
|---|---|
| Records | 10,194 transaction rows |
| Time period | Jan 2024 – Dec 2025 |
| Geography | United States & Canada |
| Products | 15 unique products across 3 divisions (Chocolate, Sugar, Other) |
| Key fields | Sales, Cost, Gross Profit, Units, Gross Margin %, Division, Region, Ship Mode |

**Files in this repo:**
- `Nassau_Candy_Distributor.csv` — raw source data
- `cleaned_nassau_candy.csv` — cleaned dataset used in Power BI
- `data_understanding1.ipynb` — Python notebook covering data cleaning, EDA, and business analysis
- `Nassau_Candy_Project_Documentation.docx` — full written project report

---

## 🧹 Data Cleaning

Performed in Python (Pandas) before any analysis:

- Converted `Order Date` and `Ship Date` to proper datetime format
- Verified no negative/zero anomalies in `Sales`
- Derived `Calculated Profit` and cross-checked it against the given `Gross Profit` field for consistency
- Engineered additional fields: `Gross Margin %`, `Profit Per Unit`, `Sales Per Unit`, `Cost Per Unit`

### ⚠️ Known Data Issue — Shipping Days excluded

A `Shipping Days` field (Ship Date − Order Date) was engineered during cleaning but returned **unrealistic values of roughly 900–1,600+ days per order** (2.5–4.5 years to ship a candy order). This points to a data quality issue in the source `Ship Date` values rather than genuine shipping delays.

**Decision:** `Shipping Days` was deliberately excluded from every KPI, chart, and filter in the final Power BI dashboard rather than presenting a misleading operational metric. This is a conscious data-quality call, documented here for transparency.

---

## 🔍 Exploratory Data Analysis

EDA was performed in Python (Seaborn / Matplotlib) and covered:

- Distribution analysis of Sales, Gross Profit, Cost, and Units (histograms + KDE)
- Top products by Sales, Gross Profit, and Average Margin
- Sales vs. Profit relationship (labelled scatter plot)
- Correlation matrix across core numeric fields
- Division-level breakdown (Sales, Profit, Margin %)
- **Pareto (80/20) analysis** on product profitability

Full charts and commentary are available in [`data_understanding1.ipynb`](./data_understanding1.ipynb) and in the [project documentation](./Nassau_Candy_Project_Documentation.docx).

---

## 💡 Key Business Insights

1. **Profit is highly concentrated** — the top 5 Wonka Bar products drive nearly 95% of total company profit, confirming the Pareto principle.
2. **High margin ≠ high profit contribution** — Everlasting Gobstopper has the highest gross margin (~80%) but low sales volume limits its overall profit impact.
3. **No high-sales / low-margin risk products** — a quantile-based screen found no products combining high sales with poor margins, suggesting a healthy pricing/cost structure.
4. **Chocolate division dominates** — it leads in both revenue and gross profit; the Other division shows comparatively weaker profitability; Sugar has limited scale.

---

## 📈 Power BI Dashboard

The dashboard is organized into four pages:

| Page | Focus |
|---|---|
| **Overview** | Company-wide KPIs (profit, sales, cost, units, orders), monthly sales trend, product profit/cost comparison |
| **Products** | Product-level ranking by margin, profit, and cost; highest/lowest margin products |
| **Geography** | Performance by Region, Division, and City/Country |
| **Insights** | Pareto (cumulative profit %) analysis, top product identification, gross margin distribution |

**Built with:**
- Power BI Desktop
- Custom DAX measures (Total Sales, Total Profit, Gross Margin %, Cumulative %, Profit Per Unit, etc.)
- Cross-filtering, drill-through, and tile-style slicers for interactivity

---

## 🛠️ Tools & Techniques

| Category | Tools |
|---|---|
| Data Cleaning | Python, Pandas |
| EDA | Seaborn, Matplotlib |
| Business Analysis | Grouped aggregation, Pareto analysis, quantile-based risk screening |
| Dashboard | Power BI Desktop, DAX |

---

## 📄 Full Documentation

For the complete write-up — methodology, all EDA charts with commentary, business recommendations, and dashboard walkthrough — see:
📘 [`Nassau_Candy_Project_Documentation.docx`](./Nassau_Candy_Project_Documentation.docx)

---

## 🚀 How to Explore This Project

1. Clone the repo
2. Open `data_understanding1.ipynb` in Jupyter to walk through the cleaning and EDA process
3. Open the Power BI `.pbix` file in Power BI Desktop to interact with the live dashboard
4. Refer to the documentation file for the full narrative and insights

---

## 👤 Author

**Devansh**
B.Tech student | Aspiring Data/Business Analyst

*If you found this project useful or interesting, feel free to ⭐ the repo!*
