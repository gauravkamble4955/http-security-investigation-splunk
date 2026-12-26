# DR03 — Excessive HTTP Request Volume

## Rule Information

| Parameter | Details |
|---|---|
| Rule ID | DR03 |
| Rule Name | Excessive HTTP Request Volume |
| Author | Gaurav Kamble |
| Role | SOC Analyst L1 |
| Organisation | Indian Cyber Club |
| Platform | Splunk Enterprise |
| Log Source | HTTP Logs |
| Index | main |
| Sourcetype | ICC_HTTP |
| Detection Type | Volume-based threshold |
| Detection Window | Five minutes |
| Initial Testing Threshold | 1,000 HTTP events |
| Suggested Review Priority | High |
| Rule Status | Historically tested |

## Detection Objective

Identify unusually concentrated HTTP request activity associated with individual source IP addresses.

The detection supports preliminary identification of automated scanning, abnormal application activity and other high-volume HTTP communication patterns.

## Detection Logic

The search extracts source and destination IP addresses from the HTTP records.

Events are grouped by source IP address and fixed five-minute intervals.

The search calculates the total HTTP event count and number of distinct destination IP addresses associated with each group.

Groups meeting the initial testing threshold are returned for defensive analyst review.

## SPL Search

The complete tested SPL query is available in:

[DR03_Excessive_HTTP_Request_Volume.txt](../SPL%20Queries/DR03_Excessive_HTTP_Request_Volume.txt)

## Historical Validation Results

| Metric | Recorded Value |
|---|---:|
| Total Dataset Events | 2,048,442 |
| Detection Matches | 84 |
| Highest Interval Count | 203,903 |
| Highest Matching Source IP | 192.168.202.79 |
| Detection Window | Five minutes |
| Event Sampling | None |

## Security Findings

The detection identified substantial concentrations of HTTP request activity associated with previously identified suspicious source IP addresses.

The highest matching interval contained 203,903 HTTP events associated with source IP address 192.168.202.79.

Repeated high-volume activity was also observed from 192.168.203.63.

Additional high-volume matches were associated with 192.168.202.110 and 192.168.202.102.

All four source IP addresses had previously been assigned high analyst review priorities during the historical HTTP investigation.

## Correlation with DR01 and DR02

Several five-minute intervals associated with 192.168.203.63 contained identical aggregate counts of total HTTP events, HTTP 404 responses and DirBuster-identifying events.

The highest matching interval associated with 192.168.202.79 contained 203,903 HTTP events, of which 202,319 were HTTP 404 responses.

These observations provided supporting evidence of concentrated automated HTTP activity.

The findings do not independently establish malicious intent, successful exploitation, service disruption or confirmed system compromise.

## Potential False Positives

- Authorised vulnerability assessments.
- Legitimate load testing.
- Automated application testing.
- High-volume legitimate application traffic.
- Misconfigured applications or automated retry behaviour.

## Recommended Analyst Actions

- Review the source IP address and associated asset information.
- Verify whether the observed activity was authorised.
- Review destination system and application logs.
- Correlate activity with HTTP status-code and User-Agent detections.
- Review available service health and availability information.
- Document findings and escalate according to organisational procedures.

## Limitations

- High HTTP request volume alone does not establish malicious activity.
- Detection matches represent grouped activity rather than individual security incidents.
- Fixed time intervals may divide related activity across adjacent windows.
- The initial testing threshold requires environment-specific validation.
- Normal application traffic baselines have not been established.
- The false-positive rate has not been established.
- Historical validation does not establish production readiness.

## Supporting Evidence

- [Detection Screenshot](../Evidence%20Screenshots/DR03_Excessive_HTTP_Request_Volume.png)
- [Detection Results CSV](../Investigation%20Results/DR03_Excessive_HTTP_Request_Volume_Results.csv)
- [Detection SPL Query](../SPL%20Queries/DR03_Excessive_HTTP_Request_Volume.txt)

## Conclusion

DR03 successfully demonstrated volume-based historical detection using Splunk SPL.

The detection identified 84 source-IP and time-interval combinations meeting the configured criteria and demonstrated correlation with previously recorded HTTP status-code and scanner-identifying activity.

Further baseline development, false-positive assessment and environment-specific tuning are recommended before operational deployment.
