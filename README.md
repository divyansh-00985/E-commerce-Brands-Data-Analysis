# E-commerce Brands Data Analysis & Cross-Store Recommendation Strategy

An end-to-end retail data analysis and customer segmentation case study presented to **XPERT**. This project analyzes customer demographics, transaction logs, and product inventories to build lookalike targeting strategies, cross-store recommendation workflows, and a Unified Customer Profile architecture[cite: 2, 4, 6].

---

## 📋 Table of Contents
- [Project Overview](#project-overview)
- [Dataset Schema](#dataset-schema)
- [Key Visual Insights](#key-visual-insights)
- [Strategic Recommendations](#strategic-recommendations)
  - [1. Single-Store Customer Enhancement & Lookalike Modeling](#1-single-store-customer-enhancement--lookalike-modeling)
  - [2. Cross-Store Recommendation Process Flow (Store A ↔ Store B)](#2-cross-store-recommendation-process-flow-store-a--store-b)
  - [3. Unified Customer Profile Architecture (Onboarding Store C)](#3-unified-customer-profile-architecture-onboarding-store-c)
- [Repository Structure](#repository-structure)
- [Tools & Skills Used](#tools--skills-used)

---

## 🎯 Project Overview
Retail brands operating across multi-store networks often sit on siloed transaction data. This project addresses three core business objectives:
1. **Customer Enrichment:** Enhancing single-store data to identify high-value segments and build lookalike audiences[cite: 4].
2. **Cross-Selling:** Designing a data-matching workflow to recommend shared or high-affinity customers between **Store A** and **Store B**[cite: 5].
3. **Network Scalability:** Structuring a **Unified Customer Profile** to instantly match existing network shoppers with a newly onboarded **Store C**[cite: 6].

---

## 🗂️ Dataset Schema
The analysis covers three primary data entities within a retail ecosystem:

| Entity | Key Attributes |
| :--- | :--- |
| **Customer Details** | `Name`, `Email`, `Address`, `Phone No.`, `Total Spent`, `Total Orders` |
| **Product Details** | `Product Name`, `Vendor`, `Price`, `Stock Availability` |
| **Transaction Details** | `Transaction ID`, `Customer ID`, `Date & Time`, `Financial Status`, `Item Quantity/Name/Price`, `Taxes`, `Shipping Method & Charges`, `Payment Method`, `Total Amount Spent` |[cite: 2, 3]

---

## 📊 Key Visual Insights

### 1. Payment Method Distribution
![Payment Method Breakdown](assets/payment_methods.png)
* **Digital Dominance:** **Razorpay** (Cards, UPI, NetBanking, Wallets, PayPal) accounts for the largest share of transactions (~48%), closely followed by **Cash on Delivery (COD)** (~43%), while **manual** payments represent a small fraction (~9%)[cite: 3].
* **Actionable Takeaway:** Offering targeted prepaid discounts on Razorpay can reduce COD return-to-origin (RTO) risks while capitalizing on the most popular checkout channel[cite: 3, 4].

### 2. Monthly Revenue Performance
![Monthly Revenue Trend](assets/monthly_revenue.png)
* **Q1 Peak:** Revenue peaks sharply in **March** (exceeding ₹1,30,000) and **February** (~₹1,25,000), before stabilizing between ₹60,000 and ₹85,000 from May through December[cite: 5].
* **Data Hygiene Note:** A minor `(blank)` timestamp category appears at the tail end of the series, highlighting the need for automated timestamp validation during ETL[cite: 5].

### 3. Order Volume Seasonality
![Order Volume Trend](assets/order_volume.png)
* **Mid-Year Surge:** Transaction volume climbs steadily through Q2 and hits an annual peak of **~85 orders in July**, followed by a sharp drop-off in August (~40 orders) through year-end[cite: 7].
* **Basket Size Contrast:** Comparing July's order peak against March's revenue peak reveals that Q1 generates higher Average Order Value (AOV), whereas July is driven by high-frequency, lower-ticket purchases[cite: 5, 7].

---

## 💡 Strategic Recommendations

### 1. Single-Store Customer Enhancement & Lookalike Modeling
* **Behavioral Segmentation:** Group customers by purchase frequency (frequent vs. occasional buyers) and `Financial Status` to tailor retention vs. acquisition campaigns[cite: 4].
* **Geographic & Channel Enrichment:** Extract city/pincode clusters from `Address` fields for regional targeting and map communication preferences across `Email` and `Phone`[cite: 4].
* **Temporal & Pricing Optimization:** Use `Date & Time` stamps to schedule promotions during peak buying windows and adjust pricing dynamically based on item demand and stock levels[cite: 4].

### 2. Cross-Store Recommendation Process Flow (Store A ↔ Store B)
1. **Consolidate & Clean:** Standardize schemas and remove null/duplicate entries across both stores[cite: 5].
2. **Entity Resolution:** Match overlapping users using deterministic identifiers (`Email`, `Phone Number`, `Name`)[cite: 5].
3. **Affinity & Spend Benchmarking:** Identify customers active in both stores, compare cross-store `Total Spent`, and analyze shared `Vendor` preferences[cite: 5].
4. **Targeted Outreach:** Deploy personalized cross-store offers via each customer's preferred communication channel and geographic region[cite: 5].

### 3. Unified Customer Profile Architecture (Onboarding Store C)
To solve the cold-start problem when **Store C** joins the network, customer records are unified into eight core modules:
* **Identity & Location:** `Customer ID`, `Name`, `Email`, `Phone`, `Address` (unique cross-store resolution & regional targeting)[cite: 6].
* **Purchase & Financial Capacity:** `Total Spent`, `Total Orders`, `Transaction IDs`, `Financial Status` (LTV scoring & tiering)[cite: 6].
* **Product & Vendor Affinity:** `Product Names`, `Categories`, `Vendor Preferences` (matching shoppers to Store C's catalog)[cite: 6].
* **Checkout & Sensitivity Metrics:** `Payment Method`, `Shipping Method/Charges`, `Taxes`, `Stock Availability` (friction-free checkout & price-sensitivity modeling)[cite: 6].

---

## 📁 Repository Structure
```text
├── assets/                  # Exported PNG charts from the analysis
├── data/                    # Anonymized sample dataset (CSV/XLSX)
├── workbooks/               # Excel pivot tables and data cleaning sheets
├── Store Report.pdf         # Full presentation deck
└── README.md                # Project documentation
