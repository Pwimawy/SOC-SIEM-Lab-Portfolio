# Security Commands Reference

## Overview
A reference of commands used during SOC lab administration, endpoint monitoring, and security investigations.

## Linux — System and Network
| Command | Purpose | Verified |
|---|---|---|
| `hostname` | Display system hostname | Yes |
| `ip -br addr` | Display network interfaces and addresses | Yes |
| `ping -c 4 [IP]` | Test network reachability | Yes |
| `nc -vz [IP] [PORT]` | Test TCP port connectivity | Yes |

## Wazuh — Agent Management
| Command | Purpose | Verified |
|---|---|---|
| `sudo /var/ossec/bin/agent_control -l` | List Wazuh agents and connection status | Yes |
| `sudo systemctl status wazuh-manager --no-pager` | Check Wazuh Manager service status | Yes |

## Documentation Notes
- Replace placeholders such as `[IP]` and `[PORT]` with appropriate lab values.
- Record new commands only after testing or clearly label them unverified.
- Never include passwords, authentication tokens, or private keys.

Status: Initial command reference created.
