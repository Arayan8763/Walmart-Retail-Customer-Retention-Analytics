# 🛒 Retail Customer Retention Analytics – Walmart (Power BI)

![Power BI](https://shields.io)
![Data Modeling](https://shields.io)
![DAX](https://shields.io)

## 📌 Project Overview
With growing competition from Amazon, Target, and other major retailers, retaining existing customers is a critical priority for **Walmart**. While Walmart collects vast amounts of data across stores, e-commerce, and loyalty programs, fragmented reporting limits actionable decision-making.

This **Customer Retention Analytics Dashboard** consolidates multi-source retail data into an interactive, 4-page Power BI report to uncover churn drivers, evaluate loyalty & promotion effectiveness, and identify high-value at-risk customers.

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

## 📊 Dashboard Architecture (4 Pages)
1. **Page 1 – Executive KPIs & Churn Overview:** Displays Churn Rate, Average CLV, Repeat Rate, Customer Conversion Funnel (*Total $\rightarrow$ Repeat $\rightarrow$ Churned*), and churn breakdowns by Region, Income, Channel, and Loyalty Tier.
2. **Page 2 – Loyalty & Promotion Impact:** Analyzes promotion adoption %, average spend with vs. without promotions, churn across loyalty tiers, and a clustered column comparison of *Points Earned vs. Points Redeemed*.
3. **Page 3 – Store & Channel Insights:** Evaluates average transaction value and churn rate by `Store_Type`, along with the correlation between `Opening_Year` and retention.
4. **Page 4 – Customer Segmentation & CLV:** Maps *CLV vs. Days Since Last Purchase* to pinpoint high-value at-risk customers and highlights top product categories (*Groceries, Electronics, Apparel, Home & Living*) among loyal buyers.

---

## 💡 Key Insights & Recommendations
*(Update the placeholders below with your exact dashboard numbers before publishing)*

* **Overall Churn & CLV:** Overall churn stands at **[X%]** with an average CLV of **$[X]**.
* **1. Prioritize High-CLV At-Risk Customers:** Target High-CLV shoppers whose *Days Since Last Purchase* exceeds **[X days]** with personalized win-back offers to prevent inactivity churn.
* **2. Strengthen Underperforming Channels:** Address higher churn in **[Online / Specific Store Type]** through targeted post-purchase engagement and exclusive channel bundles.
* **3. Boost Loyalty Redemption:** Bridge the gap between points earned and redeemed in the **[Basic / Plus]** tiers by introducing automated point-expiry reminders and instant checkout redemption.

---

## 📸 Dashboard Screenshots
> *Tip: Create an `assets/` or `screenshots/` folder in your repo and link your dashboard images here:*
> ```markdown
> ![Executive Summary](screenshots/page1_kpis.png)
> ![Loyalty & Promotions](screenshots/page2_loyalty.png)
> ```

---

## 🎥 Video Walkthrough
* **Project Explanation Video:** [Watch Video Walkthrough on Google Drive](YOUR_GOOGLE_DRIVE_LINK_HERE)

---

## 🚀 How to Use This Repository
1. Clone the repository:
   ```bash
   git clone https://github.com
   ```
2. Open the `.pbix` file in **Microsoft Power BI Desktop**.
3. Use the interactive slicers (**Region, Channel, Income Level, Loyalty Tier**) on any page to explore specific customer segments.
