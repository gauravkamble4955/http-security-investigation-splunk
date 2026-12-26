# DR04 — Multiple Destination IP Activity

## Rule Information

| Parameter | Details |
|---|---|
| Rule ID | DR04 |
| Rule Name | Multiple Destination IP Activity |
| Author | Gaurav Kamble |
| Role | SOC Analyst L1 |
| Organisation | Indian Cyber Club |
| Platform | Splunk Enterprise |
| Log Source | HTTP Logs |
| Index | main |
| Sourcetype | ICC_HTTP |
| Detection Type | Behaviour-based threshold |
| Detection Window | Five minutes |
| Initial Testing Threshold | 10 distinct destination IP addresses |
| Suggested Review Priority | Medium |
| Rule Status | Historically tested |

## Detection Objective

Identify HTTP communication patterns involving multiple destination IP addresses within defined observation intervals.

The detection supports defensive identification and review of unusual destination diversity and distributed HTTP communication activity.

## Detection Logic

The search extracts source and destination IP addresses from historical HTTP records.

Events are grouped by source IP address and fixed five-minute intervals.

The number of HTTP events and distinct destination IP addresses is calculated for each group.

Groups meeting the configured detection criteria are returned for analyst review.

## SPL Search

The complete tested SPL query is available in:

[DR04_Multiple_Destination_IP_Activity.txt](../SPL%20Queries/DR04_Multiple_Destination_IP_Activity.txt)

## Historical Validation Results

| Metric | Recorded Value |
|---|---:|
| Total Dataset Events | 2,048,442 |
| Detection Matches | 46 |
| Highest Distinct Destination Count | 36 |
| Detection Window | Five minutes |
| Event Sampling | None |

## Observed Source IP Activity

| Source IP Address | Maximum Destinations in Reviewed Results |
|---|---:|
| 192.168.204.45 | 36 |
| 192.168.202.108 | 36 |
| 192.168.202.79 | 35 |
| 192.168.202.4 | 34 |
| 192.168.202.140 | 34 |
| 192.168.202.102 | 20 |

## Security Findings

The detection identified multiple source IP addresses exhibiting substantial destination diversity.

The highest observed destination count was 36, associated with source IP addresses 192.168.204.45 and 192.168.202.108 in separate observation intervals.

Additional matches involved previously identified source IP addresses requiring security analyst review.

The results demonstrated the importance of examining destination diversity alongside HTTP request volume and other behavioural indicators.

## Correlation with Previous Investigation

The detection results were consistent with the previously completed multiple destination IP analysis documented in Figure 21.

DR04 provided additional temporal context to the historical communication patterns.

The detection complemented DR03 by examining destination diversity rather than relying exclusively on total HTTP request volume.

## Potential False Positives

- Authorised security assessments.
- Legitimate distributed application communication.
- Approved asset monitoring activities.
- Automated system health checks.
- Internal administrative and management services.

## Recommended Analyst Actions

- Verify source IP ownership using available asset inventory information.
- Review the business purpose of the observed communication.
- Determine whether the activity was authorised.
- Correlate findings with other security detection results.
- Review relevant application and network security logs.
- Document findings and escalate according to organisational procedures.

## Limitations

- Multiple destination communications do not independently establish malicious intent.
- Detection matches represent grouped activity rather than confirmed incidents.
- Fixed observation intervals may divide related communication activity.
- The detection is limited to activity visible within the HTTP dataset.
- Normal communication baselines have not been established.
- The false-positive rate has not been established.
- Historical validation does not establish production readiness.

## Supporting Evidence

- [Detection Screenshot](../Evidence%20Screenshots/DR04_Multiple_Destination_IP_Activity.png)
- [Detection Results CSV](../Investigation%20Results/DR04_Multiple_Destination_IP_Activity_Results.csv)
- [Detection SPL Query](../SPL%20Queries/DR04_Multiple_Destination_IP_Activity.txt)

## Conclusion

DR04 successfully demonstrated behaviour-based historical detection using Splunk SPL.

The detection identified 46 source-IP and time-interval combinations meeting the configured destination diversity criteria.

The results reinforced previously recorded communication patterns and demonstrated complementary value alongside volume-based security detection.

Further baseline development, false-positive assessment and environment-specific validation are recommended before operational deployment.