# Minimum Viable Product (MVP)
## Order Performance Data Product

**Document status:** Proposed MVP definition – illustrative  
**Version:** 1.0  
**Related documents:** [BRD](01_BRD.md) · [PRD](02_PRD.md) · [PoC](03_POC.md)

---

## 1. MVP definition

The MVP is the smallest release that allows a defined group of business users to perform a real, recurring order-performance use case using trusted and documented data.

For this case study, the MVP provides a curated order-line dataset, supporting dimensions, approved core metrics, essential quality controls, and a basic BI consumption experience.

The MVP is not a technical demo. It must be usable by its target users and supported by clear ownership and known limitations.

## 2. Target users and primary use case

**Primary user:** Commercial Analyst

**User story:**

> As a Commercial Analyst, I want to analyse order and sales trends by date, product, and customer segment, so that I can identify changes in commercial performance without manually combining multiple source extracts.

### MVP user journey

1. User opens the certified dataset or initial dashboard.
2. User selects a reporting period.
3. User analyses order volume and approved sales measures.
4. User breaks results down by product and available customer attributes.
5. User checks the data freshness and metric definitions.
6. User raises an issue through the agreed support route if results appear incorrect.

## 3. MVP scope

### Must have

- Batch ingestion of agreed order, customer, and product source data.
- Snowflake RAW landing tables.
- dbt staging models with standardised types and naming.
- `fct_orders` at one row per order line item.
- `dim_customers`, `dim_products`, and `dim_date`.
- Business-approved definitions for initial measures.
- Critical null, uniqueness, and relationship tests.
- Visible last successful refresh timestamp.
- Data dictionary and known limitations.
- Access approval for pilot users.
- Basic BI dataset or dashboard for the primary use case.

### Should have

- Automated orchestration using Airflow.
- Pipeline failure notification to the responsible support group.
- Basic reconciliation report.
- Usage and adoption tracking.

### Could have later

- SCD Type 2 customer history.
- Refund and returns modelling, once source logic is agreed.
- Additional sales channels.
- More advanced self-service exploration.
- CI/CD and automated deployment promotion.

### Won't have in the MVP

- Real-time streaming.
- Predictive analytics or machine learning.
- Enterprise-wide customer 360.
- Full profitability analytics without validated cost data.
- Operational write-back.

## 4. MVP architecture

```text
Orders / Customers / Products
             |
             v
       Batch ingestion
             |
             v
       Snowflake RAW
             |
             v
       dbt STAGING
             |
             v
       dbt ANALYTICS
       /     |      \
      v      v       v
 fct_orders dim_customers dim_products
             |
          dim_date
             |
             v
     Certified BI dataset
             |
             v
      Pilot business users
```

Airflow may orchestrate ingestion, dbt transformations, and tests once the initial pipeline is ready. If orchestration is not included in the first pilot, the refresh process and operational owner must still be explicit.

## 5. MVP release requirements

| ID | Capability | MVP acceptance criteria |
|---|---|---|
| MVP-01 | Data ingestion | Agreed source sample / feed is loaded successfully |
| MVP-02 | Order-line model | Grain and key are documented; uniqueness check passes |
| MVP-03 | Dimensions | Customer, product, and date joins behave as agreed |
| MVP-04 | Metrics | Core metric definitions are approved by named business owners |
| MVP-05 | Quality | Critical tests pass or exceptions are explicitly accepted and documented |
| MVP-06 | Freshness | Last successful refresh is visible to users |
| MVP-07 | Documentation | Dataset, fields, metrics, owner, and limitations are documented |
| MVP-08 | Access | Pilot users have approved access; unauthorised access is prevented |
| MVP-09 | User validation | Representative users complete agreed UAT scenarios |

## 6. Example UAT scenarios

| Scenario | Expected result |
|---|---|
| Analyse order-line volume for a selected month | Result is consistent with the agreed source/control total |
| Compare approved sales measure by product | Product breakdown is available and follows approved metric logic |
| Filter by customer segment | Only supported and approved customer attributes are exposed |
| Inspect data freshness | User can identify the latest successful refresh |
| Review metric definition | User can find the definition and owner |
| Encounter a known data exception | Limitation or issue-handling process is documented |

## 7. Release and operating model

Before pilot launch, confirm:

- Product owner and business owner.
- Technical owner and support contact.
- Refresh schedule and expected availability window.
- Data quality failure handling and escalation route.
- Access approval and privacy controls.
- Known limitations and change communication process.

### Definition of Done

The MVP is ready for pilot when:

- All Must-have capabilities are delivered.
- Critical acceptance criteria are met.
- Business metric definitions are approved.
- Access and privacy checks are complete.
- UAT is signed off by nominated representatives.
- Documentation and support ownership are published.
- The pilot group knows how to report issues.

## 8. Measuring MVP success

Do not define success only as “the pipeline runs”. Measure whether the product is used and improves the target workflow.

| Outcome | Measurement |
|---|---|
| Adoption | Active pilot users and consuming teams |
| Reuse | Number of reports / analyses using the certified dataset |
| Efficiency | Change in time spent preparing recurring analysis |
| Trust | User feedback and trend in reported discrepancies |
| Reliability | Refresh success and freshness compliance |
| Quality | Critical test outcomes and unresolved data issues |

Establish a baseline before launch and agree targets with the business sponsor.

## 9. Indicative delivery sequence

This is a planning example; actual duration depends on data access, source quality, and team capacity.

| Workstream | Main activities | Exit condition |
|---|---|---|
| Discovery | Confirm users, decisions, source owners, metric definitions | Scope and definitions agreed |
| Foundation | Environment, access, RAW ingestion | Sample data available |
| Modelling | Staging, fact, dimensions | Model and grain validated |
| Quality | Tests, reconciliation, exception handling | Critical checks accepted |
| Consumption | Certified dataset / basic dashboard | Primary user journey works |
| Pilot | UAT, feedback, support readiness | Pilot acceptance completed |

## 10. Post-MVP roadmap

Prioritise enhancements using user feedback, business value, risk, and delivery effort.

Potential next increments:

1. Add returns and refunds after confirming source semantics.
2. Introduce customer history using SCD Type 2 where a real use case exists.
3. Add more source systems or sales channels.
4. Improve observability and alerting.
5. Add CI/CD and controlled environment promotion.
6. Expand BI experiences based on adoption evidence.

## 11. MVP launch decision

- **Pilot group:**
- **Business owner:**
- **Product owner:**
- **Technical owner:**
- **Launch date:**
- **Known limitations:**
- **Open risks:**
- **Go / No-Go decision:**
- **Approver(s):**

**Important:** This is a proposed MVP scope and launch checklist. It is not evidence that a working MVP has been built or launched.
