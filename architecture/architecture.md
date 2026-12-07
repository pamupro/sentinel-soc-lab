
# SOC Lab Architecture

## Infrastructure Overview

The SOC lab uses a hybrid cloud architecture to collect,
analyse and investigate Windows endpoint security telemetry.

## Architecture Diagram

```mermaid
flowchart TD
    subgraph Local["VMware Home Lab"]
        A[Kali Linux - Testing Environment]
        B[Windows Server 2025 - WIN-SOC01]
        C[Windows Security Events]
        D[Sysmon]
        E[PowerShell Logging]
        F[Microsoft Defender Antivirus]
        G[Azure Monitor Agent]

        A -. Controlled Testing .-> B
        B --> C
        B --> D
        B --> E
        B --> F
        C --> G
        D --> G
        E --> G
        F --> G
    end

    subgraph Azure["Microsoft Azure - UK South"]
        H[Azure Arc]
        I[Data Collection Rules]
        J[Log Analytics - law-soclab]
        K[Microsoft Sentinel]
        L[Custom KQL Analytics Rules]
        M[Microsoft Defender Portal]

        H -. Machine Management .-> G
        I -. Collection Configuration .-> G
        G --> J
        J --> K
        K --> L
        L --> M
    end

    M --> N[SOC Analyst Investigation]
```

## Azure Infrastructure

| Component | Configuration |
|---|---|
| Resource Group | rg-soclab |
| Region | UK South |
| Log Analytics Workspace | law-soclab |
| Connected Machine | WIN-SOC01 |
| Connectivity | Azure Arc |
| Collection Agent | Azure Monitor Agent |
| SIEM | Microsoft Sentinel |
| Daily Ingestion Cap | 100 MB |
| Log Retention | 30 Days |

## Telemetry Sources

| Source | Log Analytics Table |
|---|---|
| Windows Security Events | SecurityEvent |
| Sysmon | Event |
| PowerShell Operational | Event |
| Defender Antivirus | Event |
| Agent Heartbeat | Heartbeat |

## Security Controls

- Windows Defender Antivirus enabled.
- Windows Firewall enabled.
- Dedicated virtual laboratory environment.
- Host-only network for controlled security testing.
- Enhanced Windows audit policies.
- PowerShell script block and module logging.
- Azure resource cost monitoring.
- Restricted collection of endpoint telemetry.

## Design Limitations

This environment is intended for educational security
research and portfolio development rather than production
deployment.

The daily ingestion cap may interrupt monitoring when
reached and does not guarantee a maximum Azure bill.

The Windows installation media provenance has not been
independently verified.
