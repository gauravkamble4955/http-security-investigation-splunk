# Final Suspicious User-Agent Assessment



## HTTP Security Investigation with Splunk SIEM



**Analyst:** Gaurav Kamble



**Role:** SOC Analyst L1



**Organisation:** Indian Cyber Club



**Dataset:** ICC_HTTP



**Observation period:** 16–17 March 2012



## 1. Assessment Summary



The investigation consolidated recorded HTTP User-Agent values into eight analytical categories.



The assessment considers scanner-identifying traffic, HTTP response-code distributions, URI categories and incomplete field observations.



## 2. User-Agent Distribution



| Category | Total Events | Review Priority |

|---|---:|---|

| DirBuster | 1,289,244 | High |

| Browser-identifying | 456,347 | Context-dependent |

| Unverified Client | 203,846 | High |

| Unspecified | 38,525 | Context-dependent |

| Missing | 32,820 | Data-quality review |

| Nikto | 14,963 | High |

| Nmap | 10,629 | High |

| Other | 2,068 | Unclassified |



Combined scanner-identifying traffic accounted for 1,314,836 events, representing approximately 64.19% of the complete dataset.



## 3. Scanner-Identifying Traffic



| Category | Total Events | HTTP 404 Responses | HTTP 200 Responses |

|---|---:|---:|---:|

| DirBuster | 1,289,244 | 1,289,221 | 10 |

| Nmap | 10,629 | 6,076 | 1,698 |

| Nikto | 14,963 | 14,271 | 87 |



These observations support behavioural interpretations consistent with automated scanning and resource discovery.



Actual software identity and authorisation remain unverified.



## 4. Unverified Client Assessment



**Recorded User-Agent:** Mozilla/5.0 SF/2.03b



| Metric | Result |

|---|---:|

| Total events | 203,846 |

| HTTP 404 responses | 202,319 |

| HTTP 404 proportion | 99.2509% |

| HTTP 200 responses | 6 |

| phpMyAdmin-related requests | 3,865 |



The review priority was increased from Medium to High following the consolidated behavioural assessment.



The actual client identity remains unverified.



## 5. Missing User-Agent Correlation



| Metric | Result |

|---|---:|

| Missing User-Agent fields | 32,820 |

| Associated missing status fields | 32,820 |

| Associated POST requests | 32,452 |

| POST proportion | 98.8787% |



All missing User-Agent fields were associated with missing HTTP status fields.



The underlying cause of incomplete indexed records remains unverified.



## 6. Investigation Confidence



**High confidence:** Recorded User-Agent category counts and associated statistical measurements.



**Moderate confidence:** Behavioural interpretations consistent with automated scanning and resource discovery.



**Unverified:** Actual originating software, authorisation, malicious intent and successful exploitation.



## 7. Recommended Defensive Follow-Up



- Verify whether scanner-identifying activity was authorised.

- Correlate User-Agent indicators with additional security telemetry.

- Monitor unusual User-Agent and response-code combinations.

- Investigate incomplete HTTP records.

- Avoid automatic blocking based solely on User-Agent strings.



## 8. Supporting Evidence



- Figure 10 — HTTP User-Agent Analysis

- Figure 11 — Directory Enumeration Analysis

- Figure 13 — Nmap Traffic Analysis

- Figure 14 — DirBuster Traffic Analysis

- Figure 15 — Browser and Scanner Traffic Comparison

- Figure 17 — Successful Response Correlation

- Figure 25 — Scanner Activity Timeline Analysis

- Figure 31 — Suspicious URI and User-Agent Assessment



## 9. Supporting Files



- Investigation Results/31_Suspicious_URI_and_User_Agent_Assessment_Results.csv

- SPL Queries/31_Suspicious_URI_and_User_Agent_Assessment.txt

- Evidence Screenshots/31_Suspicious_URI_and_User_Agent_Assessment.png



## 10. Final Assessment



The consolidated User-Agent assessment identified substantial scanner-identifying activity, unusual client behaviour and incomplete HTTP records.



The findings support prioritised defensive investigation and monitoring recommendations.



User-Agent classifications do not independently establish malicious intent, successful exploitation or system compromise.
