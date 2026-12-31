# SOC-SIEM-Lab-Portfolio

A hands-on SOC Analyst portfolio showcasing security monitoring, SIEM operations, event analysis, threat detection, investigation, and incident response using Wazuh.

This project documents the development and operation of a virtualized home Security Operations Center (SOC), with monitored Linux and Windows endpoints. It demonstrates practical security analysis through event collection, alert triage, evidence review, investigation, and technical documentation.

---

## Professional Overview

This portfolio demonstrates practical experience with:

- Security Information and Event Management (SIEM) using Wazuh.
- Linux and Windows endpoint monitoring.
- Security event collection and analysis.
- Authentication and account-management investigations.
- Alert triage and severity assessment.
- Cross-platform event analysis.
- Evidence preservation and incident documentation.
- Security monitoring and incident response workflows.

The objective is to demonstrate how a SOC analyst identifies relevant security events, validates alerts, investigates suspicious activity, evaluates risk, and documents findings using observable evidence.

## Home SOC Lab Environment

| Component | Description |
|---|---|
| Host Operating System | Parrot Security OS |
| SIEM Platform | Wazuh |
| SIEM Server | Ubuntu Server 24.04 LTS |
| Linux Endpoint | Parrot Security OS |
| Windows Endpoint | Windows 11 |
| Virtualization | KVM / QEMU |
| Virtual Machine Manager | Virt-Manager |
| Virtual Network | Libvirt Default NAT Network |

## Lab Architecture

The home SOC lab uses a centralized Wazuh deployment to collect and analyze security telemetry from monitored endpoints.

```text
                 SOC Analyst Workstation
                    Parrot Security OS
                            |
                     Wazuh Dashboard
                            |
                  Ubuntu Server 24.04
                    Wazuh SIEM Server
                            |
               -------------------------
               |                       |
        Linux Endpoint           Windows Endpoint
        Parrot Security OS       Windows 11
        Wazuh Agent              Wazuh Agent
               |                       |
               -------------------------
                  Security Telemetry
```

The Wazuh server provides centralized security monitoring, alert generation, and event investigation capabilities across the lab environment.

## Security Monitoring and Investigation

The lab focuses on practical security monitoring and investigation activities, including:

- Monitoring Linux and Windows endpoint activity.
- Reviewing authentication events and failed login attempts.
- Investigating privilege-related activity.
- Monitoring account creation and account-management changes.
- Reviewing administrative group membership changes.
- Analyzing successful and failed authentication patterns.
- Comparing security events across multiple endpoints.
- Evaluating alert severity and distinguishing suspicious activity from expected administrative behavior.
- Documenting investigation findings and supporting evidence.

## SOC Case Studies

This portfolio contains **10 individual SOC investigation case studies** covering Linux security events, Windows Security events, authentication analysis, account management, and cross-platform investigation.

| Case | Investigation | Platform |
|---|---|---|
| 001 | Linux Failed Sudo Attempts | Linux |
| 002 | Windows Failed Logon — Event ID 4625 | Windows |
| 003 | Windows Account Management Events | Windows |
| 004 | Windows User Account Creation | Windows |
| 005 | Windows Local Administrators Group — User Addition | Windows |
| 006 | Windows Local Administrators Group — User Removal | Windows |
| 007 | Windows User Account Deletion | Windows |
| 008 | Linux Authentication Failure and Host Security Audit | Linux |
| 009 | Windows Authentication Pattern Investigation | Windows |
| 010 | Cross-Platform Suspicious Authentication Correlation | Linux / Windows |

**Total documented investigations: 10**

Each investigation uses a consistent SOC workflow:

1. Alert identification and validation.
2. Event and endpoint analysis.
3. Evidence collection and preservation.
4. Timeline reconstruction.
5. Contextual and impact assessment.
6. Severity evaluation.
7. Recommended response.
8. Investigation conclusion and lessons learned.

The case studies emphasize evidence-based analysis. A security alert or event does not automatically indicate a confirmed security incident; conclusions are based on the available telemetry and investigation context.

## Technical Skills Demonstrated

**SIEM and Security Monitoring**
- Wazuh deployment and configuration.
- Endpoint agent management.
- Security event monitoring.
- Alert investigation and rule analysis.

**Operating Systems**
- Linux security monitoring and administration.
- Windows Security Event Log analysis.
- Authentication and account-management auditing.

**SOC Investigation**
- Alert triage and validation.
- Event analysis and timeline reconstruction.
- Severity and impact assessment.
- Incident response recommendations.
- Evidence-based reporting.

**Technical Documentation**
- Security investigation reports.
- JSON event evidence.
- Lab architecture and network documentation.
- Screenshots and investigation references.
- GitHub-based technical documentation.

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
│   ├── case-study-template.md
│   ├── case-001-linux-failed-sudo/
│   ├── case-002-windows-failed-logon/
│   ├── case-003-windows-account-management/
│   ├── case-004-windows-account-creation/
│   ├── case-005-windows-admin-group-addition/
│   ├── case-006-windows-admin-group-removal/
│   ├── case-007-windows-account-deletion/
│   ├── case-008-linux-authentication-failures/
│   ├── case-009-windows-authentication-patterns/
│   └── case-010-cross-platform-auth-correlation/
│
├── 06-Security-Documentation/
│   ├── README.md
│   ├── commands-reference.md
│   ├── detection-rules.md
│   └── analyst-notes.md
│
└── screenshots/
    ├── README.md
    └── numbered JPEG evidence files (01–29)
```

Individual case-study directories contain their own investigation documentation and supporting technical evidence, such as JSON and XML records.

Visual evidence is maintained centrally in the `screenshots/` directory. Its README provides an overview of the screenshot collection and its organization. Individual investigation reports reference the relevant screenshots.

## Project Scope

This portfolio is built around a controlled home lab environment. Security events are generated and investigated using authorized test systems to demonstrate monitoring and analysis techniques.

The project prioritizes:

- Practical, hands-on investigation.
- Verifiable security telemetry.
- Sanitized evidence suitable for public documentation.
- Clear distinction between observed facts and analyst conclusions.
- Repeatable investigation procedures.
- Continuous improvement of SOC analysis skills.

All published evidence should be reviewed and sanitized to avoid exposing personal information, credentials, or sensitive system details.

## Disclaimer

This project is intended for educational and portfolio purposes. All security testing and event generation are performed within an authorized, controlled lab environment.

The findings represent observations from this home lab and should not be interpreted as evidence of activity within a production enterprise environment.

---

**Practical security monitoring. Evidence-based investigation. Continuous improvement.**
