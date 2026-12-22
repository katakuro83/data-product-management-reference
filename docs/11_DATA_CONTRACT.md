# Data Contract
## Order Performance Data Product — `fct_orders`

**Document status:** Draft illustrative contract — not approved for production  
**Version:** 0.1  
**Producer:** Data Platform / Analytics Engineering (proposed)  
**Product owner:** Data Product Manager  
**Consumers:** Commercial Analytics, Finance Analytics, BI  
**Change policy:** Proposed; must be agreed with producer and consumers

> This contract is a design example. Schema, service levels, access rules, and change-notification periods are proposed and must be validated against actual source data, platform capability, and organisational policy.

## 1. Contract purpose

Set explicit expectations between the team publishing the curated order-line dataset (producer) and the teams consuming it. The contract covers meaning, schema, quality, freshness, access, support, and change management.

## 2. Product and dataset identity

| Field | Proposed value |
|---|---|
| Data product | Order Performance Data Product |
| Dataset | `ANALYTICS.FCT_ORDERS` |
| Description | Curated order-line analytical fact dataset |
| Grain | One row per order line item |
| Candidate key | `order_line_id` — must be validated as stable and unique |
| Refresh mode | Batch |
| Proposed cadence | Daily |
| Classification | To be assigned through data classification process |
| System of record | Authoritative order source to be confirmed |
| Schema version | 0.1 draft |

## 3. Proposed schema

| Field | Logical type | Nullable? | Description / rule |
|---|---|---:|---|
| `order_line_id` | STRING | No | Candidate unique identifier for an order line; source mapping to be confirmed |
| `order_id` | STRING | No | Business order identifier |
| `order_date` | DATE | No | Business order date; timezone/calendar treatment to be agreed |
| `customer_key` | STRING | Depends on agreed unknown-member rule | Key to `dim_customers`; personal identifiers should not be exposed without need |
| `product_key` | STRING | No under agreed key policy | Key to `dim_products` |
| `quantity` | NUMBER | No | Ordered quantity; valid range and cancellation treatment to be agreed |
| `unit_price` | DECIMAL | Depends on source rules | Unit price in source currency |
| `line_amount` | DECIMAL | Depends on source rules | Candidate quantity × unit price; discount/tax/shipping treatment must be explicit |
| `currency_code` | STRING | Depends on source | ISO currency code if multi-currency is present and validated |
| `record_updated_at` | TIMESTAMP | Depends on source | Source or pipeline update timestamp; semantics must be documented |

The final physical types, precision, nullability, and column list must be reconciled with source profiling and the approved PRD.

## 4. Semantics and business rules

- One row represents one order line, not one order.
- `order_count` must be calculated as distinct `order_id`, not as row count.
- Gross sales, net sales, refunds, returns, discounts, tax, shipping, and currency conversion require Finance-approved definitions.
- Do not infer profitability or margin without validated cost inputs.
- Cancelled orders and lines must follow an explicit inclusion rule.
- Unknown or missing dimension keys must follow an agreed handling policy; do not silently drop records.

## 5. Quality expectations

| Check | Proposed rule | Severity / response |
|---|---|---|
| Key uniqueness | `order_line_id` unique after agreed deduplication | Critical; block publication if violated |
| Required fields | Required business keys and order date not null | Critical; block or quarantine according to approved policy |
| Referential integrity | Customer and product keys resolve or map to approved unknown member | Critical / high; publish only under agreed exception policy |
| Quantity validity | Quantity follows agreed positive/zero/negative rules | High; investigate exceptions |
| Monetary validity | Sign, precision, and currency rules are respected | High; Finance review for material exceptions |
| Reconciliation | Row counts and selected totals reconcile to source control totals where available | High; tolerance agreed with owners |

## 6. Service expectations (proposed)

| Attribute | Proposed expectation | Status |
|---|---|---|
| Freshness | Daily batch, available by an agreed business time | To be agreed |
| Availability | Consumer access during agreed analytics operating hours | To be agreed |
| Incident notification | Notify named consumers for material data incidents | Process to be defined |
| Support route | Shared issue tracker / agreed support channel | To be defined |
| Retention | Follow approved platform and domain retention policy | Governance decision |
| Recovery | Recovery and backfill approach documented by engineering | To be defined |

Do not publish numerical uptime, latency, or recovery commitments until platform capability and business needs are assessed.

## 7. Access, privacy, and security

- Access is granted through approved roles and least-privilege principles.
- Include only customer attributes needed for approved use cases.
- Apply masking, row-level restrictions, or exclusion where required by policy.
- The data classification and lawful/approved purpose must be confirmed before release.
- Consumers must not redistribute data outside approved environments.

## 8. Ownership and support

| Responsibility | Proposed owner |
|---|---|
| Product scope and consumer alignment | Data Product Manager |
| Dataset production and technical operation | Data Engineering / Analytics Engineering |
| Business meaning and financial metric approval | Finance Data Owner and relevant domain owners |
| Source semantics and source change notice | Source System Owner |
| Access and classification approval | Data Governance / Security |
| Consumer integration and issue reporting | Consumer team / BI Lead |

## 9. Change management

**Proposed compatibility policy:**
- Additive, backward-compatible changes: communicate before release and update documentation.
- Changes to meaning, types, nullability, keys, or removal of fields: treat as potentially breaking.
- Breaking changes require impact assessment, consumer consultation, a migration plan, and a new major contract version.
- Deprecation periods and notification lead times must be agreed with consumers; no fixed period is committed in this draft.
- Emergency changes may follow incident procedures, with retrospective communication.

## 10. Consumer responsibilities

Consumers should:
- Use documented fields and approved metric definitions.
- Avoid depending on undocumented implementation details.
- Report data issues with dataset, field, example record/key where permitted, observed time, and business impact.
- Review change notices and test integrations before adopting a breaking version.
- Apply access and retention rules to any derived extracts.

## 11. Contract acceptance checklist

- [ ] Producer and consumer owners identified.
- [ ] Dataset grain and candidate key validated.
- [ ] Schema and business definitions approved.
- [ ] Critical quality rules and failure behaviour agreed.
- [ ] Freshness and support expectations agreed.
- [ ] Classification and access approved.
- [ ] Change-notification and versioning process agreed.

**Approval status:** Draft only — no producer or consumer has signed this contract.
