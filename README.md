# Retail360 Consulting Proposal & Plan — SCST1133

- **Course:** SCST1133 Data Engineering Ecosystem (Section 02, UTM)
- **Student:** Nur Hazirah Fatini Binti Rashid (A26CS0297)
- **Group / Mode:** S02-G7 (Individual initial setup; pending full group discussion)
- **Aligned CLOs:** CLO1, CLO2, CLO3

## Overview
Repository for the **Retail360** consulting proposal and implementation plan, covering requirement framing, milestone sequencing, and scope trade-offs for a data engineering and analytics solution. Currently initialized with individual preparation notes and tracking logs ahead of group discussion.

## Deliverables & Links
- **Consulting Proposal & Plan:** 
- **Activity Log:** [`ACTIVITY_LOG.md`](./ACTIVITY_LOG.md)
- **E-Portfolio:** [https://hazirahfatini.github.io](https://hazirahfatini.github.io)

# Retail360 — End-to-End Analytics & Data Pipeline Consulting Proposal

**Course:** SCST1133 Data Engineering Ecosystem (Section 02, UTM)  
**Group:** Group 7  
**Status:** Initial Framework Draft (Individual Preparation — Pending Full Group Alignment)  
**Individual Progress Log:** [View ACTIVITY_LOG.md](./ACTIVITY_LOG.md)

---

## 1. Project Overview & Business Problem
Retail360 operates across multiple retail touchpoints where sales transactions, inventory records, and customer profiles are stored in fragmented operational systems. This leads to delayed reporting, inconsistent stock visibility, and manual data reconciliation.

This consulting proposal outlines a modular, scalable **end-to-end data engineering architecture** to unify retail data sources, enforce data quality guardrails, and deliver reliable Business Intelligence (BI) reporting for operational and management decisions.

---

## 2. Core Objectives
- **Centralize Multi-Source Retail Data:** Consolidate Point-of-Sale (POS), inventory, and customer datasets into a unified analytical environment.
- **Automate Cleaning & Transformation:** Replace manual spreadsheet processing with repeatable ETL/ELT pipelines and standardized schemas.
- **Ensure Data Quality & Reliability:** Implement schema validation, deduplication, and freshness checks before data reaches BI dashboards.
- **Enable Decision-Oriented Analytics:** Support store-level sales tracking, inventory turnover analysis, and customer purchasing insights.

---

## 3. Data Sources & Ingestion Scope
| Source System | Key Entities / Data | Ingestion Pattern |
| :--- | :--- | :--- |
| **POS / Sales Transactions** | Receipts, line items, store ID, timestamps, payment totals | Daily / scheduled batch ingestion |
| **Inventory & Product Catalog** | SKU details, categories, stock levels, supplier info | Scheduled batch sync |
| **Customer & Loyalty** | Customer profiles, membership tiers, purchase history | Incremental batch updates |

---

## 4. Proposed End-to-End Architecture Flow
```text
[Operational Sources: POS · Inventory · CRM]
                    │
                    ▼
        [1. Ingestion & Raw Staging]
                    │
                    ▼
   [2. Transformation & Dimensional Modeling]
      (Cleaning · Deduplication · Star Schema)
                    │
                    ▼
      [3. Data Quality & Governance Checks]
     (Schema Validation · Null/Anomaly Rules)
                    │
                    ▼
        [4. Analytics & BI Serving Layer]
     (Sales Dashboards · Inventory Reporting)
