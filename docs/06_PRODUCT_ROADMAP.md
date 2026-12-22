# Product Roadmap
## Order Performance Data Product

**Document status:** Illustrative, proposed roadmap  
**Version:** 1.0  
**Planning horizon:** Example 2–3 quarters; dates and capacity are not committed

> This roadmap communicates outcomes and sequencing, not a delivery promise. All timing, dependencies, and scope are fictional planning assumptions.

## 1. Product direction

Build a trusted, reusable order-performance data product that reduces manual reconciliation and enables consistent commercial and finance analysis.

## 2. Roadmap principles

- Prioritise business outcomes and risk reduction over feature volume.
- Deliver a small, usable analytical dataset before adding advanced capabilities.
- Resolve metric ownership and data access before certifying outputs.
- Treat data quality, documentation, security, and observability as product capabilities.
- Re-plan when discovery evidence, capacity, or dependencies change.

## 3. Outcome-based roadmap

| Horizon | Theme | Intended outcome | Candidate capabilities | Exit evidence |
|---|---|---|---|---|
| Now — Discovery & definition | Align on problem and definitions | Stakeholders agree what the product is and which decisions it supports | Stakeholder map, metric workshops, source profiling, Data Product Canvas, initial backlog | Sponsor confirms problem and priority use cases; Finance owner identified; key unknowns logged |
| Next — Feasibility & foundation | Prove the riskiest assumptions and prepare foundations | Team understands source feasibility, grain, key quality risks, and access constraints | PoC checks, source-to-target mapping, first data contract draft, architecture decisions, access review | Evidence for source availability and stable order-line key; critical risks have owners |
| Then — MVP build & pilot | Provide a trusted first release | Approved users can consume a documented order-line dataset | `fct_orders`, `dim_customers`, `dim_products`, `dim_date`; critical dbt tests; daily batch refresh target; certified BI dataset; runbook | MVP acceptance criteria met; critical tests pass; metric definitions approved; pilot UAT completed |
| Later — Adoption & expansion | Increase reuse and operational maturity | More teams can use the product safely and confidently | Usage monitoring, improved freshness observability, additional dimensions, self-service documentation, support process | Adoption and reuse measured; support ownership active; improvement priorities evidence-based |
| Future — Advanced use cases | Extend value only when foundations are stable | Product supports broader analysis without weakening trust | Historical attribute tracking, additional source domains, profitability metrics when cost data is validated | Business case and data readiness approved for each extension |

## 4. Prioritisation view

| Candidate | Priority | Rationale | Dependency |
|---|---|---|---|
| Agree order-line grain and stable key | Must | Foundation for trustworthy joins and uniqueness | Source profiling, source owner |
| Approve order and revenue definitions | Must | Prevents conflicting commercial reporting | Finance Data Owner |
| Core fact and dimensions | Must | Delivers the primary analytical capability | Source access, model design |
| Critical data quality tests | Must | Prevents publication of invalid data | Agreed rules and keys |
| Data dictionary, lineage, ownership | Must | Makes the product understandable and supportable | Metadata and owner decisions |
| Daily batch refresh | Proposed Must for MVP | Fits initial reporting use case if source availability supports it | Platform and source schedule |
| Certified BI dataset / simple dashboard | Should / MVP decision | Provides a familiar consumption route | BI capacity and user validation |
| Historical customer attribute tracking | Later | Useful but not required for initial order performance use case | History requirements |
| Real-time processing and predictive features | Not in initial roadmap | Not justified by current problem statement | New business case and architecture review |

## 5. Roadmap dependencies and risks

- Finance approval of revenue, refunds, discounts, tax, shipping, and currency treatment.
- Source-system access, data availability, and a stable order-line key.
- Privacy and access review for customer attributes.
- Availability of BI and business users for UAT.
- Platform capability for orchestration, monitoring, and controlled publication.

## 6. Roadmap governance

The Data Product Manager owns roadmap communication and recommends changes. The Business Sponsor confirms major business priority trade-offs. Engineering and governance leads advise on feasibility, risk, and mandatory controls.

Review the roadmap monthly during active delivery and at each major evidence gate. Changes should record the reason, impact, owner, and decision date.

**Important:** This roadmap is a proposal for a fictional case study. No work is claimed to have been delivered.
