# SOC Lab — Network Topology

## 1. Network Overview

The home SOC lab uses the default libvirt virtual network to connect virtual machines.

The network supports communication between the Wazuh SIEM server and monitored endpoints.

## 2. Network Components

| Component | System | Network Details |
|---|---|---|
| Host workstation | Parrot Security OS | Host operating system |
| SIEM server | Ubuntu-Wazuh-SIEM | Previously recorded: 192.168.122.206 |
| Linux endpoint | Parrot Security OS | Previously recorded: 192.168.122.1 |
| Windows endpoint | Windows-SOC-EP | Address pending verification |

**Note:** These are previously recorded values, not yet a verified snapshot of the current network configuration. The Linux address will be checked against the libvirt gateway before finalizing this document.

## 3. Logical Network Diagram

```text
               PARROT HOST
              SOC WORKSTATION
                     |
                     |
             LIBVIRT VIRTUAL NETWORK
                 192.168.122.0/24
                     |
          +----------+-----------+
          |          |           |
          |          |           |
      UBUNTU       LINUX       WINDOWS
      WAZUH        ENDPOINT    ENDPOINT
      SERVER       PARROT      WINDOWS 11
          |          |           |
          +----------+-----------+
                     |
              SECURITY EVENTS
                     |
              WAZUH MANAGER
                     |
              ALERT INVESTIGATION
```

## 4. Monitoring Communication

The Wazuh architecture uses the following components:

- Wazuh Manager: Receives and processes endpoint security events.
- Wazuh Agent: Collects endpoint data and forwards it to the manager.
- Wazuh Dashboard: Provides the interface for monitoring and investigation.

The Wazuh agent communication port and dashboard access will be documented after verification.

## 5. Network Verification Checklist

- [ ] Confirm libvirt virtual network configuration.
- [ ] Verify Ubuntu Wazuh server IP address.
- [ ] Verify Parrot endpoint IP address.
- [ ] Identify the Windows endpoint IP address.
- [ ] Confirm Wazuh agent connectivity.
- [ ] Confirm dashboard accessibility.

## 6. Security Considerations

- The lab is intended for isolated, authorized testing.
- Private network addresses are used for internal lab communication.
- Endpoint connectivity and event collection must be validated before conducting investigations.

---

**Status:** Initial topology documented. Network verification pending.
