# Wazuh Agent Deployment

## 1. Overview

Wazuh agents are installed on monitored endpoints to collect security-related information and forward it to the Wazuh Manager for analysis.

This document records the endpoint agents configured in the home SOC lab.

## 2. Lab Endpoints

| Endpoint | Operating System | Agent Name | Agent ID |
|---|---|---|---|
| Linux Endpoint | Parrot Security OS | parrot-endpoint | 001 |
| Windows Endpoint | Windows 11 | Windows-SOC-Endpoint | 002 |

## 3. Wazuh Manager

| Property | Value |
|---|---|
| Server Hostname | wazuhserver |
| Server OS | Ubuntu Server 24.04.5 LTS |
| Manager IP | 192.168.122.206 |
| SIEM Platform | Wazuh |

## 4. Agent Registration and Connectivity

The following status was obtained using the Wazuh agent control utility.

| Agent ID | Agent Name | Observed Status |
|---|---|---|
| 000 | wazuhserver | Active / Local |
| 001 | parrot-endpoint | Active |
| 002 | Windows-SOC-Endpoint | Disconnected |

### Linux Endpoint

The Parrot Linux endpoint is registered with the Wazuh Manager and was reported as Active during verification.

### Windows Endpoint

The Windows endpoint is registered with the Wazuh Manager but was reported as Disconnected during the latest verification.

The Windows virtual machine was powered off during this check. Agent connectivity and event collection still need to be validated.

## 5. Verification Evidence

The following command was used on the Ubuntu Wazuh server:

```bash
sudo /var/ossec/bin/agent_control -l
```

The output confirmed the registered agents and their connection states.

Additional validation will include:

- Confirming agent services are running.
- Checking endpoint-to-manager communication.
- Verifying successful event transmission.
- Confirming that endpoint security events appear in Wazuh.

## 6. Deployment Objectives

The endpoint deployment supports practical exercises involving:

- Linux authentication monitoring.
- Windows authentication monitoring.
- Account management events.
- Privilege-related activity.
- Security event collection and investigation.

## 7. Current Status

**Linux Agent:** Registered and Active.

**Windows Agent:** Registered but currently Disconnected; further verification pending.

---

*This document reflects the observed lab configuration. Deployment and connectivity status will be updated as additional verification is completed.*
