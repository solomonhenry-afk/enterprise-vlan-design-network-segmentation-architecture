# Enterprise VLAN Design & Network Segmentation Architecture

## Overview

This project documents the architectural design of an enterprise VLAN and network-segmentation model for a cybersecurity lab environment. The objective was to replace flat-network trust with intentional security zones that separate users, servers, privileged identity infrastructure, management systems, monitoring platforms, and perimeter services.

A VLAN design is more than an addressing plan. It is a security architecture that defines where systems belong, which communication paths are legitimate, where controls are enforced, and how lateral movement is constrained when an endpoint is compromised.

This Task 1 architecture became the foundation for later firewall-policy engineering, east-west traffic analysis, IDS/IPS deployment, remediation validation, detection automation, and identity-resilience work.

## Objectives

* Design a logical enterprise VLAN architecture.
* Define security zones based on business function and risk.
* Separate standard-user, server, management, Tier Zero, security-operations, and perimeter assets.
* Establish a consistent IP-addressing convention.
* Define permitted and restricted inter-VLAN communication paths.
* Identify firewall enforcement points.
* Support future IDS/IPS and SIEM visibility.
* Document architecture decisions, assumptions, risks, and validation criteria.

## Design Principles

| Principle                 | Architectural Meaning                                                           |
| ------------------------- | ------------------------------------------------------------------------------- |
| Least privilege           | Systems communicate only with approved services and destinations                |
| Default deny              | Inter-VLAN traffic is blocked unless a documented rule permits it               |
| Tier Zero protection      | Identity infrastructure receives the strongest segmentation controls            |
| Administrative separation | Management interfaces are reachable only from approved management systems       |
| Visibility by design      | Security-relevant traffic is logged, inspected, and forwarded for investigation |
| Functional zoning         | Assets are grouped by role, sensitivity, and trust level                        |
| Scalable addressing       | IP ranges are predictable and allow future expansion                            |
| Defense in depth          | VLANs, firewall policy, IDS/IPS, endpoint controls, and SIEM work together      |

## Logical Enterprise Architecture

```text
                                      ┌─────────────────────┐
                                      │      Internet       │
                                      └──────────┬──────────┘
                                                 │
                                      ┌──────────▼──────────┐
                                      │       pfSense       │
                                      │ Firewall / Gateway  │
                                      │ VLAN Routing / ACLs │
                                      └──────────┬──────────┘
                                                 │
     ┌───────────────────────────────────────────┼───────────────────────────────────────────┐
     │                                           │                                           │
     ▼                                           ▼                                           ▼
┌───────────────┐                         ┌───────────────┐                         ┌───────────────┐
│ VLAN 10       │                         │ VLAN 20       │                         │ VLAN 30       │
│ User Zone     │                         │ Server Zone   │                         │ Management    │
│ Endpoints     │                         │ Applications  │                         │ Admin Systems │
└───────────────┘                         └───────────────┘                         └───────────────┘
     │                                           │                                           │
     └─────────────────────────────┐             │             ┌─────────────────────────────┘
                                   ▼             ▼             ▼
                          ┌─────────────────────────────────────────┐
                          │              VLAN 40                    │
                          │           Tier Zero Zone                │
                          │ Domain Controllers / AD / DNS / Kerberos│
                          └─────────────────────────────────────────┘
                                   │             │             │
     ┌─────────────────────────────┘             │             └─────────────────────────────┐
     ▼                                           ▼                                           ▼
┌───────────────┐                         ┌───────────────┐                         ┌───────────────┐
│ VLAN 50       │                         │ VLAN 60       │                         │ VLAN 70       │
│ Security Ops  │                         │ Perimeter /   │                         │ Guest /       │
│ Splunk        │                         │ DMZ Services  │                         │ Untrusted     │
│ Suricata      │                         │               │                         │ Devices       │
└───────────────┘                         └───────────────┘                         └───────────────┘
```

## VLAN and Addressing Plan

| VLAN ID | VLAN Name      | Subnet          | Security Zone               | Typical Assets                                 | Trust Level |
| ------: | -------------- | --------------- | --------------------------- | ---------------------------------------------- | ----------- |
|      10 | USER           | 192.168.10.0/24 | User Zone                   | Workstations, standard users                   | Low         |
|      20 | SERVER         | 192.168.20.0/24 | Server Zone                 | File, application, and internal services       | Medium      |
|      30 | MANAGEMENT     | 192.168.30.0/24 | Management Zone             | Admin workstations, approved engineering hosts | High        |
|      40 | TIER_ZERO      | 192.168.40.0/24 | Identity Zone               | Domain Controllers, DNS, LDAP, Kerberos        | Critical    |
|      50 | SECURITY_OPS   | 192.168.50.0/24 | Security Operations Zone    | Splunk, Suricata management, monitoring tools  | High        |
|      60 | DMZ            | 192.168.60.0/24 | Perimeter Zone              | Public-facing or externally exposed services   | Medium      |
|      70 | GUEST          | 192.168.70.0/24 | Untrusted Zone              | Guest or unmanaged devices                     | Untrusted   |
|      99 | INFRASTRUCTURE | 192.168.99.0/24 | Network Infrastructure Zone | Switches, access points, firewall management   | Critical    |

> The lab may use a smaller subnet arrangement during implementation. This design represents the target enterprise architecture and the segmentation model used to guide later tasks.

## Zone Responsibilities

| Zone                     | Purpose                                | Primary Security Requirement                                        |
| ------------------------ | -------------------------------------- | ------------------------------------------------------------------- |
| User Zone                | Standard employee computing            | Prevent direct administrative access to critical systems            |
| Server Zone              | Internal enterprise services           | Permit only required application and identity dependencies          |
| Management Zone          | Privileged administration              | Restrict administrative protocols to approved operators             |
| Tier Zero Zone           | Identity and privileged infrastructure | Isolate domain services and tightly control all access              |
| Security Operations Zone | Monitoring and detection engineering   | Protect SIEM, IDS/IPS, and telemetry infrastructure                 |
| DMZ                      | Perimeter-facing services              | Limit exposure and prevent direct access to internal critical zones |
| Guest Zone               | Untrusted or unmanaged devices         | Internet-only access with no internal reachability                  |
| Infrastructure Zone      | Network-device administration          | Permit management only from approved management systems             |

## Inter-VLAN Communication Model

```text
User Zone
   │
   ├── Allowed: DNS, Kerberos, LDAP, approved SMB/application access
   ├── Restricted: RDP, WinRM, SSH, administrative SMB
   ▼
Server Zone
   │
   ├── Allowed: Required application dependencies and identity services
   ├── Restricted: Broad access to users, management, and Tier Zero
   ▼
Tier Zero Zone
   │
   ├── Allowed: Authenticated identity traffic and approved administration
   └── Restricted: Direct user administration and unnecessary service exposure

Management Zone
   │
   ├── Allowed: Approved RDP, WinRM, SSH, HTTPS management paths
   └── Restricted: General user access and unmanaged administration

Security Operations Zone
   │
   ├── Allowed: Log ingestion, alerting, investigation, and controlled administration
   └── Restricted: Direct user access to SIEM and security tooling
```

## Required Communication Paths

| Source VLAN  | Destination VLAN | Protocol / Port            | Purpose                                 | Policy Direction                    |
| ------------ | ---------------- | -------------------------- | --------------------------------------- | ----------------------------------- |
| USER         | TIER_ZERO        | DNS TCP/UDP 53             | Name resolution                         | Allow                               |
| USER         | TIER_ZERO        | Kerberos TCP/UDP 88        | Domain authentication                   | Allow                               |
| USER         | TIER_ZERO        | LDAP TCP 389 / 636         | Directory services                      | Allow where required                |
| USER         | SERVER           | HTTPS TCP 443              | Approved business applications          | Allow                               |
| USER         | SERVER           | SMB TCP 445                | Approved file services only             | Allow where required                |
| MANAGEMENT   | SERVER           | RDP TCP 3389               | Remote administration                   | Allow                               |
| MANAGEMENT   | SERVER           | WinRM TCP 5985 / 5986      | Remote PowerShell administration        | Allow                               |
| MANAGEMENT   | TIER_ZERO        | RDP / WinRM                | Privileged identity administration      | Allow for authorized administrators |
| SECURITY_OPS | Splunk           | HEC TCP 8088               | Security telemetry ingestion            | Allow                               |
| SECURITY_OPS | Security tooling | HTTPS / SSH                | Controlled security-tool administration | Allow                               |
| DMZ          | SERVER           | Specific application ports | Backend service dependency              | Allow only if documented            |

## Restricted Communication Paths

| Source VLAN | Destination VLAN | Restricted Traffic                 | Security Rationale                                                 |
| ----------- | ---------------- | ---------------------------------- | ------------------------------------------------------------------ |
| USER        | TIER_ZERO        | RDP, WinRM, SSH                    | Prevent direct administration of identity infrastructure           |
| USER        | TIER_ZERO        | Administrative SMB shares          | Reduce lateral movement and credential abuse                       |
| USER        | MANAGEMENT       | Any administrative service         | Protect privileged management systems                              |
| USER        | SECURITY_OPS     | Splunk management interfaces       | Protect monitoring and investigation platforms                     |
| GUEST       | Internal VLANs   | Any internal traffic               | Prevent untrusted-device access to enterprise systems              |
| DMZ         | TIER_ZERO        | Broad access                       | Prevent perimeter compromise from reaching identity infrastructure |
| SERVER      | USER             | Unnecessary administrative traffic | Limit reverse lateral-movement paths                               |
| Any VLAN    | INFRASTRUCTURE   | Firewall/switch management         | Permit only from Management Zone                                   |

## Firewall Enforcement Strategy

The firewall is the primary enforcement point between VLANs. Every inter-VLAN rule should be specific to:

* Source VLAN or source host.
* Destination VLAN or destination host.
* Required protocol.
* Required port.
* Business or operational purpose.
* Logging requirement.
* Rule owner and review date.

| Rule Type                  | Expected Policy                                              |
| -------------------------- | ------------------------------------------------------------ |
| Required service path      | Explicit allow rule with logging                             |
| Administrative access      | Allow only from Management Zone                              |
| Tier Zero access           | Allow only approved identity and privileged-management paths |
| Unknown inter-VLAN traffic | Block and log                                                |
| Guest-to-internal traffic  | Block and log                                                |
| Firewall administration    | Allow only from designated management systems                |
| Security telemetry         | Allow only required collectors and ingestion ports           |

## Security Monitoring Architecture

```text
Traffic Crossing VLAN Boundaries
                │
                ▼
        pfSense Firewall Logs
                │
                ├──────────────► Splunk Enterprise
                │
                ▼
             Suricata
                │
                ▼
     IDS/IPS Alerts and EVE JSON
                │
                ▼
        Detection Pipeline / HEC
                │
                ▼
         Splunk Investigation
```

## Architecture Validation Criteria

| Validation Area                  | Expected Result                                | Evidence                                           |
| -------------------------------- | ---------------------------------------------- | -------------------------------------------------- |
| VLAN separation                  | Assets reside in their intended security zones | Interface, subnet, and host configuration evidence |
| Default deny                     | Unapproved inter-VLAN traffic is blocked       | pfSense firewall logs                              |
| User-to-Tier Zero administration | RDP, WinRM, and admin SMB are blocked          | Controlled connection tests and deny logs          |
| Management administration        | Approved admin paths succeed                   | RDP, WinRM, SSH, or HTTPS validation evidence      |
| Identity services                | DNS, Kerberos, and LDAP operate as required    | Domain authentication and service testing          |
| Security visibility              | Relevant firewall and IDS events reach Splunk  | Splunk searches and event screenshots              |
| Guest isolation                  | Guest systems cannot access internal zones     | Connectivity test and firewall-deny evidence       |
| Rule documentation               | Each allow rule has a business justification   | Firewall rule matrix                               |

## Risk Assessment

| Risk                                     | Impact                                      | Mitigation                                              |
| ---------------------------------------- | ------------------------------------------- | ------------------------------------------------------- |
| Flat network trust                       | High likelihood of lateral movement         | Separate systems into functional VLANs                  |
| Direct user access to Domain Controllers | Critical identity compromise risk           | Isolate Tier Zero and restrict administrative protocols |
| Broad any-to-any firewall rules          | High attack surface and weak accountability | Use explicit allow rules and default deny               |
| Unmanaged guest devices                  | Malware and unauthorized-access risk        | Internet-only guest VLAN                                |
| Unmonitored east-west traffic            | Delayed detection and investigation gaps    | Enable firewall logs, Suricata, and Splunk visibility   |
| Unrestricted management interfaces       | Privileged-access compromise                | Limit access to Management VLAN                         |
| Weak change control                      | Policy drift and accidental exposure        | Review rules regularly and document changes             |

## Implementation Roadmap

```text
Phase 1 — Architecture Design
    └── Define zones, VLAN IDs, subnets, trust levels, and required flows

Phase 2 — Firewall and Routing Configuration
    └── Create VLAN interfaces, gateways, aliases, and default-deny rules

Phase 3 — Service Enablement
    └── Permit documented DNS, Kerberos, LDAP, application, and management paths

Phase 4 — Validation
    └── Test allowed paths, denied paths, logs, and security visibility

Phase 5 — Detection Integration
    └── Monitor east-west traffic with Suricata and investigate events in Splunk

Phase 6 — Continuous Improvement
    └── Review rules, reduce residual risk, and validate changes after remediation
```

## Future Enhancements

* Implement VLANs on managed switching infrastructure.
* Add dedicated jump hosts for privileged administration.
* Apply Active Directory administrative tiering to VLAN boundaries.
* Introduce network-access control for unmanaged devices.
* Build Splunk dashboards for blocked inter-VLAN traffic.
* Add Suricata signatures focused on lateral movement and reconnaissance.
* Add firewall-rule recertification and change-control workflows.
* Implement microsegmentation for high-value servers.
* Map segmentation controls to CIS Controls and NIST guidance.
* Validate privilege paths with BloodHound against network boundaries.

## Conclusion

Enterprise VLAN design creates the structural boundaries that make secure operations possible. By separating users, services, administrators, Tier Zero assets, monitoring systems, and untrusted devices, the network becomes easier to defend, easier to investigate, and more resilient against lateral movement.

This architecture establishes the baseline for the Enterprise Security Evolution lab and supports the security engineering work developed in later tasks: firewall policy, Suricata monitoring, Splunk detection, remediation validation, automation, and identity resilience.

---

# 💻 Tech Stack

<div align="center">

![pfSense](https://img.shields.io/badge/pfSense-212121?style=for-the-badge)
![VLAN](https://img.shields.io/badge/VLAN_Architecture-005A9C?style=for-the-badge)
![Network Segmentation](https://img.shields.io/badge/Network_Segmentation-005A9C?style=for-the-badge)
![Firewall Engineering](https://img.shields.io/badge/Firewall_Engineering-8B0000?style=for-the-badge)
![Suricata](https://img.shields.io/badge/Suricata-EF3B2D?style=for-the-badge)
![Splunk](https://img.shields.io/badge/Splunk-000000?style=for-the-badge\&logo=splunk\&logoColor=white)

![Windows Server](https://img.shields.io/badge/Windows_Server-0078D4?style=for-the-badge\&logo=windows\&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active_Directory-003366?style=for-the-badge\&logo=microsoft\&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge\&logo=kalilinux\&logoColor=white)
![Kerberos](https://img.shields.io/badge/Kerberos-005A9C?style=for-the-badge)
![LDAP](https://img.shields.io/badge/LDAP-006699?style=for-the-badge)
![DNS](https://img.shields.io/badge/DNS-4B0082?style=for-the-badge)
![Tier Zero](https://img.shields.io/badge/Tier_Zero-8B0000?style=for-the-badge)
![Detection Engineering](https://img.shields.io/badge/Detection_Engineering-0A9396?style=for-the-badge)

</div>

---

# 📊 GitHub Analytics

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=solomonhenry-afk&show_icons=true&theme=chartreuse-dark&hide_border=true"/>

<img height="170" src="https://github-readme-streak-stats.herokuapp.com/?user=solomonhenry-afk&theme=chartreuse-dark&hide_border=true"/>

</div>

<br>

<div align="center">

<img width="80%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=solomonhenry-afk&theme=github_dark"/>

</div>

---

# 📈 Repository Visitors

<div align="center">

![](https://komarev.com/ghpvc/?username=solomonhenry-afk\&style=for-the-badge\&color=brightgreen)

</div>

---

#  Author

## BASSEY SOLOMON HENRY

**Cybersecurity Engineer | SOC Analyst | Detection Engineer | Purple Team | Active Directory Security | SIEM | Enterprise Security**

Passionate about building enterprise-scale security laboratories that simulate real-world attack chains, validate defensive controls, strengthen detection engineering capabilities, and bridge offensive security with enterprise defense through hands-on Purple Team operations.

---

# 🤝 Connect With Me

<div align="center">

 **LinkedIn**

https://www.linkedin.com/in/bassey-solomon-henry/

🌐 **GitHub**

https://github.com/solomonhenry-afk/Bassey-Solomon-Henry

📧 **Email**

[solomon_henry111@outlook.com](mailto:solomon_henry111@outlook.com)

</div>

---

#  Personal Philosophy

> **"A secure network begins before the first firewall rule is written: it begins by deciding which systems should never have trusted each other in the first place."**

### — Solomon Henry

---

<div align="center">

## 🌐 Enterprise Security Evolution

*Building modern cybersecurity expertise through enterprise attack simulation, Active Directory security, Detection Engineering, Purple Team validation, Threat Hunting, Digital Forensics, and Security Automation.*

**Enterprise Security Evolution is a multi-domain cybersecurity engineering portfolio documenting the design, execution, validation, and detection of enterprise attack simulations across Active Directory, Detection Engineering, Purple Team Operations, Cloud Security, Threat Hunting, Digital Forensics, and Security Automation. Each domain builds on the previous one to reflect how modern enterprise security teams defend real-world environments.**

 **If you found this project valuable, consider starring the repository and following my cybersecurity journey.**

</div>
