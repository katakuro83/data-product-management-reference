# Proof of Concept (PoC)
## Order Performance Data Product

**Document status:** Proposed experiment plan – illustrative  
**Version:** 1.0  
**Related documents:** [BRD](01_BRD.md) · [PRD](02_PRD.md)

---

## 1. Purpose

The PoC is a time-boxed experiment to validate the highest-risk assumptions before investing in a broader implementation.

It is not a production release. It should answer whether the proposed source data, dimensional model, transformation approach, and quality controls are technically and operationally viable.

## 2. PoC objectives

The PoC will test whether the team can:

1. Access representative order, customer, and product data.
2. load a small sample into a Snowflake RAW layer.
3. transform the sample into staging models using dbt.
4. build a basic order-line fact and supporting dimensions.
5. detect selected data quality issues with automated tests.
6. reconcile a small set of agreed metrics with a source extract or business control total.

## 3. Hypotheses

| ID | Hypothesis | Evidence required |
|---|---|---|
| H-01 | Required source fields are available and usable | Source-to-target mapping and profiling results |
| H-02 | A stable order-line grain can be established | No unexplained duplicate business keys in the sample |
| H-03 | Customer and product references can be resolved | Referential integrity results and exception analysis |
| H-04 | Core metrics can be calculated consistently | Reconciliation reviewed by a business representative |
| H-05 | dbt can implement the initial model and tests | Successful model build and test execution |
| H-06 | A batch refresh is sufficient for the first use case | Stakeholder confirmation of acceptable freshness |

## 4. Scope and timebox

**Suggested timebox:** 1–2 weeks, depending on access and data readiness.

### In scope

- One representative sample of orders, customers, and products.
- One Snowflake development environment.
- Basic RAW and STAGING layers.
- A minimal dimensional model.
- A small set of automated data tests.
- A short findings and recommendation report.

### Out of scope

- Production-grade orchestration and monitoring.
- Full historical backfill.
- Enterprise-wide security implementation.
- Real-time ingestion.
- Full BI experience and broad user rollout.
- Performance optimisation at production scale.

## 5. Experiment design

| Step | Experiment | Output |
|---|---|---|
| 1 | Inspect sample files and profile columns, nulls, duplicates, and formats | Data profiling summary |
| 2 | Map source fields to target business concepts | Source-to-target mapping |
| 3 | Load sample data to Snowflake RAW | Raw tables and load evidence |
| 4 | Build dbt staging models | Standardised staging views |
| 5 | Build fact and dimension models | Initial star schema |
| 6 | Add dbt tests | Test results and exception list |
| 7 | Reconcile selected measures | Reconciliation notes |
| 8 | Review findings with stakeholders | Go / adjust / stop recommendation |

## 6. Example technical validation

Illustrative checks (adapt names and SQL to the actual source):

```sql
-- Check whether the candidate order-line key is duplicated.
select
    order_id,
    order_line_id,
    count(*) as record_count
from raw_orders
group by order_id, order_line_id
having count(*) > 1;
```

```sql
-- Check for missing order identifiers.
select count(*) as missing_order_ids
from raw_orders
where order_id is null;
```

```sql
-- Check whether order lines reference unknown products.
select count(*) as unmatched_product_rows
from stg_orders o
left join stg_products p
    on o.product_id = p.product_id
where p.product_id is null;
```

These are example validation queries. Actual table and column names, key logic, and exception handling must be confirmed during source discovery.

## 7. Example PoC success criteria

| Area | Example success criterion |
|---|---|
| Data access | Representative sample is accessible and approved for use |
| Data structure | Required fields and candidate keys are understood |
| Model | Fact grain and dimension relationships can be implemented |
| Data quality | Critical null, uniqueness, and relationship checks execute |
| Metric logic | At least one agreed metric reconciles within an agreed tolerance |
| Usability | A business representative can interpret the sample output |
| Feasibility | No unresolved blocker makes the proposed MVP impractical |

Numeric thresholds should be agreed with data owners; they should not be invented merely to make a PoC appear successful.

## 8. Risks and responses

- **No stable order-line identifier:** investigate a composite key and document its limitations.
- **Unclear revenue logic:** pause metric certification until Finance confirms the calculation.
- **Poor source quality:** quantify exceptions and assess whether remediation belongs upstream or in the data product.
- **Insufficient sample representativeness:** request a broader sample before drawing conclusions.
- **Access restrictions:** resolve permissions and privacy review before loading data.

## 9. Deliverables

- Data profiling summary.
- Source-to-target mapping.
- Sample RAW and STAGING objects.
- Initial dimensional model.
- Automated test results.
- Metric reconciliation notes.
- Decision log and recommendation.

## 10. Decision framework

| Decision | When to choose it |
|---|---|
| Go | Critical hypotheses are validated and no major blocker remains |
| Go with conditions | Feasible, but named issues need mitigation before MVP |
| Iterate PoC | Evidence is inconclusive or sample data is insufficient |
| Stop / rethink | A critical assumption is disproven and no viable alternative is identified |

## 11. PoC conclusion template

Complete this section after running the experiment.

- **Decision:** Go / Go with conditions / Iterate / Stop
- **Validated hypotheses:**
- **Unvalidated hypotheses:**
- **Key data quality findings:**
- **Metric reconciliation outcome:**
- **Known limitations:**
- **Required actions before MVP:**
- **Decision owner and date:**

**Important:** This repository contains a proposed PoC plan and sample checks. It does not claim that the experiment has been executed.
