# SOC-SIEM-Lab-Portfolio — Project Roadmap

## Project Overview

This roadmap documents the development, structure, and investigation coverage of the SOC-SIEM-Lab-Portfolio.

The project is a hands-on home Security Operations Center (SOC) lab built to demonstrate practical SIEM administration, endpoint monitoring, security event detection, investigation, and incident analysis using Wazuh.

The lab integrates Linux and Windows endpoints with a centralized Wazuh SIEM environment to collect, monitor, and investigate security telemetry.

## Core Portfolio Components

| Component | Coverage | Status |
|---|---|---|
| Home SOC Lab | Virtualized lab architecture and network topology | Finished |
| Wazuh SIEM | Manager administration, agent deployment, and monitoring | Finished |
| Detection and Investigation | Linux and Windows security event analysis | Finished |
| Incident Response | Alert triage, investigation, severity assessment, and response recommendations | Finished |
| SOC Case Studies | Structured security investigation reports | Finished |
| Security Documentation | Technical references, detection rules, commands, and analyst notes | Finished |
| Evidence Repository | Screenshots, Wazuh JSON records, and Windows event evidence | Finished |

## Investigation Coverage

The portfolio contains 10 documented security investigations covering Linux, Windows, and cross-platform authentication activity.

| Case ID | Investigation | Platform | Status |
|---|---|---|---|
| 001 | Linux Failed Sudo Attempts | Linux | Finished |
| 002 | Windows Failed Logon — Event ID 4625 | Windows | Finished |
| 003 | Windows Account Management Events | Windows | Finished |
| 004 | Windows User Account Creation | Windows | Finished |
| 005 | Windows Local Administrators Group — User Addition | Windows | Finished |
| 006 | Windows Local Administrators Group — User Removal | Windows | Finished |
| 007 | Windows User Account Deletion | Windows | Finished |
| 008 | Linux Authentication Failure and Host Security Audit | Linux | Finished |
| 009 | Windows Authentication Pattern Investigation | Windows | Finished |
| 010 | Cross-Platform Suspicious Authentication Correlation | Linux / Windows | Finished |

**Total documented investigations: 10**

## Technical Coverage

### SIEM Administration and Monitoring

- Wazuh Manager deployment and administration.
- Linux and Windows agent enrollment and monitoring.
- Endpoint connectivity and agent status verification.
- Centralized security event collection.
- Wazuh alert review and investigation.

### Linux Security Monitoring

- Failed sudo authentication attempts.
- PAM authentication failures.
- Linux authentication log analysis.
- Host security audit findings.
- Investigation of account and process context.

### Windows Security Monitoring

- Successful and failed logon events.
- Windows Security Event Log analysis.
- User account creation and deletion.
- Local Administrators group membership changes.
- Authentication and account management auditing.

### Cross-Platform Investigation

- Linux and Windows authentication telemetry review.
- Event timeline comparison.
- Endpoint and account context analysis.
- Evaluation of whether observed events support a shared incident.
- Evidence-based conclusions without assuming a common threat.

## Portfolio Development Priorities

### Completed Development

1. Established the virtualized SOC lab architecture.
2. Deployed and configured the Wazuh Manager.
3. Connected Linux and Windows endpoints.
4. Validated endpoint telemetry collection.
5. Conducted and documented 10 security investigations.
6. Collected supporting screenshots and technical evidence.
7. Created investigation reports and supporting documentation.
8. Updated detection rules, event references, and security command references.

### Future Improvements

1. Expand detection coverage with additional custom Wazuh rules.
2. Develop more realistic attack simulation and detection scenarios.
3. Improve alert correlation and investigation workflows.
4. Add additional endpoint monitoring and security telemetry.
5. Refine incident response documentation and response procedures.
6. Continue improving evidence quality and portfolio presentation.

## Project Standards

The portfolio is maintained as a technical record of practical SOC activities.

All documented investigations follow these standards:

- Findings must be supported by observable evidence.
- Wazuh alerts and Windows Security Events must be interpreted in context.
- Detection severity must not be treated as proof of compromise.
- Investigation conclusions must distinguish confirmed observations from assumptions.
- Sensitive information must be sanitized before publication.
- Evidence and documentation must remain consistent across the repository.
- Completed investigations must include their available supporting artifacts and documented conclusions.

## Project Completion Summary

The initial portfolio development phase has been completed, with 10 documented investigations covering Linux, Windows, and cross-platform security monitoring.

The project demonstrates practical experience with SIEM administration, endpoint monitoring, security event analysis, alert triage, evidence handling, and SOC investigation documentation.

Future development will focus on expanding detection capabilities, improving investigation depth, and introducing additional security scenarios.

---

**Project Status:** Initial SOC lab portfolio and 10 investigation case studies completed.
