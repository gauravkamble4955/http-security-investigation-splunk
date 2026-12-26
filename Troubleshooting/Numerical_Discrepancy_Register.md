# Numerical Discrepancy Register

**Project:** HTTP Security Investigation with Splunk SIEM  

**Analyst:** Gaurav Kamble  

**Role:** SOC Analyst L1  

**Organisation:** Indian Cyber Club  

**Audit Date:** 25–26 December 2026  

**Phase:** Phase 4 — Quality Assurance  

**Reference:** Steps 61.2.9, 61.3.9 and 61.5.9

## 1. Purpose

This register documents numerical discrepancies, documentation corrections and statistical limitations identified during the quality assurance audit of the HTTP security investigation.

## 2. QA-001 — User-Agent Classification Discrepancy

**Status:** Resolved

### Description

The initial User-Agent audit returned a net classification difference of 103 events between the Browser-identifying and Other categories.

| Metric | Original Baseline | Initial Audit | Corrected Audit |
|---|---:|---:|---:|
| Browser-identifying | 456,347 | 456,450 | 456,347 |
| Other | 2,068 | 1,965 | 2,068 |
| Scanner-identifying | 1,314,836 | 1,314,836 | 1,314,836 |
| Total events | 2,048,442 | 2,048,442 | 2,048,442 |

### Root Cause

The reconstructed audit query included the mozilla keyword and omitted the trident keyword compared with the original Figure 15 classification expression.

### Corrective Action

The original classification expression was restored:

`match(ua_lower,"msie|trident|firefox|chrome|chromium|safari|opera")`

### Resolution

The corrected audit returned PASS with zero aggregate category count discrepancies. No modification to the original investigation results was required.

## 3. QA-002 — Approximate URI Diversity Limitation

**Status:** Accepted statistical limitation

### Description

Detection Rule DR05 uses the Splunk estdc() function to estimate distinct URI counts. Exact distinct-count searches previously encountered execution errors.

### Verified CSV Findings

- Total detection result rows: 78

- Rows with estimated distinct URI counts exceeding total requests: 12

- Percentage of affected rows: 15.38%

- Largest excess above total requests: 4,432

### Technical Assessment

An exact distinct URI count cannot exceed the number of requests in its corresponding group. Approximate distinct-count estimates can exceed this theoretical boundary.

The observed discrepancy is consistent with the limitations of approximate counting and does not independently establish dataset corruption.

### Corrective Action

- Preserve the original SPL query and CSV results.

- Clearly label estimated URI counts as approximate.

- Avoid presenting estimated counts as exact measurements.

- Recommend exact-count validation of selected groups where system resources permit.

- Consider estimation uncertainty when evaluating detection thresholds.

### Residual Limitation

Approximate counting may affect threshold-based classification. Exact validation remains outstanding.

## 4. Subsequent QA corrections

| ID | Issue | Corrective action | Status |
|---|---|---|---|
| QA-003 | Empty Figure 03 SPL file | Restored the saved extraction validation search; rerun reported 2,048,442 source IP extractions and 32,820 absent status fields. | Resolved |
| QA-004 | Figure 21 output field typo | Corrected `destination_coverageh` to `destination_coverage` in the final table; rerun reported 71 source rows. | Resolved |
| QA-005 | DR01 threshold omitted from documentation | Added at least 100 HTTP 404 responses per source IP per five-minute interval. | Resolved |
| QA-006 | Escaped Markdown in DR02 and DR03 | Replaced documents with corrected Markdown versions. | Resolved |
| QA-007 | D03 saved query contained scanner logic | Replaced with destination IP distinct-count search from dashboard JSON; synchronised D04 and D11 as well. | Resolved |
| QA-008 | Incorrect dashboard README paths | Corrected both screenshot references and Panel Queries directory link. | Resolved |
| QA-009 | Escaped Markdown in this register | Removed unnecessary escapes and repaired table spacing; retained original numerical findings. | Resolved |

## 5. Evidence and residual limitations

- QA-003 and QA-004 reruns were reported during the investigation; preserve original screenshots and CSVs.
- QA-005 through QA-008 local replacements were confirmed by the analyst. Static documentation checks do not establish live execution or GitHub rendering.
- QA-002 remains an accepted statistical limitation, not a corrected numerical error.
- See [Query Performance and Known Limitations](Query_Performance_and_Known_Limitations.md) for additional technical context.
- Original evidence and CSV exports must remain preserved. Aggregate validation does not establish complete record-level accuracy, production detection readiness or confirmed malicious activity.

## 6. Audit conclusion

Eight issues (QA-001 and QA-003 through QA-009) were recorded as resolved following analyst confirmation. QA-002 remains an accepted limitation. See Section 7 for the subsequent consolidated status. No fresh Splunk execution or full independent revalidation of earlier findings was performed in this documentation step.


## 7. Timeline and Suspicious Indicators QA Findings

**Audit date:** 26 December 2026

**Audit reference:** Step 61.5 — Timeline and Suspicious Indicators Review

| QA ID | Identified issue | Corrective action | Status |
|---|---|---|---|
| QA-010 | Preliminary timeline Markdown formatting | Corrected headings, lists and table formatting | Resolved |
| QA-011 | Final timeline Markdown formatting and navigation | Corrected Markdown and evidence references | Resolved |
| QA-012 | Source IP assessment formatting | Corrected both source IP documents | Resolved |
| QA-013 | Destination IP watchlist formatting | Corrected Markdown formatting | Resolved |
| QA-014 | URI assessment formatting | Corrected both URI documents | Resolved |
| QA-015 | User-Agent assessment formatting | Corrected both User-Agent documents | Resolved |
| QA-016 | HTTP method watchlist formatting | Corrected Markdown formatting | Resolved |
| QA-017 | Scanner percentage rounding discrepancy | Corrected 64.1872% to 64.1871% | Resolved |
| QA-018 | Historical pending final assessment status | Added subsequent final investigation reference | Resolved |
| QA-019 | Abnormal URI quantification clarification | Added DR09 threshold-based findings | Resolved |
| QA-020 | Pending defensive detection development statement | Added subsequent DR07 historical testing findings | Resolved |

### Corrective Action Summary

Ten timeline and suspicious indicator documents underwent individual review according to the investigation QA history. Seven Markdown formatting findings were addressed, followed by four cross-document consistency corrections. Original investigation evidence, historical observations, SPL searches and CSV exports are to remain preserved.

### Residual Limitations

- QA-002 remains an accepted approximate distinct-count limitation.
- Historical detection testing does not establish production alert readiness.
- GitHub rendering and relative link navigation require publication-stage verification.
- Malicious intent, successful exploitation and system compromise remain unverified.
- Aggregate numerical reconciliation does not establish complete record-level accuracy.

### Consolidated QA Status

Status following analyst confirmation of all four Step 61.5.9 replacement documents on 26 December 2026:

- Total recorded QA findings: 20
- Resolved findings: 19
- Accepted limitations: 1
- Outstanding recorded corrective actions: 0

The analyst confirmed local replacement of all four documents and this register. This register is based on the earlier available register and the recorded investigation QA history, not a fresh independent audit of all findings.
