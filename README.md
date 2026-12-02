# 🛒 Retail Customer Retention Analytics – Walmart (Power BI)



## 📌 Project Overview
With growing competition from Amazon, Target, and other major retailers, retaining existing customers is a critical priority for **Walmart**. While Walmart collects vast amounts of data across stores, e-commerce, and loyalty programs, fragmented reporting limits actionable decision-making.

This **Customer Retention Analytics Dashboard** consolidates multi-source retail data into an interactive, 5-page Power BI report to uncover churn drivers, evaluate loyalty & promotion effectiveness, and identify high-value at-risk customers.

---

## 🎯 Business Objectives
* **Understand Churn Drivers:** Identify why customers leave (Inactivity, Competitors, Low Engagement) across regions, income groups, and channels.
* **Customer Segmentation:** Classify customers by purchase frequency (Low, Mid, High-Tier) and Customer Lifetime Value (**CLV**).
* **Loyalty & Promotion Impact:** Measure how discounts and loyalty tiers (*Basic, Plus, Premium, Elite*) influence repeat purchases and point redemptions.
* **Store & Channel Performance:** Compare retention and transaction values across *Supercenters, Neighborhood Markets, Sam’s Club,* and *Online* channels.

---

## 🗂️ Dataset & Data Model
The project integrates **5 relational CSV datasets** cleaned and transformed using **Power Query**:

| Dataset | Key Columns | Role in Model |
| :--- | :--- | :--- |
| `Customer_Demographics.csv` | `Customer_ID`, `Age`, `Gender`, `Region`, `Income_Level`, `Membership_Since`, `Preferred_Channel` | Dimension Table |
| `Customer_Transactions.csv` | `Transaction_ID`, `Customer_ID`, `Store_ID`, `Product_Category`, `Transaction_Date`, `Amount`, `Promotion_Applied` | Fact Table |
| `Store_Locations.csv` | `Store_ID`, `Store_Type`, `Region`, `Opening_Year` | Dimension Table |
| `Loyalty_Program.csv` | `Customer_ID`, `Loyalty_Tier`, `Points_Earned`, `Points_Redeemed` | Dimension Table |
| `Churn_Labelled_Customers.csv` | `Customer_ID`, `Last_Purchase_Date`, `Churn_Flag`, `Churn_Reason` | Dimension Table |

### 🔗 Relationships (Star Schema)
* **One-to-Many (`1:*`)**: `Customer_Demographics` $\rightarrow$ `Customer_Transactions`, `Loyalty_Program`, `Churn_Labelled_Customers`
* **Many-to-One (`*:1`)**: `Customer_Transactions` $\rightarrow$ `Store_Locations`

---

## 🛠️ Key DAX Measures & Transformations
* **Data Cleaning:** Handled missing values, removed duplicates, standardized data types, and extracted `Transaction_Year` and `Transaction_Month`.
* **Membership Duration:** `Membership_Duration = DATEDIFF(Customer_Demographics[Membership_Since], TODAY(), YEAR)`
* **Churn Rate (%):** `DIVIDE(COUNTROWS(FILTER(Churn_Labelled_Customers, Churn_Flag = 1)), COUNTROWS(Customer_Demographics)) * 100`
* **Customer Lifetime Value (CLV):** `DIVIDE(SUM(Customer_Transactions[Amount]), AVERAGE(Customer_Demographics[Membership_Duration]))`
* **Dynamic Segmentation:** Categorized users into **Low (0–3)**, **Mid (4–8)**, and **High (9+)** purchase tiers, as well as **Above/Below Average CLV** segments.

---

## 📊 Dashboard Architecture (5 Pages)
1. **Page 1 –  Churn & Retention Metrics:** Displays Overall Churn Rate, Total Customers → Repeat Customers → Churned, (*Total $\rightarrow$ Repeat $\rightarrow$ Churned*), and churn breakdowns by Region, Income, Channel, and Loyalty Tier.
2. **Page 2 – Repeat Purchase Analysis:** Analyzes promotion adoption %, average spend with vs. without promotions, churn across loyalty tiers, and a clustered column comparison of *Points Earned vs. Points Redeemed*.
3. **Page 3 – Promotion & Loyalty Impact:** Evaluates average transaction value and churn rate by `Store_Type`, along with the correlation between `Opening_Year` and retention.
4. **Page 4 – Store & Channel Performance vs Retention:** Maps *CLV vs. Days Since Last Purchase* to pinpoint high-value at-risk customers and highlights top product categories (*Groceries, Electronics, Apparel, Home & Living*) among loyal buyers.
5. **Page 5 – Customer Lifetime Value:** Maps *CLV vs. Days Since Last Purchase* to pinpoint high-value at-risk customers and highlights top product categories (*Groceries, Electronics, Apparel, Home & Living*) among loyal buyers.
---

## 💡 Top 3 Recommendations

* **1. Prioritize High-CLV At-Risk Customers:
* **2. Strengthen Underperforming Channels:
* **3. Boost Loyalty Redemption:
