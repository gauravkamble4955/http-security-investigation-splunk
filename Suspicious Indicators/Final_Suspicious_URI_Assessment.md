# Final Suspicious URI Assessment

## HTTP Security Investigation with Splunk SIEM

**Analyst:** Gaurav Kamble

**Role:** SOC Analyst L1

**Organisation:** Indian Cyber Club

**Dataset:** ICC_HTTP

**Observation period:** 16–17 March 2012

## 1. Assessment Summary

The investigation examined recorded HTTP URI values across 2,048,442 HTTP events.

Previously established URI observations were consolidated with User-Agent classifications, HTTP response codes and request methods.

## 2. URI Category Distribution

| URI Category | Total Events |
|---|---:|
| Other URI | 2,030,046 |
| phpMyAdmin-related | 17,520 |
| Missing or Unspecified | 876 |

## 3. Selected URI Indicators

| Indicator | Recorded Count | Review Priority |
|---|---:|---|
| /phpmyadmin/index.php | 4,859 | Context-dependent |
| phpMyAdmin-related URI category | 17,520 | Context-dependent |
| Abnormally long URI values | Not fully quantified | High |
| Missing or unspecified URI values | 876 | Data-quality review |

The individual phpMyAdmin index URI count is included within the broader phpMyAdmin category and must not be counted separately when calculating totals.

## 4. phpMyAdmin Traffic Assessment

| Metric | Result |
|---|---:|
| Total requests | 17,520 |
| HTTP 404 responses | 7,482 |
| HTTP 200 responses | 6,766 |
| POST requests | 4,450 |
| Scanner-identifying events | 657 |
| Missing status fields | 0 |

Administrative application access was observed across multiple User-Agent categories.

The available evidence does not independently establish unauthorised administrative access or successful exploitation.

## 5. Abnormal URI Observations

Previously identified records contained unusually long URI values.

These observations warrant further data-quality and security review.

The complete population of abnormal URI values has not been independently quantified.

The original evidence is retained in the supporting investigation records.

## 6. Recommended Defensive Follow-Up

- Review administrative application access against authorised usage.
- Correlate unusual URI observations with application and endpoint logs.
- Monitor abnormal request patterns.
- Investigate incomplete indexed records.
- Validate URI-based detection logic before automated enforcement.

## 7. Supporting Evidence

- Figure 2 — Failed Extraction Investigation
- Figure 9 — HTTP URI Analysis
- Figure 11 — Directory Enumeration Analysis
- Figure 12 — phpMyAdmin Access Analysis
- Figure 22 — Multiple URI Analysis
- Figure 31 — Suspicious URI and User-Agent Assessment

## 8. Supporting Files

- Investigation Results/31_Suspicious_URI_and_User_Agent_Assessment_Results.csv
- SPL Queries/31_Suspicious_URI_and_User_Agent_Assessment.txt
- Evidence Screenshots/31_Suspicious_URI_and_User_Agent_Assessment.png

## 9. Final Assessment

The investigation identified URI categories and abnormal request observations requiring contextual security review.

The findings support defensive monitoring recommendations.

Successful exploitation and system compromise remain unverified.

## 10. Subsequent Phase 3 clarification — DR09

DR09 identified 35,155 events meeting the threshold of at least 2,048 observed URI characters, across 69 grouped results. Of these events, 32,820 had missing status fields. This threshold-based measurement does not quantify every abnormal URI or establish exploitation. Historical testing does not establish production detection readiness.
