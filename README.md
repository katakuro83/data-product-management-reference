# Data Product Management — Reference Case Study

> A practical portfolio example showing how a Data Product Manager can frame a business problem, define product requirements, validate feasibility, coordinate stakeholders, and design an initial data product.

**Case study:** E-commerce Order Performance Data Product  
**Status:** Reference example / illustrative case study  
**Domain:** E-commerce · Commercial Analytics · Data & Analytics  
**Example technology stack:** Snowflake · dbt · Apache Airflow · SQL · BI tool

---

## 1. Overview

This repository contains a connected set of example Data Product Management artefacts for a fictional online retailer. The case study follows the product from business problem definition through product planning, governance, technical design, and proposed MVP scope.

These documents are learning and portfolio examples. They are not documents from a real company, and they do not claim that a product has been implemented or launched.

## 2. Business scenario

An online retailer receives order and customer data from multiple operational systems. Commercial teams spend too much time reconciling spreadsheets and cannot consistently answer questions about order volume, revenue, product performance, and customer activity.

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

## 4. Artefact catalogue

### Product definition and delivery

| # | Artefact | Purpose | File |
|---:|---|---|---|
| 01 | BRD — Business Requirements Document | Business context, objectives, scope, stakeholders, benefits | [01_BRD.md](docs/01_BRD.md) |
| 02 | PRD — Product Requirements Document | Users, requirements, data capabilities, metrics, acceptance criteria | [02_PRD.md](docs/02_PRD.md) |
| 03 | PoC — Proof of Concept | Feasibility questions, experiment design, evidence, decision | [03_POC.md](docs/03_POC.md) |
| 04 | MVP — Minimum Viable Product | Release scope, user journey, delivery plan, launch criteria | [04_MVP.md](docs/04_MVP.md) |

### Product management and governance

| # | Artefact | Purpose | File |
|---:|---|---|---|
| 05 | Stakeholder Map | Identify stakeholders, influence, interest, decision owners, and engagement | [05_STAKEHOLDER_MAP.md](docs/05_STAKEHOLDER_MAP.md) |
| 06 | Product Roadmap | Communicate outcome-based priorities, sequencing, dependencies, and review points | [06_PRODUCT_ROADMAP.md](docs/06_PRODUCT_ROADMAP.md) |
| 07 | RACI Matrix | Clarify who is Responsible, Accountable, Consulted, and Informed | [07_RACI_MATRIX.md](docs/07_RACI_MATRIX.md) |
| 08 | Data Product Canvas | Summarise users, problem, value proposition, data, ownership, and assumptions | [08_DATA_PRODUCT_CANVAS.md](docs/08_DATA_PRODUCT_CANVAS.md) |
| 09 | KPI Framework | Define how business value, adoption, data trust, and reliability may be measured | [09_KPI_FRAMEWORK.md](docs/09_KPI_FRAMEWORK.md) |
| 10 | User Stories & Backlog | Translate user needs into prioritised, testable backlog items | [10_USER_STORIES_BACKLOG.md](docs/10_USER_STORIES_BACKLOG.md) |

### Data and architecture

| # | Artefact | Purpose | File |
|---:|---|---|---|
| 11 | Data Contract | Define producer-consumer expectations for schema, quality, freshness, access, and change | [11_DATA_CONTRACT.md](docs/11_DATA_CONTRACT.md) |
| 12 | Architecture Decision Records (ADRs) | Document the context, options, rationale, and consequences of design decisions | [12_ARCHITECTURE_DECISION_RECORDS.md](docs/12_ARCHITECTURE_DECISION_RECORDS.md) |

## 5. How the artefacts fit together

```text
Business problem and expected outcomes
                 |
                 v
          BRD — Why solve it?
                 |
                 v
          Data Product Canvas
          Stakeholder Map
                 |
                 v
          PRD — What is needed?
                 |
        +--------+---------+
        |                  |
        v                  v
 User Stories &        KPI Framework
 Product Backlog       — How measure value?
        |
        v
 Stakeholder alignment + RACI
        |
        v
 PoC — Can key assumptions be validated?
        |
        v
 ADRs + Data Contract
 — How will the solution and data expectations be governed?
        |
        v
 MVP — What is the smallest valuable release?
        |
        v
 Product Roadmap — What comes next?
        |
        v
 Measure, learn, prioritise, iterate
```

The artefacts are complementary: the BRD and PRD define the problem and product; the canvas and stakeholder map align people around value; the backlog and roadmap guide prioritisation; the RACI clarifies decision rights; the data contract defines producer-consumer expectations; ADRs record material technical choices; and the KPI framework supports outcome measurement.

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

The proposed fact table grain is one row per order line item. Revenue calculations, refunds, discounts, tax, shipping, cancellations, and currency treatment must be explicitly agreed before production use.

## 7. Product management principles demonstrated

- Start with a business problem and measurable outcomes, not a technology choice.
- Distinguish business requirements from product and technical requirements.
- Identify users, decisions, ownership, and data consumers.
- Validate high-risk assumptions before scaling delivery.
- Make data quality, freshness, lineage, access, and support part of the product.
- Keep the MVP intentionally small while making it genuinely usable.
- Measure adoption and business outcomes after launch.
- Make decision rights and producer-consumer expectations explicit.
- Record architecture decisions with context and trade-offs.

## 8. Important assumptions and limitations

All company details, stakeholder roles, targets, sample volumes, timelines, and benefits are fictional and illustrative. They should be replaced with discovery findings in a real engagement.

The PoC and MVP describe proposed approaches and example acceptance criteria. The roadmap, RACI, KPI targets, data contract, and ADRs are illustrative proposals, not approved commitments. The data contract is a draft and must not be treated as a production agreement.

---

Created as an illustrative Data Product Management portfolio case study.
