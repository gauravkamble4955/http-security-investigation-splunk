# Preliminary Suspicious URI Watchlist

Investigation: HTTP Security Investigation

Evidence References: Figures 2, 9 and 12

Classification: Preliminary — Requires Further Investigation

## Security-Sensitive URI Indicators

| URI Indicator | Observed Events | Reason for Review | Evidence |
|---|---:|---|---|
| /phpmyadmin/index.php | 4859 | Database administration interface | Figure 9 |
| phpMyAdmin-related URI category | 17520 | Administrative interface traffic and unusual HTTP method activity | Figure 12 |
| Abnormally long encoded URI values | Pending quantification | Unusual request structure | Figure 2 |

## Supporting Findings

- phpMyAdmin-related HTTP events: 17,520
- GET requests returning HTTP 404: 7,168
- GET requests returning HTTP 200: 4,189
- POST requests returning HTTP 200: 2,550
- GET requests returning HTTP 401: 684
- Uncommon HTTP methods associated with HTTP 405, 501 and 401 responses.

## Investigation Assessment

The observed URI indicators represent security-sensitive resources and unusual request characteristics requiring further investigation.

The exact phpMyAdmin index URI count is included within the broader phpMyAdmin-related traffic category. These counts must not be added together.

## Pending Investigation

- Source and destination IP correlation
- User-Agent correlation
- Activity timeline analysis
- Authentication outcome verification
- Security impact assessment

## Investigation Note

The presence of an administrative URI does not independently establish malicious activity.

All classifications remain preliminary. No successful exploitation, unauthorised database access or system compromise has been confirmed.

## Investigation Update — Figure 22

### Multiple URI Behavioural Analysis

- Total HTTP events analysed: 2,048,442
- Unique source IP addresses: 71
- Total HTTP 404 responses: 1,728,271
- Highest estimated distinct URI count: 1,253,018
- Distinct counting method: estdc()

### Assessment

Substantial differences in estimated URI diversity were identified across recorded source IP addresses.

The findings reinforce previously established directory enumeration indicators when considered alongside User-Agent and HTTP response-code evidence.

URI diversity is a behavioural measurement and does not independently establish malicious activity.

### Technical Limitations

- Distinct URI counts are estimated.
- URI values were not normalised.
- Per-source URI estimates do not represent the dataset-wide distinct URI count.
- Application context and authorisation remain unverified.

### Evidence References

- Figure 9 — HTTP URI Analysis
- Figure 11 — Directory Enumeration Analysis
- Figure 14 — DirBuster Traffic Analysis
- Figure 16 — HTTP 404 Response Investigation
- Figure 22 — Multiple URI Analysis

No successful exploitation or system compromise has been established.

## Investigation Update — Figure 31

### Consolidated URI Assessment

- Total HTTP events analysed: 2,048,442
- phpMyAdmin-related requests: 17,520
- Associated HTTP 404 responses: 7,482
- Associated HTTP 200 responses: 6,766
- Associated POST requests: 4,450
- Associated scanner-identifying events: 657

### Final Assessment Reference

Consolidated URI findings are documented in Final_Suspicious_URI_Assessment.md.

This preliminary watchlist is retained for historical investigation traceability.

Successful exploitation and unauthorised administrative access remain unverified.
