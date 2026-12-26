# Dashboard Verification Audit

**Project:** HTTP Security Investigation with Splunk SIEM  
**Audit date:** 26 December 2026  
**Phase:** Phase 4 — Quality Assurance  
**Reference:** Step 61.6 — Dashboard Verification

## 1. Scope and evidence

The audit covers the historical HTTP Security Investigation Dashboard, its exported configuration, saved queries, documentation and functional testing. The dashboard uses `main` and `ICC_HTTP`. The historical observation period is 16–17 March 2012 (UTC).

The supplied Dashboard.zip passed ZIP integrity testing and contains 29 files. Its JSON parses successfully and contains 12 visualisations and 12 data sources. The updated README contains 16 numbered sections and documents the live QA results. The two temporary WEBP screenshots passed image integrity checks and visually corroborate the twelve rendered panels and four baseline KPIs. Earlier query consistency and corrective action reviews are recorded in the QA history; this sign-off does not independently repeat every earlier check.

## 2. Baseline KPI results

| Metric | Expected | Analyst-reported live value |
|---|---:|---:|
| Total HTTP events | 2,048,442 | 2,048,442 |
| Unique source IPs | 71 | 71 |
| Unique destination IPs | 88 | 88 |
| Scanner-identifying events | 1,314,836 | 1,314,836 |

## 3. Live numerical comparisons

| Test | Matches | Comparisons |
|---|---:|---:|
| Initial KPIs | 4 | 4 |
| Methods and status codes | 12 | 12 |
| Top-five samples from four ranked charts | 20 | 20 |
| Scanner distribution | 3 | 3 |
| Selected timeline buckets | 6 | 6 |
| Restricted historical range | 1 | 1 |
| No-data KPIs | 4 | 4 |
| Baseline restoration | 4 | 4 |
| Post-refresh KPIs | 4 | 4 |
| **Total** | **58** | **58** |

All comparisons matched according to analyst submissions. These include repeated KPI checks and sampled chart values, not 58 distinct metrics.

## 4. Global time range and refresh tests

| Condition | Expected D01 | Reported D01 | Result |
|---|---:|---:|---|
| All time baseline | 2,048,442 | 2,048,442 | Pass |
| 16 March 2012, 18:00–19:00 UTC | 1,038,881 | 1,038,881 | Pass |
| Last 24 hours | 0 | 0 | Pass |
| Restored All time | 2,048,442 | 2,048,442 | Pass |

All twelve panels reportedly loaded following one normal browser refresh. No unexpected rendering errors were reported during live testing. The historical D06 and D08 errors did not recur during the tested session; permanent resolution is not established.

## 5. Corrective actions and documentation

QA-007 (saved query inconsistencies) and QA-008 (README relative paths) remain recorded as resolved in the discrepancy register. The analyst confirmed replacement of the updated dashboard README. No new dashboard corrective actions were identified during the live tests. The register records 20 findings, 19 resolved and one accepted statistical limitation (QA-002), with zero outstanding recorded corrective actions.

## 6. Residual limitations

- Historical data, not live network monitoring; scanner labels are based on User-Agent strings and do not establish malicious intent or compromise.
- Numerical checks are sampled and repeated; screenshots do not show every exact chart value.
- Fresh JSON reimport, long-term stability and performance benchmarking remain untested.
- Small labels, long strings and visible browser/account details require publication review.
- Preserve original evidence privately. Dataset redistribution authorisation, privacy review and GitHub rendering/navigation remain pending.

## 7. References

- [Dashboard documentation](../Dashboard/README.md)
- [Dashboard configuration](../Dashboard/HTTP_Security_Investigation_Dashboard.json)
- [Numerical discrepancy register](../Troubleshooting/Numerical_Discrepancy_Register.md)
- [Evidence discrepancy register](../Troubleshooting/Evidence_Discrepancy_and_Corrective_Action_Register.md)

## 8. Sign-off

**Assessment:** Accepted with documented limitations, subject to analyst confirmation of local filing and report update.

The dashboard meets the tested historical investigation requirements. This sign-off is not production readiness certification or publication approval. Live results rely on analyst observations, supported by two screenshots; no direct access to the local Splunk instance was used.
