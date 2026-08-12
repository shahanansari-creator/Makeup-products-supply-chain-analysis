# Makeup-products-supply-chain-analysis

# 💄 Supply Chain Analytics for Makeup & Beauty Products

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-1.5%2B-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

A comprehensive data analysis and visualization project evaluating end-to-end supply chain performance for a **Fashion & Beauty startup**. This project analyzes product profitability, supplier reliability, shipping efficiency, manufacturing costs, and quality control metrics to drive data-driven operational decisions.

---

## 📌 Executive Summary

> [!IMPORTANT]
> **Key Quality Risk:** **77%** of inspected products were flagged as either **"Fail"** or **"Pending"**, identifying an urgent quality assurance bottleneck.

| Metric | Value |
| :--- | :--- |
| **Total Revenue Generated** | **₹5,77,604.82** |
| **Total Units Sold** | **46,099** |
| **Dataset Scope** | **100 SKUs** across **24 Features** |
| **Top Performing Supplier** | **Supplier 1** *(Shortest lead time & lowest defect rate)* |
| **Optimal Logistics Carrier** | **Carrier B** *(Best balance of cost & delivery speed)* |

---

## 📊 Dataset Overview

The dataset tracks **24 supply chain metrics** across cosmetics, skincare, and haircare product lines:

| Category | Features Included |
| :--- | :--- |
| **🛒 Product & Sales** | `Product Type`, `SKU`, `Price`, `Availability`, `Number of products sold`, `Revenue generated` |
| **👥 Demographics & Inventory** | `Customer demographics`, `Stock levels`, `Order quantities` |
| **🚚 Logistics & Transport** | `Shipping times`, `Shipping carriers`, `Shipping costs`, `Transportation modes`, `Routes`, `Costs` |
| **🏭 Supplier & Location** | `Supplier name`, `Location`, `Lead time`, `Production volumes` |
| **🔬 Manufacturing & QA** | `Manufacturing lead time`, `Manufacturing costs`, `Inspection results`, `Defect rates` |

---

## 🔍 Key Insights & Findings

### 1. 🎯 Revenue & Demographics
* Revenue correlates closely with sales volumes across targeted customer demographic groups across **Skincare**, **Haircare**, and **Cosmetics**.

### 2. 🏭 Supplier Performance
* **Supplier 1** significantly outperformed all competitors by maintaining the shortest average lead times alongside the lowest product defect rates.

### 3. 📦 Logistics & Carrier Efficiency
* **Carrier B** proved to be the most cost-effective and timely shipping partner across primary transportation modes and routes.

### 4. ⚠️ Quality Control Risk
* Batch inspection analysis revealed that **77%** of products fall under **"Fail"** or **"Pending"**, pointing to major bottlenecks on manufacturing lines.

---

## 📈 Visualizations Produced

The automated Python script (`supply_chain_analysis.py`) generates 11 detailed visual charts:

* 📊 **Revenue & Sales Breakdown:** Bar charts analyzing revenue and units sold by `Product Type` and `Customer Demographics`.
* 💰 **Pricing Elasticity:** Scatter plot examining `Price` vs. `Revenue generated`.
* 🏭 **Supplier Benchmarking:** Dual-axis/grouped comparisons of supplier lead times vs. defect rates.
* 🚚 **Carrier & Route Costing:** Cost and delivery time breakdowns across shipping carriers and routes.
* 🔬 **Quality Assurance Map:** Scatter plot of `Manufacturing costs` vs. `Defect rates` categorized by `Inspection results`.
* 🥧 **Inspection Status Distribution:** Pie chart breaking down pass/fail/pending rates.
* 📍 **Geographic Performance:** Regional analysis comparing revenue and lead times across cities *(e.g., Mumbai, Kolkata)*.
* 🗺️ **Correlation Matrix:** Seaborn heatmap highlighting relationships across all numeric variables.
* 📦 **Inventory Dynamics:** Comparison of `Order quantities` against existing `Stock levels`.

---

## 📁 Repository Structure

```text
├── 📜 supply_chain_analysis.py    # Python script (Pandas, Matplotlib, Seaborn)
├── 📊 supply_chain_data.csv        # Makeup products supply chain dataset
├── 📄 Supply_Chain_Report.docx     # Executive project report (with detailed metrics)
└── 📘 README.md                    # Project documentation

---
## How to Run
Run in Google Colab
Open Google Colab.

Create a new notebook.

Upload supply_chain_data.csv:

from google.colab import files
uploaded = files.upload()


💡 Strategic Recommendations
Audit Quality Control: Initiate an immediate review of manufacturing facilities to reduce the high 77% non-pass rate in batch inspections.

Consolidate Shipping: Shift higher volume to Carrier B and renegotiate pricing tiers with slower, higher-cost carriers.

Scale Supplier 1: Reallocate primary production orders to Supplier 1 while establishing stricter SLA penalties for underperforming vendors.
