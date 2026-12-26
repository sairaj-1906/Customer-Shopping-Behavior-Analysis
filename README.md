# Customer Shopping Behavior Analysis

An end-to-end retail data analytics project analyzing **3,900 customer purchases** to uncover spending patterns, product performance, discount usage, and subscription behavior. The project walks through the complete analytics workflow: **Python (EDA & cleaning) → SQL (MySQL, adaptable to PostgreSQL/SQL Server) → Power BI Dashboard → Written Report → Presentation (Gamma)**.

---

## 📌 Overview

Retail teams need to understand what drives customer spending, satisfaction, and repeat purchases. Using transactional customer data, this project answers key business questions such as:

- Which demographics and age groups generate the most revenue?
- Do subscribers and Express shipping users spend more per order?
- Which products earn the highest customer ratings and highest discount rates?
- How loyal is the customer base, and where are the biggest growth opportunities?

**Repository Highlights**
- Clean, reproducible data preparation notebook in Python
- 10 analytical SQL queries using aggregations, subqueries, `CASE WHEN`, CTEs, and window functions
- Interactive single-page Power BI dashboard with cross-filtering slicers
- Executive project report (PDF) and presentation deck (Gamma PPT)

---

## 📊 Dataset

- **File:** `CustomerShoppingBehavior.csv`
- **Size:** 3,900 rows × 18 columns (no duplicate rows)
- **Coverage:** 50 US states | Ages 18–70 | 25 products across 4 categories (`Clothing`, `Accessories`, `Footwear`, `Outerwear`)
- **Total Revenue:** `$233,081` (Average order value: `$59.76` | Average review rating: `3.75 / 5.0`)
- **Missing Values:** 37 blanks in `Review Rating` (~0.95% of rows)

| Category | Columns |
| :--- | :--- |
| **Customer Demographics** | `Customer ID`, `Age`, `Gender`, `Location`, `Subscription Status` |
| **Purchase Details** | `Item Purchased`, `Category`, `Purchase Amount (USD)`, `Size`, `Color`, `Season` |
| **Shopping Behavior** | `Review Rating`, `Shipping Type`, `Discount Applied`, `Promo Code Used`, `Previous Purchases`, `Payment Method`, `Frequency of Purchases` |

---

## 🛠️ Tools & Technologies

| Stage | Tools Used |
| :--- | :--- |
| **Data Cleaning & EDA** | Python, Pandas, Jupyter Notebook |
| **Database & SQL Analysis** | MySQL (SQLAlchemy, PyMySQL) — queries easily adaptable to PostgreSQL or SQL Server |
| **Visualization** | Power BI Desktop |
| **Reporting & Storytelling** | PDF Project Report, Gamma (Presentation / PPT) |
| **Version Control** | Git & GitHub |

---

## 🔄 Project Steps

1. **Load & Explore Data (Python)**
   - Imported `CustomerShoppingBehavior.csv` using `pandas`.
   - Inspected structure, data types, nulls, and summary statistics with `df.info()` and `df.describe(include="all")`.
2. **Clean & Prepare Data (Python)**
   - Imputed 37 missing values in `Review Rating` using each product category's **median rating** (`Clothing: 3.7`, `Accessories/Footwear/Outerwear: 3.8`).
   - Standardized column names to `snake_case` and renamed `purchase_amount_(usd)` to `purchase_amount`.
   - Engineered `age_group` (4 quartiles: `Young Adult`, `Adult`, `Middle-aged`, `Senior`) and `purchase_frequency_days` (numeric mapping of text frequency labels).
   - Verified `discount_applied` and `promo_code_used` were identical on all 3,900 rows and dropped `promo_code_used`.
3. **Load into SQL Database**
   - Connected Python to MySQL via `SQLAlchemy` and `PyMySQL` and exported the cleaned dataset into table `customer_behaviour.customer` *(PostgreSQL or SQL Server can be used by swapping the connection string)*.
4. **Run Business Queries (SQL)**
   - Answered 10 business questions (`Q1–Q10`) covering gender revenue, high-spend discount buyers, product ratings, shipping comparison, subscription spend, discount dependence, loyalty segmentation, top 3 products per category, repeat buyers, and age-group revenue.
5. **Build Interactive Dashboard (Power BI)**
   - Connected Power BI directly to the SQL table to create a stakeholder-ready dashboard with KPIs, charts, and interactive slicers.
6. **Create Report & Presentation**
   - Summarized methodology, insights, and recommendations in a structured PDF report.
   - Built a clean slide deck using **Gamma** to present key findings to non-technical stakeholders.

---

## 📈 Dashboard

![Customer behavior dashboard](dashboard-preview.png)

The Power BI dashboard (`CustomerBehaviorDashboard.pbix`) is designed on a single widescreen (`1920 × 1080`) page for quick executive review:

- **KPI Cards:** Total Customers (`3.9K`), Average Purchase Amount (`$59.76`), and Average Review Rating (`3.75`)
- **Visuals:**
  - `% of Customers by Subscription Status` (Donut Chart: `73%` No / `27%` Yes)
  - `Revenue by Category` & `Sales by Category` (Clustered Column Charts)
  - `Revenue by Age Group` & `Sales by Age Group` (Clustered Bar Charts)
- **Interactive Slicers:** `Subscription Status`, `Gender`, `Category`, and `Shipping Type`

---

## 💡 Key Results & Insights

| Metric / Finding | Result |
| :--- | :--- |
| **Revenue by Gender (`Q1`)** | Male: **`$157,890`** (`67.7%`, 2,652 orders) \| Female: **`$75,191`** (`32.3%`, 1,248 orders) — *women spend slightly more per order (`$60.25` vs. `$59.54`)* |
| **High-Spend Discount Users (`Q2`)** | **`839` customers** (`50.0%` of discounted orders) spent at or above average (`$79.79` avg order, `$66,942` revenue) |
| **Top-Rated Products (`Q3`)** | `Gloves` (`3.86`), `Sandals` (`3.84`), `Boots` (`3.82`), `Hat` (`3.80`), `Skirt` (`3.78`) |
| **Shipping Comparison (`Q4`)** | Express shoppers spend **`$60.48`** vs. 2-Day **`$60.73`** and Standard **`$58.46`**. The Express–Standard gap is about `$2.02`; statistical significance has not been tested. |
| **Subscription Impact (`Q5`)** | `1,053` subscribers (`27%`, `$59.49` avg) vs. `2,847` non-subscribers (`73%`, `$59.87` avg): subscribers do **not** spend more per order in this dataset. |
| **Most Discounted Items (`Q6`)** | `Hat` (`50.0%`), `Sneakers` (`49.7%`), `Coat` (`49.1%`), `Sweater` (`48.2%`), `Pants` (`47.4%`) |
| **Customer Segments (`Q7`)** | The previous-purchases distribution is better represented with spread-based quartiles: New `0–12` (`945`), Returning `13–25` (`1,020`), Established `26–38` (`1,007`), and Loyal `39–50` (`928`) purchases. |
| **Repeat Buyers & Subs (`Q9`)** | `2,518` of `3,476` repeat buyers (`72.4%`) are **not subscribed** |
| **Top Age Group (`Q10`)** | **Young Adults (18–31):** `$62,143` revenue, `$60.45` avg order, `3.80` avg rating |

> **Standout data quality finding:** All `1,053` subscribers are male, none of the `1,248` female customers is subscribed, and every subscriber used a discount. This absolute pattern is inconsistent with ordinary observed behavior and may reflect a collection or generation rule. It does not establish that female customers “chose not to subscribe” or provide evidence for a targeted campaign.

### Strategic Recommendations
- **Investigate Subscription Data:** Audit source-system or generation rules for the subscription/gender/discount pattern before using it for customer strategy.
- **Convert Repeat Buyers:** Prompt the `2,518` unsubscribed repeat buyers (`>5` prior purchases) to join right after checkout.
- **Protect Margins:** Introduce minimum cart thresholds (e.g., `$75+`) on promo codes and reduce blanket markdowns on high-discount staples.
- **Improve Product Quality:** Review sizing and quality for lower-rated high-volume Clothing items (`Shirt: 3.62`, `Jeans: 3.65`, `Blouse: 3.68`).
- **Test Shipping Claims:** Test whether Express differs significantly from Standard (and compare 2-Day) before recommending shipping incentives.
- **Evaluate Weak Summer:** Summer revenue is the lowest of the four seasons (`$55,777` vs. `$60,018` for Fall), so Summer bundles should be framed as a test to lift a weak season, not assumed seasonal upside.

## ⚠️ Limitations

- The subscription pattern is structurally absolute: all `1,053` subscribers are male, no female customer is subscribed, and all subscribers used a discount. Treat subscription behavior as a data quality issue to investigate (including extraction, coding, sampling, and data-generation rules), not as evidence of customer preference.
- Subscribers do not spend more per order than non-subscribers (`$59.49` vs. `$59.87`).
- Shipping differences are descriptive in this analysis; significance testing is not included.
- The project brief refers to online versus offline channels, but the dataset has no online/offline channel column, so that comparison cannot be performed.
- The shipped report/PPT should be checked against these caveats before external presentation.

---

## 📁 Project Structure

```text
Customer-Shopping-Behavior-Analysis/
├── CustomerShoppingBehavior.csv          # Raw dataset (3,900 rows × 18 cols)
├── CustomerShoppingBehaviorAnalysis.ipynb # Python EDA, cleaning & DB load
├── CustomerBehaviorSQL_Queries.sql       # 10 business SQL queries (Q1–Q10)
├── CustomerBehaviorDashboard.pbix        # Interactive Power BI dashboard
├── CustomerBehaviorDashboard.pdf         # Exported dashboard
├── Customer_Shopping_Behavior_Analysis_Report.pdf # Written project report
├── Customer_Shopping_Behavior_Analysis.pptx # Presentation deck
├── Customer_Shopping_Behavior_Analysis.pdf # Exported project analysis
├── Business Problem Document.pdf         # Project brief & objectives
├── dashboard-preview.png                 # README dashboard screenshot
├── requirements.txt                      # Python dependencies
└── README.md                             # Project documentation
```

---

## 🚀 How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/sairaj-1906/Customer-Shopping-Behavior-Analysis.git
   cd Customer-Shopping-Behavior-Analysis
   ```

2. **Install Python dependencies**
   ```bash
   pip install -r requirements.txt
   ```
   *(For PostgreSQL or SQL Server, install `psycopg2-binary` or `pyodbc` and update the SQLAlchemy connection string in the notebook.)*

3. **Create the database**
   - Open MySQL Workbench (or pgAdmin / SSMS) and create a database named `customer_behaviour`.

4. **Run the Jupyter Notebook**
   - Open `CustomerShoppingBehaviorAnalysis.ipynb`.
   - Set `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_HOST`, `MYSQL_PORT`, and `MYSQL_DATABASE` in your environment before running the database-load cell.
   - Run all cells to clean the data and load it into the `customer` table.

5. **Run the SQL Queries**
   - Open `CustomerBehaviorSQL_Queries.sql` in your SQL client and execute queries `Q1–Q10` against `customer_behaviour.customer`.

6. **Explore the Power BI Dashboard**
   - Open `CustomerBehaviorDashboard.pbix` in **Power BI Desktop**.
   - Update the data source connection if needed and click **Refresh**.

---      

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

## 👤 Author

**Sairaj Arewar** — [GitHub](https://github.com/sairaj-1906)
