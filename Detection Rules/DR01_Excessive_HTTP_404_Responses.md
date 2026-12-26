# DR01 — Excessive HTTP 404 Responses

## Rule Information

| Parameter | Details |
|---|---|
| Rule ID | DR01 |
| Rule Name | Excessive HTTP 404 Responses |
| Author | Gaurav Kamble |
| Role | SOC Analyst L1 |
| Organisation | Indian Cyber Club |
| Platform | Splunk Enterprise |
| Log Source | HTTP Logs |
| Index | main |
| Sourcetype | ICC_HTTP |
| Detection Type | Threshold-based |
| Detection Window | Five minutes |
| Initial Testing Threshold | 100 HTTP 404 responses |
| Suggested Review Priority | High |
| Rule Status | Historically tested |

## Detection Objective

Identify unusually concentrated HTTP 404 response activity associated with individual source IP addresses.

Such activity may be consistent with automated directory enumeration, resource discovery or application misconfiguration.

## Detection Logic

The search extracts source IP addresses and HTTP status codes from the tab-separated HTTP records.

HTTP 404 responses are grouped by source IP address and fixed five-minute intervals. Groups containing at least 100 HTTP 404 responses within a five-minute interval are returned for analyst review.

The configured threshold is a provisional historical testing threshold and requires environment-specific validation before production deployment.

## SPL Search

The complete tested SPL query is available in:

[DR01_Excessive_HTTP_404_Responses.txt](../SPL%20Queries/DR01_Excessive_HTTP_404_Responses.txt)

## Historical Validation Results

| Metric | Result |
|---|---:|
| Total Dataset Events | 2,048,442 |
| HTTP 404 Events | 1,728,271 |
| Detection Matches | 107 |
| Highest Interval Count | 202,319 |
| Highest Matching Source IP | 192.168.202.79 |
| Event Sampling | None |

## Security Findings

The detection identified substantial concentrations of HTTP 404 responses associated with multiple source IP addresses.

The highest matching interval contained 202,319 HTTP 404 responses associated with 192.168.202.79.

Repeated high-volume matches were also associated with 192.168.203.63, consistent with previously identified enumeration-related traffic.

The results correlated with the suspicious source IP assessment conducted during the historical HTTP investigation.

## Potential False Positives

- Authorised vulnerability assessments.
- Legitimate automated application testing.
- Broken application links.
- Misconfigured applications.
- Legitimate automated resource requests.

## Recommended Analyst Actions

- Review the source and destination communication context.
- Correlate the activity with available User-Agent information.
- Review relevant application and security logs.
- Verify whether the activity was authorised.
- Document the findings and escalate according to organisational procedures.

## Limitations

- HTTP 404 responses alone do not establish malicious intent.
- Detection matches represent grouped activity rather than individual incidents.
- Missing HTTP status fields are excluded from the detection.
- Fixed time intervals may divide related activity across adjacent windows.
- The testing threshold requires environment-specific validation before production deployment.
- The false-positive rate has not been established.

## Supporting Evidence

- [Detection Screenshot](../Evidence%20Screenshots/DR01_Excessive_HTTP_404_Responses.png)
- [Detection Results CSV](../Investigation%20Results/DR01_Excessive_HTTP_404_Results.csv)
- [Detection SPL Query](../SPL%20Queries/DR01_Excessive_HTTP_404_Responses.txt)

## Conclusion

DR01 successfully identified concentrated HTTP 404 activity within the historical dataset and demonstrated correlation with previously identified suspicious communication patterns.

The rule is recommended for further defensive evaluation and environment-specific tuning before operational deployment.
