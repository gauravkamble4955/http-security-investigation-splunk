# HTTP Security Investigation Dashboard

## 1. Overview

The HTTP Security Investigation Dashboard was developed using Splunk Enterprise Dashboard Studio as part of a historical HTTP security investigation.

The dashboard provides a centralised view of HTTP traffic distributions, scanner-identifying activity, suspicious behavioural indicators, source and destination IP addresses, requested URIs, User-Agent strings and chronological traffic patterns.

It is designed to support SOC Analyst Level 1 activities, including security monitoring, preliminary threat identification, log analysis and incident investigation.

## 2. Project Information

| Parameter | Details |
|---|---|
| Analyst | Gaurav Kamble |
| Role | SOC Analyst L1 |
| Organisation | Indian Cyber Club |
| SIEM Platform | Splunk Enterprise |
| Dashboard Builder | Dashboard Studio |
| Operating System | Windows 11 |
| Dashboard ID | http_security_investigation_dashboard |
| Index | main |
| Sourcetype | ICC_HTTP |
| Dataset | http.log |
| Observation Period | 16–17 March 2012 (UTC) |
| Default Time Range | All time |
| Event Sampling | None |
| Dashboard Panels | 12 |

## 3. Dashboard Objectives

- Provide a centralised overview of historical HTTP traffic.
- Identify high-volume source and destination IP addresses.
- Analyse HTTP request methods and response status codes.
- Identify scanner-associated User-Agent strings.
- Monitor frequently requested URIs.
- Visualise traffic spikes and periods without recorded activity.
- Support evidence-based security investigations.
- Present investigation findings through an organised visual interface.

## 4. Dashboard Architecture

The dashboard uses a grid-based layout containing four key performance indicators and eight analytical visualisations.

Each panel is connected to an SPL search that retrieves and processes HTTP events from the configured Splunk index and sourcetype.

A global time-range input allows analysts to adjust the observation period across the dashboard.

## 5. Dashboard Panels

| ID | Panel Name | Visualisation | Purpose |
|---|---|---|---|
| D01 | Total HTTP Events | Single Value | Displays the total number of HTTP events. |
| D02 | Unique Source IPs | Single Value | Displays the number of distinct source IP addresses. |
| D03 | Unique Destination IPs | Single Value | Displays the number of distinct destination IP addresses. |
| D04 | Scanner-Identifying Events | Single Value | Displays events associated with recognised scanner User-Agent strings. |
| D05 | HTTP Request Methods | Pie Chart | Displays the distribution of HTTP request methods. |
| D06 | HTTP Status Codes | Bar Chart | Displays HTTP response status-code distributions. |
| D07 | Top Source IP Addresses | Bar Chart | Identifies the ten highest-volume source IP addresses. |
| D08 | Top Destination IP Addresses | Bar Chart | Identifies the ten highest-volume destination IP addresses. |
| D09 | Top Requested URIs | Bar Chart | Displays the ten most frequently requested URIs. |
| D10 | Top User-Agents | Bar Chart | Displays the ten most frequently recorded User-Agent strings. |
| D11 | Scanner Activity Distribution | Pie Chart | Compares DirBuster, Nmap and Nikto-identifying traffic. |
| D12 | HTTP Activity Timeline | Line Chart | Displays historical HTTP activity in one-hour intervals. |

## 6. Key Investigation Metrics

| Metric | Recorded Value |
|---|---:|
| Total HTTP Events | 2,048,442 |
| Unique Source IPs | 71 |
| Unique Destination IPs | 88 |
| Scanner-Identifying Events | 1,314,836 |
| Scanner-Identifying Traffic | 64.19% |
| DirBuster-Identifying Events | 1,289,244 |
| Nikto-Identifying Events | 14,963 |
| Nmap-Identifying Events | 10,629 |
| HTTP 404 Responses | 1,728,271 |
| HTTP 200 Responses | 216,649 |
| HTTP POST Requests | 165,307 |
| Missing HTTP Status Fields | 32,820 |
| Peak Hourly Event Count | 1,038,881 (16 March 2012, 18:00–19:00 UTC) |

## 7. Key Observations

- Scanner-identifying traffic accounted for approximately 64.19% of the recorded HTTP events.
- DirBuster-identifying traffic represented the dominant scanner category.
- HTTP 404 responses accounted for approximately 84.37% of the dataset.
- HEAD requests represented approximately 63.28% of all recorded HTTP events.
- The highest hourly traffic volume represented approximately 50.72% of the dataset.
- The observed patterns were consistent with substantial automated HTTP enumeration and scanning activity.
- The available HTTP logs alone did not establish successful exploitation, unauthorised access or confirmed system compromise.

## 8. Dashboard Evidence

### Upper Dashboard Section

![HTTP Security Investigation Dashboard - Upper Section](Panel%20Screenshots/D12_A_Final_Dashboard_Upper_Section.png)

### Lower Dashboard Section

![HTTP Security Investigation Dashboard - Lower Section](Panel%20Screenshots/D12_B_Final_Dashboard_Lower_Section.png)

## 9. Dashboard Configuration

The complete Dashboard Studio configuration is available in:

[HTTP_Security_Investigation_Dashboard.json](HTTP_Security_Investigation_Dashboard.json)

The JSON file contains:

- Dashboard title and description
- Twelve visualisation definitions
- Twelve SPL data sources
- Global time-range configuration
- Grid layout configuration
- Panel titles and visualisation types

The exported configuration was structurally validated before project finalisation.

## 10. Prerequisites

To reproduce the dashboard, the following requirements must be satisfied:

- A compatible Splunk Enterprise installation.
- Access to Splunk Dashboard Studio.
- Access to the authorised HTTP investigation dataset.
- An appropriately configured Splunk index.
- Sufficient storage and system resources.
- Appropriate retention settings for historical events.
- Permissions to create and edit dashboards.

## 11. Dashboard Reproduction Instructions

1. Install and configure Splunk Enterprise.
2. Import the authorised HTTP dataset.
3. Configure the dataset with the index `main` and sourcetype `ICC_HTTP`, or adapt the dashboard searches to the appropriate local configuration.
4. Verify that the historical HTTP events are searchable.
5. Create a new Dashboard Studio dashboard using the grid layout.
6. Open the dashboard source code editor.
7. Copy the complete contents of `HTTP_Security_Investigation_Dashboard.json`.
8. Replace the newly created dashboard's source code with the supplied JSON configuration.
9. Apply the changes and save the dashboard.
10. Set the Global Time Range to All time.
11. Allow the searches to complete.
12. Verify that all twelve panels display the expected results.

These reproduction instructions describe the intended workflow. A fresh import of the exported JSON into a separate dashboard has not been tested.

## 12. SPL Queries

The individual SPL searches used to develop the dashboard are available in the dashboard's [Panel Queries](Panel%20Queries/) directory.

These queries support independent validation, reproducibility and further defensive security analysis.

## 13. Limitations

- The dashboard analyses historical HTTP logs rather than live network traffic.
- Scanner classifications are based on recorded User-Agent strings, which can be modified or impersonated.
- HTTP response codes alone do not establish successful exploitation.
- Missing fields may limit the interpretation of certain events.
- Traffic volumes do not independently establish malicious intent.
- Running multiple searches simultaneously may increase system resource utilisation.
- Dashboard appearance may vary depending on Splunk version and theme settings.
- The exported JSON requires a compatible Splunk environment and the appropriate dataset.

- Chart labels may be small, and long URI and User-Agent labels may be difficult to read. Exact chart counts may require tooltips or numerical exports.
- Earlier intermittent D06 and D08 rendering errors did not recur during the recorded live tests. Their root cause and permanent resolution remain unverified.
- Numerical QA used representative chart samples and repeated KPI checks; it was not an exhaustive record-level audit or long-term performance benchmark.

## 14. Live Dashboard Quality Assurance

**Test date:** 26 December 2026  
**Reference:** Phase 4, Steps 61.6.8 and 61.6.9

| Verification area | Matching comparisons |
|---|---:|
| Initial KPIs | 4/4 |
| HTTP methods and status codes | 12/12 |
| Source IP, destination IP, URI and User-Agent samples | 20/20 |
| Scanner distribution | 3/3 |
| Selected hourly timeline values | 6/6 |
| Restricted historical range (D01) | 1/1 |
| No-data range KPIs | 4/4 |
| Restored baseline KPIs | 4/4 |
| Post-refresh KPIs | 4/4 |
| **Total** | **58/58** |

All twelve panels loaded successfully according to the analyst's live test observations. All forty bars across D07–D10 were reported visible, with five values per panel checked numerically. Six of the 33 hourly timeline values were checked. Two temporary live screenshots corroborated panel rendering and the four baseline KPI values; the other exact counts rely on the analyst's submitted tooltip and test observations.

### Global Time Range Tests

| Test | Expected D01 | Reported D01 | Result |
|---|---:|---:|---|
| A — All time baseline | 2,048,442 | 2,048,442 | Pass |
| B — 16 March 2012, 18:00–19:00 UTC | 1,038,881 | 1,038,881 | Pass |
| C — Last 24 hours (at test time) | 0 | 0 | Pass |
| D — Restore All time | 2,048,442 | 2,048,442 | Pass |

All four KPIs returned zero during Test C. The charts showed empty results or zero activity. Test D restored all four KPIs and eight charts without a manual browser refresh. A subsequent single normal browser refresh retained All time, restored all twelve panels and reproduced all four KPI values.

### Corrective Actions and Rendering History

- QA-007: saved D03, D04 and D11 queries were synchronised with the dashboard configuration, according to the recorded corrective action history.
- QA-008: relative screenshot and Panel Queries links were corrected.
- D06 previously displayed `No search results returned` during an All time load; D08 previously displayed `bad allocation`. Neither unexpected error was reported during the current live testing session. Expected empty results during Test C are not execution failures.

No new numerical discrepancies or unexpected rendering errors were reported in the live tests. The results support functional acceptance under the tested conditions, not permanent stability or production readiness.

## 15. Publication Considerations

Preserve original evidence privately. Review screenshots, configuration and documentation for sensitive information before publication, including browser addresses, account labels and long request values. Publish only authorised, appropriately sanitised copies where necessary. Dataset redistribution requires separate authorisation. Verify relative links and rendering in the eventual repository; local archive checks do not establish successful GitHub rendering. Temporary live QA screenshots are not required as permanent dashboard files.

## 16. Conclusion

The HTTP Security Investigation Dashboard consolidates the findings of a structured HTTP log investigation into a twelve-panel visual interface.

It demonstrates practical skills in Splunk SPL, security log analysis, dashboard development, traffic visualisation, preliminary threat assessment and SOC investigation documentation.

The dashboard supports evidence-based analysis while distinguishing observed suspicious behaviour from confirmed security incidents.

---

**Developed by:** Gaurav Kamble

**Role:** SOC Analyst L1

**Organisation:** Indian Cyber Club

**Project:** HTTP Security Investigation using Splunk SIEM