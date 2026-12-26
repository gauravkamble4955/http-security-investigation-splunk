# Preliminary Suspicious User-Agent Watchlist



Investigation: HTTP Security Investigation



Evidence Reference: Figure 10



Classification: Preliminary — Requires Further Investigation



| User-Agent Identifier | Events | Percentage | Classification | Investigation Status |

|---|---:|---:|---|---|

| DirBuster-0.12 | 1289244 | 62.94% | Directory enumeration scanner signature | Pending correlation |

| Nmap Scripting Engine | 10629 | 0.52% | Network security scanner signature | Pending correlation |

| Nikto/2.1.5 | 612 | 0.03% | Web security scanner signature | Pending correlation |

| Mozilla/5.0 SF/2.03b | 203846 | 9.95% | Unverified client identity | Pending classification |



## Supporting Findings



- HEAD requests: 1,296,265 events.

- HTTP 404 responses: 1,728,271 events.

- Missing User-Agent values: 32,820 events.

- Unspecified User-Agent values: 38,525 events.



## Investigation Note



The identified User-Agent strings provide evidence consistent with automated security assessment activity.



User-Agent values can be misleading and do not independently establish software identity, malicious intent, unauthorised activity or successful exploitation.



Further behavioural correlation is required before assigning final threat classifications.





## Investigation Update — Figure 11



### DirBuster Behavioural Correlation



- Total DirBuster-identifying events: 1,289,244

- HEAD requests returning HTTP 404: 1,289,217

- Total HTTP 404 responses: 1,289,221

- HTTP 200 responses: 10

- Unspecified response status: 13

- Dominant method and response combination: 99.9979%



Assessment:

Strong evidence consistent with automated directory enumeration.



Investigation status:

Method and response correlation established.



Pending:

Source IP correlation, destination IP correlation, activity timeline and security impact assessment.



Evidence references:

Figures 5, 6, 10 and 11.



Malicious intent, unauthorised activity and successful exploitation remain unverified.





## Investigation Update — Figure 13



### Nmap Behavioural Correlation



- Total Nmap-identifying events: 10,629

- Percentage of complete dataset: 0.52%

- Distinct method and response combinations: 32

- Distinct HTTP methods: 6

- Total HTTP 404 responses: 6,076

- Total HTTP 200 responses: 1,698

- Total HTTP 503 responses: 1,391

- Total HTTP 500 responses: 72

- Dominant method and response combination: HEAD 404

- Dominant combination event count: 4,609



Assessment:

Recorded behavioural characteristics are consistent with potential automated security assessment activity.



Investigation status:

Method and response correlation established.



Pending:

Source and destination IP correlation, activity timeline analysis, authorisation verification and security impact assessment.



Evidence references:

Figures 10 and 13.



The recorded server errors and service-unavailable responses do not establish that the scanning activity caused service disruption.



Malicious intent, unauthorised activity and successful exploitation remain unverified.



## Investigation Update — Figure 14



### DirBuster Network Correlation



- Total DirBuster-identifying events: 1,289,244

- Unique recorded source IPs: 1

- Unique recorded destination IPs: 1

- Traffic concentration within the identified IP pair: 100%



Assessment:

Direct network endpoint correlation established for the previously identified directory enumeration indicators.



Investigation status:

Source IP, destination IP, HTTP method and response status correlation established.



Confidence in observed traffic relationship: High.



Pending:

Activity timeline, authorisation verification and security impact assessment.



Evidence references:

Figures 7, 8, 10, 11 and 14.



Unauthorised activity and successful exploitation remain unverified.



## Investigation Update — Figure 15



### Consolidated User-Agent Classification



| Scanner Category | Total Events | Dataset Percentage |

|---|---:|---:|

| DirBuster | 1289244 | 62.9378% |

| Nikto | 14963 | 0.7305% |

| Nmap | 10629 | 0.5189% |

| Combined | 1314836 | 64.1871% |



### Updated Nikto Findings



- Initial individual User-Agent count: 612

- Broader Nikto category count: 14,963

- Additional events identified: 14,351

- Percentage of complete dataset: 0.7305%



The original count represented an individual User-Agent value. The updated count represents the broader Nikto keyword-based category.



### Additional Classification Findings



- Browser-identifying events: 456,347

- Unverified client events: 203,846

- Unspecified User-Agent events: 38,525

- Missing User-Agent events: 32,820

- Other User-Agent events: 2,068



Assessment:

Scanner-identifying traffic represents approximately 64.19% of the complete dataset.



Investigation status:

Preliminary signature-based classification completed.



Evidence references:

Figures 10, 11, 13, 14 and 15.



Classification coverage does not establish classification accuracy, malicious intent or unauthorised activity.





## Investigation Update — Figure 17



### DirBuster Chronological Correlation



- Activity date: 16 March 2012

- Total associated events: 1,289,244

- HTTP 200 responses: 10

- HTTP 404 responses: 1,289,221

- Unspecified responses: 13

- HTTP 200 observation window: 71.10 seconds

- HTTP 404 observation window: 11,143.87 seconds

- Unspecified response observation window: 2,075.95 seconds



Assessment:

Chronological evidence supports the previously identified automated directory enumeration indicators.



Investigation status:

Response-category observation windows established.



The exact initial event sequence remains unverified.



Evidence references:

Figures 11, 14 and 17.



Related deliverable:

Preliminary_Investigation_Timeline.md



Successful exploitation, unauthorised access and system compromise remain unverified.



## Investigation Update — Figure 25



### Scanner Activity Timeline Correlation



- Combined scanner-identifying events: 1,314,836

- Scanner-identifying traffic proportion: 64.19%

- DirBuster-identifying contribution to the major traffic peak: 90.75%

- Combined scanner-identifying contribution to the major traffic peak: 90.99%

- Statistical category reconciliation: 100%



### Assessment



The chronological investigation reinforces previously established scanner-identifying traffic observations.



Direct statistical correlation was established between scanner-identifying User-Agent values and the overall HTTP traffic peak.



Existing User-Agent classifications remain preliminary behavioural indicators.



User-Agent values are self-reported, and authorisation status remains unverified.



### Evidence References



Figures 10, 11, 13, 14, 15, 17, 24 and 25.



Successful exploitation and system compromise remain unverified.



## Investigation Update — Figure 31



### Consolidated User-Agent Assessment



- Total scanner-identifying events: 1,314,836

- Unverified client events: 203,846

- Unverified client HTTP 404 responses: 202,319

- Unverified client HTTP 404 proportion: 99.2509%

- Missing User-Agent fields: 32,820

- Associated missing status fields: 32,820

- Associated POST requests: 32,452



### Review Priority Revision



The Mozilla/5.0 SF/2.03b User-Agent review priority has been increased from Medium to High based on the consolidated behavioural observations.



Actual client identity remains unverified.



### Final Assessment Reference



Consolidated User-Agent findings are documented in Final_Suspicious_User_Agent_Assessment.md.



This preliminary watchlist is retained for historical investigation traceability.



Successful exploitation and system compromise remain unverified.
