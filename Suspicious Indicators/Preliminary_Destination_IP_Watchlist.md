# Preliminary Destination IP Watchlist

Investigation: HTTP Security Investigation

Evidence References: Figures 2 and 8

Classification: Preliminary — Requires Further Investigation
| Destination IP | Total HTTP Events | Reason for Investigation | Status |
|---|---:|---|---|
| 192.168.229.101 | 1310095 | Exceptional HTTP traffic concentration | Pending correlation |
| 192.168.25.203 | 225936 | Second-highest HTTP traffic volume | Pending correlation |
| 192.168.21.103 | 5618 | Previously observed unusual request URI | Pending correlation |
| 192.168.25.103 | 4973 | Previously observed unusual SEARCH request URI | Pending correlation |
| 192.168.24.152 | 4654 | Previously observed unusual request URI | Pending correlation |
| 192.168.28.103 | 2064 | Previously observed unusual request URI | Pending correlation |
| 192.168.23.152 | 1697 | Previously observed unusual request URI | Pending correlation |

## Investigation Note

These destination IP addresses have been identified as preliminary investigation candidates based on traffic concentration and previously observed unusual request characteristics.

The listed event counts represent total HTTP traffic received by each destination, not confirmed malicious requests.

Inclusion in this watchlist does not establish successful exploitation, system compromise or malicious behaviour. Further evidence and event-level correlation are required.

## Investigation Update — Figure 14

### Dominant Destination IP Correlation

- Destination IP: 192.168.229.101

- Total recorded destination events: 1,310,095

- DirBuster-identifying events: 1,289,244

- Percentage of destination traffic associated with DirBuster: 98.41%

Assessment:

The destination IP is directly associated with the recorded automated directory enumeration indicators.

Investigation status:

Source IP and User-Agent correlation established.

Confidence in recorded traffic association: High.

Pending:

Activity timeline and security impact assessment.

Evidence references:

Figures 8, 10, 11 and 14.

System compromise has not been established.
