# Final Suspicious Source IP Assessment

## HTTP Security Investigation with Splunk SIEM

**Analyst:** Gaurav Kamble

**Role:** SOC Analyst L1

**Organisation:** Indian Cyber Club

**Dataset:** ICC_HTTP

**Observation period:** 16–17 March 2012

## 1. Assessment Summary

The investigation examined 2,048,442 recorded HTTP events across 71 source IP addresses.

Source-specific behavioural observations were consolidated to establish evidence-based investigation priorities.

The assessment considers request volume, destination diversity, scanner-identifying traffic, HTTP response codes, POST requests and missing status fields.

Review priorities do not represent confirmed malicious classifications.

## 2. Assessment Framework

| Priority | Definition |
|---|---|
| High | Multiple substantial behavioural indicators supported by investigation evidence |
| Medium | Noteworthy behavioural observations requiring contextual review |
| Low | Limited supporting evidence |
| Unclassified | Insufficient evidence for a meaningful classification |

## 3. High-Priority Review Candidates

| Source IP | Total Requests | Primary Evidence |
|---|---:|---|
| 192.168.203.63 | 1,289,498 | Directory enumeration indicators |
| 192.168.202.79 | 232,259 | HTTP 404 concentration and scanner indicators |
| 192.168.202.102 | 212,234 | POST concentration and missing status fields |
| 192.168.202.110 | 169,126 | Elevated HTTP request and 404 volumes |
| 192.168.202.118 | 14,032 | Unusual URI and HTTP 404 observations |

## 4. Medium-Priority Review Candidates

| Source IP | Total Requests | Primary Evidence |
|---|---:|---|
| 192.168.204.45 | 1,888 | Destination diversity and scanner indicators |
| 192.168.202.108 | 1,336 | Destination diversity and scanner indicators |
| 192.168.202.96 | 10,487 | HTTP 404 concentration and missing fields |
| 192.168.202.140 | 28,332 | Broad destination coverage |
| 192.168.202.138 | 47,379 | Elevated HTTP request and 404 volumes |
| 192.168.202.125 | 8,794 | POST and HTTP 404 observations |
| 192.168.202.4 | 141 | Destination diversity and scanner indicators |
| 2001:dbb:c18:202:20c:29ff:fe41:4be7 | 106 | Scanner-identifying traffic |
| 2001:dbb:c18:202:20c:29ff:fe93:571e | 96 | Scanner-identifying traffic |

## 5. Missing Status Field Correlation

| Source IP | Missing Status Fields |
|---|---:|
| 192.168.202.102 | 32,678 |
| 192.168.202.118 | 83 |
| 192.168.202.96 | 59 |
| Total | 32,820 |

Approximately 99.57% of missing status fields were associated with 192.168.202.102.

This observation provides additional context for the existing data-quality investigation.

The underlying cause remains unverified.

## 6. Investigation Confidence

**High confidence:** Recorded source-specific statistical measurements.

**Moderate confidence:** Behavioural interpretations and qualitative review priorities.

**Unverified:** Individual identity, authorisation, malicious intent, successful exploitation and system compromise.

## 7. Recommended Defensive Follow-Up

- Review relevant application and authentication logs where available.

- Correlate source-specific observations with endpoint security evidence.

- Verify whether recorded scanner activity was authorised.

- Investigate incomplete HTTP records and ingestion limitations.

- Maintain monitoring visibility across IPv4 and IPv6 traffic.

- Validate detection logic before applying automated enforcement.

## 8. Supporting Evidence

- Figure 7 — Source IP Analysis

- Figure 14 — DirBuster Traffic Analysis

- Figure 16 — HTTP 404 Response Investigation

- Figure 19 — HTTP POST Request Analysis

- Figure 20 — Source and Destination IP Pair Analysis

- Figure 21 — Multiple Destination Analysis

- Figure 22 — Multiple URI Analysis

- Figure 23 — Suspicious Communication Pattern Analysis

- Figure 26 — Suspicious Source IP Timeline Analysis

- Figure 30 — Suspicious Source IP Assessment

## 9. Supporting Files

- Investigation Results/30_Suspicious_Source_Assessment_Results.csv

- SPL Queries/30_Suspicious_Source_Assessment.txt

- Evidence Screenshots/30_Suspicious_Source_Assessment.png

## 10. Final Assessment

The consolidated source IP assessment establishes qualitative investigation priorities based on recorded HTTP behavioural indicators.

Sources not explicitly prioritised remain unclassified.

The available evidence does not independently establish confirmed malicious activity, successful exploitation or system compromise.

