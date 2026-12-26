\# Final Investigation Findings



\## HTTP Security Investigation with Splunk SIEM



\*\*Analyst:\*\* Gaurav Kamble



\*\*Role:\*\* SOC Analyst L1



\*\*Organisation:\*\* Indian Cyber Club



\*\*SIEM Platform:\*\* Splunk Enterprise



\*\*Dataset:\*\* ICC\_HTTP



\*\*Observation period:\*\* 16–17 March 2012



\## 1. Executive Overview



The HTTP security investigation examined 2,048,442 recorded HTTP events to identify suspicious behavioural indicators, automated scanning activity, unusual resource access and potential security concerns.



The investigation was conducted across seven structured analytical levels.



\## 2. Investigation Coverage



| Metric | Result |

|---|---:|

| Total HTTP events | 2,048,442 |

| Unique source addresses | 71 |

| Unique destination addresses | 88 |

| Investigation levels | 7 |

| Investigation evidence figures | 33 |

| Scanner-identifying events | 1,314,836 |

| HTTP 404 responses | 1,728,271 |

| HTTP 200 responses | 216,649 |

| HTTP 5xx responses | 2,302 |

| Missing status fields | 32,820 |



\## 3. Investigation Levels



| Level | Investigation Area |

|---|---|

| Level 1 | Dataset Overview |

| Level 2 | URI and User-Agent Analysis |

| Level 3 | Scanner Traffic Analysis |

| Level 4 | HTTP Behavioural Analysis |

| Level 5 | Communication Pattern Analysis |

| Level 6 | Timeline Analysis |

| Level 7 | Final Incident Investigation |



\## 4. Major Findings



\### Automated Directory Enumeration



A total of 1,289,244 DirBuster-identifying events were recorded.



The associated behavioural observations were consistent with automated directory enumeration.



\### Scanner-Identifying Traffic



| User-Agent Category | Events |

|---|---:|

| DirBuster | 1,289,244 |

| Nmap | 10,629 |

| Nikto | 14,963 |

| Total | 1,314,836 |



Combined scanner-identifying traffic represented approximately 64.19% of the dataset.



\### HTTP Response Distribution



HTTP 404 responses accounted for 1,728,271 events, representing approximately 84.37% of the dataset.



\### Unverified Client Behaviour



The Mozilla/5.0 SF/2.03b User-Agent category accounted for 203,846 events.



Approximately 99.25% of these events contained HTTP 404 responses.



\### POST Request Concentration



A total of 165,307 POST requests were recorded.



One recorded source address accounted for approximately 93.06% of all POST activity.



\### Administrative Application Access



A total of 17,520 phpMyAdmin-related requests were identified.



Unauthorised administrative access remains unverified.



\### Unusual HTTP Method Values



A total of 6,272 events contained method-field values other than HEAD, GET and POST.



\### Monitoring Visibility Limitation



A total of 32,820 indexed events contained missing User-Agent and HTTP status fields.



The underlying cause remains unverified.



\## 5. High-Priority Source Review Candidates



| Source IP Address | Primary Observation |

|---|---|

| 192.168.203.63 | Directory enumeration indicators |

| 192.168.202.79 | HTTP 404 concentration and scanner indicators |

| 192.168.202.102 | POST concentration and incomplete records |

| 192.168.202.110 | Elevated request and HTTP 404 volumes |

| 192.168.202.118 | Unusual URI and HTTP 404 observations |



These are qualitative review priorities rather than confirmed malicious classifications.



\## 6. Final Incident Classification



| Assessment Parameter | Result |

|---|---|

| Incident category | Suspected reconnaissance and automated scanning |

| Severity | Medium — Provisional |

| Investigation priority | High |

| Behavioural evidence | Strong |

| Malicious intent | Unverified |

| Unauthorised access | Unverified |

| Successful exploitation | Unverified |

| System compromise | Unverified |

| Operational impact | Undetermined |



\## 7. CIA Triad Impact Assessment



| Security Dimension | Confirmed Impact |

|---|---|

| Confidentiality | Not established |

| Integrity | Not established |

| Availability | Not established |

| Monitoring visibility | Confirmed data-quality limitation |



\## 8. Investigation Confidence



\*\*High confidence:\*\* Recorded statistical measurements, source and destination distributions, HTTP response distributions and missing field correlations.



\*\*Behavioural assessment:\*\* Strong evidence consistent with automated scanning and resource discovery.



\*\*Unverified:\*\* Actual originating software, individual identity, authorisation, malicious intent, successful exploitation and system compromise.



\## 9. Recommended Defensive Follow-Up



\- Verify scanner authorisation.

\- Review application and authentication logs.

\- Correlate endpoint security telemetry.

\- Investigate incomplete indexed HTTP records.

\- Review administrative application access controls.

\- Review service availability and performance records.

\- Validate defensive monitoring searches.

\- Reassess severity following additional evidence collection.



\## 10. Investigation Limitations



The investigation was restricted to historical HTTP records.



User-Agent values are self-reported, and HTTP response codes do not independently establish exploitation outcomes.



Selected URI diversity calculations were estimated due to processing limitations.



Organisational severity policies, asset criticality and actual business impact were not independently verified.



\## 11. Supporting Investigation Documents



\- Final\_Suspicious\_Source\_IP\_Assessment.md

\- Final\_Suspicious\_URI\_Assessment.md

\- Final\_Suspicious\_User\_Agent\_Assessment.md

\- Final\_Incident\_Timeline.md

\- Incident\_Severity\_and\_Impact\_Assessment.md

\- HTTP Security Investigation Report.docx



\## 12. Final Statistical Evidence



\- Evidence Screenshots/33\_Final\_Investigation\_Findings.png

\- SPL Queries/33\_Final\_Investigation\_Findings.txt

\- Investigation Results/33\_Final\_Investigation\_Findings\_Results.csv



All seventeen selected numerical counts matched previously established investigation results.



\## 13. Final Conclusion



The recorded HTTP activity was consistent with suspected reconnaissance and automated scanning.



The investigation established substantial behavioural evidence and a confirmed monitoring visibility limitation.



Provisional Medium severity and High investigation priority were assigned.



Successful exploitation, unauthorised access and system compromise remain unverified.



The analytical investigation of the available HTTP dataset is complete, and the findings provide a foundation for defensive monitoring and further security investigation.

