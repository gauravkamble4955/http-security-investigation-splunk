\# Evidence Verification Audit



\## 1. Project Information



| Parameter | Details |

|---|---|

| Project | HTTP Security Investigation with Splunk SIEM |

| Analyst | Gaurav Kamble |

| Role | SOC Analyst L1 |

| Organisation | Indian Cyber Club |

| Audit Date | 26 December 2026 |

| Audit Phase | Phase 4 — Quality Assurance |

| Audit Step | 61.4 — Evidence Screenshot Verification |

| Assessment | Accepted with Documented Limitations |



\## 2. Audit Objective



The objective of this audit was to assess the completeness, technical integrity, readability, numerical consistency and documentation suitability of the screenshots collected during the HTTP security investigation.



\## 3. Evidence Inventory



| Evidence Category | Expected | Recorded as Reviewed |

|---|---:|---:|

| Investigation Screenshots | 37 | 37 |

| Detection Rule Screenshots | 10 | 10 |

| Dashboard Screenshots | 15 | 15 |

| Total | 62 | 62 |



The recorded evidence inventory coverage was 100%.



\## 4. Verification Methodology



The evidence verification process included:



\- Screenshot collection and inventory verification.

\- Filename and figure numbering checks.

\- Archive and PNG technical integrity checks.

\- Preliminary visual readability screening.

\- Selected screenshot-to-result comparisons.

\- Supporting CSV numerical reconciliation.

\- Detection threshold and timestamp alignment checks.

\- Dashboard KPI and visual consistency assessment.

\- Documentation of evidence limitations and corrective actions.



\## 5. Audit Results



| Audit Step | Verification Area | Assessment |

|---|---|---|

| 61.4.1 | Evidence collection and inventory | Completed |

| 61.4.2 | Filename and figure numbering | Completed |

| 61.4.3 | Image integrity and readability | Accepted with Limitations |

| 61.4.4 | Field extraction and dataset evidence | Accepted with Limitations |

| 61.4.5 | HTTP traffic and suspicious activity evidence | Accepted with Limitations |

| 61.4.6 | Timeline and final investigation evidence | Accepted with Limitations |

| 61.4.7 | Detection rule evidence | Accepted with Limitations |

| 61.4.8 | Dashboard screenshot evidence | Accepted with Limitations |

| 61.4.9 | Evidence discrepancies and corrective actions | Completed |

| 61.4.10 | Evidence verification sign-off | Completed upon Analyst Confirmation |



\## 6. Key Numerical Baselines



| Indicator | Recorded Value |

|---|---:|

| Total HTTP Events | 2,048,442 |

| Unique Source IPs | 71 |

| Unique Destination IPs | 88 |

| Directional Source-Destination Pairs | 698 |

| Scanner-Identifying Events | 1,314,836 |

| HTTP 404 Responses | 1,728,271 |

| HTTP 200 Responses | 216,649 |

| HTTP POST Requests | 165,307 |

| Missing HTTP Status Fields | 32,820 |

| Detection Rules | 10 |

| Grouped Detection Results | 865 |

| Dashboard Panels | 12 |



These baselines were used during the recorded numerical and visual consistency assessments.



\## 7. Discrepancies and Corrective Actions



No additional numerical discrepancies were recorded during the evidence verification process.



Previously identified quality assurance findings remain documented in the numerical discrepancy register. Approximate URI diversity counting remains an accepted analytical limitation.



Evidence presentation limitations and pending publication considerations are documented in the following supporting registers:



\- \[Numerical Discrepancy Register](../Troubleshooting/Numerical\_Discrepancy\_Register.md)

\- \[Evidence Discrepancy and Corrective Action Register](../Troubleshooting/Evidence\_Discrepancy\_and\_Corrective\_Action\_Register.md)

\- \[Query Performance and Known Limitations](../Troubleshooting/Query\_Performance\_and\_Known\_Limitations.md)



\## 8. Audit Limitations



\- Screenshot review depth varied between technical validation, visual screening and selected numerical comparisons.

\- Not every screenshot cell was independently compared with its corresponding CSV export.

\- Some statistics tables contain small text, long queries or paginated results.

\- Estimated URI diversity values are not exact distinct counts.

\- Detection result groups may overlap and do not represent unique incidents.

\- Historical detection searches do not establish production alert effectiveness.

\- Dashboard screenshots demonstrate successful rendering at capture time rather than long-term stability.

\- This sign-off consolidates previously recorded audit results and does not constitute a new independent re-execution of all investigation searches.



\## 9. Publication Considerations



The original investigation evidence must be preserved privately.



Raw suspicious request content, potentially sensitive HTTP information, personal identifiers and administrator interface details require review before public distribution.



Publication approval remains pending Step 61.9 — Privacy and Safe Publication Review.



\## 10. Final Audit Conclusion



The recorded evidence verification results support acceptance of the investigation screenshots, detection rule evidence and dashboard evidence with documented limitations.



The evidence inventory is complete according to the recorded review. No immediate screenshot replacement requirement has been identified.



This assessment does not establish successful exploitation, confirmed compromise or production detection effectiveness.



\## 11. Analyst Sign-off



| Parameter | Details |

|---|---|

| Analyst | Gaurav Kamble |

| Role | SOC Analyst L1 |

| Sign-off Date | 26 December 2026 |

| Evidence Assessment | Accepted with Documented Limitations |

| Publication Approval | Pending |

| Next Audit Step | 61.5 — Timeline and Suspicious Indicators Review |



\*\*Final Status: Evidence Verification Complete upon Analyst Confirmation.\*\*

