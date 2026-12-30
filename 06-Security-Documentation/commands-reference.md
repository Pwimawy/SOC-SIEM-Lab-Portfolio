# Security Commands Reference

## Overview

This directory contains a reference of commands used during SOC lab administration, endpoint monitoring, security event investigation, and evidence collection.

The commands are organized by platform and function to support the practical workflows demonstrated in the SOC-SIEM-Lab-Portfolio.

Commands are included based on their use in the lab. Placeholders should be replaced with the appropriate lab values.

## Linux — System and Network

| Command | Purpose | Verified |
|---|---|---|
| `hostname` | Display the system hostname | Yes |
| `ip -br addr` | Display network interfaces and IP addresses | Yes |
| `ping -c 4 [IP]` | Test network reachability | Yes |
| `nc -vz [IP] [PORT]` | Test TCP port connectivity | Yes |

## Linux — Authentication and Security

| Command | Purpose | Verified |
|---|---|---|
| `sudo [COMMAND]` | Execute a command with elevated privileges | Yes |

## Windows — User and Account Management

| Command | Purpose | Verified |
|---|---|---|
| `net user` | Display local user accounts | Yes |
| `net user [USERNAME]` | Display information about a local user account | Yes |
| `net localgroup Administrators` | Display members of the local Administrators group | Yes |

## Windows — Security Auditing

| Command | Purpose | Verified |
|---|---|---|
| `auditpol /get /category:*` | Display the current audit policy configuration | Yes |
| `auditpol /set /subcategory:"User Account Management" /success:enable /failure:enable` | Enable successful and failed auditing for user account management | Yes |
| `auditpol /set /subcategory:"Security Group Management" /success:enable /failure:enable` | Enable successful and failed auditing for security group management | Yes |

## Wazuh — Agent Management

| Command | Purpose | Verified |
|---|---|---|
| `sudo /var/ossec/bin/agent_control -l` | List Wazuh agents and their connection status | Yes |
| `sudo systemctl status wazuh-manager --no-pager` | Check the Wazuh Manager service status | Yes |

## Documentation and Usage Notes

- Replace placeholders such as `[IP]`, `[PORT]`, and `[USERNAME]` with appropriate lab values.
- Run administrative commands with the required privileges.
- Record commands only after testing them or clearly label them as unverified.
- Be careful when executing commands that modify accounts, permissions, audit policies, or system configurations.
- Never include passwords, authentication tokens, private keys, or other sensitive credentials in this reference.
- Commands should be documented with their purpose and relevant investigation context.

## Verification Standard

A command is marked **Verified** when it has been executed successfully or its expected behavior has been confirmed during the lab workflow.

Commands that have not been tested must be marked **No** until verified.

---

**Status:** Expanded command reference covering Linux administration, Windows security auditing, and Wazuh agent management.
