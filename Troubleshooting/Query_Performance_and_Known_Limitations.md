# Query Performance and Known Limitations

**Project:** HTTP Security Investigation with Splunk SIEM  
**Audit reference:** Step 61.3.8  
**Audit date:** 26 December 2026

## 1\. Purpose

Record observed search execution problems, successful workarounds and residual limitations. This is a historical review, not a controlled performance benchmark.

## 2\. Search execution and operational issues

|Issue|Observed outcome and workaround|Residual limitation|
|-|-|-|
|Historical event retention|Investigation history records a retention increase to 20 years and one-shot reingestion.|Retention and storage limits remain environment-specific.|
|Field extraction|Tab-separated extraction improved source IP coverage to 100%.|32,820 records lack later fields; truncation is a possible but unconfirmed explanation.|
|Figure 09 URI search|Search failed after 1,289,376 events with a temporary spill-directory symbolic link error. Fast Mode, restricted fields and top aggregation produced 20 results across 2,048,442 events.|Underlying symbolic link failure remains unresolved.|
|Figure 22 distinct URI search|Exact dc(uri) failed with a symbolic link error. Estimated estdc(uri) completed with 71 source rows.|Counts are approximate; underlying failure remains unresolved.|
|Dashboard execution|Investigation history records intermittent bad allocation and no-results errors. Closing duplicate tabs and refreshing restored visible panels.|Root cause and long-term stability are unverified.|

## 3\. Data quality and analytical limitations

* Of 2,048,442 events, 2,015,622 have 27 fields and 32,820 have 10 fields (98.40% and 1.60%, respectively).
* Source IP extraction coverage is not proof of field accuracy.
* Figure 17 first and last timestamps do not establish a complete activity sequence.
* Figure 21 uses a fixed destination denominator of 88; dataset-specific denominators in Figures 28 and 32 require review before reuse.
* Figure 22 and DR05 use estimated URI diversity. The discrepancy register records 12 of 78 DR05 rows exceeding the corresponding request count, with a largest excess of 4,432. These are previously documented findings, not freshly recalculated results.
* DR07 includes unspecified and non-standard method values.
* DR09 measures observed URI character length, not byte length.
* DR10 identifies incomplete records, not confirmed malicious activity.
* Scanner classifications rely on recorded User-Agent strings and do not prove tool identity or intent.
* HTTP response codes and traffic volume alone do not establish compromise.
* Detection thresholds are provisional historical testing thresholds, not validated production alert settings.

## 4\. Performance practices

Use Fast Mode where appropriate, restrict fields, filter early, bound frequency outputs with top, and aggregate with stats or timechart. Estimated distinct counting may reduce resource requirements but introduces uncertainty. Fixed time bins support grouped analysis rather than incident identification. Avoid unnecessary concurrent dashboard searches.

No measured speedup or resource savings are claimed.

## 5\. Supporting documentation

* [Figure 09 search failure](URI_Search_Failure_and_Resolution.txt)
* [Figure 22 search failure](Multiple_URI_Search_Failure_and_Resolution.txt)
* [Numerical discrepancy register](Numerical_Discrepancy_Register.md)

## 6\. Audit conclusion

The two search failure documents were inspected directly from the supplied Troubleshooting.zip archive. Retention and dashboard observations are based on earlier investigation history. No fresh Splunk execution, CSV recalculation, root-cause investigation or controlled performance testing was performed. Preserve original evidence and distinguish successful workarounds from permanent fixes.

