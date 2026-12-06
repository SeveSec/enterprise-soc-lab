# Enterprise SOC Home Lab

A hands-on cybersecurity home lab focused on Active Directory, security monitoring, SIEM implementation, detection engineering, threat hunting, incident response, and security automation through a simulated enterprise environment.

**Status:** In Progress  
**Last Updated:** December 2026

## Overview

This project documents my journey building a simulated enterprise environment to gain practical experience in security operations, detection engineering, threat hunting, and incident response.

The lab is designed to replicate enterprise infrastructure and security operations through centralized identity management, endpoint telemetry, log aggregation, security monitoring, and simulated adversarial activity.

## Network Architecture

```mermaid
flowchart TD
    HOST["VMware Workstation"]
    NET["VMnet1 - Host-Only Network<br/>192.168.213.0/24"]
    HOST --- NET
    NET --- DC["DC01 - 192.168.213.10<br/>Windows Server 2019<br/>Active Directory / DNS"]
    NET --- WS["WS01 - 192.168.213.20<br/>Windows 11 Pro"]
    NET --- KALI["Kali Linux<br/>Security Testing"]
    NET --- SIEM["SIEM01 - 192.168.213.40<br/>Ubuntu Server / Splunk Enterprise"]
    DC -->|Authentication and Group Policy| WS
    DC --> DCS["Windows Event Logs / Sysmon"]
    WS --> WSS["Windows Event Logs / Sysmon"]
    WSS --> UF["Splunk Universal Forwarder"]
    UF -->|TCP 9997| SIEM
    DCS -.->|Planned Forwarding| SIEM
    KALI -.->|Planned Security Testing| WS
    SIEM --> IDX1["wineventlog"]
    SIEM --> IDX2["sysmon"]
    IDX1 --> SOC["SOC Analysis"]
    IDX2 -.-> SOC
    SOC -.-> DET["Detection Engineering"]
    SOC -.-> TH["Threat Hunting"]
    SOC -.-> IR["Incident Response"]
    classDef infra fill:#334155,stroke:#64748b,color:#fff
    classDef windows fill:#1d4ed8,stroke:#60a5fa,color:#fff
    classDef linux fill:#9a3412,stroke:#fb923c,color:#fff
    classDef security fill:#166534,stroke:#4ade80,color:#fff
    classDef planned fill:#374151,stroke:#9ca3af,color:#fff,stroke-dasharray:5 5
    class HOST,NET infra
    class DC,WS windows
    class KALI linux
    class SIEM,UF,IDX1,SOC security
    class IDX2,DET,TH,IR planned
```

**Domain:** homelab.test  
**Network Type:** VMware Host-Only (VMnet1)  
**Subnet:** 192.168.213.0/24  
**Subnet Mask:** 255.255.255.0

The enterprise environment operates within an isolated virtual network to support controlled security testing and monitoring without exposing the lab infrastructure directly to external networks.

## Project Objectives

- Build and administer a simulated enterprise Active Directory environment.
- Implement centralized security monitoring and log collection.
- Develop security detections using Splunk Search Processing Language (SPL).
- Simulate adversarial activity mapped to the MITRE ATT&CK framework.
- Conduct threat hunting and incident response investigations.
- Explore security automation using Python, PowerShell, and AI-assisted workflows.

## Lab Environment

| **Technology** | **Purpose** |
|---|---|
| VMware Workstation | Virtualization |
| Windows Server 2019 | Active Directory Domain Controller |
| Windows 11 Pro | Enterprise Client Endpoint |
| Ubuntu Server | SIEM Infrastructure |
| Kali Linux | Security Testing and Attack Simulation |
| Splunk Enterprise | Centralized Security Monitoring and SIEM |
| Splunk Universal Forwarder | Endpoint Log Collection and Forwarding |
| Sysmon | Endpoint Telemetry and Monitoring |
| Active Directory | Identity and Access Management |
| Group Policy | Centralized Security Policy Management |

## Virtual Machine Inventory

| **Hostname** | **Operating System** | **IP Address** | **Role** |
|---|---|---|---|
| DC01 | Windows Server 2019 | 192.168.213.10 | Domain Controller and DNS |
| WS01 | Windows 11 Pro | 192.168.213.20 | Enterprise Workstation |
| Kali | Kali Linux | 192.168.213.30 (Planned) | Security Testing |
| SIEM01 | Ubuntu Server | 192.168.213.40 | Splunk Enterprise Server |

## Project Roadmap

### Phase 1 — Enterprise Infrastructure

- [x] Virtual machine deployment
- [x] Virtual network configuration
- [x] Static IP addressing
- [x] Firewall configuration and connectivity testing
- [x] Active Directory and DNS deployment
- [x] Domain-joined endpoints
- [x] Organizational units and employee accounts
- [x] Security group creation

### Phase 2 — Endpoint Security and Auditing

- [x] Workstation Group Policy and security auditing
- [ ] Domain controller security auditing (Partially Verified)
- [x] Sysmon deployment on WS01
- [x] Sysmon deployment on DC01
- [x] SwiftOnSecurity Sysmon configuration
- [x] Local Sysmon event validation

### Phase 3 — SIEM Implementation

- [x] Ubuntu Server deployment
- [x] SSH configuration
- [x] Splunk Enterprise installation
- [x] Splunk non-root service configuration
- [x] Automatic service startup using systemd
- [x] Splunk receiving port configuration (TCP 9997)
- [x] Dedicated Windows Event Log and Sysmon indexes
- [x] Universal Forwarder deployment on WS01
- [x] Windows Event Log forwarding configuration
- [x] Windows Event Log ingestion validation
- [ ] Sysmon ingestion validation (In Progress)
- [ ] Centralized time synchronization (In Progress)
- [ ] Universal Forwarder deployment on DC01
- [ ] SIEM communication and certificate hardening

### Phase 4 — Detection Engineering

- [ ] Splunk Search Processing Language (SPL)
- [ ] Windows authentication monitoring
- [ ] Suspicious PowerShell activity detection
- [ ] Process creation and command-line analysis
- [ ] Privilege escalation detection
- [ ] MITRE ATT&CK mapping
- [ ] Security dashboards and alerting

### Phase 5 — Threat Hunting and Incident Response

- [ ] Simulated adversarial activity
- [ ] Threat hunting investigations
- [ ] Security event correlation
- [ ] Incident timeline reconstruction
- [ ] Incident response playbooks
- [ ] Incident investigation reports

### Phase 6 — Security Automation and Expansion

- [ ] Python-based security automation
- [ ] PowerShell-based security automation
- [ ] AI-assisted security workflows
- [ ] Microsoft Sentinel and KQL
- [ ] Microsoft Defender integration


## Documentation

| **Phase** | **Documentation** | **Status** |
|---|---|---|
| 1 | [Network Configuration](documentation/01-network-configuration.md) | Completed |
| 2 | [Active Directory Deployment](documentation/02-active-directory-deployment.md) | Completed |
| 3 | [Enterprise Environment](documentation/03-enterprise-environment.md) | Completed |
| 4 | [Group Policy and Security Auditing](documentation/04-group-policy-and-security-auditing.md) | In Progress |
| 5 | [Sysmon Deployment](documentation/05-sysmon-deployment.md) | Completed |
| 6 | [Splunk Enterprise Deployment](documentation/06-splunk-enterprise-deployment.md) | Completed |
| 7 | [Windows Log Forwarding](documentation/07-windows-log-forwarding.md) | In Progress |


## Security Log Collection

| **Log Source** | **Destination Index** | **Status** |
|---|---|---|
| Windows Security | wineventlog | Configured |
| Windows System | wineventlog | Configured |
| Windows Application | wineventlog | Configured |
| Sysmon Operational | sysmon | Troubleshooting |
| Splunk Internal Logs | _internal | Verified |

## Skills Demonstrated

- Active Directory administration
- Identity and access management
- Windows security auditing
- Group Policy configuration
- Network configuration and troubleshooting
- Linux server administration
- Windows and Linux service management
- Endpoint security monitoring
- SIEM deployment and administration
- Centralized log collection
- Splunk configuration management
- SPL fundamentals
- Security telemetry troubleshooting
