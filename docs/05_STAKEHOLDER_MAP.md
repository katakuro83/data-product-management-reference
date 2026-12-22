# Stakeholder Map
## Order Performance Data Product

**Document status:** Illustrative portfolio artefact  
**Version:** 1.0  
**Related artefacts:** BRD, PRD, RACI Matrix, Product Roadmap  
**Scenario:** Fictional e-commerce retailer

> This map is a proposed stakeholder view for the case study. Names, roles, influence levels, and engagement assumptions are fictional and must be validated in a real organisation.

## 1. Purpose

Identify the people and groups who influence, build, govern, support, or consume the Order Performance Data Product. The map helps the Data Product Manager plan engagement, resolve decisions, and maintain alignment.

## 2. Stakeholder register

| Stakeholder / role | Interest and expected contribution | Influence | Impact of product | Engagement approach |
|---|---|---:|---:|---|
| Head of Commercial Operations (Business Sponsor) | Owns business outcomes, confirms priorities and funding direction | High | High | Manage closely; monthly steering review and decision log |
| Finance Representative / Finance Data Owner | Approves revenue, refund, tax, discount, and currency definitions | High | High | Manage closely; metric workshops and formal sign-off |
| Sales Operations Manager | Defines operational questions, validates order reporting needs | Medium–High | High | Involve actively; discovery sessions and UAT |
| Commercial Analyst (primary user) | Uses dataset for recurring analysis; provides usability feedback | Medium | High | Involve actively; prototype reviews and pilot feedback |
| BI Analyst / BI Lead | Integrates certified dataset into dashboards and semantic models | Medium–High | High | Collaborate frequently; design reviews and release planning |
| Data Product Manager | Owns product vision, prioritisation, roadmap, adoption, and outcomes | High | High | Coordinate all stakeholder interactions |
| Data Engineering Lead | Owns ingestion/platform implementation and operational feasibility | High | Medium–High | Technical planning, dependency and risk reviews |
| Analytics Engineer | Builds transformations, tests, metric logic, and documentation | Medium | High | Daily delivery collaboration and peer reviews |
| Data Governance / Security | Advises on access, privacy, classification, retention, and policy | High | Medium–High | Engage early at design gates and before release |
| Source System Owner | Confirms source meaning, availability, change notices, and access | Medium–High | Medium | Source-data workshops and change communication |
| Data Platform / Operations | Supports environments, orchestration, monitoring, and incidents | Medium | Medium | Operational readiness and handover reviews |

## 3. Influence–interest assessment

| Segment | Stakeholders | Management strategy |
|---|---|---|
| High influence / high interest | Business Sponsor, Finance Data Owner, Data Product Manager | Manage closely; explicit decisions and regular checkpoints |
| High influence / lower day-to-day interest | Governance / Security, Data Engineering Lead | Keep satisfied; involve at key decision points |
| Lower influence / high interest | Commercial Analyst, Sales Operations, BI Analyst | Keep informed and actively involve in validation |
| Delivery / dependency partners | Source System Owner, Analytics Engineer, Data Platform / Operations | Maintain working-level collaboration and clear hand-offs |

The segments are indicative, not a substitute for direct stakeholder interviews.

## 4. Key decisions and decision owners

| Decision | Recommended decision owner | Contributors |
|---|---|---|
| Business priority and outcome trade-offs | Business Sponsor | Data Product Manager, Sales Operations |
| Revenue and financial metric definitions | Finance Data Owner | Commercial Analyst, Data Product Manager |
| Product scope and backlog ordering | Data Product Manager | Users, Sponsor, delivery leads |
| Source-system meaning and availability | Source System Owner | Data Engineering Lead |
| Technical design and platform feasibility | Data Engineering Lead | Analytics Engineer, Platform / Operations |
| Data access and privacy approval | Governance / Security authority | Data Product Manager, source owner |
| Business acceptance / UAT | Business Sponsor or delegate | Finance, Sales Operations, BI users |

## 5. Engagement cadence

| Touchpoint | Participants | Frequency / trigger | Output |
|---|---|---|---|
| Product working session | Data Product Manager, engineering, analytics | Weekly during delivery | Decisions, blockers, backlog updates |
| Business discovery / metric workshop | Finance, Sales Operations, analysts, DPM | At discovery and when definitions change | Agreed definitions and open questions |
| Steering checkpoint | Sponsor, DPM, delivery lead, Finance as needed | Monthly or at scope gates | Priority and escalation decisions |
| Design / governance review | Engineering, Governance, Security, source owner | Before implementation and release | Design actions and approvals |
| UAT / pilot review | Representative consumers, BI, DPM | Before pilot and at pilot close | Acceptance evidence and feedback |

## 6. Risks to stakeholder alignment

- Revenue definitions may remain disputed. Mitigation: assign a named Finance Data Owner and do not certify unresolved metrics.
- Users may have different expectations of the dataset. Mitigation: agree priority decisions and use cases during discovery.
- Governance may be engaged too late. Mitigation: include access and privacy review before build, not only before launch.
- Source-system changes may affect reliability. Mitigation: establish a source contact and change-notification route.

## 7. Review and maintenance

The Data Product Manager should review this map at discovery, before MVP scope approval, and whenever ownership or stakeholder influence changes.

**Approval status:** Example only — no real stakeholder consultation or approval is implied.
