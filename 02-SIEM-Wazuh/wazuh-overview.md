# Wazuh SIEM — Platform Overview

## 1. Introduction

Wazuh is an open-source security platform used for security monitoring, threat detection, vulnerability detection, and security event analysis.

In this project, Wazuh serves as the centralized SIEM platform for collecting and analyzing security events from monitored endpoints.

## 2. Role in the Home SOC Lab

The Wazuh deployment consists of a central server and endpoint agents.

The Wazuh Manager receives and analyzes security data from connected agents. Security events are processed using configured rules to identify potentially suspicious activity and generate alerts.

The platform provides a centralized view of endpoint security activity for investigation and monitoring.

## 3. Core Components

| Component | Purpose |
|---|---|
| Wazuh Manager | Processes endpoint data and security events |
| Wazuh Agent | Collects and forwards endpoint telemetry |
| Wazuh Dashboard | Provides the interface for security monitoring and investigation |
| Wazuh Indexer | Stores and indexes security data for searching and analysis |

## 4. Lab Deployment

| Component | Lab Configuration |
|---|---|
| SIEM Server | Ubuntu Server 24.04.5 LTS |
| Hostname | wazuhserver |
| Server IP | 192.168.122.206 |
| Linux Endpoint | Parrot Security OS |
| Windows Endpoint | Windows 11 |
| Virtualization | KVM / QEMU |

## 5. Current Deployment Status

The Wazuh Manager service has been verified as active and running.

The following agent status was observed during the latest verification:

| Agent ID | Agent Name | Status |
|---|---|---|
| 000 | wazuhserver | Active / Local |
| 001 | parrot-endpoint | Active |
| 002 | Windows-SOC-Endpoint | Disconnected |

The Windows endpoint was powered off during this check. Its agent connectivity will be verified during a future lab exercise.

## 6. Monitoring Objectives

The deployment will be used to investigate:

- Authentication failures
- Privilege escalation-related activity
- Windows security events
- Account and group modifications
- File integrity monitoring alerts
- Suspicious endpoint activity

## 7. Project Objectives

The purpose of this deployment is to develop practical experience in:

- SIEM administration
- Endpoint monitoring
- Security alert analysis
- Event correlation and investigation
- Incident triage
- Security documentation

## 8. Verification Evidence

The following checks have been performed:

- Wazuh Manager service status
- Linux agent connectivity
- Windows agent registration
- Ubuntu server network connectivity
- SSH accessibility

Detailed investigation evidence and screenshots will be added as the portfolio develops.

---

**Status:** Initial platform documentation completed. Additional deployment validation and investigation exercises are planned.
