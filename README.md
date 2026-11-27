# SOC-SIEM-Lab-Portfolio

A hands-on SOC Analyst portfolio documenting practical experience in Security Information and Event Management (SIEM), security monitoring, threat detection, investigation, and incident response.

## About This Project

This repository documents the development of a home-based Security Operations Center (SOC) lab.

The goal is to build practical SOC Analyst skills by collecting security telemetry, monitoring endpoints, investigating security alerts, analyzing suspicious activities, and documenting evidence-based findings.

Each investigation will include the alert context, supporting evidence, analysis, severity assessment, and recommended response.

## Lab Environment

| Component | Technology |
|---|---|
| Host Operating System | Parrot Security OS |
| SIEM Platform | Wazuh |
| SIEM Server | Ubuntu Server 24.04 LTS |
| Linux Endpoint | Parrot Security OS |
| Windows Endpoint | Windows 11 |
| Virtualization | KVM / QEMU / Virt-Manager |

## Lab Architecture

The lab is designed around a centralized Wazuh server that collects security events from Linux and Windows endpoints.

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
                  ----------------
                  |              |
                  |              |
             LINUX AGENT    WINDOWS AGENT
               Parrot         Windows 11
```

*Architecture and agent connectivity will be verified and documented as the lab is developed.*

## Areas of Investigation

- Linux authentication and privilege-related events
- Windows authentication failures
- Windows account and group management
- Suspicious activity detection
- Security alert triage and prioritization
- Incident investigation and response

## SOC Case Studies

| Case | Investigation | Status |
|---|---|---|
| 001 | Linux Failed Sudo Attempts | In progress |
| 002 | Windows Failed Logon (Event ID 4625) | In progress |
| 003 | Windows Account Management Events | Planned |
| 004 | Suspicious Authentication Activity | Planned |

## Technical Skills

- SIEM monitoring and alert analysis
- Wazuh manager and agent administration
- Linux security event analysis
- Windows Event Log investigation
- Security incident triage
- Risk assessment and prioritization
- Evidence collection and documentation
- Incident response fundamentals

## Repository Structure

```text
SOC-SIEM-Lab-Portfolio/
├── README.md
├── 01-Home-SOC-Lab/
├── 02-SIEM-Wazuh/
├── 03-Detection-and-Investigation/
├── 04-Incident-Response/
├── 05-SOC-Case-Studies/
├── 06-Security-Documentation/
└── screenshots/
```

## Project Status

**Currently in development.**

This portfolio will be expanded through hands-on exercises, technical documentation, and evidence-based security investigations.

Only completed and verified activities will be marked as completed.

## Disclaimer

This project is conducted in an isolated, authorized home lab for educational and professional development purposes. No unauthorized systems are targeted.

---

*Building practical SOC Analyst skills through continuous hands-on learning and investigation.*
