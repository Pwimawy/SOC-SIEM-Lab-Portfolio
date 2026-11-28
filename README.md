# SOC-SIEM-Lab-Portfolio

A hands-on **Security Operations Center (SOC) Analyst portfolio** showcasing SIEM monitoring, security event analysis, threat detection, incident investigation, and incident response using Wazuh.

## Professional Overview

This portfolio demonstrates practical SOC Analyst workflows through a virtualized home lab environment. It focuses on centralized security monitoring, endpoint telemetry, authentication analysis, suspicious activity investigation, and evidence-based incident assessment.

The project documents the tools, procedures, investigation methodologies, and technical findings involved in identifying and analyzing security events across Linux and Windows endpoints.

## Home SOC Lab Environment

| Component | Technology |
|---|---|
| Host Operating System | Parrot Security OS |
| SIEM Platform | Wazuh |
| SIEM Server | Ubuntu Server 24.04 LTS |
| Linux Endpoint | Parrot Security OS |
| Windows Endpoint | Windows 11 |
| Virtualization | KVM / QEMU / Virt-Manager |
| Network | Libvirt Virtual Network |

## Lab Architecture

The environment uses a centralized Wazuh Manager to collect and analyze security telemetry from monitored Linux and Windows endpoints.

```text
                 SOC ANALYST WORKSTATION
                     Parrot Security OS
                            |
                            |
                     Wazuh Dashboard
                            |
                            |
                    UBUNTU SERVER
                     Wazuh Manager
                            |
                  ---------------------
                  |                   |
                  |                   |
             LINUX ENDPOINT     WINDOWS ENDPOINT
                Parrot              Windows 11
              Wazuh Agent          Wazuh Agent
```

## Security Monitoring and Investigation

The portfolio covers the following SOC operational areas:

- Linux authentication and privilege escalation-related events
- Windows successful and failed authentication
- Windows user account creation and deletion
- Windows security group membership changes
- Suspicious authentication patterns
- Wazuh alert monitoring and triage
- Security event correlation and investigation
- Incident severity assessment and response recommendations
- Evidence collection and technical reporting

## SOC Case Studies

| Case ID | Investigation | Platform |
|---|---|---|
| 001 | Linux Failed Sudo Attempts | Linux / Wazuh |
| 002 | Windows Failed Logon — Event ID 4625 | Windows / Wazuh |
| 003 | Windows Account Management Events | Windows / Wazuh |
| 004 | Suspicious Authentication Activity | Linux / Windows |

Each case study follows a structured investigation process covering alert identification, event analysis, supporting evidence, investigation findings, severity assessment, and recommended response.

## Technical Skills Demonstrated

- SIEM deployment and administration
- Wazuh Manager and Agent management
- Security event monitoring and analysis
- Linux system and authentication log investigation
- Windows Security Event Log analysis
- Alert triage and prioritization
- Authentication and account activity investigation
- Incident response methodology
- Technical documentation and reporting

## Repository Structure

```text
SOC-SIEM-Lab-Portfolio/
│
├── README.md
│
├── 01-Home-SOC-Lab/
│   ├── lab-architecture.md
│   └── network-topology.md
│
├── 02-SIEM-Wazuh/
│   ├── wazuh-overview.md
│   ├── agent-deployment.md
│   └── alert-monitoring.md
│
├── 03-Detection-and-Investigation/
│   ├── README.md
│   ├── linux-security-events/
│   ├── windows-security-events/
│   └── event-analysis/
│
├── 04-Incident-Response/
│   └── README.md
│
├── 05-SOC-Case-Studies/
│   ├── README.md
│   └── case-study-template.md
│
├── 06-Security-Documentation/
│   ├── README.md
│   ├── commands-reference.md
│   ├── detection-rules.md
│   └── analyst-notes.md
│
└── screenshots/
```

## Project Scope

This portfolio brings together practical lab administration, security monitoring, detection analysis, and incident documentation in one organized technical project.

Investigation records distinguish observed events from analytical conclusions and recommendations. Technical claims are supported by available lab evidence.

## Disclaimer

All activities are performed within an authorized virtual home lab for educational and professional development purposes. No unauthorized systems are targeted.

---

*Practical security monitoring. Evidence-based investigation. Continuous improvement.*
