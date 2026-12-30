<div align="center">

# Hi 👋, I'm Balakrishnan Premnath

### Data Science Undergraduate | Data Analytics | Machine Learning | Business Intelligence

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3500&pause=1100&color=38BDF8&center=true&vCenter=true&width=720&lines=Building+tools+for+smarter+retail+purchasing;Forecasting+air+quality+one+hour+ahead;Python+%7C+SQL+%7C+Power+BI+%7C+Machine+Learning;Open+to+internship+opportunities" alt="Retail analytics, air quality forecasting and machine learning" />

<br />

<a href="https://www.linkedin.com/in/balakrishnan-premnath"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:balakrishnanpremnath1902@gmail.com"><img src="https://img.shields.io/badge/Email-Contact_Me-334155?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://github.com/balakrishnanpremnath?tab=repositories"><img src="https://img.shields.io/badge/GitHub-My_Projects-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub projects" /></a>

</div>

---

## 👨‍💻 About Me

I'm a **Data Science undergraduate at SLTC Research University, Sri Lanka**. Working with stock records and invoices made me curious about how a shop decides what to reorder when money is tight. That question led me to build **RetailMind AI**.

I use **Python, SQL and Power BI** to prepare data, test models and build dashboards. I also lead **AirGuard AI**, a student project exploring next-hour air quality forecasts.

- 🎓 **Education:** BSc (Hons) in Data Science · SLTC · 2024–2028
- 🔍 **Interests:** Machine learning, AI, big data, business intelligence and software development
- 🌱 **Currently learning:** Forecasting, model evaluation, advanced analytics, data engineering, Hadoop and AWS
- 💼 **Open to internships:** Data Analytics, Power BI, Data Science and Machine Learning
- 📍 **Based in:** Sri Lanka

---

## 🚀 Featured Projects

### 🛒 RetailMind AI · Solo project in development

**What should a shop buy when it can’t afford every item on its reorder list?**

I’m building a purchasing tool that considers cost, supplier lead times and a fixed budget. I’ve implemented order cost checks and a reproducible way to split daily sales into transactions using Python, pandas, PyArrow, Parquet and pytest.

<details>
<summary>Two checks I run before trusting the numbers</summary>

- An order exactly at the budget limit should pass. One rupee over should fail.
- If the daily record says 20 units sold, the individual transactions must add up to 20.

</details>

### 🌫️ AirGuard AI · Machine learning team lead · In development

**How much PM2.5 will be in the air an hour from now?**

Our team is studying hourly readings from 12 Beijing monitoring stations. I coordinate the team and lead the LSTM experiments. We plan to compare them with Ridge regression and XGBoost.

I’ve explored how pollution and missing readings vary by hour using Python, pandas and Jupyter. For a forecast made at 10 am, the target is the measured 11 am value. If that reading is missing, we leave the example out of scoring.

### 🌧️ ClimateGuard AI · Group proposal

I helped scope a study comparing rainfall trends with historical flood patterns. Our plan covers approximately **1.89 million hourly weather records**. We propose batch processing with checks for missing, duplicate and inconsistent observations. The technology stack is still open.

### 🏪 [Retail Sales & Inventory Intelligence Platform](https://github.com/balakrishnanpremnath/retail-intelligence-platform) · [v1.0.0](https://github.com/balakrishnanpremnath/retail-intelligence-platform/releases/tag/v1.0.0)

[![CI](https://github.com/balakrishnanpremnath/retail-intelligence-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/balakrishnanpremnath/retail-intelligence-platform/actions/workflows/ci.yml) ![Synthetic data](https://img.shields.io/badge/Dataset-Synthetic-64748B?style=flat-square)

I built a PostgreSQL warehouse and dashboards to explore which products might run short in 7 or 14 days. The simulation covers **19,329 transactions across 4 stores, 30 products and 500 customers**. All replenishment scenarios use synthetic data.

<details>
<summary>Explore the warehouse, customer segments and forecasts</summary>

- I built the dimensional model, Python ETL and SQL views behind Streamlit and Power BI dashboards for sales, profit, stock and customers.
- I used pandas and scikit-learn for analysis, including RFM scoring and K-Means clustering into three customer segments.
- I compared a seven-day rolling average, Poisson regression and Random Forest for demand forecasting.
- I added automated tests, Docker and [GitHub Actions CI](https://github.com/balakrishnanpremnath/retail-intelligence-platform/actions/workflows/ci.yml).

</details>

### 💬 [Spam Message Detector](https://github.com/balakrishnanpremnath/spam-message-detector) · Working app

I built a Python and Streamlit app for single SMS messages and CSV batches. I compared scikit-learn classifiers using TF-IDF features. A saved Linear SVM run scored **0.957 spam F1 on 1,034 test messages**. The repository covers evaluation limits, automated tests and CI.

### 📊 [Sales Analytics Dashboard](https://github.com/balakrishnanpremnath/sales-analytics-powerbi) · Three-page Power BI report

I used Power Query, DAX, KPIs and interactive slicers to compare sales and profitability by product, customer and region. The practice dataset represents **LKR 115.80 million in sales** with a **23.39% profit margin**.

### ✈️ [Airline Data Warehouse](https://github.com/balakrishnanpremnath/airline-data-warehouse) · Academic group project

I implemented incremental ETL in Python and SQLite, from source and staging tables to dimensions and facts. I used SCD Type 2 to preserve passenger history and documented SQL validation queries.

### 📈 [AAPL Stock Forecasting](https://github.com/balakrishnanpremnath/aapl-stock-forecasting) · Preliminary experiment

I compared naive, Prophet and LSTM forecasts of Apple closing prices using Python, pandas and TensorFlow. I evaluated MAE and RMSE and documented the limitations. The naive forecast had the lowest preliminary MAE (**8.07**). That result is why I want to see a baseline before choosing a more complex model.

---

## 🧰 Technical Skills

**Programming & Data Analysis**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square)

**Machine Learning & Business Intelligence**

![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square)
![DAX](https://img.shields.io/badge/DAX-374151?style=flat-square)
![Power Query](https://img.shields.io/badge/Power_Query-217346?style=flat-square)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)

**Databases & Tools**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

---

## 💼 Professional Experience

**Storekeeping & Accounting Support — Jayanthi Distributors**

I maintained inventory records, handled invoices, reconciled payments and prepared Excel reports. This experience guides how I design purchasing checks and sales dashboards.

---

## 🤝 Leadership Experience

- **Machine Learning Project Team Leader — AirGuard AI:** I coordinate our three-person team, organize the shared workflow and take responsibility for the LSTM experiments.
- **Vice President — SLTC Cultural Society:** I help organize campus events, coordinate volunteers and plan fundraising activities.

---

## 📊 GitHub Statistics

<p align="center">
  <a href="https://github.com/balakrishnanpremnath?tab=repositories"><img src="https://img.shields.io/github/stars/balakrishnanpremnath?style=for-the-badge&color=38BDF8&label=GitHub%20Stars" alt="GitHub stars" /></a>
  <a href="https://github.com/balakrishnanpremnath?tab=followers"><img src="https://img.shields.io/github/followers/balakrishnanpremnath?style=for-the-badge&color=7AA2F7" alt="GitHub followers" /></a>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=balakrishnanpremnath&theme=tokyonight&hide_border=true" width="75%" alt="GitHub contribution streak" />
</p>

[![Contribution activity graph](https://github-readme-activity-graph.vercel.app/graph?username=balakrishnanpremnath&bg_color=1a1b27&color=7aa2f7&line=38bdf8&point=ffffff&area=true&hide_border=true)](https://github.com/balakrishnanpremnath#year-list-container)

<p align="center"><a href="https://github.com/balakrishnanpremnath#year-list-container">Contribution calendar</a> · <a href="https://github.com/balakrishnanpremnath?achievement=pull-shark&tab=achievements">Pull Shark achievement</a></p>

---

<div align="center">

### 🤝 Let's Connect

I'm open to **internship opportunities** and collaborative projects in data analytics, business intelligence, data science and machine learning.

<a href="https://www.linkedin.com/in/balakrishnan-premnath"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:balakrishnanpremnath1902@gmail.com"><img src="https://img.shields.io/badge/Email-Contact_Me-334155?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

**Thanks for visiting! 👋**

</div>
