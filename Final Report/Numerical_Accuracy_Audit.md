\# Dataset and Numerical Accuracy Audit



\*\*Project:\*\* HTTP Security Investigation with Splunk SIEM  

\*\*Analyst:\*\* Gaurav Kamble  

\*\*Role:\*\* SOC Analyst L1  

\*\*Organisation:\*\* Indian Cyber Club   

\*\*Phase:\*\* Phase 4 — Quality Assurance  

\*\*Reference:\*\* Step 61.2



\---



\## 1. Audit Objective



The objective of this audit was to verify the numerical consistency, structural completeness and reproducibility of the principal findings documented throughout the HTTP security investigation.



The audit included fresh Splunk searches, comparison with previously established investigation baselines, detection rule CSV reconciliation and numerical discrepancy documentation.



\## 2. Audit Environment



| Parameter | Configuration |

|---|---|

| SIEM platform | Splunk Enterprise 10.6.2.5 |

| Operating system | Windows 11 |

| Index | main |

| Sourcetype | ICC\_HTTP |

| Search time range | All time |

| Search mode | Fast Mode |

| Event sampling | No Event Sampling |

| Timeline audit timezone | UTC (+0000) |

| Dataset observation period | 16–17 March 2012 |



\## 3. Dataset and Field Completeness



| Validation metric | Verified result |

|---|---:|

| Total indexed HTTP events | 2,048,442 |

| Expected HTTP events | 2,048,442 |

| Event count difference | 0 |

| Structurally complete records | 2,015,622 |

| Incomplete records | 32,820 |

| Structural completeness | 98.40% |

| Incomplete record percentage | 1.60% |

| Missing source IP fields | 0 |

| Missing destination IP fields | 0 |

| Missing HTTP method fields | 0 |

| Missing URI fields | 0 |

| Missing User-Agent fields | 32,820 |

| Missing HTTP status fields | 32,820 |

| Records missing both User-Agent and status | 32,820 |



\*\*Assessment:\*\* PASS — Aggregate numerical and structural consistency.



\## 4. HTTP Method Distribution



| HTTP method category | Event count | Percentage |

|---|---:|---:|

| HEAD | 1,296,265 | 63.28% |

| GET | 580,598 | 28.34% |

| POST | 165,307 | 8.07% |

| Other method values | 6,272 | 0.31% |

| Total | 2,048,442 | 100.00% |



The dataset contains 144 distinct method-field values, including 876 unspecified values.



\*\*Assessment:\*\* PASS.



\## 5. HTTP Status Code Distribution



| Status category | Event count |

|---|---:|

| HTTP 404 | 1,728,271 |

| HTTP 200 | 216,649 |

| HTTP 400 | 30,028 |

| HTTP 303 | 11,305 |

| HTTP 403 | 8,674 |

| Other numeric status codes | 16,236 |

| Missing status | 32,820 |

| Unspecified status | 4,459 |

| Total | 2,048,442 |



Numeric status values account for 2,011,163 events, representing 98.18% of the dataset.



\*\*Assessment:\*\* PASS.



\## 6. Network Communication Statistics



| Validation metric | Verified result |

|---|---:|

| Unique source IP values | 71 |

| Unique destination IP values | 88 |

| Unique directional communication pairs | 698 |

| IP field availability | 100% |



\*\*Assessment:\*\* PASS.



\## 7. Scanner and User-Agent Statistics



| Traffic category | Verified events |

|---|---:|

| DirBuster | 1,289,244 |

| Nmap | 10,629 |

| Nikto | 14,963 |

| Browser-identifying | 456,347 |

| Unverified Client | 203,846 |

| Unspecified | 38,525 |

| Missing | 32,820 |

| Other | 2,068 |

| Total | 2,048,442 |



Combined scanner-identifying traffic accounts for 1,314,836 events, representing 64.19% of the dataset.



The initial audit classification discrepancy was resolved by restoring the original Figure 15 browser classification expression.



\*\*Assessment:\*\* PASS — Discrepancy resolved.



\## 8. Investigation Timeline Validation



| Validation metric | Verified result |

|---|---|

| Total timeline events | 2,048,442 |

| Hourly buckets | 33 |

| Active hourly buckets | 20 |

| Zero-event hourly buckets | 13 |

| First hourly bucket | 2012-03-16 12:00 UTC |

| Last hourly bucket | 2012-03-17 20:00 UTC |

| Peak hourly bucket | 2012-03-16 18:00 UTC |

| Peak hourly events | 1,038,881 |

| Peak traffic contribution | 50.72% |

| Event count difference | 0 |



\*\*Assessment:\*\* PASS — Timeline summary metrics.



\## 9. Detection Rule CSV Reconciliation



Ten detection rule CSV files were submitted for reconciliation.



| Detection rule | Expected result rows |

|---|---:|

| DR01 | 107 |

| DR02 | 78 |

| DR03 | 84 |

| DR04 | 46 |

| DR05 | 78 |

| DR06 | 94 |

| DR07 | 243 |

| DR08 | 17 |

| DR09 | 69 |

| DR10 | 49 |

| Total | 865 |



The result rows represent detection groupings rather than unique security incidents. Detection rules may identify overlapping event populations.



The previous reconciliation reported matching row counts and a statistical limitation affecting DR05. Independent repeat verification of the CSV contents and saved SPL implementations remains a quality assurance consideration.



\## 10. Numerical Discrepancy Register



| Issue ID | Description | Status |

|---|---|---|

| QA-001 | Net User-Agent classification difference of 103 events | Resolved |

| QA-002 | Approximate distinct URI count limitation in DR05 | Accepted limitation |



QA-001 was resolved by correcting the reconstructed audit query without modifying the original investigation findings.



QA-002 relates to the use of estimated distinct URI counts. Original estimates have been preserved, and exact-count validation is recommended where resources permit.



Detailed documentation is maintained in \[Numerical Discrepancy Register](../Troubleshooting/Numerical\_Discrepancy\_Register.md).



\## 11. Audit Limitations



\- Matching event counts do not establish cryptographic dataset integrity.

\- Structural field completeness does not guarantee field-value accuracy.

\- Approximate distinct URI counts may affect detection threshold classification.

\- The root cause of incomplete HTTP records remains unconfirmed.

\- Individual investigation CSV rows and saved report contents require further review.

\- Scanner-identifying User-Agents do not independently establish malicious intent.

\- HTTP success responses do not establish successful exploitation.

\- Historical detection results do not establish production detection readiness.



\## 12. Numerical Audit Sign-off



The principal aggregate numerical findings were successfully reproduced through fresh Splunk searches. The User-Agent classification discrepancy was resolved, and the approximate URI counting limitation was documented.



\*\*Overall assessment:\*\* PASS WITH DOCUMENTED LIMITATIONS.



\*\*Audit scope:\*\* Aggregate numerical consistency and reproducibility of selected investigation findings.



\*\*Original evidence preservation:\*\* Confirmed by analyst.



\*\*Analyst:\*\* Gaurav Kamble  

\*\*Sign-off date:\*\* 25 December 2026  

\*\*Next activity:\*\* Step 61.3 — SPL Query and Detection Rule Verification.

