# Phase 6 - Splunk Enterprise Deployment

**Status:** Completed

## Objective

Deploy Splunk Enterprise as the centralized Security Information and Event Management (SIEM) platform for the enterprise home lab.

The SIEM will provide centralized log collection, security event analysis, detection engineering, threat hunting, and incident investigation capabilities.

## Server Configuration

| Component | Configuration |
|---|---|
| Hostname | SIEM01 |
| Operating System | Ubuntu Server 26.04.1 LTS |
| Virtualization | VMware Workstation |
| CPU | 4 vCPUs |
| Memory | 4 GB |
| Storage | 100 GB |
| IP Address | 192.168.213.40 |
| Subnet Mask | 255.255.255.0 |
| DNS Server | 192.168.213.10 |
| Network | VMnet1 - Host-Only |
| Administrative Account | labadmin |
| SIEM Platform | Splunk Enterprise 10.6.2.5 |

## Ubuntu Server Deployment

Created a dedicated Ubuntu Server virtual machine to host Splunk Enterprise.

The server was initially connected to the VMware NAT network (VMnet8) to allow internet access for operating system updates and software installation.

### System Updates

Updated the package repositories and installed available system updates:

```bash
sudo apt update
sudo apt upgrade -y
sudo reboot
```

Verified that the operating system was up to date following the restart.

## SSH Configuration

Installed OpenSSH Server to enable remote administration from the physical Windows host.

```bash
sudo apt install openssh-server
```

Established an SSH connection using Windows PowerShell:

```powershell
ssh labadmin@192.168.225.131
```

SSH provided a convenient method for remote server administration, file transfers, and configuration management.

## Splunk Enterprise Installation

Downloaded the Linux AMD64 Debian installation package from the official Splunk website.

Installation package:

```text
splunk-10.6.2.5-b07ce3b48d58-linux-amd64.deb
```

### File Transfer

Transferred the installation package from the physical Windows host to SIEM01 using Secure Copy Protocol (SCP).

```powershell
scp .\splunk-10.6.2.5-b07ce3b48d58-linux-amd64.deb labadmin@192.168.225.131:/home/labadmin/
```

### Package Installation

Installed Splunk Enterprise using the Debian package manager:

```bash
sudo dpkg -i splunk-10.6.2.5-b07ce3b48d58-linux-amd64.deb
```

Default installation directory:

```text
/opt/splunk
```

## Service Account and Permissions

Verified the dedicated Splunk service account:

```bash
id splunk
```

Verified ownership of the Splunk installation directory:

```bash
ls -ld /opt/splunk
```

| Component | Configuration |
|---|---|
| Service Account | splunk |
| Primary Group | splunk |
| Installation Directory | /opt/splunk |
| Directory Owner | splunk:splunk |

Splunk was configured to operate under a dedicated non-root service account to implement the principle of least privilege and reduce unnecessary administrative access.

## Initial Splunk Startup

Started Splunk Enterprise using the dedicated service account:

```bash
sudo -u splunk /opt/splunk/bin/splunk start --accept-license
```

Completed the initial Splunk administrator account configuration.

Accessed the Splunk Web interface from the physical host:

```text
http://192.168.225.131:8000/en-US/account/login
```

Successfully authenticated and accessed the Splunk Enterprise dashboard.

## Automatic Service Startup

Configured Splunk Enterprise to start automatically when SIEM01 boots.

Stopped the running Splunk instance:

```bash
sudo -u splunk /opt/splunk/bin/splunk stop
```

Enabled systemd-managed startup:

```bash
sudo /opt/splunk/bin/splunk enable boot-start -systemd-managed 1 -user splunk
```

Verified that the systemd service was registered and enabled:

```bash
systemctl list-unit-files | grep -i splunk
```

Observed output:

```text
Splunkd.service    enabled    enabled
```

Started the service:

```bash
sudo systemctl start Splunkd.service
```

Verified service status:

```bash
systemctl status Splunkd.service
```

| Service Property | Observed Status |
|---|---|
| Service Name | Splunkd.service |
| Startup Configuration | Enabled |
| Service State | Active (Running) |
| Service Manager | systemd |

## Process Ownership Verification

Verified that Splunk processes were running under the dedicated service account:

```bash
ps -eo user,pid,ppid,comm | grep splunk
```

The observed Splunk processes were running under the splunk user rather than root.

This configuration supports least-privilege service execution and persistent service availability across system restarts.

## Static Network Configuration

Following installation, SIEM01 was migrated from the NAT network to the isolated enterprise network.

### Network Migration

| Configuration | Initial | Final |
|---|---|---|
| VMware Network | VMnet8 | VMnet1 |
| Network Type | NAT | Host-Only |
| IP Address | 192.168.225.131 | 192.168.213.40 |
| Address Assignment | DHCP | Static |
| DNS Server | DHCP Assigned | 192.168.213.10 |

### Netplan Configuration

Identified the Ubuntu network configuration file:

```text
/etc/netplan/00-installer-config.yaml
```

Created a backup of the original configuration:

```bash
sudo cp /etc/netplan/00-installer-config.yaml /etc/netplan/00-installer-config.yaml.bak
```

Modified the Netplan configuration:

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: false
      dhcp6: false
      addresses:
        - 192.168.213.40/24
      nameservers:
        addresses:
          - 192.168.213.10
```

Validated the configuration syntax:

```bash
sudo netplan generate
```

Shut down the virtual machine:

```bash
sudo shutdown -h now
```

Changed the VMware network adapter from VMnet8 to VMnet1 and restarted SIEM01.

Verified the assigned IP address:

```bash
ip -br a
```

The ens33 network interface was confirmed to be active with the static IP address 192.168.213.40/24.

No default gateway was configured to maintain network isolation.

## Network Connectivity Troubleshooting

### Issue

Following the migration to VMnet1, SSH connections from the physical Windows host to SIEM01 timed out.

### Investigation

Reviewed the physical host network configuration:

```powershell
ipconfig
```

Identified that the VMware VMnet1 virtual network adapter had an Automatic Private IP Addressing (APIPA) address instead of an address within the enterprise lab subnet.

| Configuration | Observed Value |
|---|---|
| Adapter | VMware Network Adapter VMnet1 |
| IPv4 Address | 169.254.238.42 |
| Subnet Mask | 255.255.0.0 |
| Expected Subnet | 192.168.213.0/24 |

The physical host did not have a correctly configured interface on the enterprise lab subnet.

### Resolution

Opened Windows Network Connections:

```text
ncpa.cpl
```

Manually configured the IPv4 properties of the VMnet1 adapter:

| Setting | Value |
|---|---|
| IPv4 Address | 192.168.213.1 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | None |
| DNS Server | None |

Retested SSH connectivity:

```powershell
ssh labadmin@192.168.213.40
```

Successfully established an SSH connection to SIEM01.

Verified access to Splunk Web using the new static IP address:

```text
http://192.168.213.40:8000/en-US/account/login
```

## Splunk Receiving Port Configuration

Configured Splunk Enterprise to receive incoming data from Universal Forwarders.

Navigated to:

```text
Settings
└── Forwarding and receiving
    └── Configure receiving
        └── New Receiving Port
```

Configured the following receiving port:

| Setting | Value |
|---|---|
| Protocol | TCP |
| Port | 9997 |
| Purpose | Forwarder Data Ingestion |
| Status | Enabled |

Verified connectivity from WS01 using PowerShell:

```powershell
Test-NetConnection 192.168.213.40 -Port 9997
```

Observed result:

```text
TcpTestSucceeded : True
```

## Splunk Index Configuration

Created dedicated indexes to organize incoming security telemetry.

Navigated to:

```text
Settings
└── Indexes
    └── New Index
```

| Index Name | Data Type | Maximum Index Size | Purpose |
|---|---|---|---|
| wineventlog | Events | 10,000 MB | Native Windows Event Logs |
| sysmon | Events | 10,000 MB | Sysmon Endpoint Telemetry |

Separating native Windows Event Logs from Sysmon telemetry simplifies targeted searches, data management, and security detection development.

## SIEM Network Architecture

```text
VMware Host-Only Network (VMnet1)
192.168.213.0/24

DC01 - 192.168.213.10
Windows Server 2019
Active Directory / DNS
        |
        | Planned Log Forwarding
        |
        v
SIEM01 - 192.168.213.40
Ubuntu Server / Splunk Enterprise
        ^
        |
        | TCP 9997
        |
WS01 - 192.168.213.20
Windows 11 Pro
Universal Forwarder
```

### Splunk Communication Ports

| Port | Protocol | Purpose |
|---|---|---|
| 8000 | TCP | Splunk Web Interface |
| 8089 | TCP | Splunk Management API |
| 9997 | TCP | Forwarder Data Ingestion |

## Deployment Validation

| Validation | Status |
|---|---|
| Ubuntu Server installation | Completed |
| Operating system updates | Completed |
| SSH connectivity | Verified |
| Splunk Enterprise installation | Completed |
| Dedicated service account | Verified |
| systemd service registration | Verified |
| Automatic startup configuration | Enabled |
| Splunk Web authentication | Verified |
| Static IP configuration | Verified |
| Host-only network connectivity | Verified |
| TCP 9997 connectivity from WS01 | Verified |
| Dedicated security indexes | Created |

## Lessons Learned

- Dedicated service accounts reduce unnecessary privileges for application services.
- systemd provides centralized Linux service management and startup persistence.
- Static IP addressing provides consistent connectivity for centralized infrastructure.
- APIPA addresses can indicate missing DHCP services or incorrect network configuration.
- Network connectivity should be independently verified before configuring application-level communication.
- Dedicated SIEM indexes improve log organization and targeted security analysis.
- Successful SIEM deployment establishes the foundation for centralized monitoring and detection engineering.

## Next Steps

- Configure the Splunk Universal Forwarder on Windows endpoints.
- Validate Windows Security, System, and Application log ingestion.
- Integrate Sysmon telemetry.
- Establish consistent time synchronization across the enterprise environment.
- Develop SPL searches and security detection rules.
- Implement security dashboards and monitoring workflows.
- Harden Splunk communication and certificate configurations.

## References

- [Splunk Enterprise Documentation](https://docs.splunk.com/)
- [Splunk Enterprise Downloads](https://www.splunk.com/en_us/download/splunk-enterprise.html)
- [Ubuntu Server Documentation](https://documentation.ubuntu.com/server/)
- [Netplan Documentation](https://netplan.readthedocs.io/)
