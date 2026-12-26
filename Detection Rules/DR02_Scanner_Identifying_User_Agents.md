# DR02 — Scanner-Identifying User-Agents

## Rule Information

| Parameter | Details |
|---|---|
| Rule ID | DR02 |
| Rule Name | Scanner-Identifying User-Agents |
| Author | Gaurav Kamble |
| Role | SOC Analyst L1 |
| Organisation | Indian Cyber Club |
| Platform | Splunk Enterprise |
| Log Source | HTTP Logs |
| Index | main |
| Sourcetype | ICC_HTTP |
| Detection Type | Signature-based |
| Detection Window | Five minutes |
| Minimum Matching Events | 1 |
| Suggested Review Priority | High |
| Rule Status | Historically tested |

## Detection Objective

Identify HTTP traffic containing recorded User-Agent signatures associated with recognised security scanning tools.

The detection supports preliminary identification of automated scanning and enumeration-related activity for defensive security analysis.

## Detection Logic

The search extracts source IP addresses, destination IP addresses and User-Agent strings from the HTTP records.

User-Agent strings are converted to lowercase for case-insensitive classification.

Matching events are classified into DirBuster, Nikto and Nmap categories and grouped by source IP address, scanner category and fixed five-minute interval.

The search also calculates the number of distinct destination IP addresses associated with each matching group.

## SPL Search

The complete tested SPL query is available in:

[DR02_Scanner_Identifying_User_Agents.txt](../SPL%20Queries/DR02_Scanner_Identifying_User_Agents.txt)

## Historical Validation Results

| Metric | Recorded Value |
|---|---:|
| Total Dataset Events | 2,048,442 |
| Scanner-Identifying Events | 1,314,836 |
| Percentage of Dataset | 64.19% |
| Detection Matches | 78 |
| Highest Interval Count | 103,373 |
| Highest Matching Source IP | 192.168.203.63 |
| Highest Matching Scanner Category | DirBuster |
| Event Sampling | None |

## Previously Validated Scanner Distribution

| Scanner Category | Total Events |
|---|---:|
| DirBuster | 1,289,244 |
| Nikto | 14,963 |
| Nmap | 10,629 |
| Total | 1,314,836 |

The combined scanner-identifying event count matched the results of the previous User-Agent investigation and dashboard analysis.

## Security Findings

The detection identified substantial concentrations of DirBuster-identifying activity associated with source IP address 192.168.203.63.

The highest matching interval contained 103,373 scanner-identifying events.

Nikto and Nmap-identifying activity was also observed from source IP address 192.168.202.79.

Both source IP addresses had previously been assigned high analyst review priorities during the historical HTTP investigation.

## Correlation with DR01

Several five-minute intervals associated with 192.168.203.63 contained identical aggregate counts in DR01 and DR02.

This provided supporting evidence of a relationship between excessive HTTP 404 responses and scanner-identifying activity.

The correlation does not independently establish successful exploitation or confirmed system compromise.

## Potential False Positives

- Authorised vulnerability assessments.
- Approved security testing.
- Legitimate internal security audits.
- Automated application testing.
- User-Agent strings containing scanner-related terms without actual scanner usage.

## Recommended Analyst Actions

- Verify whether the observed activity was authorised.
- Correlate source IP addresses with asset inventory information.
- Review associated destination systems and application logs.
- Correlate detection matches with HTTP status-code and traffic-volume detections.
- Document findings and escalate according to organisational procedures.

## Limitations

- User-Agent strings are self-reported and may not accurately identify the actual client software.
- The detection does not identify every possible scanning tool.
- Missing User-Agent fields are excluded from matching.
- Detection matches represent grouped activity rather than confirmed incidents.
- The five-minute grouping interval requires environment-specific evaluation.
- The false-positive rate has not been established.
- Historical validation does not establish production readiness.

## Supporting Evidence

- [Detection Screenshot](../Evidence%20Screenshots/DR02_Scanner_Identifying_User_Agents.png)
- [Detection Results CSV](../Investigation%20Results/DR02_Scanner_Identifying_User_Agents_Results.csv)
- [Detection SPL Query](../SPL%20Queries/DR02_Scanner_Identifying_User_Agents.txt)

## Conclusion

DR02 successfully demonstrated signature-based detection using historical HTTP logs and Splunk SPL.

The detection identified 1,314,836 scanner-identifying events across 78 grouped detection matches and demonstrated correlation with previously recorded suspicious communication patterns.

Further evaluation and environment-specific tuning are recommended before operational deployment.
