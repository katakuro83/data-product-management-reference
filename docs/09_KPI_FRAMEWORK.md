# KPI Framework
## Order Performance Data Product

**Document status:** Proposed measurement framework  
**Version:** 1.0

> All targets are intentionally left for baseline and stakeholder agreement. No performance results are claimed.

## 1. Measurement approach

Measure product success across four dimensions:

1. **Business value** — does the product improve the work and decisions it was created to support?
2. **Adoption and reuse** — are intended consumers using the product?
3. **Data trust and quality** — is the data fit for its agreed purpose?
4. **Service reliability** — is the product available and refreshed as expected?

A dashboard view count alone is not proof of business value. Combine usage telemetry with user feedback and operational evidence.

## 2. KPI catalogue

| KPI | Dimension | Definition / formula | Data source | Owner | Target |
|---|---|---|---|---|---|
| Active consumer adoption | Adoption | Distinct approved users who queried or used the dataset during the period | Warehouse / BI usage logs | DPM | Set after baseline |
| Consuming team coverage | Adoption | Number of target teams with at least one active consumer | BI / access logs | DPM | Set after baseline |
| Downstream reuse | Adoption | Count of approved reports, dashboards, or products using the certified dataset | BI catalogue / lineage | BI Lead | Track baseline, then agree target |
| Report preparation effort | Business value | Median analyst hours spent preparing selected recurring reports per cycle | Time study / user survey | Business Sponsor | Baseline before pilot |
| Metric discrepancy rate | Business value / trust | Material metric discrepancies confirmed per reporting cycle | Issue log / reconciliation | Finance Data Owner | Reduce from baseline |
| Critical test pass rate | Data quality | Passed critical checks ÷ total executed critical checks × 100 | dbt test results | Analytics Engineering | No critical failure at publication |
| Freshness compliance | Reliability | Scheduled refreshes completed within agreed window ÷ scheduled refreshes × 100 | Orchestration metadata | Data Engineering | Agree service target |
| Pipeline success rate | Reliability | Successful production refresh runs ÷ total scheduled production runs × 100 | Airflow / platform logs | Data Engineering | Agree service target |
| Data issue resolution time | Reliability / trust | Median elapsed time from accepted issue to resolution or agreed workaround | Issue tracker | Data Engineering | Establish baseline |
| Consumer confidence | Business value / trust | Average response to a consistent user-confidence question set | Pilot survey | DPM | Baseline during pilot |

## 3. KPI definitions and guardrails

- Define the measurement period, eligible users, and exclusions before comparing periods.
- Distinguish unique users from query volume; automated service accounts should not inflate adoption.
- Define what qualifies as a material metric discrepancy with Finance.
- A test pass rate must not hide criticality: any failed critical test may block publication even if the overall percentage is high.
- Freshness must be measured against an agreed business deadline and timezone, not an arbitrary timestamp.
- Report preparation effort should compare like-for-like recurring reports and account for changes in scope.

## 4. Baseline and target-setting plan

| Stage | Activity | Output |
|---|---|---|
| Before pilot | Select representative reports and users; capture current effort and discrepancy examples | Baseline dataset |
| During pilot | Capture usage, refresh, test, and issue telemetry | Initial operational and adoption view |
| After pilot | Survey consumers and compare report-preparation effort | Pilot outcome review |
| After adoption period | Review trends with Sponsor and owners | Approved targets and improvement priorities |

## 5. Product review cadence

| Review | Frequency | Questions |
|---|---|---|
| Operational health | Each refresh / daily review as appropriate | Did the pipeline run? Did critical checks pass? Is data fresh? |
| Product performance | Monthly | Are target users adopting and reusing the dataset? |
| Business value review | Quarterly or after pilot | Is manual effort or metric inconsistency improving? |
| KPI definition review | When product scope or business definitions change | Are metrics still meaningful and consistently measured? |

## 6. Decision rules

- Do not claim business benefit without a baseline and comparable post-release measurement.
- If adoption is low, investigate discoverability, usability, trust, and relevance before adding features.
- If data quality is below the agreed threshold, prioritise remediation over expansion.
- If freshness targets are repeatedly missed, review source dependencies and operational capacity.

**Approval status:** Proposed framework only. KPI owners and numerical targets require stakeholder agreement.
