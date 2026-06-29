# 📊 UPI Transaction Analytics Dashboard — Power BI

> An interactive Power BI dashboard that provides end-to-end visibility into Unified Payments Interface (UPI) transaction activity across Indian cities, banks, merchants, and customer demographics — enabling finance teams and business analysts to monitor payment health, detect failure patterns, and understand spending behaviour in real time.

---

## 📌 Table of Contents

- [Project Overview](#project-overview)
- [Key Features & Insights](#key-features--insights)
- [Data Architecture & Model](#data-architecture--model)
- [DAX Measures & Calculations](#dax-measures--calculations)
- [Dashboard Design & Pages](#dashboard-design--pages)
- [How to Use / Installation](#how-to-use--installation)
- [Tech Stack](#tech-stack)
- [Screenshots](#screenshots)

---

## Project Overview

The **UPI Transaction Analytics Dashboard** is a multi-page Power BI report built to solve a critical fintech business challenge: understanding the volume, value, success rates, and failure trends of UPI payments across diverse customer segments, geographic regions, banks, and merchant categories. With over **20,000 transaction records** spanning the full calendar year 2024, the dashboard empowers analysts to interactively slice transaction data by 10 dimensions simultaneously — making it suitable for operational monitoring, executive reporting, and customer behaviour analysis. The report surfaces both a time-series **Overview** of transaction and balance trends, and a granular **Insights** matrix that cross-references city, currency, and monthly performance — all in a single `.pbix` file.

---

## Key Features & Insights

- **📅 Full-Year Monthly Trends (2024):** Line and column chart views of total transaction `Amount` and `RemainingBalance` across all 12 months, with May recording the peak transaction month (~₹17.07L) and August the lowest (~₹15.99L).
- **🔀 Switchable Chart Views:** A bookmark navigator allows users to toggle between four chart modes — *Line Chart Amount*, *Column Chart Amount*, *Line Chart Balance*, and *Column Chart Balance* — without navigating away from the page.
- **🏦 Bank-Level Filtering:** Dual slicers for `BankNameSent` and `BankNameReceived` enable cross-bank flow analysis across SBI Bank, HDFC Bank, ICICI Bank, and Axis Bank.
- **🏙️ City Segmentation:** Transactions are distributed equally across four metro cities — Delhi, Mumbai, Bangalore, and Hyderabad — allowing regional performance benchmarking.
- **📲 Payment Method Breakdown:** Three payment channels — *Phone Number*, *QR Code*, and *UPI ID* — are evenly represented and filterable, enabling channel-effectiveness analysis.
- **📱 Device Type Analysis:** Desktop, Tablet, and Mobile usage is captured, with each accounting for approximately one-third of transactions.
- **🛍️ Merchant & Purpose Intelligence:** Five major merchants (Amazon, Flipkart, Zomato, Swiggy, IRCTC) and five spending purposes (Food, Travel, Bill Payment, Shopping, Others) are tracked for spend distribution.
- **👤 Demographic Filters:** Gender (Male/Female) and Customer Age Group slicers enable demographic spend analysis for customers aged 20–59.
- **✅ Transaction Success Rate:** 80% of transactions (16,000 of 20,000) are marked `Success`; the `Failed` 20% (4,000 transactions) can be isolated via the `Status` filter.
- **🌍 Multi-Currency Support:** Transactions are recorded in INR, USD, EUR, and GBP — each representing a quarter of the dataset — supporting cross-currency comparisons in the Insights matrix.
- **⏱️ Payment Mode Split:** 50% Instant vs. 50% Scheduled transactions enable analysis of real-time versus deferred payment preferences.
- **📊 Pivot Matrix by City × Currency × Month:** The Insights page provides a cross-tabulated breakdown of `Sum of Amount` and `Sum of RemainingBalance` by city (Bangalore → EUR, Delhi → USD, Hyderabad → GBP, Mumbai → INR) across each month of the year.

---

## Data Architecture & Model

### Data Source

| File | Description |
|---|---|
| `UPI_Transactions.xlsx` | Primary flat-file data source containing 20,000 UPI transaction records for the calendar year 2024, loaded directly into Power BI via Power Query. |

### Table Structure

The data model uses a **single flat-table (denormalised) architecture** with one central fact table: **`UPI Transaction`**. All dimension attributes are embedded within this table, making it a wide, self-contained model well-suited for direct aggregation and filtering.

**Fact Table: `UPI Transaction`**

| Column | Data Type | Description |
|---|---|---|
| `TransactionID` | Text | Unique identifier for each UPI transaction (e.g., TXN00001) |
| `TransactionDate` | Date | Date the transaction was initiated |
| `TransactionTime` | Time | Time of day the transaction occurred |
| `Amount` | Decimal | Transaction value in the relevant currency |
| `RemainingBalance` | Decimal | Customer account balance after the transaction |
| `BankNameSent` | Text | Sending bank (SBI, HDFC, ICICI, Axis) |
| `BankNameReceived` | Text | Receiving bank |
| `City` | Text | Customer's city (Delhi, Mumbai, Bangalore, Hyderabad) |
| `Gender` | Text | Customer gender |
| `CustomerAge` | Whole Number | Customer age (range: 20–59) |
| `Age Groups` | Text | Calculated age group bin (derived column) |
| `TransactionType` | Text | Transfer or Payment |
| `Status` | Text | Success or Failed |
| `DeviceType` | Text | Mobile, Tablet, or Laptop |
| `PaymentMethod` | Text | Phone Number, QR Code, or UPI ID |
| `PaymentMode` | Text | Instant or Scheduled |
| `MerchantName` | Text | Amazon, Flipkart, Zomato, Swiggy, IRCTC |
| `Purpose` | Text | Food, Travel, Shopping, Bill Payment, Others |
| `Currency` | Text | INR, USD, EUR, GBP |
| `CustomerAccountNumber` | Text | Masked customer account number |
| `MerchantAccountNumber` | Text | Masked merchant account number |

> **Note:** The report-level filter excludes the `Currency` column from certain report views to maintain clean cross-currency aggregation. A `Currency` slicer is applied at the filter pane level to enable focused analysis when needed.

### Data Model Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                         UPI Transaction                             │
│  (Fact Table — 20,000 rows)                                         │
│                                                                     │
│  TransactionID (PK) │ TransactionDate │ Amount │ RemainingBalance   │
│  BankNameSent       │ BankNameReceived│ City   │ Gender             │
│  CustomerAge        │ Age Groups      │ Status │ TransactionType    │
│  DeviceType         │ PaymentMethod   │ Purpose│ MerchantName       │
│  PaymentMode        │ Currency        │ ...                         │
└─────────────────────────────────────────────────────────────────────┘
         │
         │  Aggregated by Power BI engine at query time
         ▼
  ┌──────────────┐   ┌─────────────────┐   ┌──────────────────────┐
  │ Monthly Trend │   │ Pivot Matrix    │   │ Slicer Dimensions    │
  │ (Line/Column) │   │ City×Currency   │   │ Bank, City, Device,  │
  │ Amount &      │   │ ×Month          │   │ Gender, Age, Merchant│
  │ Balance       │   │                 │   │ Method, Purpose, Type│
  └──────────────┘   └─────────────────┘   └──────────────────────┘
```

---

## DAX Measures & Calculations

The following measures and calculated columns represent the core business logic of the report.

---

### 1. `Total Transaction Amount`

```dax
Total Transaction Amount =
SUM('UPI Transaction'[Amount])
```

**Purpose:** The foundational KPI measure that aggregates the sum of all transaction values within the current filter context. This measure powers both the line chart and column chart on the Overview page, and responds dynamically to all 10 slicers simultaneously. When filtered to a specific month (e.g., May 2024), it returns the monthly transaction volume — for example, **₹17,06,786** as displayed in the dashboard tooltip.

---

### 2. `Transaction Success Rate`

```dax
Transaction Success Rate =
DIVIDE(
    CALCULATE(
        COUNTROWS('UPI Transaction'),
        'UPI Transaction'[Status] = "Success"
    ),
    COUNTROWS('UPI Transaction'),
    0
)
```

**Purpose:** Calculates the ratio of successful transactions to total transactions within any filter context. The `DIVIDE` function safely handles zero-denominator scenarios. With the full dataset unfiltered, this returns **80%** (16,000 of 20,000 records), but becomes highly valuable when filtered by bank, city, merchant, or device to identify where failure rates are highest — a critical KPI for operational risk and payment reliability teams.

---

### 3. `Age Groups` (Calculated Column)

```dax
Age Groups =
SWITCH(
    TRUE(),
    'UPI Transaction'[CustomerAge] >= 20 && 'UPI Transaction'[CustomerAge] <= 29, "20–29",
    'UPI Transaction'[CustomerAge] >= 30 && 'UPI Transaction'[CustomerAge] <= 39, "30–39",
    'UPI Transaction'[CustomerAge] >= 40 && 'UPI Transaction'[CustomerAge] <= 49, "40–49",
    'UPI Transaction'[CustomerAge] >= 50 && 'UPI Transaction'[CustomerAge] <= 59, "50–59",
    "Other"
)
```

**Purpose:** A calculated column that transforms the continuous `CustomerAge` field (ranging from 20 to 59) into meaningful generational cohorts. The `SWITCH(TRUE(), ...)` pattern evaluates each condition sequentially and assigns the first matching label. This column is surfaced as the **Age Groups** slicer in the report, allowing analysts to compare transaction behaviour across millennial, Gen-X, and near-retirement customer segments without needing a separate dimension table.

---

## Dashboard Design & Pages

The report contains **two pages**, navigable via the page tabs at the bottom of the Power BI window.

---

### Page 1 — UPI Transaction Overview

**Purpose:** High-level operational monitoring of transaction volume and customer balance trends across the full year 2024.

**Slicer Panel (Top Row — 10 Filters):**
A persistent filter row spans the top of the page, providing 10 drop-down slicers that apply simultaneously across all visuals:

| Slicer | Values |
|---|---|
| BankNameSent | SBI Bank, HDFC Bank, ICICI Bank, Axis Bank |
| BankNameReceived | SBI Bank, HDFC Bank, ICICI Bank, Axis Bank |
| City | Delhi, Mumbai, Bangalore, Hyderabad |
| DeviceType | Mobile, Tablet, Laptop |
| Gender | Male, Female |
| Age Groups | 20–29, 30–39, 40–49, 50–59 |
| MerchantName | Amazon, Flipkart, Zomato, Swiggy, IRCTC |
| PaymentMethod | Phone Number, QR Code, UPI ID |
| Purpose | Food, Travel, Bill Payment, Shopping, Others |
| TransactionType | Transfer, Payment |

**Bookmark Navigator (Chart Toggle):**
Four bookmark buttons allow users to switch the main chart between four views without changing the page:
- **Line Chart Amount** — Smooth area line showing monthly transaction values (Jan–Dec 2024). Peak: May (~1.707M), Trough: August (~1.599M).
- **Column Chart Amount** — Vertical bar chart of the same monthly transaction data; May tooltip confirms `Sum of Amount = 17,06,786`.
- **Line Chart Balance** — Area line tracking aggregate `RemainingBalance` by month. Peak: June (~8.536M), Low: May (~8.222M).
- **Column Chart Balance** — Column chart of monthly remaining balance, ranging ~8.2M–8.5M across the year.

> 📸 See [Screenshots](#screenshots) below for visual references of each view.

---

### Page 2 — UPI Transaction Insights

**Purpose:** Granular cross-dimensional analysis combining city, currency, and monthly transaction data in a matrix format to support deep-dive business investigation.

**Slicer Panel (Top Row — 10 Filters):**
Identical to Page 1 — all 10 slicers are synchronised across both pages using Power BI's **Sync Slicers** feature, ensuring filter context is preserved when navigating between pages.

**Matrix Visual (Pivot Table):**
A pivot/matrix table cross-tabulates:
- **Rows:** Month (January–December)
- **Columns:** City → Currency → Metric (Amount, RemainingBalance)
- **Values:** `Sum of Amount` and `Sum of RemainingBalance`

The city-to-currency mapping observed in the data:

| City | Primary Currency |
|---|---|
| Bangalore | EUR |
| Delhi | USD |
| Hyderabad | GBP |
| Mumbai | INR |

This matrix enables analysts to answer questions such as: *"In which months did Hyderabad (GBP) transactions peak, and how did that correlate with remaining balances?"* — without needing to build separate reports per region.

---

## How to Use / Installation

### Prerequisites

- **Power BI Desktop** (version 2.155.385.0 or later — the version used to create this report)
- The source data file: `UPI_Transactions.xlsx`

### Step-by-Step Setup

**1. Clone or download this repository**

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

**2. Ensure the data file is accessible**

Place `UPI_Transactions.xlsx` in the same directory as `UPI_Transaction.pbix`, or note its full file path for the data source update in Step 4.

**3. Open the report in Power BI Desktop**

Double-click `UPI_Transaction.pbix` — Power BI Desktop will open the report with the last saved data snapshot.

**4. Update the data source path (if needed)**

If Power BI prompts a data source error, update the file path:
- Go to **Home → Transform Data → Data Source Settings**
- Select the `UPI_Transactions.xlsx` source
- Click **Change Source** and browse to the correct file location
- Click **OK → Close & Apply**

**5. Refresh the data**

Click **Home → Refresh** (or press `Alt + F5`) to reload all data from the Excel file. The visuals will update automatically.

**6. Explore the dashboard**

- Use the **10 drop-down slicers** at the top of each page to filter the report dynamically
- Use the **bookmark buttons** (Line Chart Amount / Column Chart Amount / Line Chart Balance / Column Chart Balance) to switch chart types
- Navigate between **UPI Transaction Overview** and **UPI Transaction Insights** using the page tabs at the bottom
- Hover over chart bars/lines to see month-level tooltips with exact values

### Publishing to Power BI Service (Optional)

1. Sign in to your Power BI account: **File → Publish → Publish to Power BI**
2. Select your destination workspace
3. Once published, configure a **scheduled data refresh** if the Excel file is stored in OneDrive or SharePoint

---

## Tech Stack

| Tool / Technology | Role |
|---|---|
| **Power BI Desktop** (v2.155.385.0) | Report authoring, visual design, and publishing |
| **DAX (Data Analysis Expressions)** | Calculated columns (Age Groups), measures (Total Amount, Success Rate), and filter context logic |
| **Power Query / M Language** | ETL pipeline — data import, type casting, and transformation from Excel source |
| **Microsoft Excel (.xlsx)** | Source data file containing 20,000 UPI transaction records |
| **Power BI Bookmarks** | Chart-type toggle navigation (Line/Column, Amount/Balance) |
| **Power BI Sync Slicers** | Cross-page filter synchronisation between Overview and Insights pages |

---

## Screenshots

### Page 1 — Transaction by Month: Line Chart (Amount)
> Monthly UPI transaction amount trend for 2024. May is the peak month (~1.707M).

![Transaction by Month - Line Chart](./1.png)

---

### Page 1 — Transaction by Month: Column Chart (Amount)
> Bar chart view of the same monthly transaction amounts. Tooltip shows May total = ₹17,06,786.

![Transaction by Month - Column Chart](./2.png)

---

### Page 1 — Balance by Month: Line Chart (Remaining Balance)
> Monthly remaining balance trend. June peaks at ~8.536M; May dips to ~8.222M.

![Balance by Month - Line Chart](./3.png)

---

### Page 1 — Balance by Month: Column Chart (Remaining Balance)
> Column view of monthly remaining balances, showing a consistently stable range of 8.2M–8.5M.

![Balance by Month - Column Chart](./4.png)

---

### Page 2 — UPI Transaction Insights (Pivot Matrix)
> Cross-tabulated view of Amount and RemainingBalance by City → Currency → Month.

![UPI Transaction Insights - Pivot Matrix](./Screenshot%202026-06-28%20090804.png)

---

## 📁 Repository Structure

```
├── UPI_Transaction.pbix          # Power BI report file
├── UPI_Transactions.xlsx         # Source data (20,000 transaction records)
├── 1.png                         # Screenshot — Line Chart: Transaction Amount
├── 2.png                         # Screenshot — Column Chart: Transaction Amount
├── 3.png                         # Screenshot — Line Chart: Remaining Balance
├── 4.png                         # Screenshot — Column Chart: Remaining Balance
├── Screenshot 2026-06-28 090804.png  # Screenshot — Insights Pivot Matrix
└── README.md                     # This file
```

---

## 📄 License

This project is intended for portfolio and educational purposes. The dataset (`UPI_Transactions.xlsx`) is a synthetic dataset generated for demonstration. Please do not use this data for any commercial or production application.

---

*Built with Power BI Desktop · DAX · Power Query*
