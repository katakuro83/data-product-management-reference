# Product Requirements Document (PRD)
## Order Performance Data Product

**Document status:** Example – proposed product definition  
**Version:** 1.0  
**Related document:** [BRD](01_BRD.md)

---

## 1. Product summary

The Order Performance Data Product is a curated and documented analytical data asset that enables commercial and finance users to analyse order-line performance consistently.

It combines standardised order, customer, product, and date information into a reusable dimensional model, with defined metrics, quality controls, and an agreed refresh expectation.

## 2. Product vision

Enable business teams to make faster and more consistent commercial decisions using trusted, understandable, and reusable order performance data.

## 3. Users and jobs to be done

| User persona | Need / job to be done | Desired outcome |
|---|---|---|
| Commercial Analyst | Understand sales trends by period and product | Identify performance changes and opportunities |
| Sales Operations Manager | Monitor order volumes and operational trends | Spot exceptions and support operational planning |
| Finance Analyst | Reconcile reported sales measures | Use consistent, explainable figures |
| BI Analyst | Build reports without recreating core business logic | Reuse a certified dataset |

## 4. Product boundaries

### Included in the initial product

- Curated order-line fact dataset.
- Customer, product, and date dimensions.
- Agreed metric definitions.
- Data dictionary and lineage documentation.
- Automated data quality tests.
- Scheduled batch refresh.
- Controlled access for approved users.

### Not included in the initial product

- Real-time event processing.
- Customer identity resolution across unrelated systems.
- Forecasting and machine learning.
- Profit and margin metrics without validated cost inputs.
- Self-service write-back or operational workflows.

## 5. Functional requirements

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| FR-01 | Provide one record per order line item | Must | Grain is documented and uniqueness is tested using the agreed order-line key |
| FR-02 | Link each order line to a customer | Must | Customer key resolves to a valid dimension record or an agreed unknown member |
| FR-03 | Link each order line to a product | Must | Product key resolves to a valid dimension record or an agreed unknown member |
| FR-04 | Provide a calendar date dimension | Must | Order date can be analysed by day, month, quarter, and year |
| FR-05 | Provide approved order and sales measures | Must | Metric formulas are documented and signed off by business owners |
| FR-06 | Expose a documented, reusable dataset | Must | Data dictionary includes field names, descriptions, types, and ownership |
| FR-07 | Support filtering by date, product, and customer attributes | Should | BI consumer can filter using the published dimensions |
| FR-08 | Show data freshness information | Should | Latest successful load timestamp is accessible to consumers |

## 6. Data requirements

### Proposed logical model

**Fact:** `fct_orders`  
**Grain:** one row per order line item.

Candidate measures:

- `quantity`
- `unit_price`
- `line_amount`

Candidate foreign keys:

- `customer_key`
- `product_key`
- `order_date_key`

**Dimensions:**

- `dim_customers`
- `dim_products`
- `dim_date`

### Important metric definitions to agree

| Metric | Proposed definition | Open decision |
|---|---|---|
| Order line count | Count of order-line records | Confirm treatment of cancelled lines |
| Order count | Count of distinct order IDs | Confirm treatment of cancelled orders |
| Gross line sales | Quantity × unit price | Confirm discounts, tax, shipping, and currency |
| Net sales | Business-approved net sales formula | Requires Finance definition and refund treatment |

Do not publish a metric as certified until its owner approves the definition.

## 7. Non-functional requirements

| ID | Area | Requirement |
|---|---|---|
| NFR-01 | Freshness | Initial target: daily refresh, subject to source availability and business agreement |
| NFR-02 | Reliability | Failed pipeline runs must be visible to the support owner |
| NFR-03 | Data quality | Critical tests must run before the dataset is marked ready |
| NFR-04 | Security | Access must follow least-privilege principles and approved data policies |
| NFR-05 | Privacy | Personal data must be minimised and exposed only where justified |
| NFR-06 | Documentation | Dataset, columns, metrics, owner, and refresh expectations must be documented |
| NFR-07 | Maintainability | Transformation logic must be version-controlled and modular |
| NFR-08 | Observability | Pipeline status, test results, and freshness must be inspectable |

These are proposed requirements. Performance, availability, retention, and recovery targets require platform and stakeholder agreement.

## 8. Data quality requirements

Minimum checks for the initial release:

- Required business keys are not null.
- The agreed order-line key is unique.
- Foreign keys resolve to dimension records.
- Quantity is valid according to agreed business rules.
- Monetary values follow the agreed sign and currency rules.
- Row counts and key measures are reconciled against an agreed source control total where available.

Exceptions must be logged, triaged, and assigned an owner. The team must agree whether a failed check blocks publication or creates a warning.

## 9. Product analytics and success metrics

| Product metric | How it is measured | Initial target |
|---|---|---|
| Adoption | Active users or consuming teams | Set after baseline |
| Reuse | Number of downstream reports / use cases using the dataset | Track after launch |
| Freshness compliance | Refreshes completed within agreed window | Target agreed with users |
| Test pass rate | Passed critical tests / total critical tests | No critical test failure at publication |
| User confidence | Structured user feedback | Baseline during pilot |
| Time saved | Change in recurring report preparation effort | Baseline before launch |

## 10. User experience and consumption

The data product should be discoverable through the organisation's approved catalogue or BI environment.

A consumer should be able to answer:

- What does this dataset represent?
- What is the row-level grain?
- Who owns it?
- When was it last refreshed?
- What do the measures mean?
- What are its known limitations?
- How can an issue be reported?

## 11. Dependencies and open questions

- Which source system is authoritative for orders?
- What is the stable order-line business key?
- How are cancellations, returns, refunds, discounts, tax, and shipping represented?
- Are multiple currencies present?
- What is the agreed business calendar and timezone?
- Which customer attributes are approved for analytical use?
- What refresh window is useful and achievable?
- Which BI or data catalogue platform will expose the product?

## 12. Release acceptance criteria

The initial release can be considered ready for business pilot when:

1. The agreed model grain and key definitions are documented.
2. Required dimensions and the fact dataset are available.
3. Critical data quality tests pass.
4. Finance / business owners approve the published metric definitions.
5. Data freshness and pipeline status are visible.
6. Access has been reviewed and approved.
7. Representative users complete UAT and confirm the priority use cases.
8. Known limitations and support route are published.
