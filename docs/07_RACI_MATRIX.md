# RACI Matrix
## Order Performance Data Product

**Document status:** Illustrative responsibility model  
**Version:** 1.0

> Roles and assignments are proposed for the fictional case. Confirm actual organisational authority before using a RACI in a real programme.

## 1. RACI definitions

- **R — Responsible:** performs the work.
- **A — Accountable:** owns the outcome and final decision. Aim for one A per activity.
- **C — Consulted:** provides input before the decision or work is completed.
- **I — Informed:** receives updates.

## 2. Roles

| Abbreviation | Role |
|---|---|
| BS | Business Sponsor — Head of Commercial Operations |
| DPM | Data Product Manager |
| FIN | Finance Data Owner / Representative |
| BIZ | Sales Operations and representative business users |
| BI | BI Analyst / BI Lead |
| DE | Data Engineering Lead |
| AE | Analytics Engineer |
| GOV | Data Governance / Security |
| SRC | Source System Owner |
| OPS | Data Platform / Operations |

## 3. Responsibility matrix

| Activity / deliverable | BS | DPM | FIN | BIZ | BI | DE | AE | GOV | SRC | OPS |
|---|---|---|---|---|---|---|---|---|---|---|
| Define business problem and desired outcomes | A | R | C | C | I | I | I | I | I | I |
| Maintain product vision and roadmap | C | A/R | C | C | C | C | I | I | I | I |
| Prioritise product backlog | C | A/R | C | C | C | C | C | I | I | I |
| Approve revenue and financial metric definitions | I | C | A/R | C | C | I | C | I | C | I |
| Define operational use cases and UAT scenarios | I | A | C | R | R | I | C | I | I | I |
| Confirm source meaning and source access | I | C | C | I | I | R | C | C | A | I |
| Design ingestion and platform approach | I | C | I | I | C | A/R | C | C | C | C |
| Build transformations and data tests | I | C | C | I | C | A | R | C | C | I |
| Define data contract and change process | I | A | C | I | C | R | R | C | C | C |
| Approve data access and privacy controls | I | C | I | I | I | C | C | A/R | C | C |
| Publish dataset and BI consumption layer | I | A | C | C | R | C | R | C | I | C |
| Monitor pipeline and operational incidents | I | C | I | I | I | A | R | I | C | R |
| Coordinate business acceptance / pilot | A | R | C | R | R | C | C | I | I | I |
| Track adoption and product outcomes | C | A/R | C | C | C | I | I | I | I | I |

## 4. Governance notes

1. The Business Sponsor is accountable for business outcomes and major business priority decisions, not for technical implementation.
2. The Data Product Manager coordinates product decisions and owns product-level outcomes and prioritisation.
3. Finance is the proposed authority for financial metric definitions; this authority must be confirmed.
4. Governance / Security retains approval authority for access and privacy decisions under the organisation's policies.
5. Engineering accountability for technical delivery does not replace source-system ownership or business sign-off.
6. Where one team combines roles, retain the decision rights even if the same person performs multiple functions.

## 5. Escalation

- Unresolved business priority conflict → Business Sponsor.
- Unresolved financial metric definition → Finance Data Owner, then Sponsor if business trade-off remains.
- Source availability or semantic dispute → Source System Owner.
- Technical feasibility or operational risk → Data Engineering Lead / Platform Operations.
- Access, privacy, or policy concern → Governance / Security authority.

**Approval status:** Example only — this matrix has not been agreed by real stakeholders.
