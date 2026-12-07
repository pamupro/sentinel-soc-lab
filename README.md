<div align="center">
  <img src="architecture/portfolio-banner.svg" alt="Sentinel SOC Lab — Detection Engineering and Incident Response" width="100%" />

  <br />

  ![Microsoft Sentinel](https://img.shields.io/badge/Microsoft-Sentinel-0078D4?style=for-the-badge)
  ![KQL](https://img.shields.io/badge/Detection-KQL-0F766E?style=for-the-badge)
  ![Azure Arc](https://img.shields.io/badge/Azure-Arc-2563EB?style=for-the-badge)
  ![Status](https://img.shields.io/badge/Status-In%20Development-D97706?style=for-the-badge)

  **A hands-on cloud-connected SOC portfolio by Pamuditha Kulathunga**

  [Architecture](architecture/architecture.md) · [Detection rule](detections/SOC-LAB-001.kql) · [Incident report](incident-reports/INC-001.md) · [Validation](evidence/validation-results.md)
</div>

---

## Project at a glance

A personal Security Operations Centre lab built to demonstrate the complete workflow from Windows endpoint telemetry to SIEM detection, alert triage and incident response using Microsoft Sentinel.

| Validated detection | Investigated incident | Detection ingestion | Endpoint remediation |
| :---: | :---: | :---: | :---: |
| **01** | **01** | **38 s** | **18 s** |

*Ingestion latency is from the repeat EICAR test; remediation time is from the initial test. These are individual lab observations, not production benchmarks.*

## Architecture

```mermaid
flowchart LR
    subgraph Endpoint[Windows Server 2025]
        A[Security / Sysmon / PowerShell / Defender logs] --> B[Azure Monitor Agent]
    end
    subgraph Cloud[Azure UK South]
        C[Log Analytics] --> D[Microsoft Sentinel]
        D --> E[Analytics rules]
        E --> F[Incident investigation]
    end
    B --> C
    G[Data Collection Rules] -. Configuration .-> B
    H[Azure Arc] -. Management .-> B
```

**Infrastructure:** VMware · Windows Server 2025 · Kali Linux · Azure Arc · Azure Monitor Agent · Log Analytics · Microsoft Sentinel

[Explore the infrastructure and telemetry configuration](architecture/architecture.md)

## Featured investigation — INC-001

**Microsoft Defender Malware Detection** | High severity | Controlled EICAR simulation

The endpoint detected the harmless EICAR test signature. A custom Sentinel analytics rule generated an alert and incident, which was investigated using endpoint detection and remediation telemetry.

| Investigation finding | Observed result |
| --- | --- |
| Detection | Windows Defender Event ID 1116 |
| Remediation | Windows Defender Event ID 1117 |
| Endpoint | WIN-SOC01 |
| Response | Successful automated remediation |
| Analyst verdict | Expected, authorised security testing |

[Read the full incident investigation](incident-reports/INC-001.md) · [Simulation methodology](simulations/EICAR.md)

## Detection engineering

| ID | Detection | ATT&CK | Progress |
| --- | --- | --- | --- |
| [SOC-LAB-001](detections/SOC-LAB-001.kql) | Defender malware detection | Generic detection | Validated in lab* |
| SOC-LAB-002 | Suspicious PowerShell execution | T1059.001 | Planned |
| SOC-LAB-003 | Repeated failed authentication | T1110 | Planned |
| SOC-LAB-004 | Scheduled task creation | T1053.005 | Planned |
| SOC-LAB-005 | Registry Run key persistence | T1547.001 | Planned |
| SOC-LAB-006 | Local account creation | T1136.001 | Planned |

*The deployed first rule generated an incident successfully. The repository copy of its KQL is pending exact comparison with the deployed rule.*

## Technical evidence

| Resource | Description |
| --- | --- |
| [Architecture](architecture/architecture.md) | Infrastructure, collection pipeline and design limitations |
| [KQL detection](detections/SOC-LAB-001.kql) | First detection query |
| [Incident report](incident-reports/INC-001.md) | Investigation timeline, findings and response |
| [Simulation](simulations/EICAR.md) | Controlled antivirus validation methodology |
| [Validation results](evidence/validation-results.md) | Telemetry and detection validation measurements |

Twelve evidence screenshots have been collected locally and are pending privacy review before publication. Workbooks and additional detections are planned.

## Skills demonstrated

- Cloud SIEM deployment and endpoint telemetry onboarding
- Windows security event analysis and KQL detection engineering
- Alert triage, event correlation and remediation verification
- Technical documentation and controlled security testing

## Roadmap

- [x] Deploy hybrid SOC infrastructure
- [x] Validate endpoint telemetry and first analytics rule
- [x] Investigate first security incident
- [ ] Verify exported detection configuration and publish sanitised evidence
- [ ] Expand ATT&CK-aligned detection coverage
- [ ] Build monitoring workbooks and threat hunting investigations

## Responsible testing

All simulations are conducted in an authorised personal lab. EICAR is a harmless antivirus test signature. No production systems are targeted. Raw logs, credentials and unreviewed screenshots are excluded from publication.

---

**Pamuditha Kulathunga** · BSc (Hons) Cyber Security — First Class Honours · [GitHub](https://github.com/pamupro)
