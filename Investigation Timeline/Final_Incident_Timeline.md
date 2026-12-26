# Final Incident Timeline

## HTTP Security Investigation with Splunk SIEM

**Analyst:** Gaurav Kamble

**Role:** SOC Analyst L1

**Organisation:** Indian Cyber Club

**Dataset:** ICC_HTTP

**Observation period:** 16–17 March 2012

**Time-zone offset:** UTC (+0000)

**Investigation status:** Consolidated timeline completed; subsequent final investigation findings recorded in Figure 33.

## 1. Executive Timeline Summary

The investigation analysed 2,048,442 recorded HTTP events using Splunk Enterprise.

Previously established HTTP behavioural observations were consolidated into a unified chronological statistical timeline.

The investigation identified significant traffic concentrations, scanner-identifying User-Agent values, HTTP response-code patterns, unusual HTTP behaviour and data-quality observations.

The available HTTP evidence does not independently establish successful exploitation or system compromise.

## 2. Timeline Evidence Summary
| Metric | Recorded Result |
|---|---:|
| Total HTTP events | 2,048,442 |
| Unique source IP addresses | 71 |
| Unique destination IP addresses | 88 |
| Unique source-destination pairs | 698 |
| Hourly statistical records | 33 |
| Active hourly buckets | 20 |
| Zero-event hourly buckets | 13 |
| Scanner-identifying events | 1,314,836 |
| HTTP 404 responses | 1,728,271 |
| HTTP 200 responses | 216,649 |
| HTTP 5xx responses | 2,302 |
| POST requests | 165,307 |
| Missing status fields | 32,820 |

## 3. Consolidated Behavioural Observations
| Observation | Supporting Evidence | Assessment |
|---|---|---|
| Directory enumeration indicators | Figures 11 and 14 | Strong evidence consistent with automated enumeration |
| Scanner-identifying traffic | Figures 10, 13 and 15 | User-Agent-based identification |
| HTTP 404 concentration | Figures 16 and 27 | Consistent with resource discovery behaviour |
| Successful HTTP responses | Figures 17 and 27 | Exploitation remains unverified |
| Unusual HTTP method values | Figure 18 | Requires contextual assessment |
| POST request concentration | Figure 19 | Submitted content remains unverified |
| Source-destination relationships | Figures 20 and 21 | Recorded communication patterns |
| Estimated URI diversity | Figure 22 | Approximate statistical measurement |
| Consolidated source behaviour | Figure 23 | Preliminary investigation priorities |
| Chronological traffic concentration | Figures 24–29 | Statistically supported |
| Missing HTTP status fields | Figures 3, 4, 27 and 29 | Data-quality issue; cause unverified |

## 4. Consolidated Activity Measurements
| Timeline Measurement | Recorded Result |
|---|---:|
| Highest hourly request count | 1,038,881 |
| Highest bucket contribution | Approximately 50.72% |
| Highest hourly POST count | 101,021 |
| Highest hourly HTTP 200 count | 112,768 |
| Highest hourly HTTP 5xx count | 1,296 |
| Events within ten highest-volume buckets | 2,026,137 |
| Top ten bucket dataset coverage | Approximately 98.91% |

The recorded activity demonstrates substantial variation in HTTP request volume and behavioural characteristics.

The highest-volume activity was associated with substantial scanner-identifying and HTTP 404 concentrations.

Separate POST request concentrations were also identified.

These observations do not independently establish coordination or a common attack objective.

## 5. Detailed Chronological Evidence

The complete 33-row chronological statistical timeline is retained in:

[Consolidated timeline CSV](../Investigation%20Results/29_Consolidated_Incident_Timeline_Results.csv)

The corresponding SPL query is retained in:

[Consolidated timeline SPL](../SPL%20Queries/29_Consolidated_Incident_Timeline.txt)

The supporting screenshot is retained in:

[Consolidated timeline screenshot](../Evidence%20Screenshots/29_Consolidated_Incident_Timeline.png)

The CSV serves as the detailed chronological evidence source for this document.

## 6. Investigation Confidence

**High confidence:** Recorded event counts, HTTP field distributions and statistical concentrations.

**Moderate confidence:** Behavioural interpretations consistent with automated enumeration and scanner-identifying activity.

**Unverified:** Attacker identity, authorisation, malicious intent, successful exploitation, service disruption and system compromise.

## 7. Investigation Limitations

- HTTP logs provide limited visibility into endpoint and application activity.
- User-Agent values are self-reported.
- Hourly aggregation may conceal shorter activity bursts.
- Some indexed events contain incomplete HTTP fields.
- URI diversity measurements in Figure 22 are approximate.
- Zero-event intervals do not independently establish network inactivity.
- Additional endpoint, authentication and application evidence would be required to establish compromise.

## 8. Evidence References

- Figure 24 — HTTP Traffic Timeline Analysis
- Figure 25 — Scanner Activity Timeline Analysis
- Figure 26 — Suspicious Source IP Timeline Analysis
- Figure 27 — HTTP Response Timeline Analysis
- Figure 28 — HTTP Activity Peak Analysis
- Figure 29 — Consolidated Incident Timeline Analysis

## 9. Final Timeline Assessment

The consolidated incident timeline successfully reconciles previously established HTTP investigation measurements.

The findings provide a structured evidence base for suspicious indicator assessment, incident severity evaluation and defensive monitoring recommendations.

The final incident classification was pending when this timeline was prepared. Subsequent investigation findings are recorded in Figure 33. Successful exploitation and system compromise remain unverified.

Successful exploitation and system compromise remain unverified.
