# ⚡ SuperStore Sales Dashboard & Forecasting — Power BI + Python

> **Business Problem:** A retail chain needs to understand where sales come from, which categories are losing money, and what the next 20 days of revenue look like.

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)

---

## Management decision brief

| Business decision | Evidence / proposed follow-up |
|---|---|
| Investigate margin leakage | Tables are loss-making in the analysed dataset; compare product costs, prices and discount levels before changing assortment. |
| Improve discount decisions | Discounts above 20% correlate with weaker margins; test a pricing rule rather than treating the threshold as causal. |
| Plan stock and staffing | Use the 20-day ETS forecast and its 95% interval as planning inputs; compare predictions with actual sales when available. |
| Evaluate performance | Track sales, profit, margin by category/region and forecast error. |

**Limitations:** Historical sample data and forecast intervals are not proof of future sales or a realized business uplift. Review the dashboard screenshots and open the PBIX in Power BI Desktop.


## ⚡ At a Glance

| | |
|:--|:--|
| **🙋 My role** | Solo build: Python EDA, Power BI dashboard with DAX measures, 20-day forecast and written findings |
| **📈 Result** | Found a **loss-making sub-category (Tables)** and a **20% discount threshold** associated with weaker profit margins · **20-day sales forecast** |
| **🛠️ Stack** | Power BI · DAX · Python · Pandas · Time-series forecasting |
| **🔗 Live / Source** | Dashboard `.pbix` and screenshots in this repo |

## 🔍 Key Findings

- **West region consistently leads in profit** — South region shows worst margins despite average sales volume, suggesting a pricing or discount problem specific to that region
- **Tables sub-category is losing money** — despite appearing in sales reports, Tables show negative profit margins; the business is selling them at a loss
- **Discounts above 20% are associated with weaker margin** — strong negative correlation between discount level and profit beyond this threshold
- **Strong Q4 seasonality** — sales spike every Q4; pre-stocking and campaigns should be planned in Q3

---

## 🎯 Project Overview

Interactive Power BI dashboard + Python EDA notebook on the SuperStore retail dataset. Full picture from high-level KPIs to product-level profitability, plus a 20-day forward-looking sales forecast.

---

## 📊 Dashboard Features

| Section | What It Shows |
|---------|--------------|
| KPI Cards | Total Sales, Total Profit, Total Quantity |
| Category Breakdown | Sales & profit by Category and Sub-Category |
| Regional Performance | Sales across 4 US regions |
| Monthly Trend | Seasonality patterns |
| 20-Day Forecast | ETS forecasting with 95% confidence interval |

---

## 🔮 Forecasting Details

| Parameter | Value |
|-----------|-------|
| Forecast Horizon | 20 days |
| Method | Exponential Smoothing (ETS) |
| Confidence Interval | 95% |
| Tool | Power BI Analytics Pane |

---

## 📸 Dashboard Screenshots

### Sales Overview
![Dashboard](screenshots/dashboard_overview.png)

### 20-Day Sales Forecast
![Forecast](screenshots/sales_forecast_20_days.png)

---

## 🚀 How to Use

**Power BI Dashboard:**
1. Download `Sales Forecasting.pbix`
2. Open in **Power BI Desktop** (free)
3. All data embedded — no external connection needed

**Python EDA Notebook:**
```bash
pip install -r requirements.txt
jupyter notebook notebooks/superstore_eda.ipynb
```

---

## 📂 Project Structure

```
SuperStore-PowerBI-Sales-Forecast/
├── Sales Forecasting.pbix           # Power BI report
├── SuperStore_Sales_Dataset.csv     # Source dataset
├── notebooks/
│   └── superstore_eda.ipynb         # Python EDA notebook
├── screenshots/
│   ├── dashboard_overview.png
│   └── sales_forecast_20_days.png
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 🛠 Tools Used

- **Power BI Desktop** — Dashboard & forecasting
- **DAX** — Custom measures for KPIs
- **Python** — Pandas, Matplotlib, Seaborn for EDA
- **Jupyter Notebook** — Analysis environment

---

## 🙋 My Contribution

Individual project. What I did:

- Cleaned and explored the SuperStore data in Python (`notebooks/superstore_eda.ipynb`) to find profit leaks by region, category and discount level
- Designed the Power BI dashboard (KPI cards, category and regional views) and wrote the DAX measures
- Built the 20-day sales forecast and documented the business findings

## 🧰 Skills Demonstrated

Power BI | DAX | Python | Pandas | EDA | Time-series forecasting | Data storytelling

## 👤 Author

**Gaurav Nikam** — Data Analyst | MCA Graduate (2026)
[LinkedIn](https://www.linkedin.com/in/gaurav-nikam-ds) · [GitHub](https://github.com/gaurav-nikam-ds) · [Portfolio](https://gauravnikam.vercel.app)
