# QuickBooks to Power BI Financial Reporting Solution

[![QuickBooks API](https://img.shields.io/badge/QuickBooks-Online%20API-2CA01C?style=for-the-badge&logo=intuit&logoColor=white)](https://developer.intuit.com/)
[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)

A comprehensive **end-to-end financial reporting solution** that extracts data from **QuickBooks Online** via OAuth 2.0 API, transforms it through a **Medallion Architecture** (Bronze → Silver → Gold), stores it in **MySQL**, and visualizes it in **Power BI** with professional financial statements.

---

## Table of Contents

- [Overview](#overview)
- [Key Achievements](#key-achievements)
- [Architecture](#architecture)
- [Features](#features)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [QuickBooks API Setup](#quickbooks-api-setup)
- [Database Setup](#database-setup)
- [Running the Pipeline](#running-the-pipeline)
- [Power BI Reports](#power-bi-reports)
- [Data Model](#data-model)
- [DAX Measures Library](#dax-measures-library)
- [Validation & Accuracy](#validation--accuracy)
- [Key Technical Learnings](#key-technical-learnings)
- [Known Limitations](#known-limitations)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

---

## Overview

This project demonstrates a **production-grade financial data pipeline** that:

1. **Extracts** 27+ entity types from QuickBooks Online API using OAuth 2.0 authentication
2. **Transforms** data through a 3-tier Medallion Architecture (Bronze → Silver → Gold)
3. **Loads** into MySQL database with proper dimensional modeling (Star Schema)
4. **Builds** a complete General Ledger with double-entry accounting records
5. **Visualizes** in Power BI with professional financial statements

### Why This Project?

QuickBooks Online is excellent for day-to-day accounting, but its built-in reports have limitations:
- No drill-down to transaction details
- Limited customization options
- Can't combine data with external sources
- No advanced analytics or forecasting

This solution bridges that gap by:
- Replicating QB reports with 100% accuracy
- Adding drill-down and date-slicing capabilities
- Enabling custom KPIs and visualizations
- Supporting data combination with other sources

---

## Key Achievements

| Metric | Value | Notes |
|--------|-------|-------|
| **Balance Sheet Accuracy** | 100% | All 18 accounts match QuickBooks exactly |
| **P&L Accuracy** | 99.999% | $24.47 variance on $2.8M Net Income |
| **Expense Match** | 100% | All expense categories match exactly |
| **General Ledger Records** | 4,242 | Complete double-entry accounting |
| **Transaction Types Processed** | 10 | Invoices, Bills, Payments, etc. |
| **QuickBooks Entities Extracted** | 27 | Full accounting data export |

---

## Architecture

### High-Level Data Flow

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              ARCHITECTURE OVERVIEW                               │
├─────────────────────────────────────────────────────────────────────────────────┤
│                                                                                  │
│   ┌──────────────┐                                                               │
│   │  QuickBooks  │──── OAuth 2.0 ────┐                                          │
│   │  Online API  │                   │                                          │
│   └──────────────┘                   ▼                                          │
│                              ┌──────────────┐                                    │
│                              │    Python    │                                    │
│                              │  Extractor   │                                    │
│                              └──────┬───────┘                                    │
│                                     │                                            │
│   ┌─────────────────────────────────┼─────────────────────────────────────┐     │
│   │                          MySQL Database                                │     │
│   │  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────────┐   │     │
│   │  │   BRONZE    │─▶│   SILVER    │─▶│           GOLD              │   │     │
│   │  │  (Raw JSON) │  │ (Normalized)│  │    (Star Schema)            │   │     │
│   │  │  12 Tables  │  │  12 Tables  │  │     15 Tables               │   │     │
│   │  └─────────────┘  └─────────────┘  └─────────────────────────────┘   │     │
│   └───────────────────────────────────────────────────────────────────────┘     │
│                                     │                                            │
│                                     ▼                                            │
│                           ┌──────────────────┐                                   │
│                           │    Power BI      │                                   │
│                           │   ┌──────────┐   │                                   │
│                           │   │ P&L      │   │                                   │
│                           │   ├──────────┤   │                                   │
│                           │   │ Balance  │   │                                   │
│                           │   │  Sheet   │   │                                   │
│                           │   ├──────────┤   │                                   │
│                           │   │ Cash     │   │                                   │
│                           │   │  Flow    │   │                                   │
│                           │   └──────────┘   │                                   │
│                           └──────────────────┘                                   │
│                                                                                  │
└─────────────────────────────────────────────────────────────────────────────────┘
```

### Medallion Architecture Details

| Layer | Schema | Purpose | Tables |
|-------|--------|---------|--------|
| **Bronze** | `ICLA_FINANCE_Bronze` | Raw data ingestion - JSON blobs from QB API | 12 |
| **Silver** | `ICLA_FINANCE_Silver` | Cleansed, normalized, properly typed data | 12 |
| **Gold** | `ICLA_FINANCE_Gold` | Star schema optimized for analytics | 15 |

### Why Medallion Architecture?

1. **Data Lineage**: Easy to trace data from source to report
2. **Reprocessing**: Can rebuild Silver/Gold without re-extracting from QB
3. **Quality Gates**: Each layer has validation before proceeding
4. **Performance**: Gold layer optimized for Power BI queries

---

## Features

### Financial Statements (3 Complete Reports)

| Statement | Features |
|-----------|----------|
| **Profit & Loss** | SVG KPI cards, Individual line items, Gross Profit, Operating Expenses, Net Income, YoY comparisons, Waterfall visualization |
| **Balance Sheet** | HTML-rendered statement, Assets/Liabilities/Equity breakdown, Date slicer for historical "as of" reporting, Financial ratios, Trend analysis |
| **Cash Flow Statement** | HTML-rendered statement, Operating/Investing/Financing activities, SVG KPI summary card, Fiscal Year/Month filtering |

### Advanced Analytics

- **AR Aging Analysis**: Receivables by customer with aging buckets (Current, 1-30, 31-60, 61-90, 90+ days)
- **AP Aging Analysis**: Payables by vendor with aging buckets
- **General Ledger**: Complete double-entry records with date slicing
- **Revenue Analysis**: By customer, item, and time period
- **Expense Analysis**: By vendor, account category, and time period

### Technical Features

- **SVG KPI Cards**: Dynamic sparkline visualizations with YoY trend indicators
- **HTML Reports**: Pixel-perfect formatted financial statements
- **Time Intelligence**: SPLY, rolling periods, fiscal calendar support
- **Date Slicing**: "Balance as of X date" for any historical date

---

## Project Structure

```
Financial Reporting using Quickbooks Data/
│
├── ICLA Finance Power BI Project/           # Main project folder
│   │
│   ├── ICLA Finance Project.pbip            # Power BI Project file (PBIP format)
│   ├── ICLA Finance Project.pbix            # Power BI Binary (legacy format)
│   │
│   ├── ICLA Finance Project.Report/         # Report definitions (PBIR)
│   │   └── definition/
│   │       ├── pages/
│   │       │   ├── 994fc452.../             # Profit & Loss page
│   │       │   │   ├── page.json
│   │       │   │   └── visuals/             # Visual definitions
│   │       │   ├── 7214090d.../             # Balance Sheet page
│   │       │   └── 39cc49e7.../             # Cash Flow Statement page
│   │       ├── bookmarks/                   # Report bookmarks
│   │       └── report.json                  # Report configuration
│   │
│   └── ICLA Finance Project.SemanticModel/  # Data model (TMDL format)
│       └── definition/
│           ├── model.tmdl                   # Model configuration
│           ├── relationships.tmdl           # All table relationships
│           ├── tables/
│           │   ├── Dim Account.tmdl         # Chart of Accounts (89 accounts)
│           │   ├── Dim Customer.tmdl        # Customer dimension (47 customers)
│           │   ├── Dim Vendor.tmdl          # Vendor dimension (28 vendors)
│           │   ├── Dim Date.tmdl            # Date dimension (10 years)
│           │   ├── Dim Item.tmdl            # Products/Services (36 items)
│           │   ├── Dim Aging Bucket.tmdl    # Aging categories (5 buckets)
│           │   ├── Fact Invoice.tmdl        # Invoice headers (431 invoices)
│           │   ├── Fact Invoice Line.tmdl   # Invoice line items
│           │   ├── Fact Bill.tmdl           # Bill headers (395 bills)
│           │   ├── Fact Bill Line.tmdl      # Bill line items
│           │   ├── Fact Payment.tmdl        # Customer payments (375)
│           │   ├── Fact AR Aging.tmdl       # AR aging snapshot
│           │   ├── Fact AP Aging.tmdl       # AP aging snapshot
│           │   ├── Fact BS Balance.tmdl     # Balance Sheet balances
│           │   ├── Fact PL Line.tmdl        # P&L transaction lines
│           │   ├── Fact General Ledger.tmdl # General Ledger (4,242 records)
│           │   ├── BS Header Table.tmdl     # BS template structure
│           │   ├── PL Header Table.tmdl     # P&L template structure
│           │   └── _Measures.tmdl           # All DAX measures (100+)
│           └── cultures/
│               └── en-US.tmdl               # Localization
│
├── pipeline/                                # ETL Pipeline (Python)
│   ├── bronze/
│   │   └── bronze_ingestion.py              # QB API JSON → MySQL Bronze
│   ├── silver/
│   │   └── silver_transformation.py         # Bronze → Silver (normalize)
│   ├── gold/
│   │   └── gold_transformation.py           # Silver → Gold (star schema)
│   └── utils/
│       └── db_connection.py                 # MySQL connection utility
│
├── src/
│   └── quickbooks_explorer.py               # QB OAuth & data extraction
│
├── sample_data/                             # Extracted QB data (27 JSON files)
│   ├── company_info.json                    # Company settings
│   ├── accounts.json                        # Chart of Accounts (89)
│   ├── customers.json                       # Customers (47)
│   ├── vendors.json                         # Vendors (28)
│   ├── invoices.json                        # Sales invoices (431)
│   ├── bills.json                           # Vendor bills (395)
│   ├── payments.json                        # Customer payments (375)
│   ├── bill_payments.json                   # Vendor payments (175)
│   ├── journal_entries.json                 # Manual entries (8)
│   ├── purchases.json                       # Direct purchases (26)
│   ├── deposits.json                        # Bank deposits (5)
│   ├── sales_receipts.json                  # Cash sales (5)
│   ├── credit_memos.json                    # Customer credits (1)
│   ├── items.json                           # Products/Services (36)
│   ├── employees.json                       # Employees (1)
│   ├── classes.json                         # Classes (3)
│   ├── departments.json                     # Departments (3)
│   └── ... (more entities)
│
├── DOCUMENTATION.md                         # Technical documentation
├── DOCUMENTATION_PL_MATCHING.md             # P&L matching analysis
├── learning document.md                     # Development learnings log
├── ROADMAP.md                               # Future development plans
├── create_bs_structure.py                   # BS template generator
├── verify_pl.py                             # P&L validation script
└── tokens.json                              # QB OAuth tokens (gitignored!)
```

---

## Prerequisites

### Software Requirements

| Software | Version | Purpose |
|----------|---------|---------|
| Python | 3.8+ | ETL pipeline execution |
| MySQL | 8.0+ | Data warehouse |
| Power BI Desktop | Latest | Report development |
| QuickBooks Online | Any tier | Data source |

### Python Dependencies

```bash
pip install mysql-connector-python requests
```

### QuickBooks Requirements

- QuickBooks Online account (Sandbox for development)
- Intuit Developer account
- OAuth 2.0 app configured

---

## Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/sulaiman013/qbo-powerbi.git
cd qbo-powerbi
```

### Step 2: Install Python Dependencies

```bash
pip install mysql-connector-python requests
```

### Step 3: Configure Database Connection

Edit `pipeline/utils/db_connection.py`:

```python
DB_CONFIG = {
    'host': 'localhost',
    'user': 'root',
    'password': 'your_password',
    'charset': 'utf8mb4'
}
```

### Step 4: Set Up QuickBooks API (see below)

---

## QuickBooks API Setup

### 1. Create Intuit Developer Account

1. Go to [developer.intuit.com](https://developer.intuit.com/)
2. Sign up for a developer account (free)
3. Navigate to **Dashboard** → **Create an app**
4. Select **QuickBooks Online and Payments**

### 2. Configure Your App

1. In your app settings, add a redirect URI:
   ```
   http://localhost:8000/callback
   ```
2. Note your **Client ID** and **Client Secret**

### 3. Configure the Python Script

Edit `src/quickbooks_explorer.py`:

```python
# Your QuickBooks OAuth Credentials
CLIENT_ID = "your_client_id_here"
CLIENT_SECRET = "your_client_secret_here"
REDIRECT_URI = "http://localhost:8000/callback"
```

### 4. Run Authentication & Data Extraction

```bash
python src/quickbooks_explorer.py
```

This will:
1. Open your browser for QuickBooks authorization
2. Start a local server to capture the OAuth callback
3. Exchange the authorization code for access tokens
4. Save tokens to `tokens.json`
5. Extract all 27 entity types to `sample_data/` folder

### Extracted QuickBooks Entities

| Entity | Description | Sample Count |
|--------|-------------|--------------|
| Account | Chart of Accounts | 89 |
| Customer | Customer master | 47 |
| Vendor | Vendor master | 28 |
| Invoice | Sales invoices | 431 |
| Bill | Vendor bills | 395 |
| Payment | Customer payments | 375 |
| BillPayment | Vendor payments | 175 |
| JournalEntry | Manual entries | 8 |
| Purchase | Direct purchases | 26 |
| Deposit | Bank deposits | 5 |
| SalesReceipt | Cash sales | 5 |
| CreditMemo | Customer credits | 1 |
| RefundReceipt | Customer refunds | 0 |
| Estimate | Quotes | 4 |
| PurchaseOrder | Purchase orders | 0 |
| VendorCredit | Vendor credits | 0 |
| Item | Products/Services | 36 |
| Employee | Employees | 1 |
| Class | Classes | 3 |
| Department | Departments | 3 |
| PaymentMethod | Payment methods | 8 |
| Term | Payment terms | 8 |
| TaxCode | Tax codes | 3 |
| TaxRate | Tax rates | 2 |
| TimeActivity | Time entries | 0 |
| Transfer | Bank transfers | 0 |

---

## Database Setup

### Automatic Schema Creation

The pipeline automatically creates three schemas:

```sql
-- Created by bronze_ingestion.py
CREATE DATABASE IF NOT EXISTS ICLA_FINANCE_Bronze;
CREATE DATABASE IF NOT EXISTS ICLA_FINANCE_Silver;
CREATE DATABASE IF NOT EXISTS ICLA_FINANCE_Gold;
```

### Running the Complete Pipeline

```bash
# Step 1: Load raw JSON data into Bronze layer
python pipeline/bronze/bronze_ingestion.py

# Step 2: Transform Bronze to Silver (normalize, type, cleanse)
python pipeline/silver/silver_transformation.py

# Step 3: Transform Silver to Gold (star schema, GL, aggregates)
python pipeline/gold/gold_transformation.py
```

### Pipeline Output Summary

After running all three steps:

| Layer | Tables | Records |
|-------|--------|---------|
| Bronze | 12 | ~1,500 |
| Silver | 12 | ~2,000 |
| Gold | 15 | ~6,000 |

### Gold Layer Tables

| Table | Description | Key Columns |
|-------|-------------|-------------|
| `dim_account` | Chart of Accounts | account_key, account_name, classification |
| `dim_customer` | Customer master | customer_key, customer_name, email |
| `dim_vendor` | Vendor master | vendor_key, vendor_name, email |
| `dim_date` | Date dimension | date_key, fiscal_year, quarter, month |
| `dim_item` | Products/Services | item_key, item_name, type, price |
| `dim_aging_bucket` | Aging categories | bucket_key, bucket_name, min_days, max_days |
| `fact_invoice` | Invoice headers | invoice_key, customer_key, total_amount |
| `fact_invoice_line` | Invoice lines | line_key, invoice_key, account_key, amount |
| `fact_bill` | Bill headers | bill_key, vendor_key, total_amount |
| `fact_bill_line` | Bill lines | line_key, bill_key, account_key, amount |
| `fact_payment` | Payments | payment_key, type, amount |
| `fact_ar_aging` | AR aging snapshot | ar_key, customer_key, bucket amounts |
| `fact_ap_aging` | AP aging snapshot | ap_key, vendor_key, bucket amounts |
| `fact_bs_balance` | Balance Sheet balances | balance_key, account_key, display_balance |
| `fact_pl_line` | P&L transactions | line_key, account_key, amount |
| `fact_general_ledger` | General Ledger | gl_key, debit_amount, credit_amount |

---

## Running the Pipeline

### Full Refresh Mode

```bash
# Execute all three layers sequentially
python pipeline/bronze/bronze_ingestion.py
python pipeline/silver/silver_transformation.py
python pipeline/gold/gold_transformation.py
```

### Validation

```bash
# Validate P&L calculations against QuickBooks
python verify_pl.py
```

Expected output:
```
P&L Validation Results:
-----------------------
Total Income:     QB: $5,011,212.57  |  Ours: $5,011,216.85  |  Variance: +$4.28
COGS:             QB: $1,016,968.00  |  Ours: $1,016,996.75  |  Variance: +$28.75
Total Expenses:   QB: $1,176,828.31  |  Ours: $1,176,828.31  |  Variance: $0.00 ✓
Net Income:       QB: $2,814,500.26  |  Ours: $2,814,475.79  |  Variance: -$24.47

Overall Accuracy: 99.999%
```

---

## Power BI Reports

### Opening the Project

1. Open **Power BI Desktop**
2. File → Open → `ICLA Finance Project.pbip`
3. When prompted, configure MySQL connection:
   - Server: `localhost`
   - Database: `icla_finance_gold`
   - User: `root`
   - Password: `your_password`
4. Click **Refresh All**

### Report Pages

The Power BI solution includes **3 comprehensive financial reports**:

#### 1. Profit & Loss Statement
**Page Name:** `Profit & Loss`

Interactive income statement featuring:
- **SVG KPI Cards** with dynamic sparklines:
  - Total Revenue (with YoY comparison)
  - Gross Profit & Gross Margin %
  - Net Operating Income
  - Net Income & Net Profit Margin
- **Detailed P&L breakdown** by account category
- **Fiscal Year/Month slicers** for time-based filtering
- **Waterfall visualization** for variance analysis
- **Page navigation** with hamburger menu

#### 2. Balance Sheet
**Page Name:** `Balance Sheet`

Comprehensive financial position report featuring:
- **HTML-rendered Balance Sheet** matching QuickBooks format exactly
- **Assets section**: Current Assets, Fixed Assets, Total Assets
- **Liabilities section**: Current Liabilities, Long-term Liabilities
- **Equity section**: Opening Balance Equity, Retained Earnings, Net Income
- **Interactive date slicer** for point-in-time "as of" balances
- **Financial ratios** (Debt Ratio, Leverage, Equity Ratio)
- **Trend analysis** visuals

#### 3. Cash Flow Statement
**Page Name:** `Cashflow Statement`

Complete cash flow analysis featuring:
- **HTML-rendered Cash Flow Statement** using `GL Cash Flow HTML` measure
- **SVG KPI - Cash Flow Summary** card with key metrics
- **Fiscal Year/Month dropdown slicer** for period selection
- **Operating Activities**: Cash from core business operations
- **Investing Activities**: Capital expenditures and investments
- **Financing Activities**: Debt and equity transactions
- **Net Change in Cash** calculation

### Visual Components

#### SVG KPI Cards
Custom SVG-based KPI cards across all reports provide:
- Current period value with currency formatting
- Year-over-Year change percentage badge
- Dynamic sparkline (monthly when year selected, annual otherwise)
- Color-coded trend indicators (green for positive, red for negative)

#### HTML Content Visuals
Pixel-perfect financial statements using HTML Content visual:
- Custom CSS styling matching QuickBooks format
- Proper indentation for account hierarchy
- Accounting format (parentheses for negatives)
- Scrollable container with custom scrollbars

---

## Data Model

### Star Schema Design

```
                           ┌─────────────────┐
                           │   Dim Account   │
                           │  (89 accounts)  │
                           └────────┬────────┘
                                    │
     ┌──────────────────────────────┼──────────────────────────────┐
     │                              │                              │
     ▼                              ▼                              ▼
┌──────────────┐            ┌──────────────┐            ┌──────────────┐
│ Fact PL Line │            │Fact BS Bal.  │            │ Fact Gen.    │
│ (P&L Trans)  │            │(BS Balances) │            │ Ledger       │
└──────────────┘            └──────────────┘            │ (4,242 rows) │
     │                              │                   └──────────────┘
     │                              │                              │
     └──────────────────────────────┼──────────────────────────────┘
                                    │
                           ┌────────┴────────┐
                           │    Dim Date     │
                           │   (10 years)    │
                           └─────────────────┘
                                    │
         ┌──────────────────────────┼──────────────────────────────┐
         │                          │                              │
         ▼                          ▼                              ▼
  ┌──────────────┐          ┌──────────────┐            ┌──────────────┐
  │ Dim Customer │          │  Dim Vendor  │            │   Dim Item   │
  │(47 customers)│          │ (28 vendors) │            │  (36 items)  │
  └──────────────┘          └──────────────┘            └──────────────┘
         │                          │                              │
         ▼                          ▼                              ▼
  ┌──────────────┐          ┌──────────────┐            ┌──────────────┐
  │Fact AR Aging │          │Fact AP Aging │            │Fact Inv Line │
  └──────────────┘          └──────────────┘            │Fact Bill Line│
                                                        └──────────────┘
```

### Key Relationships

| From Table | To Table | Join Key | Type |
|------------|----------|----------|------|
| Fact Invoice | Dim Customer | customer_key | Many-to-One |
| Fact Invoice | Dim Date | invoice_date | Many-to-One |
| Fact Invoice Line | Dim Account | account_key | Many-to-One |
| Fact Bill | Dim Vendor | vendor_key | Many-to-One |
| Fact Bill Line | Dim Account | account_key | Many-to-One |
| Fact General Ledger | Dim Account | account_key | Many-to-One |
| Fact General Ledger | Dim Date | transaction_date | Many-to-One |
| Fact BS Balance | Dim Account | account_key | Many-to-One (Bi-directional) |
| Fact AR Aging | Dim Customer | customer_key | Many-to-One |
| Fact AR Aging | Dim Aging Bucket | bucket_key | Many-to-One |
| Fact AP Aging | Dim Vendor | vendor_key | Many-to-One |

---

## DAX Measures Library

### Core Financial Measures

```dax
// Revenue & Expenses
Total Revenue = SUM('Fact Invoice'[total_amount])
Total Expenses = SUM('Fact Bill'[total_amount])
Net Income = [Total Revenue] - [Total Expenses]
Gross Margin % = DIVIDE([Net Income], [Total Revenue], 0)

// From Line Items
Revenue Amount = SUM('Fact Invoice Line'[amount])
Expense Amount = SUM('Fact Bill Line'[amount])

// Cost Analysis
Cost of Goods Sold =
    CALCULATE(
        [Expense Amount],
        'Dim Account'[account_type] = "Cost of Goods Sold"
    )

Gross Profit = [Revenue Amount] - [Cost of Goods Sold]
```

### Time Intelligence

```dax
// Prior Year Comparison
Revenue PY =
    CALCULATE(
        [Total Revenue],
        SAMEPERIODLASTYEAR('Dim Date'[date_key])
    )

// Year-over-Year Change
Revenue YoY % =
    DIVIDE(
        [Total Revenue] - [Revenue PY],
        [Revenue PY],
        0
    )
```

### General Ledger Measures (Date Slicing)

```dax
// Running Balance with Date Slicer Support
_GL_AccountBalance =
VAR SelectedDate = MAX('Dim Date'[date_key])
VAR AccountClass = SELECTEDVALUE('Dim Account'[classification])
VAR Debits = CALCULATE(
    SUM('Fact General Ledger'[debit_amount]),
    'Fact General Ledger'[transaction_date] <= SelectedDate
)
VAR Credits = CALCULATE(
    SUM('Fact General Ledger'[credit_amount]),
    'Fact General Ledger'[transaction_date] <= SelectedDate
)
RETURN
    IF(
        AccountClass IN {"Liability", "Equity"},
        Credits - Debits,  -- Credit-normal accounts
        Debits - Credits   -- Debit-normal accounts (Assets, Expenses)
    )

// Balance Sheet Category Totals
_GL_AssetBalance =
    CALCULATE([_GL_AccountBalance], 'Dim Account'[classification] = "Asset")

_GL_LiabilityBalance =
    CALCULATE([_GL_AccountBalance], 'Dim Account'[classification] = "Liability")

_GL_EquityBalance =
    CALCULATE([_GL_AccountBalance], 'Dim Account'[classification] = "Equity")
```

### P&L Template Measures

```dax
// Income Categories
_TotalIncome =
    CALCULATE(
        SUM('Fact PL Line'[amount]),
        'Dim Account'[account_type] = "Income"
    )

_CostofGoodsSold =
    CALCULATE(
        SUM('Fact PL Line'[amount]),
        'Dim Account'[account_type] = "Cost of Goods Sold"
    )

_GrossProfit = [_TotalIncome] - [_CostofGoodsSold]

// Expense Categories (individual line items)
_Advertising =
    CALCULATE(
        SUM('Fact PL Line'[amount]),
        'Dim Account'[fully_qualified_name] = "Advertising"
    )

_TotalExpenses =
    CALCULATE(
        SUM('Fact PL Line'[amount]),
        'Dim Account'[account_type] = "Expense"
    )

_NetOperatingIncome = [_GrossProfit] - [_TotalExpenses]

_TotalOtherExpenses =
    CALCULATE(
        SUM('Fact PL Line'[amount]),
        'Dim Account'[account_type] = "Other Expense"
    )

_NetIncome = [_NetOperatingIncome] - [_TotalOtherExpenses]
```

### Balance Sheet HTML Measure

```dax
GL Balance Sheet HTML =
VAR SelectedDate = MAX('Dim Date'[date_key])
VAR TotalAssets = [_BS_TotalAssets_Trend]
VAR TotalLiabilities = [_BS_TotalLiabilities_Trend]
VAR TotalEquity = [_BS_TotalEquity_Trend]
VAR CSS = "
<style>
    .bs-container { font-family: Segoe UI, sans-serif; font-size: 11px; }
    .bs-header { font-weight: bold; background: #f0f0f0; padding: 4px; }
    .bs-account { padding-left: 20px; }
    .bs-total { font-weight: bold; border-top: 1px solid black; }
</style>"
RETURN
    CSS & "<div class='bs-container'>...</div>"
```

---

## Validation & Accuracy

### Balance Sheet Validation (100% Match)

| Account | Our Value | QuickBooks | Status |
|---------|-----------|------------|--------|
| Checking | $1,201.00 | $1,201.00 | ✓ |
| Savings | $800.00 | $800.00 | ✓ |
| Accounts Receivable | $792,248.55 | $792,248.55 | ✓ |
| Inventory Asset | $596.25 | $596.25 | ✓ |
| Undeposited Funds | $4,216,107.29 | $4,216,107.29 | ✓ |
| Original Cost (Truck) | $13,495.00 | $13,495.00 | ✓ |
| Accounts Payable | $2,189,756.67 | $2,189,756.67 | ✓ |
| Mastercard | $157.72 | $157.72 | ✓ |
| Board of Equalization | $370.94 | $370.94 | ✓ |
| Loan Payable | $4,000.00 | $4,000.00 | ✓ |
| Notes Payable | $25,000.00 | $25,000.00 | ✓ |
| Opening Balance Equity | -$9,337.50 | -$9,337.50 | ✓ |
| **Total Assets** | **$5,024,448.09** | **$5,024,448.09** | ✓ |
| **Total Liabilities** | **$2,219,285.33** | **$2,219,285.33** | ✓ |
| **Total Equity** | **$2,805,162.76** | **$2,805,162.76** | ✓ |

### P&L Validation (99.999% Accuracy)

| Category | QuickBooks | Our Data | Variance | Accuracy |
|----------|------------|----------|----------|----------|
| Total Income | $5,011,212.57 | $5,011,216.85 | +$4.28 | 99.9999% |
| Cost of Goods Sold | $1,016,968.00 | $1,016,996.75 | +$28.75 | 99.997% |
| Gross Profit | $3,994,244.57 | $3,994,220.10 | -$24.47 | 99.9994% |
| **Total Expenses** | **$1,176,828.31** | **$1,176,828.31** | **$0.00** | **100%** |
| **Other Expenses** | **$2,916.00** | **$2,916.00** | **$0.00** | **100%** |
| **Net Income** | **$2,814,500.26** | **$2,814,475.79** | **-$24.47** | **99.999%** |

---

## Key Technical Learnings

### 1. Double-Entry Accounting in General Ledger

Every transaction creates balanced debit/credit entries:

```
Invoice:        Debit A/R           $X  |  Credit Income        $X
CustomerPmt:    Debit Cash/UF       $X  |  Credit A/R           $X
Bill:           Debit Expense       $X  |  Credit A/P           $X
BillPayment:    Debit A/P           $X  |  Credit Cash          $X
JournalEntry:   Debit Account1      $X  |  Credit Account2      $X
```

### 2. Opening Balance Equity Sign Convention

Opening Balance Equity is an **unusual equity account**:
- Normal equity accounts: **Credit balance** (positive on BS)
- OBE can have: **Debit balance** when more withdrawals than contributions
- API returns: **Absolute value** (always positive)
- Display: Must show as **negative** when debit balance

```python
# In gold_transformation.py
if account_sub_type == 'OpeningBalanceEquity':
    display_balance = -1 * abs(current_balance)  # Show as negative
```

### 3. GL Opening Balance Reconciliation

When QB API doesn't export certain transactions (Transfers, Tax Payments):

```python
# Formula: Opening Balance = QB CurrentBalance - GL Calculated Balance
# This ensures: GL Transactions + Opening Balance = QB CurrentBalance (100% match)

for each balance_sheet_account:
    gl_balance = sum(debits) - sum(credits)  # or credits - debits for liabilities
    qb_balance = account.current_balance
    if gl_balance != qb_balance:
        create_opening_balance_entry(qb_balance - gl_balance)
```

### 4. Account Balance Calculation Patterns

| Classification | Normal Balance | Calculation |
|----------------|----------------|-------------|
| Asset | Debit | Debits - Credits |
| Expense | Debit | Debits - Credits |
| Liability | Credit | Credits - Debits |
| Equity | Credit | Credits - Debits |
| Revenue | Credit | Credits - Debits |
| OBE (Special) | Can be Debit | Debits - Credits (display as negative) |

### 5. Collation Mismatch with JSON_TABLE

When using MySQL's `JSON_TABLE` to parse JSON columns, output has different collation:

```sql
-- Fix: Add COLLATE to JOIN conditions
JOIN dim_account da ON da.account_id = je_line.account_id COLLATE utf8mb4_unicode_ci
```

---

## Known Limitations

### QuickBooks API Limitations

| Missing Data | Impact | Workaround |
|--------------|--------|------------|
| Transfer transactions | Can't calculate bank transfers directly | Use QB CurrentBalance instead |
| Tax payment transactions | Tax payable calculation incomplete | Use QB CurrentBalance |
| Bank opening balances | Missing from journal entries | Create GL reconciliation entries |
| P&L CurrentBalance | Always $0 (period-based) | Calculate from transactions |

### Workarounds Implemented

1. **Balance Sheet**: Uses QB `CurrentBalance` for accounts missing transaction data
2. **General Ledger**: Creates OpeningBalance entries to reconcile with QB
3. **P&L**: Calculated from transactions (99.999% accuracy achieved)

### Minor Variances Explained

- **Income (+$4.28)**: Line-level `ItemAccountRef` categorization differs slightly from QB internal processing
- **COGS (+$28.75)**: Purchase line items categorized differently
- **Net variance (-$24.47)**: 0.00087% - acceptable for financial reporting

---

## Troubleshooting

### OAuth Token Expired

```
Error: 401 Unauthorized
```

**Solution**: Re-run `quickbooks_explorer.py` to get new tokens. Access tokens expire after 1 hour; refresh tokens after 100 days.

### MySQL Connection Failed

```
Error: Can't connect to MySQL server
```

**Solution**: Ensure MySQL is running and credentials in `db_connection.py` are correct.

### Power BI Data Source Error

```
Error: Unable to connect to data source
```

**Solution**:
1. Transform Data → Data Source Settings
2. Update MySQL connection parameters
3. Enter credentials again

### Collation Error in Silver/Gold

```
Error: Illegal mix of collations
```

**Solution**: Add `COLLATE utf8mb4_unicode_ci` to string comparisons in JOIN conditions.

---

## Roadmap

### Phase 1: Core Financials (Complete)
- [x] QuickBooks API OAuth 2.0 integration
- [x] Medallion Architecture (Bronze/Silver/Gold)
- [x] Profit & Loss statement with 100% expense accuracy
- [x] Balance Sheet with 100% accuracy
- [x] General Ledger with 4,242 double-entry records
- [x] Opening Balance reconciliation

### Phase 2: Advanced Analytics (Complete)
- [x] AR Aging analysis with buckets
- [x] AP Aging analysis with buckets
- [x] SVG KPI cards with sparklines
- [x] Cash Flow Statement with HTML rendering
- [ ] Budget vs Actual analysis
- [ ] 13-week cash flow forecast

### Phase 3: Enterprise Features (Planned)
- [ ] Multi-company support
- [ ] Incremental refresh (delta loads)
- [ ] Automated scheduled refresh
- [ ] Email report distribution
- [ ] Custom financial report builder
- [ ] API for external integrations

---

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Code Style

- Python: Follow PEP 8
- SQL: Use uppercase for keywords
- DAX: Use consistent formatting

---

## Author

**Sulaiman Ahmed**

- GitHub: [@sulaiman013](https://github.com/sulaiman013)
- Email: sulaimanahmed013@gmail.com
- LinkedIn: [Sulaiman Ahmed](https://www.linkedin.com/in/sulaiman-ahmed-/)

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Acknowledgments

- [QuickBooks Online API](https://developer.intuit.com/app/developer/qbo/docs/api/accounting/all-entities/account) - Financial data source
- [Intuit Developer Portal](https://developer.intuit.com/) - API documentation
- [Power BI](https://powerbi.microsoft.com/) - Data visualization platform
- [MySQL](https://www.mysql.com/) - Database platform

---

*Built with QuickBooks Online API, Python, MySQL, and Power BI Desktop*
