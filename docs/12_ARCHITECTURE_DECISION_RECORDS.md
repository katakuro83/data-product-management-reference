# Architecture Decision Records (ADRs)
## Order Performance Data Product

**Document status:** Illustrative proposed decisions  
**Version:** 1.0

> These ADRs document example decisions for the target design. They are not evidence that the architecture has been implemented. Each decision should be revisited if new constraints or evidence emerge.

## ADR-001 — Use a dimensional model for the initial analytical product

**Status:** Proposed  
**Date:** Illustrative  
**Decision owner:** Data Engineering Lead, with product and business input

### Context

The initial use cases require consistent analysis of order performance by date, customer, and product. Consumers need a reusable model rather than separate report-specific transformations.

### Decision

Use a dimensional model with:
- `fct_orders` at one row per order line item.
- `dim_customers`.
- `dim_products`.
- `dim_date`.

The candidate business key for the fact is `order_line_id`, subject to source validation.

### Options considered

1. A single wide denormalised table — simple for some consumers but can duplicate attributes and complicate maintenance.
2. A dimensional model — separates measurable events from descriptive dimensions and supports consistent slicing.
3. Report-specific tables — quick for isolated reports but encourages duplicated business logic.

### Consequences

**Positive:** clear grain, reusable dimensions, understandable analytical structure.  
**Trade-offs:** requires key management, join discipline, and explicit handling of dimension history.  
**Follow-up:** validate key stability, dimension change requirements, and performance with representative queries.

---

## ADR-002 — Use scheduled batch refresh for the MVP

**Status:** Proposed  
**Decision owner:** Data Product Manager with Data Engineering Lead

### Context

The initial business problem concerns recurring commercial and finance reporting. No confirmed requirement for real-time decisions is present in the illustrative BRD/PRD.

### Decision

Start with scheduled batch ingestion and transformation. A daily cadence is a candidate target, subject to source availability and business agreement.

### Options considered

1. Real-time streaming — higher operational complexity and not justified by current use cases.
2. Frequent micro-batch — may be considered if discovery identifies a shorter freshness need.
3. Daily batch — simpler initial operating model and likely adequate for recurring reporting.

### Consequences

**Positive:** simpler operations, easier reconciliation, lower initial complexity.  
**Trade-offs:** data is not real-time; missed runs may delay reporting.  
**Follow-up:** agree business deadline, timezone, late-arriving data handling, and backfill procedure.

---

## ADR-003 — Use dbt-managed transformations and tests

**Status:** Proposed  
**Decision owner:** Analytics Engineering Lead / Data Engineering Lead

### Context

The target stack in the case study includes Snowflake, dbt, and Airflow. Transformations need to be version-controlled, testable, and documented.

### Decision

Use dbt for staging and analytical transformations, with tests for required fields, uniqueness, relationships, and agreed business rules. Use Airflow as the proposed orchestration layer.

### Options considered

1. Transformations implemented as unmanaged SQL scripts — possible, but testing and documentation conventions may be inconsistent.
2. dbt-managed SQL models — supports modular models, tests, and generated documentation.
3. All transformation logic embedded in BI — risks duplicated logic and inconsistent metrics.

### Consequences

**Positive:** repeatable transformation patterns, testability, documentation, and version control.  
**Trade-offs:** requires dbt project conventions, deployment practices, and ownership.  
**Follow-up:** define environments, CI checks, model materialisations, and failure handling.

---

## ADR-004 — Do not certify financial metrics before business approval

**Status:** Proposed governance decision  
**Decision owner:** Finance Data Owner

### Context

Revenue and sales calculations may differ based on treatment of discounts, returns, refunds, tax, shipping, cancellations, and currency. Technical implementation alone cannot resolve business meaning.

### Decision

Publish candidate measures only as provisional until the Finance Data Owner approves definitions and exclusions. Certified metrics must include a documented formula, owner, and effective date.

### Options considered

1. Implement a convenient technical formula immediately — fast, but risks misleading reporting.
2. Delay all dataset delivery until every metric is agreed — protects trust but may unnecessarily block non-financial data capabilities.
3. Publish the core dataset while clearly separating provisional and approved measures — balances progress and governance.

### Consequences

**Positive:** reduces risk of conflicting or misleading financial reporting.  
**Trade-offs:** some metrics may be unavailable in the first release.  
**Follow-up:** hold metric workshop; record decisions and test examples with Finance.

---

## ADR template for future decisions

Use this template when a new material architecture or product-technology decision is required.

### ADR-XXX — [Decision title]

- **Status:** Proposed / Accepted / Superseded / Rejected
- **Date:**
- **Decision owner:**
- **Context:** What problem or constraint requires a decision?
- **Decision:** What option is selected?
- **Options considered:** What alternatives were evaluated?
- **Rationale:** Why is this option preferred?
- **Consequences:** Benefits, trade-offs, risks, and operational impact.
- **Dependencies / follow-up:** What must be validated or completed?
- **Related artefacts:** PRD, Data Contract, Roadmap, backlog item(s).

**Governance note:** ADR status must reflect an actual decision. Do not label a proposed option as Accepted until the accountable decision-maker has approved it.
