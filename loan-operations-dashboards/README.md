# Loan Operations & Analytics Dashboards

## Overview
A suite of Power BI dashboards built during a Data Analytics internship at a fintech/NBFC company, designed to track loan disbursement, collections, compliance (CKYC), and product-level performance across co-lending partnerships covering a large-scale loan portfolio spanning multiple banking partners and states.

> **Note:** All figures, account numbers, company names, and other identifying details shown in the screenshots below have been blurred/masked to protect confidential business information. These are shared solely to demonstrate dashboard design, data modeling, and analytical approach.

## Business Problem
The operations and compliance teams needed a centralized way to monitor loan performance, flag compliance gaps, and track collections across states and banking partners — without manually compiling reports from raw transactional data each time.

## Tools & Techniques
- **Power BI** — DAX measures, Power Query for data transformation, interactive slicers and drill-throughs
- **Excel** — Pivot Tables for pre-analysis and validation
- Data cleaning, preprocessing, and integration on large-scale financial and compliance datasets
- State-wise and branch-wise data modeling for operational reporting

---

## Dashboards

### 1. Co-Lending Dashboard
Tracks disbursed loan amounts by financial year, branch, and mode of transaction, and shows the co-lending share split between banking partners.

![Co-Lending Dashboard](loan-operations-dashboards/Co_lending_dashboard.jpg)

**Key Insight:** Disbursement volume showed a sharp upward trend year-over-year, with a small set of branches driving a disproportionate share of total disbursement.

---

### 2. Audit Irregularity Dashboard
Flags and quantifies irregularities identified during audits across states, tracking total irregularity amount, pending resubmissions, and pending audit confirmations over time.

![Audit Irregularity Dashboard](loan-operations-dashboards/audit_irregularity_dashboard.jpg)

**Key Insight:** A small number of states accounted for the majority of flagged irregularities, helping the compliance team prioritize follow-up efforts.

---

### 3. Gold Loan Product Analysis Dashboard
Analyzes outstanding gold loan amounts by financial year, scheme, and state, alongside weight-based metrics (gross weight, net weight, eligible weight).

![Gold Loan Product Analysis Dashboard](loan-operations-dashboards/Gold_loan_product_dashboard.jpg)

**Key Insight:** Outstanding balances scaled significantly in recent financial years, with a few loan schemes contributing the bulk of total outstanding value.

---

### 4. Balance Confirmation Dashboard (v1)
Tracks disbursed amounts, bank share, and loan status (disbursed/closed) across states and financial years, supporting balance confirmation reconciliation with banking partners.

![Balance Confirmation Dashboard v1](loan-operations-dashboards/Balance_confirmation_v1.jpg)

---

### 5. Balance Confirmation Dashboard (v2)
A refined iteration of the balance confirmation view, adding Total POS (Principal Outstanding) and TOS tracking, account status breakdown (closed vs. live), and sanction limit summaries.

![Balance Confirmation Dashboard v2](loan-operations-dashboards/Balance_confirmation_v2.jpg)

**Key Insight:** Iterating on the original design to separate POS/TOS tracking made it easier for the finance team to reconcile live vs. closed accounts at a glance.

---

### 6. Other Loan Product Analysis Dashboard
Extends product analysis beyond gold loans — tracking outstanding amounts by region, interest and charges breakdown, and loan amount by product line across a multi-year historical window.

![Other Loan Product Analysis Dashboard](loan-operations-dashboards/Other_loan_dashboard.jpg)

---

### 7. Compliance Status Tracking Dashboard
Monitors KYC compliance status — pending vs. received — by branch and by number of days since disbursement, helping the team identify bottlenecks in compliance completion.

![Compliance Status Tracking Dashboard](loan-operations-dashboards/CKYC_status_tracking_dashboard.jpg)

**Key Insight:** Identified specific branches with consistently high pending-compliance counts, which informed a targeted follow-up process to speed up closure.

---

## Skills Demonstrated
- End-to-end dashboard design: from raw data cleaning to final stakeholder-ready visuals
- DAX measure creation for dynamic KPIs (totals, percentages, share calculations)
- Multi-page, filter-driven dashboard architecture (state, financial year, account status slicers)
- Iterative design improvement (see Balance Confirmation v1 → v2)
- Translating compliance and financial data into actionable business insights
