

\# Microsoft Sentinel SOC Home Lab



!\[Status](https://img.shields.io/badge/Project-Active\_Development-blue)

!\[SIEM](https://img.shields.io/badge/SIEM-Microsoft\_Sentinel-0078D4)

!\[Language](https://img.shields.io/badge/Language-KQL-orange)

!\[Detection](https://img.shields.io/badge/Detections-1\_Validated-success)



\## Project Overview



A hands-on Security Operations Centre (SOC) home lab demonstrating detection engineering, security monitoring, threat hunting and incident response using Microsoft Sentinel.



This project implements a cloud-connected security monitoring environment, collecting real endpoint telemetry, developing custom detection rules and investigating security incidents through controlled attack simulations.



\## Project Objectives



\- Build a cloud-connected SOC monitoring environment.

\- Collect and analyse Windows endpoint security telemetry.

\- Develop custom KQL analytics rules.

\- Perform controlled security simulations.

\- Investigate, classify and resolve security incidents.

\- Map relevant detections to MITRE ATT\&CK.

\- Develop security monitoring dashboards.

\- Document reproducible investigation workflows.



\## Technology Stack



| Technology | Purpose |

|---|---|

| Microsoft Sentinel | SIEM and security analytics |

| Microsoft Defender Antivirus | Endpoint protection |

| Azure Arc | Hybrid machine connectivity |

| Azure Monitor Agent | Endpoint telemetry collection |

| Azure Log Analytics | Centralised log analysis |

| Windows Server 2025 | Monitored endpoint |

| Sysmon | Advanced endpoint monitoring |

| PowerShell | Administration and security testing |

| KQL | Detection engineering and threat hunting |

| VMware | Virtualisation infrastructure |

| Kali Linux | Controlled security testing |



\## SOC Architecture



```mermaid

flowchart TD

&#x20;   A\[Windows Server 2025 - WIN-SOC01]

&#x20;   B\[Windows Security Events]

&#x20;   C\[Sysmon]

&#x20;   D\[PowerShell Logging]

&#x20;   E\[Microsoft Defender Antivirus]

&#x20;   F\[Azure Monitor Agent]

&#x20;   G\[Azure Log Analytics]

&#x20;   H\[Microsoft Sentinel]

&#x20;   I\[Custom KQL Analytics Rules]

&#x20;   J\[Microsoft Defender Portal]

&#x20;   K\[SOC Incident Investigation]



&#x20;   A --> B

&#x20;   A --> C

&#x20;   A --> D

&#x20;   A --> E

&#x20;   B --> F

&#x20;   C --> F

&#x20;   D --> F

&#x20;   E --> F

&#x20;   F -->|Data Collection Rules| G

&#x20;   G --> H

&#x20;   H --> I

&#x20;   I --> J

&#x20;   J --> K

```



The Windows endpoint is connected to Azure through Azure Arc. Azure Monitor Agent collects selected endpoint telemetry using configured Data Collection Rules.



\## Detection Engineering



| Rule ID | Detection | MITRE ATT\&CK | Status |

|---|---|---|---|

| SOC-LAB-001 | Microsoft Defender Malware Detection | Generic malware detection | Validated |

| SOC-LAB-002 | Suspicious PowerShell Execution | T1059.001 | Planned |

| SOC-LAB-003 | Repeated Failed Authentication | T1110 | Planned |

| SOC-LAB-004 | Scheduled Task Creation | T1053.005 | Planned |

| SOC-LAB-005 | Registry Run Key Persistence | T1547.001 | Planned |

| SOC-LAB-006 | Local Account Creation | T1136.001 | Planned |



\## Incident Investigation 001



\### Microsoft Defender Malware Detection



A controlled EICAR antivirus test was conducted to validate the complete security monitoring and incident response pipeline.



| Attribute | Result |

|---|---|

| Incident ID | 1 |

| Detection Rule | SOC-LAB-001 |

| Endpoint | WIN-SOC01 |

| Threat | Virus:DOS/EICAR\_Test\_File |

| Detection Event ID | 1116 |

| Remediation Event ID | 1117 |

| Alert Severity | High |

| Remediation | Successful |

| Investigation Verdict | Authorised security simulation |



\### Investigation Workflow



1\. Generate a controlled EICAR test event.

2\. Verify Microsoft Defender Antivirus detection.

3\. Confirm endpoint telemetry ingestion.

4\. Analyse security events using KQL.

5\. Validate the custom Sentinel analytics rule.

6\. Investigate the generated security incident.

7\. Verify successful endpoint remediation.

8\. Document findings and classify the activity.



\## Performance and Validation



| Metric | Observed Result |

|---|---|

| Detection event ingestion latency | 38 seconds |

| Remediation event ingestion latency | 25 seconds |

| Initial detection-to-remediation time | 18 seconds |

| Custom analytics rules validated | 1 |

| Security incidents investigated | 1 |

| Endpoint remediation | Successful |



Ingestion latency measurements were obtained during a repeat EICAR test. These are individual laboratory observations and are not production performance benchmarks.



\## Repository Structure



```text

sentinel-soc-lab/

├── architecture/

├── detections/

├── evidence/

├── incident-reports/

├── screenshots/

│   ├── infrastructure/

│   └── SOC-LAB-001/

├── simulations/

├── workbooks/

├── .gitignore

└── README.md

```



\## Skills Demonstrated



\- SIEM configuration and administration

\- Cloud security monitoring

\- Windows security event analysis

\- KQL detection engineering

\- Endpoint telemetry collection

\- Security alert triage

\- Incident investigation and response

\- Threat classification

\- Detection validation

\- Technical security documentation



\## Project Roadmap



\- \[x] Deploy Windows Server lab environment

\- \[x] Configure Sysmon and Windows auditing

\- \[x] Enable PowerShell security logging

\- \[x] Configure Azure Arc connectivity

\- \[x] Deploy Azure Monitor Agent

\- \[x] Configure Data Collection Rules

\- \[x] Enable Microsoft Sentinel

\- \[x] Validate endpoint telemetry ingestion

\- \[x] Deploy first custom analytics rule

\- \[x] Generate first security incident

\- \[x] Investigate and verify endpoint remediation

\- \[ ] Complete remaining detection rules

\- \[ ] Conduct MITRE ATT\&CK-aligned simulations

\- \[ ] Develop security monitoring workbooks

\- \[ ] Complete threat hunting investigations

\- \[ ] Publish sanitised technical evidence



\## Ethical and Security Considerations



All security simulations are conducted within an authorised personal laboratory environment.



No production systems or unauthorised third-party infrastructure are targeted. The EICAR test file is a harmless antivirus testing signature, not actual malware.



Sensitive information, credentials and personal identifiers must be removed from evidence before public publication.



\## Author



\*\*Pamuditha Kulathunga\*\*



BSc (Hons) Cyber Security - First Class Honours



Cyber Security | SOC Operations | Detection Engineering | Cloud Security



\[GitHub Profile](https://github.com/pamupro)



\---



This repository is actively maintained and will be updated as additional detection engineering and incident response exercises are completed.



