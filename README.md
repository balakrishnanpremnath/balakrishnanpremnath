![Balakrishnan Premnath • Data Science](assets/header.svg)

**Data Science undergraduate at SLTC Research University, Sri Lanka** · BSc (Hons) · 2024–2028

I’m Balakrishnan Premnath. I build tools to help retailers decide what to reorder, and I lead a student team forecasting air pollution one hour ahead.

**Open to internships in data analytics, Power BI, data science and machine learning.**

[Email me](mailto:balakrishnanpremnath1902@gmail.com) · [LinkedIn](https://www.linkedin.com/in/balakrishnan-premnath) · [Public repositories](https://github.com/balakrishnanpremnath?tab=repositories)

## What I’m building

### RetailMind AI · Solo project in development

**What should a shop buy when it can’t afford every item on its reorder list?**

At Jayanthi Distributors, I worked in storekeeping and accounting support. I maintained stock records, handled invoices, reconciled payments and prepared Excel reports. That experience shapes how I approach inventory software.

I’m building a purchasing tool that considers cost, supplier lead times and a fixed budget. I’ve implemented order cost checks and a reproducible way to split daily sales into transactions using Python, pandas, PyArrow, Parquet and pytest.

<details>
<summary>Two checks I run before trusting the numbers</summary>

- An order exactly at the budget limit should pass. One rupee over should fail.
- If the daily record says 20 units sold, the individual transactions must add up to 20.

</details>

### AirGuard AI · Machine learning team lead · In development

**How much PM2.5 will be in the air an hour from now?**

Our team is studying hourly readings from 12 Beijing monitoring stations. I coordinate the team and lead the LSTM experiments. We plan to compare them with Ridge regression and XGBoost.

I’ve explored how pollution and missing readings vary by hour using Python, pandas and Jupyter. For a forecast made at 10 am, the target is the measured 11 am value. If that reading is missing, we leave the example out of scoring.

### ClimateGuard AI · Group proposal

I helped scope a study comparing rainfall trends with historical flood patterns. Our plan covers approximately **1.89 million hourly weather records**. We propose batch processing with checks for missing, duplicate and inconsistent observations. The technology stack is still open.

## Selected public work

### [Retail Sales & Inventory Intelligence Platform](https://github.com/balakrishnanpremnath/retail-intelligence-platform) · [v1.0.0](https://github.com/balakrishnanpremnath/retail-intelligence-platform/releases/tag/v1.0.0)

I built a PostgreSQL warehouse and dashboards to explore which products might run short in 7 or 14 days. The simulation covers **19,329 transactions across 4 stores, 30 products and 500 customers**. All replenishment scenarios use synthetic data.

<details>
<summary>Explore the warehouse, customer segments and forecasts</summary>

- I built the dimensional model, Python ETL and SQL views behind Streamlit and Power BI dashboards for sales, profit, stock and customers.
- I used pandas and scikit-learn for analysis, including RFM scoring and K-Means clustering into three customer segments.
- I compared a seven-day rolling average, Poisson regression and Random Forest for demand forecasting.
- I added automated tests, Docker and [GitHub Actions CI](https://github.com/balakrishnanpremnath/retail-intelligence-platform/actions/workflows/ci.yml).

</details>

### [Spam Message Detector](https://github.com/balakrishnanpremnath/spam-message-detector) · Working app

I built a Python and Streamlit app for single SMS messages and CSV batches. I compared scikit-learn classifiers using TF-IDF features. A saved Linear SVM run scored **0.957 spam F1 on 1,034 test messages**. The repository covers evaluation limits, automated tests and CI.

### [Sales Analytics Dashboard](https://github.com/balakrishnanpremnath/sales-analytics-powerbi) · Three-page Power BI report

I used Power Query, DAX, KPIs and interactive slicers to compare sales and profitability by product, customer and region. The practice dataset represents **LKR 115.80 million in sales** with a **23.39% profit margin**.

<details>
<summary>Two more projects — passenger history and a forecasting baseline</summary>

#### [Airline Data Warehouse](https://github.com/balakrishnanpremnath/airline-data-warehouse) · Academic group project

I implemented incremental ETL in Python and SQLite, from source and staging tables to dimensions and facts. I used SCD Type 2 to preserve passenger history and documented SQL validation queries.

#### [AAPL Stock Forecasting](https://github.com/balakrishnanpremnath/aapl-stock-forecasting) · Preliminary experiment

I compared naive, Prophet and LSTM forecasts of Apple closing prices using Python, pandas and TensorFlow. I evaluated MAE and RMSE and documented the limitations. The naive forecast had the lowest preliminary MAE (**8.07**). That result is why I want to see a baseline before choosing a more complex model.

</details>

## Tools I use

![Python](assets/python.svg) ![SQL](assets/sql.svg) ![Power BI](assets/bi.svg)

| Area | Practical experience |
| --- | --- |
| Programming | Python, SQL, Java |
| Data analysis | pandas, NumPy, Excel, Jupyter |
| Machine learning and AI | scikit-learn, TensorFlow, Prophet, NLP, time series |
| Visualization and BI | Power BI, DAX, Power Query, Matplotlib, Plotly, Streamlit |
| Databases | PostgreSQL, SQLite, dimensional modeling, ETL |
| Big data and cloud | Parquet and PyArrow for data processing. Learning Hadoop and AWS through coursework. |
| Development | Git, GitHub Actions, Docker, pytest, VS Code |

## Where I’m headed

I’m working toward a career in data science and ML engineering. My current priorities are time-based model evaluation, advanced analytics and data engineering. I want to build software that makes it easy to trace a recommendation back to the records behind it.

Alongside leading AirGuard AI, I serve as **Vice President of the SLTC Cultural Society**, where I help organize campus events and coordinate fundraising.

<details>
<summary>Public GitHub activity and achievements</summary>

<!-- snapshot:start -->
[Browse my repositories](https://github.com/balakrishnanpremnath?tab=repositories)
<!-- snapshot:end -->

[Contribution calendar](https://github.com/balakrishnanpremnath#year-list-container) · [Pull Shark achievement](https://github.com/balakrishnanpremnath?achievement=pull-shark&tab=achievements)

</details>

Interested in working together on forecasting, retail analytics or BI? [Send me an email](mailto:balakrishnanpremnath1902@gmail.com).

![Check the data. Test the baseline. Explain the decision.](assets/footer.svg)
