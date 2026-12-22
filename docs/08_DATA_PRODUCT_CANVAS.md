# Data Product Canvas
## Order Performance Data Product

**Document status:** Illustrative product definition canvas  
**Version:** 1.0

> The canvas summarises the product hypothesis. It is not evidence of validated demand, implemented capabilities, or stakeholder approval.

## 1. Product identity

| Canvas element | Illustrative definition |
|---|---|
| Product name | Order Performance Data Product |
| Domain | E-commerce / Commercial Analytics |
| Product type | Analytical data product |
| Product owner | Data Product Manager (proposed) |
| Business sponsor | Head of Commercial Operations (illustrative) |
| Primary consumers | Commercial Analysts, Sales Operations, Finance, BI Analysts |
| Core data | Orders, order lines, customers, products, dates |
| Primary delivery form | Curated dimensional dataset and certified BI consumption layer |

## 2. Customer problem and jobs

**Problem:** Teams reconcile extracts manually and use inconsistent definitions of orders and revenue. This delays reporting and reduces confidence in commercial decisions.

**Jobs to be done:**
- As a Commercial Analyst, I need to analyse order and sales trends by date and product so that I can identify performance changes.
- As a Finance Analyst, I need traceable, approved financial measures so that I can reconcile reported sales.
- As a Sales Operations Manager, I need consistent order volumes and operational trends so that I can monitor performance.
- As a BI Analyst, I need reusable, documented data so that I do not recreate core business logic in every report.

## 3. Value proposition

Provide one governed, documented, reusable view of order-line performance, with agreed definitions, visible data quality controls, and an understood refresh expectation.

**Expected value hypotheses (not achieved results):**
- Less time spent preparing recurring reports.
- Fewer discrepancies between teams' metrics.
- Greater reuse of common data and transformation logic.
- Better traceability from business measures to source data.

## 4. Data inputs and outputs

| Element | Definition |
|---|---|
| Candidate inputs | Operational order, customer, and product records |
| Source owners | To be confirmed for each source system |
| Core output | `fct_orders` at one row per order line item |
| Dimensions | `dim_customers`, `dim_products`, `dim_date` |
| Candidate measures | Quantity, unit price, line amount; certified revenue measures only after Finance approval |
| Consumers | BI datasets, dashboards, SQL analysis, approved downstream data products |
| Refresh | Proposed daily batch; final window depends on source and business agreement |

## 5. Product capabilities and quality attributes

| Capability / attribute | Initial expectation |
|---|---|
| Discoverability | Dataset has a clear name, description, owner, and usage guidance |
| Understandability | Grain, column definitions, metric logic, and known limitations are documented |
| Trust | Critical tests cover nulls, uniqueness, referential integrity, and agreed business rules |
| Timeliness | Refresh timestamp and last successful load are visible |
| Security | Least-privilege access; customer data minimised |
| Interoperability | Stable, documented schema for approved consumers |
| Supportability | Named support route, issue classification, and change communication |

## 6. Ownership and operating model

| Concern | Proposed owner |
|---|---|
| Product vision, prioritisation, adoption | Data Product Manager |
| Business outcomes and sponsorship | Head of Commercial Operations |
| Financial metric definitions | Finance Data Owner |
| Source meaning and availability | Source System Owner |
| Platform and ingestion | Data Engineering |
| Transformations, tests, technical documentation | Analytics Engineering |
| Access and privacy policy | Data Governance / Security |
| BI consumption | BI Analyst / BI Lead |
| Operational monitoring | Data Engineering / Platform Operations |

## 7. Risks and assumptions

- Source systems provide sufficient history and stable identifiers.
- Finance can agree the treatment of cancellations, refunds, discounts, tax, shipping, and currency.
- Customer attributes can be used under approved access and privacy rules.
- A daily batch cadence is sufficient for the initial use cases.
- Consumers will adopt a shared dataset instead of maintaining separate metric logic.

## 8. Success signals

Measure adoption, downstream reuse, freshness compliance, critical test pass rate, user confidence, and change in report-preparation effort. Establish baselines before setting numerical targets.

## 9. Open questions

1. Which source is authoritative for orders and order lines?
2. What is the stable business key for an order line?
3. Which revenue definition is approved and who signs it off?
4. Which customer attributes are necessary and permitted?
5. What refresh window is useful to consumers?
6. Which BI catalogue or discovery mechanism will expose the product?

**Canvas outcome:** A shared product hypothesis and list of decisions to validate before committing to delivery.
