\# Evidence Discrepancy and Corrective Action Register



\## 1. Project Information



| Parameter | Details |

|---|---|

| Project | HTTP Security Investigation with Splunk SIEM |

| Analyst | Gaurav Kamble |

| Role | SOC Analyst L1 |

| Organisation | Indian Cyber Club |

| Audit Date | 26 December 2026 |

| Audit Phase | Phase 4 — Quality Assurance |

| Audit Step | 61.4.9 — Evidence Discrepancies and Corrective Actions |

| Assessment | Accepted with Documented Limitations |



\## 2. Purpose



This register consolidates evidence-related findings, presentation limitations, corrective actions and pending publication considerations identified during the HTTP security investigation evidence verification process.



\## 3. Evidence Inventory



| Evidence Category | Expected | Recorded as Reviewed |

|---|---:|---:|

| Investigation Screenshots | 37 | 37 |

| Detection Rule Screenshots | 10 | 10 |

| Dashboard Screenshots | 15 | 15 |

| Total | 62 | 62 |



The recorded evidence review covers the complete screenshot inventory. Review depth varies between technical integrity checks, visual screening, selected numerical comparisons and supporting CSV reconciliation.



\## 4. Related Quality Assurance Findings



| Finding ID | Description | Recorded Status |

|---|---|---|

| QA-001 | Browser classification discrepancy | Resolved |

| QA-002 | Approximate URI diversity overestimation | Accepted Limitation |

| QA-003 | Empty Figure 03 SPL query file | Resolved |

| QA-004 | Figure 21 output field-name typo | Resolved |

| QA-005 | Missing DR01 numerical threshold documentation | Resolved |

| QA-007 | Dashboard panel query mismatch | Resolved |



Refer to `Numerical\_Discrepancy\_Register.md` for the detailed quality assurance history.



\## 5. Evidence Presentation Limitations



| ID | Limitation | Corrective or Mitigating Action | Status |

|---|---|---|---|

| EV-L01 | Small statistics text | Review original-resolution screenshots | Accepted |

| EV-L02 | Low-contrast statistics text | Consult supporting CSV exports | Accepted |

| EV-L03 | Long SPL queries | Consult saved SPL query files | Accepted |

| EV-L04 | Paginated statistics tables | Consult complete CSV exports | Accepted |

| EV-L05 | Dense final assessment tables | Use image zoom during review | Accepted |

| EV-L06 | Small timeline legends | Consult timeline statistics and documentation | Accepted |

| DB-L01 | Small dashboard chart labels | Review original-resolution screenshots | Accepted |

| DB-L02 | Long URI and User-Agent labels | Consult supporting investigation results | Accepted |

| DB-L03 | Exact chart values not always displayed | Consult SPL queries and CSV results | Accepted |

| DB-L04 | Historical dashboard rendering errors | Preserve troubleshooting documentation | Documented |

| DB-L05 | Browser and administrator interface details | Conduct privacy and publication review | Pending |



\## 6. Analytical Limitations



\- Field extraction coverage does not establish complete field extraction accuracy.

\- Approximate distinct URI counts must not be represented as exact values.

\- Scanner-identifying User-Agents do not independently establish malicious intent.

\- HTTP 200 responses do not establish successful exploitation.

\- Detection rule result groups may overlap and must not be counted as unique incidents.

\- Historical detection searches do not establish production alert effectiveness.

\- Dashboard screenshots demonstrate successful rendering at the time of capture, not long-term stability.

\- Aggregate numerical reconciliation does not establish record-level identity.



\## 7. Pending Publication Review



| ID | Evidence Scope | Required Action | Status |

|---|---|---|---|

| PUB-001 | Figure 02 — Failed Extraction Investigation | Assess raw suspicious request content and prepare a sanitised publication copy if necessary | Pending |

| PUB-002 | URI and raw HTTP evidence | Review potentially sensitive request information | Pending |

| PUB-003 | Dashboard screenshots | Review browser and administrator interface details | Pending |

| PUB-004 | Complete screenshot inventory | Review personal information and local system identifiers | Pending |



These considerations will be addressed during Step 61.9 — Privacy and Safe Publication Review.



Original evidence must be preserved privately. Any sanitised publication copies should be clearly distinguished from the original investigation evidence.



\## 8. Corrective Action Summary



| Action | Current Assessment |

|---|---|

| Screenshot replacement | No new requirement identified |

| Screenshot renaming | No new requirement identified |

| SPL query modification | No new requirement identified |

| CSV re-export | No new requirement identified |

| Original evidence preservation | Required |

| Publication suitability review | Pending |

| Evidence verification sign-off | Pending Step 61.4.10 |



\## 9. Verification Scope



This register consolidates the recorded results of Steps 61.4.1 through 61.4.8. It does not represent a new independent inspection of every source file.



Not every screenshot cell was compared individually against its corresponding CSV export. No fresh Splunk searches, record-level dataset comparisons or production alert tests were performed as part of this consolidation.



\## 10. Conclusion



The recorded evidence verification results support acceptance of the investigation evidence with documented limitations.



No additional numerical discrepancies or immediate screenshot replacement requirements were identified in the preceding evidence review results.



The evidence remains subject to final report verification, privacy review and safe publication assessment.



\*\*Overall Evidence Assessment: Accepted with Documented Limitations\*\*



\*\*Publication Status: Pending Privacy and Safe Publication Review\*\*

