# Preliminary Suspicious IP Watchlist

Investigation: HTTP Security Investigation  
Evidence References: Figures 2 and 7  
Classification: Preliminary — Requires Further Investigation

|Source IP|Total Requests|Priority|Reason|Investigation Status|
|-|-:|-|-|-|
|192.168.203.63|1289498|High|Exceptional HTTP traffic volume|Pending correlation|
|192.168.202.79|232259|Medium|High HTTP traffic volume|Pending correlation|
|192.168.202.102|212234|High|High traffic volume and unusually long encoded request URIs|Pending correlation|
|192.168.202.110|169126|Medium|High HTTP traffic volume|Pending correlation|
|192.168.202.118|14032|High|Previously observed unusually long SEARCH request URI|Pending correlation|

## Investigation Note

These IP addresses are preliminary investigation candidates. Their inclusion does not establish malicious activity or successful exploitation. Classifications must be updated as additional evidence becomes available.

## Investigation Update — Figure 14

### Dominant Source IP Correlation

- Source IP: 192.168.203.63

- Total recorded source events: 1,289,498

- DirBuster-identifying events: 1,289,244

- Percentage of source traffic associated with DirBuster: 99.98%

Assessment:

Strong evidence consistent with automated directory enumeration.

Investigation status:

User-Agent and destination IP correlation established.

Confidence in recorded traffic association: High.

Pending:

Activity timeline, authorisation verification and security impact assessment.

Evidence references:

Figures 7, 10, 11 and 14.

Malicious intent and successful exploitation remain unverified.

## Investigation Update — Figure 16

### HTTP 404 Behavioural Correlation

| Source IP | Total Requests | HTTP 404 Responses | 404 Rate | Review Priority |
|---|---:|---:|---:|---|
| 192.168.203.63 | 1289498 | 1289282 | 99.9832% | High |
| 192.168.202.79 | 232259 | 222401 | 95.7556% | High |
| 192.168.202.110 | 169126 | 109343 | 64.6518% | High |
| 192.168.202.102 | 212234 | 42558 | 20.0524% | High |
| 192.168.202.138 | 47379 | 26583 | 56.1071% | Medium |
| 192.168.202.140 | 28332 | 13379 | 47.2222% | Medium |
| 192.168.202.118 | 14032 | 11610 | 82.7395% | High |
| 192.168.202.96 | 10487 | 8780 | 83.7227% | Medium |
| 192.168.202.125 | 8794 | 3268 | 37.1617% | Medium |

### Additional Observations

- Total source IP addresses associated with HTTP 404 responses: 46

- Total HTTP 404 responses: 1,728,271

- Dominant source contribution: 74.5995%

- Combined contribution of the top three sources: Approximately 93.79%

### Low-Volume Observation

Source IP: 192.168.202.73

- Total requests: 3

- HTTP 404 responses: 3

- HTTP 404 rate: 100%

- Review priority: Low based on currently available evidence.

A high HTTP 404 percentage alone is insufficient to establish suspicious activity.

### Assessment

The observed traffic distribution supports further investigation of potential automated resource discovery and directory enumeration.

Review priorities are preliminary analyst judgements based on traffic volume, response patterns and previous investigation evidence. They do not represent confirmed threat severity.

### Investigation Status

HTTP 404 behavioural correlation completed.

Pending:

Further User-Agent correlation, destination correlation, activity timeline analysis, authorisation verification and security impact assessment.

Evidence references:

Figures 2, 6, 7, 11, 14 and 16.

Malicious intent and successful exploitation remain unverified.

## Investigation Update — Figure 19

### HTTP POST Behavioural Correlation

Source IP: 192.168.202.102

- Total HTTP requests: 212,234

- Total POST requests: 153,830

- Contribution to overall POST traffic: 93.0572%

- POST proportion of source traffic: Approximately 72.48%

- POST HTTP 200 responses: 118,497

- POST HTTP 404 responses: 2,447

- POST HTTP 401 responses: 4

- Remaining POST response values: 32,882

### Assessment

The source demonstrates an exceptional concentration of POST traffic within the investigated dataset.

Previous investigations identified unusually long HTTP requests and substantial HTTP request volumes associated with the same source.

Review priority: High for further investigation.

This priority represents a preliminary analyst judgement and does not establish confirmed threat severity.

### Pending Investigation

- Source and destination correlation

- User-Agent correlation

- Application context verification

- Activity timeline analysis

- Authorisation verification

- Security impact assessment

### Evidence References

- Figure 2 — Failed Extraction Investigation

- Figure 7 — Source IP Analysis

- Figure 16 — HTTP 404 Response Investigation

- Figure 19 — HTTP POST Request Analysis

Malicious intent, unauthorised activity and system compromise remain unverified.

## Investigation Update — Figure 20

### Source and Destination Communication Correlation

- Total HTTP requests analysed: 2,048,442

- Unique source IP addresses: 71

- Unique destination IP addresses: 88

- Unique communication pairs: 698

- Highest-volume communication pair requests: 1,289,360

- Highest-volume pair contribution: 62.9434%

- Top three pair contribution: 76.04%

- Top ten pair contribution: 85.54%

### Correlation Assessment

The dominant communication relationship is consistent with the previously established DirBuster findings.

Previously identified DirBuster events account for approximately 99.9910% of the dominant communication pair's recorded traffic.

Additional high-volume communication relationships require further contextual review.

### Investigation Status

Source and destination pair correlation completed.

Pending:

- Multiple destination analysis

- Multiple URI analysis

- Further behavioural correlation

- Activity timeline analysis

- Application context and authorisation verification

### Evidence References

Figures 7, 8, 14 and 20.

Malicious intent and system compromise remain unverified.

## Investigation Update — Figure 21

### Multiple Destination Behavioural Analysis

- Total HTTP events analysed: 2,048,442

- Total source IP addresses: 71

- Dataset destination IP addresses: 88

- Combined destination counts: 698

- Maximum distinct destination count: 57

- Maximum destination coverage: 64.77%

- Multiple-destination sources: 46

- Single-destination sources: 25

### Assessment

The investigation identified substantial variation between concentrated and distributed HTTP communication patterns.

High request volume and high destination diversity represent different behavioural characteristics.

Destination diversity alone is insufficient to establish malicious activity or assign confirmed threat severity.

Existing source IP review priorities remain preliminary and require additional contextual validation.

### Evidence References

- Figure 7 — Source IP Analysis

- Figure 8 — Destination IP Analysis

- Figure 14 — DirBuster Traffic Analysis

- Figure 20 — Source and Destination IP Pair Analysis

- Figure 21 — Multiple Destination Analysis

### Investigation Status

Multiple destination analysis completed.

Further application context, behavioural correlation, authorisation verification and chronological analysis remain pending.

No system compromise has been established.

## Investigation Update — Figure 23

### Consolidated Communication Pattern Analysis

- Total HTTP events analysed: 2,048,442

- Unique source IP addresses: 71

- Scanner-identifying events: 1,314,836

- Scanner-identifying traffic proportion: 64.19%

- Sources with matching scanner identifiers: 14

- Sources without matching scanner identifiers: 57

### Behavioural Observations

- Previously established directory enumeration indicators were reinforced.

- High-volume POST activity demonstrated distinct HTTP behavioural characteristics.

- Destination diversity provided additional communication context.

- Scanner-identifying event totals matched the previously established User-Agent analysis.

### Assessment

The consolidated investigation provides supporting evidence for further defensive analysis.

Existing review priorities remain preliminary.

Individual behavioural indicators do not independently establish malicious intent, unauthorised activity or system compromise.

### Pending Investigation

- Chronological activity analysis

- Investigation timeline development

- Application context verification

- Authorisation verification

- Defensive detection search development

- Final incident assessment

### Evidence References

Figures 7, 8, 11, 13, 14, 15, 16, 19, 20, 21, 22 and 23.

### Investigation Status

Level 5 source and destination correlation searches completed.

Further temporal and contextual investigation remains pending.

## Investigation Update — Figure 26

### Source IP Timeline Correlation

- Total HTTP events analysed: 2,048,442

- Selected source IP addresses: 5

- Selected source events: 1,917,149

- Selected source contribution: 93.59%

- Other source events: 131,293

- Hourly statistical records: 33

- Statistical reconciliation: 100%

### Assessment

The chronological investigation reinforces previously established source IP behavioural observations.

Different traffic distributions were identified across the selected source categories.

Existing source IP review priorities remain preliminary.

Traffic concentration and chronological overlap do not independently establish malicious intent, coordination or unauthorised activity.

### Evidence References

Figures 7, 14, 16, 19, 20, 21, 22, 23, 24, 25 and 26.

### Investigation Status

Source-specific chronological analysis completed.

Final incident assessment remains pending.

Successful exploitation and system compromise remain unverified.

## Investigation Update — Figure 30

### Consolidated Source IP Assessment

- Total HTTP events analysed: 2,048,442

- Source IP records: 71

- High-priority review candidates: 5

- Medium-priority review candidates: 9

### Additional Data-Quality Finding

All 32,820 missing HTTP status fields were associated with three recorded source IP addresses.

Approximately 99.57% were associated with 192.168.202.102.

The underlying cause remains unverified.

### Final Assessment Reference

Consolidated source IP findings and qualitative review priorities are documented in Final_Suspicious_Source_IP_Assessment.md.

This preliminary watchlist is retained for historical investigation traceability.

### Investigation Status

Consolidated source IP assessment completed.

Final incident severity and impact assessment remain pending.

Successful exploitation and system compromise remain unverified.

