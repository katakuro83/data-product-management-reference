# Data Product Management – Reference Case Study

> A practical portfolio example showing how a Data Product Manager can frame a business problem, define product requirements, validate feasibility, and deliver an initial data product.

**Case study:** E-commerce Order Performance Data Product  
**Status:** Reference example / illustrative case study  
**Domain:** E-commerce · Commercial Analytics · Data & Analytics  
**Example technology stack:** Snowflake · dbt · Apache Airflow · SQL · BI tool

---

## 1. Overview

This repository contains four example product artefacts that demonstrate a structured approach to taking a data product from an initial business need to a defined minimum viable product (MVP):

1. **BRD – Business Requirements Document:** why the business needs the product and what outcomes it expects.
2. **PRD – Product Requirements Document:** what the product must do, who it serves, and how success will be measured.
3. **PoC – Proof of Concept:** how key assumptions and technical feasibility can be tested before committing to a full build.
4. **MVP – Minimum Viable Product:** the smallest usable release that delivers measurable value and creates a foundation for iteration.

The documents are connected and use one consistent fictional business scenario. They are examples for learning and portfolio demonstration, not documents from a real company.

## 2. Business scenario

An online retailer receives order and customer data from multiple operational systems. Commercial teams spend too much time reconciling spreadsheets and cannot consistently answer basic questions about order volume, revenue, product performance, and customer activity.

The proposed **Order Performance Data Product** provides trusted, documented, and reusable order-level data for commercial reporting and analysis.

## 3. Product at a glance

| Item | Definition |
|---|---|
| Product name | Order Performance Data Product |
| Primary users | Sales Operations, Commercial Analysts, Finance, BI Analysts |
| Business owner | Head of Commercial Operations (illustrative) |
| Product owner | Data Product Manager |
| Core domain | Orders, customers, products, dates |
| Primary value | Consistent, trusted view of order performance |
| Initial delivery | Curated dimensional data model and certified BI dataset |
| Illustrative platform | Snowflake + dbt + Airflow |

## 4. Artefacts

| Artefact | Purpose | File |
|---|---|---|
| BRD | Business context, objectives, scope, stakeholders, benefits | [`docs/01_BRD.md`](docs/01_BRD.md) |
| PRD | Users, requirements, data product capabilities, metrics, acceptance criteria | [`docs/02_PRD.md`](docs/02_PRD.md) |
| PoC | Feasibility questions, experiment design, evidence, decision | [`docs/03_POC.md`](docs/03_POC.md) |
| MVP | Release scope, user journey, delivery plan, launch criteria | [`docs/04_MVP.md`](docs/04_MVP.md) |

## 5. How the artefacts fit together

```text
Business problem
      |
      v
     BRD  ---- Why should we solve this?
      |
      v
     PRD  ---- What should the data product provide?
      |
      v
     PoC  ---- Can the riskiest assumptions be validated?
      |
      v
     MVP  ---- What is the smallest valuable release?
      |
      v
Measure adoption, value, quality and reliability
      |
      +----> Iterate the product roadmap
```

## 6. Illustrative target data flow

```text
Operational sources
 (orders, customers, products)
          |
          v
   Snowflake RAW layer
          |
          v
    dbt STAGING layer
 (standardised, typed, deduplicated)
          |
          v
  ANALYTICS / MARTS layer
  - fct_orders
  - dim_customers
  - dim_products
  - dim_date
          |
          v
 Certified dataset / BI dashboard
          |
          v
 Commercial and finance decisions
```

The example follows a simple dimensional model. The proposed fact table grain is **one row per order line item**. Revenue calculations, refunds, discounts, tax, and currency treatment must be explicitly agreed before production use.

## 7. Product management principles demonstrated

- Start with a business problem and measurable outcomes, not a technology choice.
- Distinguish business requirements from product and technical requirements.
- Identify users, decisions, ownership, and data consumers.
- Validate high-risk assumptions before scaling delivery.
- Define data quality, freshness, lineage, access, and support expectations.
- Keep the MVP intentionally small while making it genuinely usable.
- Measure adoption and business outcomes after launch.

## 8. Important assumptions and limitations

All company details, stakeholder roles, targets, sample volumes, timelines, and benefits in this repository are **fictional and illustrative**. They should be replaced with discovery findings in a real engagement.

This reference case does not claim that the product has been implemented or that the proposed targets have been achieved. The PoC and MVP sections describe a proposed approach and example acceptance criteria.

## 9. Suggested portfolio walkthrough

When presenting this case study in an interview:

1. Explain the business problem and the decisions the product supports.
2. Show how the BRD turns the problem into outcomes and scope.
3. Explain how the PRD defines users, requirements, metrics, and service expectations.
4. Describe which uncertainties the PoC is designed to resolve.
5. Explain why the MVP excludes non-essential features and how success will be measured.

---

*Created as an illustrative Data Product Management portfolio case study.*

