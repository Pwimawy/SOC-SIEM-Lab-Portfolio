# Home SOC Lab — Architecture

## 1. Project Overview

This project uses a virtualized home lab to practice Security Operations Center (SOC) workflows, including centralized log collection, security monitoring, alert investigation, and incident triage.

The SIEM platform is Wazuh.

## 2. Lab Infrastructure

| Component | Details |
|---|---|
| Host OS | Parrot Security OS 7.4 |
| Hypervisor | KVM / QEMU |
| Management Tool | Virt-Manager |
| SIEM Server VM | Ubuntu-Wazuh-SIEM |
| SIEM Server OS | Ubuntu Server 24.04.5 LTS |
| SIEM Platform | Wazuh |
| Linux Endpoint | Parrot Security OS |
| Windows Endpoint VM | Windows-SOC-EP |# Home SOC Lab — Architecture

## 1. Project Overview

This project uses a virtualized home lab to practice Security Operations Center (SOC) workflows, including centralized log collection, security monitoring, alert investigation, and incident triage.

The SIEM platform is Wazuh.

## 2. Lab Infrastructure

| Component | Details |
|---|---|
| Host OS | Parrot Security OS 7.4 |
| Hypervisor | KVM / QEMU |
| Management Tool | Virt-Manager |
| SIEM Server VM | Ubuntu-Wazuh-SIEM |
| SIEM Server OS | Ubuntu Server 24.04.5 LTS |
| SIEM Platform | Wazuh |
| Linux Endpoint | Parrot Security OS |
| Windows Endpoint VM | Windows-SOC-EP |
| Windows OS | Windows 11 |

## 3. Network Information

The following addresses were recorded during initial lab configuration:

| System | Recorded IP Address |
|---|---|
| Wazuh Manager | 192.168.122.206 |
| Parrot Linux Host / Agent | 192.168.122.1 |

The lab uses the default libvirt virtual network.

The Windows endpoint's current IP address will be documented after verification.

## 4. Logical Architecture

```text
          SOC ANALYST WORKSTATION
               Parrot Security OS
                       |
                       |
                Wazuh Dashboard
                       |
                       |
               WAZUH SIEM SERVER
                Ubuntu Server
                 Wazuh Manager
                       |
              -------------------
              |                 |
              |                 |
        PARROT ENDPOINT    WINDOWS ENDPOINT
          Linux Agent       Windows Agent
```

## 5. Monitoring Objectives

The lab is intended to collect and investigate:

- Linux authentication events
- Failed sudo authentication attempts
- Windows failed logons
- Windows account creation and deletion
- Windows security group membership changes
- Suspicious authentication patterns

## 6. Current Implementation Status

The Wazuh server and Linux agent were previously configured, and the Linux agent successfully connected to the manager.

The Windows endpoint was prepared for Wazuh monitoring. Its agent connectivity and event collection will be verified as part of the next lab activities.

## 7. Next Steps

1. Verify Wazuh manager and agent connectivity.
2. Confirm Windows endpoint enrollment and communication.
3. Validate security event collection.
4. Document the lab network topology.
5. Begin structured detection and investigation exercises.

---

**Documentation note:** IP addresses and connectivity details should be revalidated before being treated as current operational state.
| Windows OS | Windows 11 |

## 3. Network Information

The following addresses were recorded during initial lab configuration:

| System | Recorded IP Address |
|---|---|
| Wazuh Manager | 192.168.122.206 |
| Parrot Linux Host / Agent | 192.168.122.1 |

The lab uses the default libvirt virtual network.

The Windows endpoint's current IP address will be documented after verification.

## 4. Logical Architecture

```text
          SOC ANALYST WORKSTATION
               Parrot Security OS
                       |
                       |
                Wazuh Dashboard
                       |
                       |
               WAZUH SIEM SERVER
                Ubuntu Server
                 Wazuh Manager
                       |
              -------------------
              |                 |
              |                 |
        PARROT ENDPOINT    WINDOWS ENDPOINT
          Linux Agent       Windows Agent
```

## 5. Monitoring Objectives

The lab is intended to collect and investigate:

- Linux authentication events
- Failed sudo authentication attempts
- Windows failed logons
- Windows account creation and deletion
- Windows security group membership changes
- Suspicious authentication patterns

## 6. Current Implementation Status

The Wazuh server and Linux agent were previously configured, and the Linux agent successfully connected to the manager.

The Windows endpoint was prepared for Wazuh monitoring. Its agent connectivity and event collection will be verified as part of the next lab activities.

## 7. Next Steps

1. Verify Wazuh manager and agent connectivity.
2. Confirm Windows endpoint enrollment and communication.
3. Validate security event collection.
4. Document the lab network topology.
5. Begin structured detection and investigation exercises.

---

**Documentation note:** IP addresses and connectivity details should be revalidated before being treated as current operational state.
