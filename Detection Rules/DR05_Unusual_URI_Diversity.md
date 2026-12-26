# DR05 — Unusual URI Diversity

## Rule Information

| Parameter | Details |
|---|---|
| Rule ID | DR05 |
| Rule Name | Unusual URI Diversity |
| Author | Gaurav Kamble |
| Role | SOC Analyst L1 |
| Organisation | Indian Cyber Club |
| Platform | Splunk Enterprise |
| Log Source | HTTP Logs |
| Index | main |
| Sourcetype | ICC_HTTP |
| Detection Type | Behaviour-based threshold |
| Detection Window | Five minutes |
| Counting Technique | Estimated distinct count |
| Initial Testing Threshold | 500 estimated distinct URIs |
| Suggested Review Priority | Medium |
| Rule Status | Historically tested with estimation limitations |

## Detection Objective

Identify HTTP communication patterns involving substantial diversity in requested URI values.

The detection supports preliminary defensive identification and review of automated enumeration-related activity and unusual web resource access patterns.

## Detection Logic

The search extracts source IP addresses and URI values from historical HTTP records.

Missing and unspecified URI values are excluded from the analysis.

Events are grouped by source IP address and fixed five-minute intervals.

The search calculates the total number of retained HTTP events and estimates the number of distinct URI values using the Splunk estdc() function.

Groups meeting the configured detection criteria are returned for analyst review.

## SPL Search

The complete tested SPL query is available in:

[DR05_Unusual_URI_Diversity.txt](../SPL%20Queries/DR05_Unusual_URI_Diversity.txt)

## Historical Validation Results

| Metric | Recorded Value |
|---|---:|
| Total Dataset Events | 2,048,442 |
| Events Retained After URI Filtering | 2,047,566 |
| Excluded Events | 876 |
| Dataset Coverage | 99.96% |
| Detection Matches | 78 |
| Highest Estimated Distinct URI Count | 197,254 |
| Highest Matching Source IP | 192.168.202.79 |
| Detection Window | Five minutes |
| Event Sampling | None |

## Observed Source IP Activity

| Source IP Address | Highest URI Estimate in Reviewed Results |
|---|---:|
| 192.168.202.79 | 197,254 |
| 192.168.203.63 | 107,802 |
| 192.168.202.102 | 31,238 |
| 192.168.202.110 | 13,484 |

## Security Findings

The detection identified substantial estimated URI diversity associated with previously identified source IP addresses requiring security analyst review.

The results supported earlier observations concerning automated HTTP activity and unusual web resource access patterns.

The findings demonstrated the complementary value of URI diversity analysis alongside request volume, HTTP status-code and User-Agent detections.

## Technical Considerations

During the earlier distinct URI analysis, an exact distinct count search encountered a Splunk temporary-directory symbolic-link creation error.

The estimated distinct count function was selected for DR05 to reduce aggregation resource requirements.

The DR05 search completed successfully without encountering the previously observed error.

This successful execution does not independently establish that the underlying resource-related issue has been permanently resolved.

## Estimation Limitations

Several result rows contained estimated distinct URI counts exceeding their corresponding total HTTP request counts.

For example, one observation interval contained 103,370 HTTP events and an estimated distinct URI count of 107,802.

An exact distinct URI count cannot exceed the number of retained HTTP events in these groups.

This observation demonstrates the approximation limitations associated with estimated distinct counting.

The original search results were preserved without manual modification.

The estimated values are intended for preliminary behavioural detection rather than exact URI measurement.

Exact-count validation of selected groups is recommended where resources permit.

## Potential False Positives

- Authorised vulnerability assessments.
- Legitimate website crawling.
- Search engine indexing activity.
- Automated application testing.
- Applications generating numerous dynamic URI values.
- Legitimate requests containing varying query parameters.

## Recommended Analyst Actions

- Review the business purpose of the observed HTTP activity.
- Verify whether the activity was authorised.
- Correlate findings with HTTP status-code and User-Agent detections.
- Review associated application and network security logs.
- Validate estimated counts where precise measurement is required.
- Document findings and escalate according to organisational procedures.

## Limitations

- Estimated distinct counts may overestimate or underestimate actual URI diversity.
- Groups near the configured threshold may be incorrectly included or excluded.
- Distinct URI values do not necessarily represent distinct web pages.
- Missing and unspecified URI values are excluded.
- Fixed observation intervals may divide related activity.
- Normal URI diversity baselines have not been established.
- The false-positive rate has not been established.
- Historical validation does not establish production readiness.

## Supporting Evidence

- [Detection Screenshot](../Evidence%20Screenshots/DR05_Unusual_URI_Diversity.png)
- [Detection Results CSV](../Investigation%20Results/DR05_Unusual_URI_Diversity_Results.csv)
- [Detection SPL Query](../SPL%20Queries/DR05_Unusual_URI_Diversity.txt)

## Conclusion

DR05 successfully demonstrated estimated URI diversity detection using historical HTTP logs and Splunk SPL.

The detection identified 78 source-IP and time-interval combinations meeting the configured estimated diversity criteria.

The results reinforced previously observed communication patterns while demonstrating the technical limitations of approximate distinct counting.

Further count validation, baseline development and false-positive assessment are recommended before operational deployment.