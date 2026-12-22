# Supply Chain Analysis: Improving OTIF Performance & Optimizing Logistics Costs

**An End-to-End Data Analytics Project | Python & Power BI**

> How can a distributor improve delivery reliability, identify supply chain bottlenecks, and optimize logistics costs?

This project explores supply chain performance through an end-to-end data analytics approach, focusing on **On-Time In-Full (OTIF) performance, delivery delays, supplier reliability, transportation efficiency, and freight cost optimization.**

Using a synthetic dataset of 75,300 transaction rows, I conducted data cleaning, exploratory data analysis (EDA), KPI evaluation, and business performance analysis to uncover operational inefficiencies and develop data-driven recommendations.

The analysis revealed an overall OTIF performance of **71.7%**, indicating that nearly 3 out of 10 orders failed to meet both on-time and in-full delivery expectations.

The ultimate goal is to identify opportunities to improve supply chain reliability from the existing 71.7% OTIF baseline toward a proposed target of 80%.

---

## Table of Contents

- [Project Overview](#-project-overview)
- [Business Context & Problem Statement](#-business-context--problem-statement)
- [Business Questions & Objectives](#-business-questions--objectives)
- [Dataset Overview](#-dataset-overview)
- [Tools & Techniques](#-tools--techniques)
- [Analytical Methodology](#-analytical-methodology)
- [Data Preparation](#-data-preparation)
- [Key Performance Indicators](#-key-performance-indicators)
- [Key Findings & Insights](#-key-findings--insights)
- [Business Recommendations](#-business-recommendations)
- [Dashboard & Visualization](#-dashboard--visualization)
- [Project Limitations](#-project-limitations)
- [Potential Improvements](#-potential-improvements)

---

## Project Overview

| Project Information | Details |
|---|---|
| Project Name | Supply Chain Analysis |
| Project Type | End-to-End Data Analytics |
| Industry | Supply Chain & Logistics |
| Dataset | Synthetic Supply Chain Transaction Data |
| Data Period | January 2025 – August 2026 |
| Initial Dataset | 75,300 rows |
| Unique Orders | 30,158 |
| Warehouses | 5 |
| Destination Provinces | 14 |
| Suppliers | 12 |
| Transportation Modes | 4 |
| Tools | Python, Power BI |
| Primary KPI | On-Time In-Full (OTIF) |

**Project Scope:**

1. Understand supply chain operational performance.
2. Identify the primary drivers of delivery delays and incomplete orders.
3. Evaluate transportation mode, carrier, and supplier performance.
4. Investigate seasonal fluctuations in delivery performance.
5. Analyze freight costs relative to order value.
6. Translate analytical findings into actionable business recommendations.

---

## Business Context & Problem Statement

The business scenario involves a multi-category distributor operating across several warehouses, suppliers, and delivery destinations.

Despite its operational scale, the company faces challenges in maintaining consistent delivery performance.

The initial analysis identified an overall OTIF rate of only **71.7%**, suggesting significant room for improvement in order fulfillment and delivery reliability.

The business needs to understand:

- Why are orders frequently delivered late?
- Which transportation modes and suppliers contribute most to poor performance?
- Does peak-season demand affect delivery reliability?
- Where can logistics costs be optimized without compromising service quality?

As a Data Analyst, my role was to transform raw transaction data into meaningful business insights that could support operational decision-making.

### Project Targets

The following targets were proposed as improvement objectives:

| KPI | Proposed Target |
|---|---|
| Overall OTIF | Improve from 71.7% toward 80% |
| Sea Freight Lead Time | Reduce by 3 days |
| Freight Cost Ratio | Below 1% of order value |

*These are proposed business targets, not achieved results.*

---

## Business Questions & Objectives

The analysis was structured around four main business questions:

**1. How well is the supply chain performing?**

- What is the overall OTIF rate?
- How do On-Time and In-Full performance compare?
- Where are the biggest fulfillment gaps?

**2. Which operational factors affect delivery performance?**

- Which transportation modes have the lowest OTIF?
- Which carriers and suppliers perform poorly?
- How do delivery delays relate to OTIF and fulfillment rates?

**3. Does seasonality influence supply chain performance?**

- Does delivery performance deteriorate during November–December?
- How does increased order volume affect operational reliability?

**4. Where can logistics costs be optimized?**

- Which transportation modes have relatively high freight costs?
- Are there opportunities to shift shipments to more cost-efficient alternatives?

---

## Dataset Overview

The project uses a synthetic supply chain dataset containing 35 columns and approximately 75,300 initial transaction rows.

Each row represents one order line, identified by a unique `Order_Line_ID`.

### Dataset Dimensions

| Data Category | Number of Columns |
|---|---:|
| Dimensions | 12 |
| Datetime Fields | 4 |
| Metrics | 10 |
| KPI Fields | 9 |
| **Total** | **35** |

### Data Quality Challenges

The initial dataset required extensive preparation due to several quality issues:

- 300 duplicate records.
- 19,500 missing or placeholder cells.
- 9,375 dates with inconsistent formatting.
- Numeric values stored as text.
- Inconsistent categorical naming conventions.
- Extreme values in freight costs, quantities, and inventory.

These challenges made data preparation an essential part of the analytical process.

---

## Tools & Techniques

| Tool | Application |
|---|---|
| Python | Data cleaning, manipulation, feature engineering, and EDA |
| Power BI | KPI monitoring, data visualization, and interactive dashboard development |

**Analytical techniques:**

- Data quality assessment
- Data cleaning and transformation
- Missing-value treatment
- Outlier analysis
- Feature engineering
- Descriptive analytics
- Diagnostic analytics
- Correlation analysis
- Pareto analysis
- KPI analysis
- Business recommendations

---

## Analytical Methodology

The project followed an end-to-end analytical workflow:

### 1. Business Understanding

Defined the business context, operational challenges, analytical objectives, and proposed performance targets.

### 2. Data Understanding

Explored the dataset structure, data types, business dimensions, KPI fields, and data quality issues.

### 3. Data Preparation

Cleaned and transformed the raw dataset to ensure consistency and analytical usability.

### 4. Exploratory Data Analysis (EDA)

Investigated distributions, outliers, trends, relationships, and operational performance across different supply chain dimensions.

### 5. Dashboard Development

Developed a Power BI dashboard to communicate key performance indicators and operational insights.

### 6. Recommendations

Translated analytical findings into prioritized recommendations aimed at improving delivery reliability and logistics efficiency.

---

## Data Preparation

Data preparation was performed using Python.

The dataset was transformed from 75,300 raw rows into **74,348 analysis-ready rows**.

### A. Data Cleaning

- Removed 300 duplicate records.
- Standardized inconsistent date formats.
- Removed currency (`Rp`) and weight (`Kg`) text units from numeric fields.
- Replaced placeholder values with `Unknown`.
- Removed 652 records with missing `Order_Date`.

### Data Manipulation

- Converted currency strings into numeric values.
- Handled missing values using relationships between relevant columns.
- Corrected anomalous and negative values.
- Standardized geographical names and categorical values.
- Estimated missing distance and weight values using median-based approaches.

### Feature Engineering

Created or recalculated analytical features, including:

| Feature | Description |
|---|---|
| `Backorder_Qty` | Derived from negative inventory values |
| `Lead_Time` | Recalculated using median-based logic |
| `OTIF` | Calculated from On-Time and In-Full indicators |
| `Order_Month` | Extracted from order dates for monthly analysis |
| `Peak_Season_Flag` | Identifies November–December transactions |
| `Freight_Cost_Percentage` | Freight cost relative to order value |

These transformations established a consistent foundation for evaluating supply chain performance.

---

## Key Performance Indicators (KPIs)

The analysis focused on the following operational and financial indicators:

| KPI | Purpose |
|---|---|
| OTIF | Measures whether orders are delivered on time and in full |
| On-Time Rate | Measures delivery punctuality |
| In-Full Rate | Measures order fulfillment completeness |
| Lead Time | Measures delivery duration |
| Delay Days | Quantifies delivery delays |
| Fill Rate | Evaluates inventory fulfillment |
| Freight Cost | Measures transportation expenses |
| Freight Cost % | Measures freight cost relative to order value |
| Defect Rate | Monitors product quality performance |

---

## Key Findings & Insights

The analysis uncovered several important supply chain performance gaps.

### 1. Delivery Delays Are the Main Contributor to Low OTIF

<ins>Overall OTIF: 71.7%</ins>

| Performance Metric | Result |
|---|---:|
| On-Time Rate | 78.3% |
| In-Full Rate | 91.5% |
| Overall OTIF | 71.7% |

The comparison indicates that delivery punctuality is a more significant performance gap than order completeness.

While most orders are fulfilled in full, a considerable proportion fail to arrive on time.

**Business implication:** Improving delivery reliability should be a primary operational priority.

### 2. Sea Transportation Has the Lowest OTIF Performance

| Transportation Mode | OTIF |
|---|---:|
| Sea | 61.9% |
| Air | 80.3% |

Sea transportation recorded the lowest OTIF performance, at 61.9%.

Its average lead time reached approximately 14.2 days, around twice that of other transportation modes.

**Business implication:** Sea shipments require better lead-time planning, more realistic delivery commitments, and stronger carrier performance monitoring.

### 3. Peak Season Creates Additional Operational Pressure

November–December showed weaker delivery performance compared with the overall baseline.

- Peak-season OTIF was reported at 64.1% in the key findings.
- Order volume increased by approximately 7%.
- Another presentation analysis reported peak-season OTIF at 65.8%.

Both figures indicate weaker performance during the peak period, although the exact peak-season KPI should be reconciled before operational reporting.

**Business implication:** Demand increases during peak season may create additional pressure on transportation capacity and fulfillment operations.

### 4. Supplier Performance Is Uneven

Three suppliers recorded particularly low OTIF performance:

| Supplier | OTIF |
|---|---:|
| Garda Sparepart | 57.2% |
| Sumber Boga | 61.2% |
| Mode Nusantara | 62.8% |

All three suppliers performed below 70% OTIF.

**Business implication:** Supplier-specific performance monitoring and corrective action plans could help improve overall supply chain reliability.

### 5. Transportation Costs Present Optimization Opportunities

Freight cost as a percentage of order value differed considerably between transportation modes.

| Transportation Mode | Freight Cost / Order Value |
|---|---:|
| Air | 4.98% |
| Rail | 0.80% |

Air transportation had a substantially higher freight cost ratio than rail.

**Business implication:** Non-urgent FMCG shipments could be evaluated for alternative transportation options, provided delivery requirements and operational feasibility are maintained.

### 6. Delivery Delays Have a Negative Relationship with OTIF

The correlation analysis indicated:

- Delay Days have a negative relationship with On-Time performance.
- Delay Days also have a negative relationship with OTIF.
- Fill Rate has a positive relationship with In-Full performance.

**Business implication:** Reducing delivery delays and improving fulfillment planning are important areas for operational improvement.

*Note: Correlation indicates statistical relationships, not proof of causation.*

---

## Business Recommendations

Based on the analytical findings, four recommendations were developed.

### Priority 1: Strengthen Sea Freight Planning

**Problem:** Sea transportation has the lowest OTIF at 61.9%, with an average lead time of 14.2 days.

**Recommended actions:**
- Add a 3-day buffer to sea freight delivery commitments.
- Establish clearer carrier Service Level Agreements (SLAs).
- Monitor lead-time deviations and carrier reliability.
- Evaluate alternative transportation arrangements where necessary.

**Expected direction:** More realistic delivery commitments and improved delivery reliability.

### Priority 2: Implement Supplier Performance Scorecards

**Problem:** Three suppliers recorded OTIF below 70%.

**Recommended actions:**
- Develop regular supplier performance scorecards.
- Monitor OTIF and delivery consistency.
- Establish corrective action plans for underperforming suppliers.
- Conduct periodic supplier performance reviews.

**Target suppliers:**
- Garda Sparepart
- Sumber Boga
- Mode Nusantara

**Expected direction:** Better supplier accountability and more consistent order fulfillment.

### Priority 3: Develop a Peak-Season Supply Chain Strategy

**Problem:** OTIF deteriorates during November–December as order volume increases.

**Recommended actions:**
- Prepare safety stock before peak season.
- Forecast demand and inventory requirements.
- Secure additional carrier capacity.
- Monitor fulfillment and delivery performance more frequently.

**Expected direction:** Reduced operational pressure and better delivery performance during periods of increased demand.

### Priority 4: Optimize Transportation Mode Allocation

**Problem:** Air freight has a considerably higher freight cost ratio than rail.

**Recommended actions:**
- Identify non-urgent FMCG shipments currently transported by air.
- Evaluate the feasibility of shifting eligible shipments to rail or land transportation.
- Consider delivery urgency, lead time, and transportation availability.
- Monitor the impact of transportation changes on total logistics costs and OTIF.

**Expected direction:** Lower transportation expenses without compromising service requirements.

---

## Dashboard & Visualization

The project includes a Power BI dashboard designed to communicate supply chain performance and support business monitoring.

The dashboard translates the analytical results into visual insights, helping stakeholders evaluate operational performance and identify areas requiring attention.

**Dashboard focus areas:**
- Overall supply chain KPI performance.
- OTIF and fulfillment performance.
- Transportation mode comparison.
- Supplier performance.
- Monthly and seasonal trends.
- Logistics cost analysis.

![Supply Chain Analysis Dashboard]
---<img width="934" height="552" alt="OTIF Performance Dashboard" src="https://github.com/user-attachments/assets/668ee18c-515f-4d39-83fe-3f124e4ea9ed" />


## Project Limitations

Several limitations should be considered when interpreting the results:

1. **Synthetic Dataset:** The analysis uses synthetic transaction data and may not fully represent the complexity of real-world supply chain operations.

2. **Imputed Financial Values:** Some currency and freight cost values were recalculated using formulas and require further validation.

3. **Combined Monthly Trends:** Monthly performance trends combine observations from 2025 and 2026, which may obscure year-over-year differences.

4. **Correlation vs. Causation:** Correlation analysis identifies relationships between variables but does not establish causal effects.

5. **Unknown Supplier Records:** Transactions categorized as `Unknown` could not be mapped to specific suppliers.

6. **Data Imputation:** Missing-value treatment and outlier corrections may influence the resulting analytical metrics.

---

## Potential Improvements & Next Steps

Further analysis could expand the project's business value through:

- Sensitivity analysis to evaluate the impact of different missing-value imputation methods.
- Year-over-year performance comparison between 2025 and 2026.
- Quantification of delivery delay costs in Indonesian Rupiah.
- Anomaly detection for unusual freight charges and duplicate orders.
- More detailed supplier and carrier performance monitoring.
- Further investigation into the relationship between inventory availability and fulfillment performance.

---

