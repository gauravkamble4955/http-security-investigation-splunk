\# Incident Severity and Impact Assessment



\## HTTP Security Investigation with Splunk SIEM



\*\*Analyst:\*\* Gaurav Kamble



\*\*Role:\*\* SOC Analyst L1



\*\*Organisation:\*\* Indian Cyber Club



\*\*Dataset:\*\* ICC\_HTTP



\*\*Observation period:\*\* 16–17 March 2012



\## 1. Executive Assessment



The investigation analysed 2,048,442 recorded HTTP events using Splunk Enterprise.



Substantial scanner-identifying activity, automated enumeration indicators, unusual HTTP behaviour and incomplete indexed records were identified.



The available evidence supports a suspected reconnaissance and automated scanning classification.



Successful exploitation and system compromise remain unverified.



\## 2. Incident Classification



| Assessment Parameter | Result |

|---|---|

| Incident category | Suspected reconnaissance and automated scanning |

| Severity | Medium — Provisional |

| Investigation priority | High |

| Behavioural evidence | Strong |

| Successful exploitation | Unverified |

| Unauthorised access | Unverified |

| System compromise | Unverified |

| Operational impact | Undetermined |



\## 3. Consolidated Security Evidence



| Indicator | Recorded Count |

|---|---:|

| Total HTTP events | 2,048,442 |

| Unique source IP addresses | 71 |

| Unique destination IP addresses | 88 |

| Scanner-identifying events | 1,314,836 |

| HTTP 200 responses | 216,649 |

| HTTP 401 responses | 2,364 |

| HTTP 403 responses | 8,674 |

| HTTP 404 responses | 1,728,271 |

| HTTP 5xx responses | 2,302 |

| POST requests | 165,307 |

| phpMyAdmin-related requests | 17,520 |

| Missing status fields | 32,820 |



\## 4. Severity Assessment Framework



| Severity | Assessment Criteria |

|---|---|

| Critical | Confirmed severe compromise or major operational impact |

| High | Strong evidence of compromise or substantial security impact |

| Medium | Significant suspicious behaviour requiring further investigation |

| Low | Limited security indicators with minimal observed impact |

| Informational | Observations primarily relevant to monitoring or data quality |



The framework represents a qualitative project-specific assessment methodology.



\## 5. Severity Justification



The investigation identified substantial behavioural evidence consistent with automated scanning and resource discovery.



However, confirmed unauthorised access, successful exploitation and operational impact were not established.



Medium severity and High investigation priority were therefore selected provisionally.



\## 6. CIA Triad Impact Assessment



| Security Dimension | Potential Concern | Confirmed Impact |

|---|---|---|

| Confidentiality | Unauthorised information access | Not established |

| Integrity | Unauthorised data modification | Not established |

| Availability | Service degradation or disruption | Not established |



\## 7. Monitoring Visibility



A total of 32,820 indexed HTTP events contained missing status fields.



Incomplete records represent a confirmed monitoring visibility limitation.



The underlying cause remains unverified.



\## 8. Investigation Confidence



\### High Confidence



\- Recorded HTTP event counts.

\- Source and destination address distributions.

\- Recorded HTTP response-code distributions.

\- User-Agent category counts.

\- Missing HTTP field correlations.



\### Behavioural Assessment



Strong evidence consistent with automated enumeration and scanning.



\### Unverified Findings



\- Actual originating software identity.

\- Scanner authorisation.

\- Individual identity and malicious intent.

\- Unauthorised access.

\- Successful exploitation.

\- Data exfiltration.

\- Service disruption.

\- System compromise.



\## 9. Recommended Defensive Actions



| Recommended Action | Priority |

|---|---|

| Verify scanner authorisation | High |

| Review application and authentication logs | High |

| Correlate endpoint security telemetry | High |

| Investigate incomplete indexed records | High |

| Review service performance and availability | Medium |

| Develop and validate defensive detection rules | High |

| Reassess severity following additional evidence | High |



\## 10. Supporting Evidence



\- Figure 4 — Missing HTTP Status Code Investigation

\- Figure 11 — Directory Enumeration Analysis

\- Figure 14 — DirBuster Traffic Analysis

\- Figure 15 — Browser and Scanner Traffic Comparison

\- Figure 16 — HTTP 404 Response Investigation

\- Figure 17 — Successful Response Correlation

\- Figure 18 — Unusual HTTP Method Analysis

\- Figure 19 — HTTP POST Request Analysis

\- Figure 23 — Suspicious Communication Pattern Analysis

\- Figure 29 — Consolidated Incident Timeline

\- Figure 30 — Suspicious Source IP Assessment

\- Figure 31 — Suspicious URI and User-Agent Assessment

\- Figure 32 — Incident Severity and Impact Assessment



\## 11. Supporting Files



\- Investigation Results/32\_Incident\_Severity\_and\_Impact\_Assessment\_Results.csv

\- SPL Queries/32\_Incident\_Severity\_and\_Impact\_Assessment.txt

\- Evidence Screenshots/32\_Incident\_Severity\_and\_Impact\_Assessment.png



\## 12. Assessment Limitations



The investigation is limited to the available historical HTTP dataset.



Asset criticality, organisational severity policies, scanner authorisation and actual business impact have not been independently verified.



Additional application, authentication, endpoint and service availability evidence would be required to establish confirmed incident impact.



\## 13. Final Assessment



The recorded HTTP activity is consistent with suspected reconnaissance and automated scanning.



\*\*Provisional severity:\*\* Medium



\*\*Investigation priority:\*\* High



\*\*Confirmed system compromise:\*\* Not established



\*\*Operational impact:\*\* Undetermined



The severity classification remains subject to revision if additional evidence becomes available.

