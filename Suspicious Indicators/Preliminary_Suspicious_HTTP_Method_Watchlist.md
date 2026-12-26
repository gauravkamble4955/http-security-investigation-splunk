# Preliminary Suspicious HTTP Method Watchlist

## Investigation Information

- Analyst: Gaurav Kamble

- Platform: Splunk Enterprise SIEM

- Dataset: ICC_HTTP

- Investigation status: Preliminary

- Evidence references: Figures 5, 6 and 18

## Dataset-Specific Baseline

Common HTTP methods:

- GET

- HEAD

- POST

Total baseline events: 2,042,170

Total non-baseline events: 6,272

Percentage of complete dataset outside baseline: 0.3062%

## Method Category Observations

| Method Category | Events | Review Priority |
|---|---:|---|
| Other Standard Methods | 3961 | Context dependent |
| Other Method Values | 988 | Elevated |
| Missing or Unspecified | 876 | Data quality review |
| Extended Methods | 447 | Context dependent |

## Response Code Correlation

| Status Code | Non-Baseline Events | Dataset Total | Contribution |
|---|---:|---:|---:|
| 405 | 515 | 545 | 94.50% |
| 501 | 332 | 341 | 97.36% |

## Behavioural Indicators

- HTTP method values outside the established dataset baseline.

- Unclassified or unrecognised method values.

- Concentration of HTTP 405 and HTTP 501 responses.

- Missing or unspecified HTTP method values requiring data quality assessment.

## Assessment

Non-baseline HTTP method events exhibit a substantial association with method rejection and unsupported functionality responses.

The observed patterns warrant further defensive investigation.

Review priorities represent preliminary analyst judgements rather than confirmed threat severity ratings.

## Pending Investigation

- Source IP correlation

- Destination IP correlation

- User-Agent correlation

- Activity timeline analysis

- Application context verification

- Defensive detection search development

## Limitations

Uncommon HTTP methods are not necessarily malicious.

Missing method values may reflect logging or data quality limitations.

HTTP 200 responses do not independently establish unauthorised access or successful exploitation.

No system compromise has been established.

## Subsequent Phase 3 clarification — DR07

The pending defensive detection development item above was subsequently addressed through DR07 historical testing. The export contains 243 grouped results covering 6,272 non-baseline method events, including 2,180 HTTP 200, 635 HTTP 404, 515 HTTP 405 and 332 HTTP 501 responses. Production alert deployment and application-context verification remain unverified.
