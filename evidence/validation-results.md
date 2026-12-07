

\# Technical Validation Results



\## Validation Date



7 December 2026



\## Infrastructure Validation



| Component | Result |

|---|---|

| Azure Arc connectivity | PASS |

| Azure Monitor Agent | PASS |

| Agent heartbeat ingestion | PASS |

| Windows Security Events ingestion | PASS |

| Endpoint telemetry ingestion | PASS |

| Microsoft Sentinel connectivity | PASS |



\## Detection Validation



| Component | Result |

|---|---|

| Defender Event ID 1116 | PASS |

| Defender Event ID 1117 | PASS |

| KQL field extraction | PASS |

| Host entity mapping | PASS |

| Custom analytics rule deployment | PASS |

| Security alert generation | PASS |

| Security incident creation | PASS |

| Endpoint remediation | PASS |



\## Observed Performance



| Metric | Result |

|---|---|

| Detection ingestion latency | 38 seconds |

| Remediation ingestion latency | 25 seconds |

| Initial endpoint remediation time | 18 seconds |

| Repeat endpoint remediation time | 13 seconds |

| Initial detection-to-incident creation | 611 seconds |



\## Measurement Limitations



Ingestion latency was calculated using the difference

between ingestion\_time() and TimeGenerated in KQL.



The latency measurements were obtained during the

repeat EICAR test. Incident creation time relates

to the initial test.



These are individual laboratory observations and

should not be interpreted as production benchmarks

or statistical performance guarantees.



