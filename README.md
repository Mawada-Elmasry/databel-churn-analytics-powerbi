<p align="center">
  <img width="120" alt="Gemini_Generated_Image_2ousqh2ousqh2ous" src="https://github.com/user-attachments/assets/f32df030-8f2f-41d4-a478-be5236a0c230" />
</p>

<h1 align="center">Databel Churn Analytics: Power BI Dashboard</h1>

<p align="center">
  <b>Customer Risk, Retention &amp; Revenue Impact</b><br>
  An interactive Power BI report that shows why customers leave Databel, a US telecom company, and which customers are most at risk.
</p>

<p align="center">
  <img alt="Power BI" src="https://img.shields.io/badge/Power%20BI-Desktop-F2C811?logo=powerbi&logoColor=black">
  <img alt="Power Query" src="https://img.shields.io/badge/Power%20Query-M-1E2A38">
  <img alt="DAX" src="https://img.shields.io/badge/DAX-Measures-4A1430">
  <img alt="Records" src="https://img.shields.io/badge/Customers-6%2C687-E53935">
</p>

---

## 📸 Dashboard Preview

<img width="1067" height="742" alt="DataBel" src="https://github.com/user-attachments/assets/d0b8b12d-0826-4532-8218-321402735553" />


---

## 📌 Table of Contents

1. [Project Overview](#-project-overview)
2. [Business Questions](#-business-questions)
3. [Dataset](#-dataset)
4. [Data Preparation (Power Query)](#-data-preparation-power-query)
5. [Data Model & DAX Measures](#-data-model--dax-measures)
6. [Dashboard Walkthrough](#-dashboard-walkthrough)
7. [Key Insights](#-key-insights)
8. [Recommendations](#-recommendations)
9. [Design & Theme](#-design--theme)
10. [Repository Structure](#-repository-structure)
11. [How to Use](#-how-to-use)
12. [Tools](#-tools)
13. [Author](#-author)

---

## 🧭 Project Overview

**Databel** is a fictional US mobile telecom provider. Its churn rate is higher than the company wants, and management needs to understand:

- **how many** customers are leaving,
- **why** they are leaving,
- **who** is most likely to leave next.

This project turns 6,687 customer records into a one-page Power BI dashboard. The page combines headline KPIs, churn drivers, churn reasons, geography and customer demographics. Slicers for **Contract Type**, **State** and **Customer Group** let users filter the whole page, and a clear-filters button resets everything with one click.

---

## ❓ Business Questions

| # | Question | Answered by |
|---|----------|-------------|
| 1 | What is the overall churn rate, and how many customers have churned? | KPI cards |
| 2 | How much revenue does the customer base generate? | Total Charges / Avg Monthly Charge cards |
| 3 | Does the number of customer service calls predict churn? | Line chart: Churn Rate by Customer Service Calls |
| 4 | Which churn categories matter most? | Donut chart: Churned Customers by Churn Category |
| 5 | What specific reasons do customers give for leaving? | Bar chart: Churned Customers by Churn Reason |
| 6 | Which states have the highest churn? | Filled map: Churn Rate by State |
| 7 | How does churn change with customer age? | Combo chart: Total Customers and Churn Rate by Age |

---

## 🗂 Dataset

-**File:** [`data/Databel - Data.csv`](data/Databel%20-%20Data.csv)
- **Rows:** 6,687 customers (one row per customer)
- **Columns:** 29
- **Scope:** 51 US states/territories, customers aged 19–85

| Category | Columns |
|----------|---------|
| **Identity** | Customer ID, Phone Number, State |
| **Churn** | Churn Label, Churn Category, Churn Reason |
| **Usage** | Account Length (in months), Local Calls, Local Mins, Intl Calls, Intl Mins, Avg Monthly GB Download, Customer Service Calls |
| **Plans & Add-ons** | Intl Active, Intl Plan, Unlimited Data Plan, Device Protection & Online Backup |
| **Billing** | Contract Type, Payment Method, Monthly Charge, Total Charges, Extra International Charges, Extra Data Charges |
| **Demographics** | Gender, Age, Under 30, Senior |
| **Group plans** | Group, Number of Customers in Group |

> `Churn Category` and `Churn Reason` are filled in only for churned customers (`Churn Label = Yes`).

---

## 🧹 Data Preparation (Power Query)

The full M script is in [`power-query/Databel_Applied_Steps.pq`](power-query/Databel_Applied_Steps.pq).

**Applied steps**

1. **Source:** load the CSV (comma-delimited, 29 columns).
2. **Promoted Headers:** use the first row as column names.
3. **Changed Column Type:** assign the correct data type to every column:
   - **Text:** IDs, labels, yes/no flags, state, gender, contract type, payment method, churn category and reason
   - **Whole number:** calls, account length, age, GB download, charges, group size
   - **Decimal number:** Local Mins, Intl Mins

```powerquery
let
  Source = Csv.Document(File.Contents("C:\path\to\data\Databel - Data.csv"),
           [Delimiter = ",", Columns = 29, QuoteStyle = QuoteStyle.None]),
  #"Promoted headers" = Table.PromoteHeaders(Source, [PromoteAllScalars = true]),
  #"Changed column type" = Table.TransformColumnTypes(#"Promoted headers", {
      {"Customer ID", type text}, {"Churn Label", type text},
      {"Account Length (in months)", Int64.Type}, {"Local Calls", Int64.Type},
      {"Local Mins", type number}, {"Intl Calls", Int64.Type}, {"Intl Mins", type number},
      {"Intl Active", type text}, {"Intl Plan", type text},
      {"Extra International Charges", Int64.Type}, {"Customer Service Calls", Int64.Type},
      {"Avg Monthly GB Download", Int64.Type}, {"Unlimited Data Plan", type text},
      {"Extra Data Charges", Int64.Type}, {"State", type text}, {"Phone Number", type text},
      {"Gender", type text}, {"Age", Int64.Type}, {"Under 30", type text}, {"Senior", type text},
      {"Group", type text}, {"Number of Customers in Group", Int64.Type},
      {"Device Protection & Online Backup", type text}, {"Contract Type", type text},
      {"Payment Method", type text}, {"Monthly Charge", Int64.Type},
      {"Total Charges", Int64.Type}, {"Churn Category", type text}, {"Churn Reason", type text}})
in
  #"Changed column type"
```

**In the model**

- **Age (bins):** a 5-year bin group on `Age` (15, 20, 25 … 85), used for the age analysis.

---

## 🧮 Data Model & DAX Measures

The model is a single flat table, `Databel - Data`, with these measures:

```dax
Total Customers =
    COUNTROWS ( 'Databel - Data' )

Churned Customers =
    CALCULATE (
        COUNTROWS ( 'Databel - Data' ),
        'Databel - Data'[Churn Label] = "Yes"
    )

Churn Rate =
    DIVIDE ( [Churned Customers], [Total Customers] )

Returned Customers =            -- customers who stayed (retained)
    [Total Customers] - [Churned Customers]

Total Charges =
    SUM ( 'Databel - Data'[Total Charges] )

Avg Monthly Charge =
    AVERAGE ( 'Databel - Data'[Monthly Charge] )
```

> These are the definitions behind the KPI values shown in the report. Open `report/Databel.pbix` to see the measures exactly as they were written.

---

## 📊 Dashboard Walkthrough

### Header and filters
- **Title bar:** *Churn Analytics Overview: Customer Risk, Retention & Revenue Impact*
- **Slicers:** Select Contract Type · Select State · Select Customer Group
- **Clear-filters button:** resets all slicers

### KPI cards

| KPI | Value |
|-----|------:|
| Total Customers | **6,687** |
| Churned Customers | **1,796** |
| Churn Rate | **26.86%** |
| Total Charges | **$7.25M** |
| Avg Monthly Charge | **$31** |
| Returned (Retained) Customers | **4,891** |

### Visuals

| Visual | Type | What it shows |
|--------|------|---------------|
| Churn Rate by Customer Service Calls | Line chart | Churn rises with every support call |
| Churned Customers by Churn Category | Donut chart | Share of Competitor, Attitude, Dissatisfaction, Price, Other |
| Churn Rate by State | Shape map (US) | Darker red = higher churn |
| Churned Customers by Churn Reason | Clustered bar chart | Top 10 reasons, ranked |
| Total Customers and Churn Rate by Age (bins) | Column + line combo | Customer volume against churn rate per age band |

---

## 💡 Key Insights

**1. Competitors are the #1 cause of churn.**
44.8% of churned customers (805) left for a competitor. The two biggest single reasons are *"Competitor made better offer"* (303) and *"Competitor had better devices"* (297).

**2. Customer service calls are a strong warning sign.**

| Service calls | 0 | 1 | 2 | 3 | 4 | 5 |
|---------------|---|---|---|---|---|---|
| Churn rate | 9% | 31% | 37% | 88% | 100% | 100% |

From the 3rd call onward, almost every customer churns.

**3. Support staff attitude is the #2 category.**
Attitude (16.0%) and Dissatisfaction (15.9%) together explain about a third of churn. "Attitude of support person" alone accounts for 203 customers.

**4. Contract type matters a lot.**

| Contract | Churn rate |
|----------|-----------:|
| Month-to-Month | **46.3%** |
| One Year | 11.3% |
| Two Year | 2.8% |

**5. California is the outlier.**
California's churn rate is **63.2%**, far above the next states, Ohio (34.8%) and Pennsylvania (33.3%).

**6. Older customers churn more.**
Churn rate climbs steeply after age 65, peaking in the oldest age bands. Seniors churn at **38.5%** compared with 24.2% for non-seniors.

**7. Other drivers**
- **Group plans:** 6.5% churn vs 32.8% without a group
- **Payment method:** Paper Check 38.0%, Direct Debit 34.5%, Credit Card 14.5%
- **Unlimited Data Plan:** 32.1% churn with it vs 16.1% without
- **Device Protection & Online Backup:** 23.0% with vs 28.9% without

---

## ✅ Recommendations

1. **Fix the support experience first.** Flag any customer with 3+ service calls for a retention callback, and invest in support-staff training.
2. **Move customers to longer contracts.** Offer discounts or perks to switch month-to-month customers to 1- or 2-year plans.
3. **Respond to competitor offers.** Review pricing, data allowances and device upgrade deals against competitors.
4. **Investigate California.** Run a dedicated review of pricing, network quality and competitor activity there.
5. **Grow group and family plans,** since grouped customers rarely leave.
6. **Build a senior-friendly offer** with simpler plans and dedicated support.
7. **Encourage credit-card autopay** in place of paper checks.

---

## 🎨 Design & Theme

The custom theme is in [`theme/Databel_Churn_Theme.json`](theme/Databel_Churn_Theme.json) (*Databel Churn: Maroon Red Navy*).

| Role | Color |
|------|-------|
| Primary / bad | `#E53935` red |
| Text / foreground | `#1E2A38` navy |
| Accent / buttons | `#4A1430` maroon |
| Neutral | `#FFB300` amber |
| Good | `#43A047` green |
| Page background | `#F4F5F7` light grey |
| Diverging scale | `#FDECEA` → `#EF9A9A` → `#B71C1C` |

- **Font:** Segoe UI (Bold callouts at 28 pt, Semibold titles at 13 pt)
- **Visual containers:** white cards, 8 px rounded borders, soft drop shadow, visual headers hidden
- **Icons:** custom navy KPI icons, in [`assets/icons`](assets/icons)

To apply the theme to another report: **View → Themes → Browse for themes →** select the JSON file.

---

## 📁 Repository Structure

```
databel-churn-analytics-powerbi/
├── README.md
├── data/
│   └── Databel - Data.csv            # raw dataset (6,687 rows × 29 columns)
├── report/
│   └── Databel.pbix                  # Power BI report
├── power-query/
│   └── Databel_Applied_Steps.pq      # M script for data loading & typing
├── theme/
│   └── Databel_Churn_Theme.json      # custom report theme
└── assets/
    ├── dashboard-overview.png        # dashboard screenshot
    ├── databel-logo.jpg
    └── icons/                        # KPI card icons
        ├── total-customers.jpg
        ├── churned-customers.jpg
        ├── churn-rate.jpg
        ├── total-charges.jpg
        ├── avg-monthly-charge.jpg
        ├── returned-customers.jpg
        └── clear-filters.jpg
```

---

## 🚀 How to Use

1. **Clone the repo**
   ```bash
   git clone https://github.com/<your-username>/databel-churn-analytics-powerbi.git
   ```
2. Open **`report/Databel.pbix`** in **Power BI Desktop**.
3. If the data doesn't refresh, update the source path:
   **Transform data → Data source settings → Change Source →** point to `data/Databel - Data.csv`.
4. Click **Refresh** and use the slicers to explore.

---

## 🛠 Tools

- **Power BI Desktop:** report building and visualisation
- **Power Query (M):** data loading and type cleaning
- **DAX:** KPI measures
- **Custom JSON theme:** consistent branding

---

## 👤 Author

**Mawada**

⭐ If you found this project useful, consider giving it a star!
