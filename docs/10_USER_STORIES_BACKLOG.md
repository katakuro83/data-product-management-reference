# User Stories & Product Backlog
## Order Performance Data Product

**Document status:** Illustrative prioritised backlog  
**Version:** 1.0

> This backlog is a planning example, not a committed sprint plan. Estimates, sequencing, and priorities must be validated with delivery teams and users.

## 1. Prioritisation method

Use **MoSCoW** for initial release scope:
- **Must:** required for a usable, safe MVP.
- **Should:** important, but a short-term workaround is acceptable.
- **Could:** useful enhancement if capacity allows.
- **Won't (this release):** explicitly excluded from the current MVP.

Priority reflects the proposed initial use case, not technical ease.

## 2. Backlog

| ID | Epic | User story | Acceptance criteria (summary) | Priority |
|---|---|---|---|---|
| US-01 | Data foundation | As a Commercial Analyst, I want one record per order line so that I can analyse sales at a consistent grain. | Grain is documented; agreed order-line key is unique; duplicate handling is defined. | Must |
| US-02 | Data foundation | As a BI Analyst, I want order lines linked to customer, product, and date dimensions so that I can slice performance consistently. | Foreign keys resolve or use an agreed unknown member; joins are tested. | Must |
| US-03 | Business metrics | As a Finance Analyst, I want approved definitions for order count and sales measures so that reports can be reconciled. | Finance owner approves formulas and exclusions; definitions are published. | Must |
| US-04 | Data quality | As a data consumer, I want critical data quality checks to run before publication so that invalid data is not silently released. | Null, uniqueness, referential, and agreed business-rule checks run; failure policy is documented. | Must |
| US-05 | Documentation | As a consumer, I want a data dictionary and product description so that I can understand fields, grain, ownership, and limitations. | Dataset and columns have descriptions; owner, grain, refresh, and issue route are visible. | Must |
| US-06 | Freshness | As a Sales Operations Manager, I want to see when the dataset was last refreshed so that I know whether it is current enough for my work. | Last successful load timestamp is exposed; timezone and refresh expectation are documented. | Should |
| US-07 | Consumption | As a Commercial Analyst, I want to filter data by date and product so that I can investigate performance trends. | Certified BI dataset exposes approved dimensions and supports agreed filters. | Should |
| US-08 | Governance | As a Data Governance representative, I want access to customer attributes to be controlled so that data is used according to policy. | Access roles are reviewed; unnecessary personal fields are excluded or masked. | Must |
| US-09 | Observability | As a support owner, I want pipeline failures and test failures to be visible so that I can respond to issues. | Failed runs alert the agreed support route; runbook identifies triage steps. | Should |
| US-10 | Reuse | As a BI Lead, I want downstream reports to reuse the certified dataset so that metric logic is not duplicated. | Dataset is discoverable; one pilot report consumes it; lineage is recorded. | Could |
| US-11 | History | As a Commercial Analyst, I want selected customer attribute changes tracked over time so that historical analysis reflects the correct business context. | History requirements and effective dating are agreed before implementation. | Could |
| US-12 | Advanced analytics | As a Commercial Manager, I want predictive sales forecasts so that I can plan future performance. | Separate validated business case, data readiness assessment, and model governance are required. | Won't (MVP) |

## 3. MVP candidate scope

**Proposed Must scope:** US-01, US-02, US-03, US-04, US-05, US-08.

**Proposed Should scope:** US-06, US-07, US-09, subject to MVP capacity and the release acceptance criteria.

A Must story is not complete until its acceptance criteria are met and evidence is available. Security, privacy, and critical quality controls are not optional backlog polish.

## 4. Example story detail

### US-03 — Approved order and sales measures

**Story:** As a Finance Analyst, I want approved definitions for order count and sales measures so that commercial reports can be reconciled.

**Acceptance criteria:**
1. The business meaning of order count is documented, including treatment of cancelled orders.
2. Gross and net sales are not conflated.
3. Discounts, tax, shipping, refunds, returns, and currency conversion are explicitly addressed.
4. A named Finance Data Owner approves each metric definition.
5. Unapproved measures are labelled as provisional and are not presented as certified.

**Dependencies:** Finance Data Owner, source-system semantics, metric workshop.

## 5. Backlog refinement checklist

- Is the user and business outcome clear?
- Is the story small enough to estimate and validate?
- Are acceptance criteria testable?
- Are data ownership, privacy, and quality implications understood?
- Are dependencies and open decisions visible?
- Does the story support an agreed product KPI or user job?
- Is the priority consistent with the MVP boundary?

## 6. Definition of Ready (example)

A story is ready for delivery discussion when it has a clear user outcome, acceptance criteria, known dependencies, an identified decision owner, and no unresolved ambiguity that would materially change the solution.

## 7. Definition of Done (example)

A story is done when acceptance criteria pass, code and tests are reviewed, documentation is updated, required governance controls are met, and operational ownership is clear.

**Approval status:** Illustrative backlog; no sprint commitment or delivery completion is implied.
