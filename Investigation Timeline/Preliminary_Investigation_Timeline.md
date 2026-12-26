# HTTP Security Investigation — Preliminary Timeline

## Investigation Information

- Analyst: Gaurav Kamble

- Platform: Splunk Enterprise SIEM

- Dataset: ICC_HTTP

- Timeline status: Preliminary

- Timezone: Splunk display timezone, pending verification

## Chronological Evidence

| Date | Time | Recorded Observation | Evidence |
|---|---|---|---|
| 2012-03-16 | 17:48:30 | Earliest observed DirBuster HTTP 200 response | Figure 17 |
| 2012-03-16 | 17:48:30 | Earliest observed DirBuster HTTP 404 response | Figure 17 |
| 2012-03-16 | 17:49:41 | Latest observed DirBuster HTTP 200 response | Figure 17 |
| 2012-03-16 | 17:57:21 | Earliest unspecified DirBuster response | Figure 17 |
| 2012-03-16 | 18:31:57 | Latest unspecified DirBuster response | Figure 17 |
| 2012-03-16 | 20:54:13 | Latest observed DirBuster HTTP 404 response | Figure 17 |

## Associated Network Indicators

- Recorded source IP: 192.168.203.63

- Recorded destination IP: 192.168.229.101

- User-Agent category: DirBuster

- Total associated events: 1,289,244

## Observation Windows

- HTTP 200: 71.10 seconds

- HTTP 404: 11,143.87 seconds

- Unspecified responses: 2,075.95 seconds

## Investigation Notes

The earliest HTTP 200 and HTTP 404 responses share the same displayed second. Their exact chronological order remains unverified.

The recorded observation windows do not establish continuous activity.

The timeline will be expanded during subsequent investigation stages.

No successful exploitation or system compromise has been established.

## Evidence References

- Figure 11 — Directory Enumeration Analysis

- Figure 14 — DirBuster Traffic Analysis

- Figure 17 — Successful Responses and Enumeration Correlation

## Investigation Update — Figure 24

### Overall HTTP Traffic Timeline

Dataset: ICC_HTTP

Time bucket size: 1 hour

Exported time-zone offset: UTC (+0000)

### Timeline Summary

| Metric | Recorded Result |
|---|---:|
| Total HTTP events | 2,048,442 |
| Hourly buckets | 33 |
| Non-zero hourly buckets | 20 |
| Zero-event hourly buckets | 13 |
| Peak hourly request count | 1,038,881 |
| Peak hourly contribution | 50.72% |
| Average requests per hourly bucket | 62,074 |

### Daily Activity Distribution

| Date (UTC) | Recorded Events | Dataset Contribution |
|---|---:|---:|
| 2012-03-16 | 1,956,755 | 95.52% |
| 2012-03-17 | 91,687 | 4.48% |

### Chronological Observations

- A substantial concentration of recorded HTTP activity occurred during the first recorded day.

- Five consecutive hourly buckets accounted for 1,805,351 events.

- The highest-volume hourly bucket accounted for approximately half of the complete dataset.

- Thirteen consecutive hourly buckets contained no recorded HTTP events.

- Lower overall traffic volumes were recorded during the second day.

### Assessment

The overall HTTP timeline provides additional chronological context for previously identified behavioural indicators.

Scanner-specific temporal correlation remains pending.

### Time-Zone Verification Update

The Figure 24 CSV export contains the +0000 time-zone offset.

The exported hourly timestamps are therefore identified as UTC.

Earlier timeline entries and original timestamp interpretation require independent verification before final timeline consolidation.

### Evidence References

- Figure 17 — Successful Response Correlation

- Figure 23 — Suspicious Communication Pattern Analysis

- Figure 24A — HTTP Traffic Timeline Statistics

- Figure 24B — HTTP Traffic Timeline Visualization

### Investigation Status

Overall HTTP traffic timeline analysis completed.

Further chronological correlation remains pending.

## Investigation Update — Figure 25

### Scanner Activity Timeline Analysis

Dataset: ICC_HTTP

Time bucket size: 1 hour

Exported time-zone offset: UTC (+0000)

### Timeline Summary

| Metric | Recorded Result |
|---|---:|
| Total HTTP events | 2,048,442 |
| Hourly statistical records | 33 |
| Scanner-identifying events | 1,314,836 |
| Scanner-identifying traffic proportion | 64.19% |
| Hourly buckets containing scanner-identifying traffic | 17 |
| Other traffic | 733,606 |

### Traffic Peak Correlation

| Metric | Recorded Result |
|---|---:|
| Overall peak hourly request count | 1,038,881 |
| DirBuster-identifying contribution | 942,748 |
| DirBuster-identifying proportion | 90.75% |
| Combined scanner-identifying contribution | 945,294 |
| Combined scanner-identifying proportion | 90.99% |

### Chronological Observations

- Scanner-identifying traffic was the dominant contributor to the major HTTP traffic peak.

- DirBuster and Nikto-identifying events were recorded exclusively on 16 March 2012.

- Nmap-identifying events were recorded on both 16 and 17 March 2012.

- Daily event totals matched the overall HTTP traffic timeline.

- Scanner-identifying category totals matched Figure 15.

### Assessment

The investigation establishes direct statistical correlation between scanner-identifying User-Agent values and the overall HTTP traffic peak.

The findings reinforce previously established behavioural observations.

User-Agent identification does not independently establish malicious intent or successful exploitation.

### Evidence References

- Figure 11 — Directory Enumeration Analysis

- Figure 13 — Nmap Traffic Analysis

- Figure 14 — DirBuster Traffic Analysis

- Figure 15 — Browser and Scanner Traffic Comparison

- Figure 17 — Successful Response Correlation

- Figure 24 — HTTP Traffic Timeline Analysis

- Figure 25A — Scanner Activity Timeline Statistics

- Figure 25B — Scanner Activity Timeline Visualization

### Investigation Status

Scanner activity timeline analysis completed.

Further source-specific and HTTP response timeline correlation remains pending.

## Investigation Update — Figure 26

### Suspicious Source IP Timeline Analysis

Dataset: ICC_HTTP

Time bucket size: 1 hour

Exported time-zone offset: UTC (+0000)

### Timeline Summary

| Metric | Recorded Result |
|---|---:|
| Total HTTP events | 2,048,442 |
| Hourly statistical records | 33 |
| Selected source IP addresses | 5 |
| Selected source events | 1,917,149 |
| Other source events | 131,293 |
| Selected source contribution | 93.59% |
| Statistical reconciliation | 100% |

### Chronological Observations

- The five previously selected sources accounted for the majority of recorded HTTP traffic.

- Different chronological traffic distributions were observed across the selected source categories.

- Previously established directory enumeration observations were reinforced.

- Overlapping activity was observed across multiple source categories.

- All source category totals matched the previously established source IP analysis.

### Assessment

The investigation provides additional chronological context for previously identified HTTP behavioural indicators.

Source-specific traffic concentration and chronological overlap do not independently establish malicious intent or coordination.

### Evidence References

- Figure 7 — Source IP Analysis

- Figure 14 — DirBuster Traffic Analysis

- Figure 16 — HTTP 404 Response Investigation

- Figure 19 — HTTP POST Request Analysis

- Figure 23 — Suspicious Communication Pattern Analysis

- Figure 24 — HTTP Traffic Timeline Analysis

- Figure 25 — Scanner Activity Timeline Analysis

- Figure 26A — Suspicious Source IP Timeline Statistics

- Figure 26B — Suspicious Source IP Timeline Visualization

### Investigation Status

Source IP timeline analysis completed.

HTTP response timeline correlation and activity peak analysis remain pending.

## Investigation Update — Figure 27

### HTTP Response Timeline Analysis

Dataset: ICC_HTTP

Time bucket size: 1 hour

Exported time-zone offset: UTC (+0000)

### Timeline Summary

| Metric | Recorded Result |
|---|---:|
| Total HTTP events | 2,048,442 |
| Hourly statistical records | 33 |
| Populated response categories | 8 |
| HTTP 404 responses | 1,728,271 |
| HTTP 200 responses | 216,649 |
| HTTP 5xx responses | 2,302 |
| Missing status fields | 32,820 |
| Unspecified status values | 4,459 |
| Statistical reconciliation | 100% |

### Traffic Peak Correlation

| Metric | Recorded Result |
|---|---:|
| Overall peak hourly request count | 1,038,881 |
| HTTP 404 contribution | 982,635 |
| HTTP 404 proportion | 94.59% |
| Missing status field contribution | 32,537 |
| Proportion of all missing status fields | 99.14% |

### Chronological Observations

- HTTP 404 responses dominated the major recorded traffic peak.

- Missing status fields were substantially concentrated within the same hourly bucket.

- Successful HTTP responses and server errors exhibited different chronological distributions.

- All response category totals matched previously established investigation results.

### Assessment

The response timeline provides additional chronological context for previously established directory enumeration observations and data-quality findings.

The underlying cause of the missing status field concentration remains unverified.

HTTP response codes do not independently establish malicious intent, successful exploitation or system compromise.

### Evidence References

- Figure 3 — Improved Field Extraction Validation

- Figure 4 — Missing HTTP Status Code Investigation

- Figure 6 — HTTP Status Code Analysis

- Figure 16 — HTTP 404 Response Investigation

- Figure 24 — HTTP Traffic Timeline Analysis

- Figure 25 — Scanner Activity Timeline Analysis

- Figure 26 — Suspicious Source IP Timeline Analysis

- Figure 27A — HTTP Response Timeline Statistics

- Figure 27B — HTTP Response Timeline Visualization

### Investigation Status

HTTP response timeline analysis completed.

Final activity peak analysis remains pending.

## Investigation Update — Figure 28

### HTTP Activity Peak Analysis

Dataset: ICC_HTTP

Time bucket size: 1 hour

Exported time-zone offset: UTC (+0000)

### Consolidated Timeline Summary

| Metric | Recorded Result |
|---|---:|
| Complete HTTP dataset | 2,048,442 |
| Retained hourly buckets | 10 |
| Events within retained buckets | 2,026,137 |
| Dataset coverage | 98.91% |
| Events outside retained buckets | 22,305 |
| Highest hourly request count | 1,038,881 |
| Highest bucket dataset contribution | 50.7157% |
| Scanner-identifying events within retained buckets | 1,308,424 |
| HTTP 404 responses within retained buckets | 1,723,327 |
| POST requests within retained buckets | 163,402 |
| Missing status fields within retained buckets | 32,818 |

### Chronological Observations

- Recorded HTTP activity was heavily concentrated within the ten highest-volume hourly buckets.

- Scanner-identifying traffic and HTTP 404 responses represented substantial proportions of the recorded traffic concentrations.

- Different HTTP behavioural patterns were identified across the retained activity buckets.

- Missing HTTP status fields were substantially concentrated within the retained buckets.

- Previously established timeline measurements were successfully reconciled.

### Assessment

The investigation consolidates previously established chronological and behavioural observations.

The findings provide supporting evidence for the final incident assessment and defensive monitoring recommendations.

Traffic concentration and overlapping behavioural indicators do not independently establish malicious intent, causation or successful exploitation.

### Evidence References

- Figure 24 — HTTP Traffic Timeline Analysis

- Figure 25 — Scanner Activity Timeline Analysis

- Figure 26 — Suspicious Source IP Timeline Analysis

- Figure 27 — HTTP Response Timeline Analysis

- Figure 28 — HTTP Activity Peak Analysis

### Investigation Status

All five Level 6 timeline investigations have been executed.

Final incident investigation and consolidated evidence assessment remain pending.

Successful exploitation and system compromise remain unverified.

## Investigation Update — Figure 29

### Consolidated Incident Timeline

All 33 hourly statistical records have been reviewed.

The consolidated timeline successfully reconciled all previously established numerical measurements.

Total HTTP events: 2,048,442

Active hourly buckets: 20

Zero-event hourly buckets: 13

Missing statistical cells: 0

Exported time-zone offset: UTC (+0000)

### Final Timeline Reference

The consolidated timeline is documented in Final_Incident_Timeline.md.

Detailed chronological statistical evidence is retained in 29_Consolidated_Incident_Timeline_Results.csv.

This preliminary timeline is retained for historical investigation traceability.

### Investigation Status

Consolidated timeline analysis completed.

Final suspicious indicator assessment and incident severity evaluation remain pending.

Successful exploitation and system compromise remain unverified.
