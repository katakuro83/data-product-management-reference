# Business Requirements Document (BRD)
## Order Performance Data Product

**Document status:** Example – for portfolio purposes  
**Version:** 1.0  
**Business domain:** E-commerce / Commercial Operations  
**Product type:** Analytical data product

---

## 1. Executive summary

The business currently relies on data extracted from multiple operational systems and manually combined in spreadsheets. Different teams may use different definitions of orders, revenue, and product performance. This creates reconciliation effort, delays reporting, and reduces confidence in commercial decisions.

The proposed **Order Performance Data Product** will provide a governed, reusable view of order-line performance, supported by agreed business definitions, documented data lineage, and data quality controls.

The intended outcome is not simply to deliver another dashboard. It is to establish a trusted data asset that can support multiple analytical use cases.

## 2. Business context

The fictional retailer operates an e-commerce business and captures information about orders, customers, and products. Data is available in source systems, but it is not consistently prepared for cross-functional analysis.

### Current challenges

- Analysts repeatedly extract and combine data manually.
- Teams use inconsistent definitions of order count and revenue.
- Product and customer attributes are not always aligned across reports.
- It is difficult to trace a reported metric back to its source.
- Data quality issues are often discovered after a report has been distributed.

## 3. Problem statement

Commercial and finance teams lack a consistent, trusted, and reusable view of order performance. As a result, they spend time reconciling data instead of analysing business performance, and decisions may be based on inconsistent metrics.

## 4. Business objectives

| ID | Objective | Expected outcome |
|---|---|---|
| BO-01 | Establish consistent order and revenue definitions | Teams use the same approved metric logic |
| BO-02 | Reduce manual data preparation | Less analyst time spent reconciling extracts |
| BO-03 | Improve trust in reporting data | Data quality issues are visible and monitored |
| BO-04 | Enable reusable analysis | Multiple teams consume the same curated dataset |
| BO-05 | Improve traceability | Users can access definitions and source lineage |

## 5. Expected business benefits

The following are proposed benefit hypotheses, not achieved results:

- Reduced time spent preparing recurring commercial reports.
- Fewer discrepancies between reports.
- Faster access to product, customer, and order insights.
- Improved confidence in commercial performance discussions.
- Lower duplication of transformation logic across analytics assets.

Benefits should be baselined during discovery and measured after launch.

## 6. Stakeholders

| Stakeholder | Responsibility / interest |
|---|---|
| Head of Commercial Operations | Business sponsor; prioritises business outcomes |
| Finance representative | Validates revenue definitions and reconciliation needs |
| Sales Operations | Defines operational reporting needs |
| Commercial Analyst | Primary analytical user |
| BI Analyst | Consumes curated data and develops reporting |
| Data Product Manager | Owns product vision, scope, prioritisation, and outcomes |
| Data Engineer | Builds ingestion and platform components |
| Analytics Engineer | Develops transformations, tests, and documentation |
| Data Governance / Security | Advises on access, privacy, and data policies |

## 7. Scope

### In scope

- Order-line-level analytical dataset.
- Customer, product, and date dimensions.
- Agreed definitions for initial order and sales metrics.
- Data quality checks for completeness, uniqueness, and referential integrity.
- Documented data dictionary and lineage.
- Initial consumption through a certified BI dataset or simple dashboard.

### Out of scope for the initial release

- Real-time streaming analytics.
- Predictive customer lifetime value.
- Recommendation engine.
- Full customer 360 profile across every channel.
- Complex profitability modelling where cost data is not yet validated.
- Write-back to operational systems.

## 8. High-level business requirements

| ID | Requirement | Priority |
|---|---|---|
| BR-01 | Users must be able to analyse orders over time | Must |
| BR-02 | Users must be able to analyse performance by product | Must |
| BR-03 | Users must be able to analyse performance by customer | Must |
| BR-04 | Revenue and order metrics must have approved definitions | Must |
| BR-05 | Data quality issues must be detected and communicated | Must |
| BR-06 | Dataset definitions and ownership must be documented | Must |
| BR-07 | Users should be able to filter by relevant business dimensions | Should |
| BR-08 | Historical change tracking for customer attributes should be supported | Could / later |

## 9. Business success measures

Initial targets must be confirmed with stakeholders after a baseline is established.

| Measure | Proposed measurement approach |
|---|---|
| Reporting preparation effort | Compare analyst hours before and after release |
| Adoption | Number of active target users / teams |
| Metric consistency | Number of material metric discrepancies reported |
| Data trust | User feedback and data issue trend |
| Data availability | Percentage of scheduled refreshes completed within the agreed window |

## 10. Assumptions and dependencies

### Assumptions

- Order, customer, and product data can be accessed for analytical use.
- Business stakeholders will nominate owners for metric definitions.
- The initial use case can be served by batch data refresh.
- The organisation has, or will provide, an approved cloud data platform.

### Dependencies

- Source-system access and data extraction permissions.
- Finance agreement on revenue treatment.
- Data privacy and access review.
- Availability of business users for validation and acceptance testing.
- Platform, environment, and deployment access.

## 11. Risks

| Risk | Potential impact | Mitigation |
|---|---|---|
| Revenue definition is disputed | Conflicting reports continue | Agree and document definitions with Finance |
| Source data is incomplete | Low trust in output | Profile data early; publish known limitations |
| Low user adoption | Limited business value | Involve users in discovery and UAT |
| Scope expands during delivery | Delayed MVP | Use explicit MVP boundaries and change control |
| Sensitive customer data is exposed | Privacy and compliance impact | Minimise personal data; apply approved access controls |

## 12. Business acceptance

The business sponsor and nominated representatives should confirm that:

- The problem and expected outcomes are correctly represented.
- The initial scope addresses a meaningful business need.
- Metric owners and decision-makers are identified.
- Success measures and baseline collection are agreed.
- Out-of-scope items are understood.

**Approval status:** Example only – no real stakeholder approval is implied.
