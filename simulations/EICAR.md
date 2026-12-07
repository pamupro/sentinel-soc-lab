

\# Controlled EICAR Antivirus Simulation



\## Objective



Validate the complete endpoint detection, telemetry

collection, SIEM alerting and incident investigation

workflow using the EICAR antivirus test signature.



\## Test Environment



\- Endpoint: WIN-SOC01

\- Operating System: Windows Server 2025

\- Antivirus: Microsoft Defender Antivirus

\- SIEM: Microsoft Sentinel

\- Detection Rule: SOC-LAB-001

\- Test Date: 7 December 2026



\## Simulation Methodology



1\. Generate the standard EICAR antivirus test file.

2\. Allow Microsoft Defender Antivirus to detect it.

3\. Verify Windows Defender Event ID 1116.

4\. Verify remediation through Event ID 1117.

5\. Confirm event ingestion into Azure Log Analytics.

6\. Validate the custom Sentinel analytics rule.

7\. Investigate the generated security incident.

8\. Verify successful endpoint remediation.

9\. Document the investigation verdict.



\## Results



| Validation | Result |

|---|---|

| Endpoint detection | PASS |

| Security telemetry ingestion | PASS |

| KQL field extraction | PASS |

| Analytics rule execution | PASS |

| Alert generation | PASS |

| Incident creation | PASS |

| Endpoint remediation | PASS |



\## Safety



The EICAR test signature is not actual malware.



All testing was performed within an authorised personal

laboratory environment. Antivirus protection remained

enabled throughout the simulation.



The test signature itself is not distributed in this

repository.



\## Related Documentation



\- \[Detection Rule](../detections/SOC-LAB-001.kql)

\- \[Incident Report](../incident-reports/INC-001.md)

\- \[Architecture](../architecture/architecture.md)



