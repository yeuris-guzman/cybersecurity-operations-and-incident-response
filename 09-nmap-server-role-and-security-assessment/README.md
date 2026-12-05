
# Nmap Server Role and Security Assessment

## Project Overview

A guided cybersecurity training exercise focused on using a simulated Nmap command-line environment to identify network hosts, enumerate open TCP ports, determine likely system roles, and identify services that violate a supplied security policy.

- **Project ID:** 09
- **Completion Date:** November 14, 2026
- **Classification:** Guided Cybersecurity Training
- **Security Domain:** Network Reconnaissance, Service Enumeration, and Security Assessment
- **Assessment Result:** Completed Successfully

## Scenario

The exercise required assessing five simulated network systems using Nmap scan results.

Each system exposed a combination of network services associated with its intended operational role.

The objective was to identify each system's IP address, determine its role using the displayed open ports and supplied reference table, and identify a non-compliant service according to the exercise's security policy.

## Objectives

- Execute Nmap commands within a simulated command-line environment.
- Interpret Nmap host and port scan results.
- Identify hostnames and associated IPv4 addresses.
- Enumerate open TCP ports and interpret their associated service labels.
- Determine likely system roles based on exposed network services.
- Identify services that violate the supplied security policy.
- Evaluate potential security risks associated with unnecessary or insecure services.

## Technologies and Security Concepts

| Technology or Concept | Application |
|---|---|
| Nmap | Simulated host discovery and TCP port enumeration |
| Transmission Control Protocol (TCP) | Interpretation of open network ports |
| IPv4 | Network host identification |
| Hostnames | Identification of systems within the simulated network |
| Secure Shell (SSH) | Secure remote administration |
| Domain Name System (DNS) | Domain name resolution |
| MySQL | Database service identification |
| Telnet | Recognition of unencrypted remote administration |
| HTTP and HTTPS | Web service identification |
| File Transfer Protocol (FTP) | Recognition of unencrypted file transfer |
| Microsoft RPC and SMB | Recognition of Windows-related network services |
| SMTP and IMAPS | Mail service identification |
| Security Compliance | Identification of services violating the supplied policy |
| Attack Surface Reduction | Evaluation of unnecessary network service exposure |

## Investigation Methodology

1. Reviewed the exercise instructions and supplied security reference table.
2. Identified the five hostnames requiring assessment.
3. Entered Nmap commands within the simulated command-line environment.
4. Reviewed the displayed host addresses and open TCP ports.
5. Correlated the displayed ports with their associated service labels.
6. Determined each system's expected operational role using the supplied reference table.
7. Compared the exposed services against the exercise's security policy.
8. Identified a non-compliant port for each system.
9. Submitted the system roles, IP addresses, and non-compliant ports.
10. Reviewed the final assessment validation.

## Nmap Commands

The exercise used basic hostname-based Nmap scanning within the simulated environment.

```bash
nmap server1.lab.local
nmap server2.lab.local
nmap server3.lab.local
nmap server4.lab.local
nmap server5.lab.local
```

A basic Nmap scan can provide information about host availability, open TCP ports, and associated service labels.

By default, a standard Nmap TCP port scan normally examines the 1,000 most common TCP ports rather than all 65,535 nonzero TCP port numbers.

The default TCP scan technique generally depends on execution privileges. Nmap typically uses a TCP SYN scan when raw packet privileges are available and a TCP connect scan when they are not.

Actual scanning behavior also depends on command options, target accessibility, network conditions, and Nmap configuration.

The commands in this exercise were entered into a simulated console rather than executed against independently deployed network infrastructure.

## Network Assessment Findings

| Hostname | IP Address | Listed Open TCP Ports | Identified Role | Non-Compliant Port |
|---|---|---|---|---:|
| `server1.lab.local` | `192.168.1.10` | 22, 53, 3306 | Database Server | 53 |
| `server2.lab.local` | `192.168.1.20` | 22, 23 | Switch | 23 |
| `server3.lab.local` | `192.168.1.30` | 22, 80, 443 | Web Server | 80 |
| `server4.lab.local` | `192.168.1.40` | 21, 135, 139, 445 | File Server | 21 |
| `server5.lab.local` | `192.168.1.50` | 25, 993 | Mail Server | 25 |

The listed open port combinations correspond to the supplied exercise reference table.

The non-compliant ports reflect the training scenario's security policy rather than universal restrictions on these services.

## Network Service Reference

| TCP Port | Common Service | Typical Function |
|---:|---|---|
| 21 | FTP | File transfer control connection |
| 22 | SSH | Secure remote administration |
| 23 | Telnet | Unencrypted remote terminal access |
| 25 | SMTP | Mail transfer between systems |
| 53 | DNS | Domain name resolution over TCP |
| 80 | HTTP | HTTP communication without TLS |
| 135 | Microsoft RPC Endpoint Mapper | RPC endpoint discovery |
| 139 | NetBIOS Session Service | Legacy session-based communication, including SMB over NetBIOS |
| 443 | HTTPS | HTTP communication protected by TLS |
| 445 | SMB | Direct-hosted file and resource sharing |
| 993 | IMAPS | IMAP protected by implicit TLS |
| 3306 | MySQL | Database client-server communication |

These associations represent common service assignments.

Port numbers and default service labels alone do not independently establish which application, protocol implementation, or software version is actually running.

## Individual System Assessments

### Server 1 — Database Server

- **Hostname:** `server1.lab.local`
- **IP Address:** `192.168.1.10`
- **Listed Open TCP Ports:** 22, 53, 3306
- **Identified Role:** Database Server
- **Non-Compliant Port:** 53 (DNS)

The presence of TCP port 3306 supports the database server classification within the supplied scenario.

TCP port 22 is consistent with remote administration through SSH.

TCP port 53 was identified as non-compliant according to the exercise's security policy.

DNS is not inherently insecure. However, an unnecessary DNS service on a dedicated database server may increase its attack surface.

The service should be evaluated against operational requirements before its exposure is restricted or the service is disabled.

### Server 2 — Network Switch

- **Hostname:** `server2.lab.local`
- **IP Address:** `192.168.1.20`
- **Listed Open TCP Ports:** 22, 23
- **Identified Role:** Switch
- **Non-Compliant Port:** 23 (Telnet)

The supplied reference table associates this combination of ports with a network switch.

TCP ports 22 and 23 are commonly associated with SSH and Telnet remote administration.

Conventional Telnet does not provide encryption for transmitted credentials or session data.

SSH provides a more secure alternative when appropriately configured.

The open port combination alone would not independently establish that a real network device is a switch. Device identification would require additional evidence.

### Server 3 — Web Server

- **Hostname:** `server3.lab.local`
- **IP Address:** `192.168.1.30`
- **Listed Open TCP Ports:** 22, 80, 443
- **Identified Role:** Web Server
- **Non-Compliant Port:** 80 (HTTP)

TCP ports 80 and 443 are commonly associated with HTTP and HTTPS web services.

TCP port 22 is consistent with remote administration through SSH.

TCP port 80 was identified as non-compliant according to the supplied security policy.

Conventional HTTP does not provide transport-layer encryption for application data.

In a production environment, port 80 may legitimately remain available for HTTPS redirection, certificate validation, or other approved operational requirements.

Its presence alone does not establish a security vulnerability.

### Server 4 — File Server

- **Hostname:** `server4.lab.local`
- **IP Address:** `192.168.1.40`
- **Listed Open TCP Ports:** 21, 135, 139, 445
- **Identified Role:** File Server
- **Non-Compliant Port:** 21 (FTP)

The combination of FTP, Microsoft RPC, NetBIOS Session Service, and SMB-related ports is consistent with the file server classification supplied by the exercise.

Conventional FTP does not encrypt authentication credentials or transferred files.

TCP port 21 was identified as non-compliant within the scenario.

Potential alternatives include:

- SFTP, which provides file transfer through SSH.
- FTPS, which protects FTP communication using TLS when appropriately configured.

These are distinct protocols with different operational and compatibility requirements.

The remaining Windows-related services should also be evaluated for necessity, access restrictions, and appropriate security configuration.

### Server 5 — Mail Server

- **Hostname:** `server5.lab.local`
- **IP Address:** `192.168.1.50`
- **Listed Open TCP Ports:** 25, 993
- **Identified Role:** Mail Server
- **Non-Compliant Port:** 25 (SMTP)

TCP port 25 is commonly associated with SMTP mail transfer, while TCP port 993 is associated with IMAP protected by implicit TLS.

The supplied exercise policy identifies TCP port 25 as non-compliant.

However, SMTP over port 25 is a standard requirement for many legitimate server-to-server email delivery operations.

SMTP may support transport encryption through STARTTLS. Whether encryption is negotiated, required, or appropriately validated depends on the mail server configuration and applicable delivery policies.

An open SMTP port does not independently establish that email is transmitted without encryption or that the server is improperly configured.

Any remediation must account for mail delivery requirements, encryption policies, relay restrictions, and operational dependencies.

## Assessment Results

The final assessment confirmed that all five submitted system assessments were correct.

| Assessment Component | Correct Findings |
|---|---:|
| System Role Identification | 5/5 |
| IP Address Identification | 5/5 |
| Non-Compliant Port Identification | 5/5 |
| Total Correct Assessment Fields | 15/15 |

- **Systems Successfully Assessed:** 5/5
- **Assessment Status:** Completed Successfully

The total of 15 correct assessment fields is derived from the three required fields for each of the five systems rather than a separately displayed numerical assessment score.

The final validation confirms the correctness of the submitted answers, not the successful implementation of system configuration changes.

## Assessment Summary

| Parameter | Result |
|---|---:|
| Systems Assessed | 5 |
| Listed Open TCP Port Entries | 14 |
| Unique TCP Port Numbers | 12 |
| Identified Non-Compliant Services | 5 |
| Correct Assessment Fields | 15 |

The listed open-port entries represent the port combinations documented in the supplied reference table, not an independently verified inventory of every available network service.

## Technical Considerations

- **Nmap Service Identification:** A basic Nmap scan commonly assigns service labels using known port associations. Service version detection can provide additional evidence about the application responding on a port.
- **Open Port Interpretation:** An open TCP port indicates that an application is accepting TCP connections under the observed scan conditions. It does not independently establish a vulnerability.
- **Scan Coverage:** A default TCP scan does not examine every possible TCP port and does not perform a UDP port scan.
- **Host Discovery:** Host discovery results depend on network accessibility, filtering, and the discovery techniques used. A host that does not respond to discovery probes is not necessarily offline.
- **System Role Identification:** Open port combinations provide indicators of a system's likely function but do not conclusively establish its operational role or device type.
- **Security Compliance:** A service may be non-compliant because it violates an organizational policy even when the underlying protocol is legitimate.
- **DNS Security:** DNS uses both TCP and UDP port 53. A TCP scan alone does not establish UDP service availability or whether unauthorized recursive queries are permitted.
- **Telnet Security:** Conventional Telnet does not encrypt credentials or session traffic. Appropriately configured SSH is generally preferred for secure remote administration.
- **HTTP Security:** Conventional HTTP does not provide transport encryption. HTTPS provides TLS protection when correctly configured.
- **FTP Security:** Conventional FTP does not encrypt credentials or transferred data. SFTP and FTPS provide distinct secure file transfer alternatives.
- **SMTP Security:** TCP port 25 remains important for server-to-server mail delivery. SMTP transport security cannot be determined solely from an open port.
- **IMAPS Security:** TCP port 993 commonly provides IMAP over implicit TLS. Its presence does not independently validate certificate trust or TLS configuration.
- **Attack Surface Reduction:** Unnecessary services should be restricted or disabled following dependency analysis and approved change management.
- **Vulnerability Validation:** Port enumeration should be supplemented with service identification, configuration review, and vulnerability assessment before declaring a system vulnerable.

## Potential Follow-Up Investigation

The following Nmap commands represent supplementary examples for an authorized live lab environment.

| Command | Investigative Purpose |
|---|---|
| `nmap -sV server1.lab.local` | Attempt service and version identification on discovered open ports |
| `nmap -p 22,53,3306 server1.lab.local` | Assess selected TCP ports |
| `nmap -p- server1.lab.local` | Scan TCP ports 1 through 65535 |
| `sudo nmap -sU -p 53 server1.lab.local` | Assess UDP port 53 |
| `sudo nmap -O server2.lab.local` | Attempt operating system identification using network stack fingerprinting |

The commands assume that Nmap is installed, the target hostnames resolve correctly, and the required privileges are available.

Service version detection and operating system fingerprinting provide investigative evidence but may produce incomplete or inconclusive results.

These supplementary commands were not executed during the recorded exercise.

Network scanning should be limited to systems for which appropriate authorization has been established.

## Potential Remediation Considerations

| System | Identified Service | Recommended Security Review |
|---|---|---|
| Database Server | DNS (TCP 53) | Determine whether the DNS service is required and restrict or disable unnecessary exposure |
| Network Switch | Telnet (TCP 23) | Disable Telnet where feasible and use appropriately configured SSH |
| Web Server | HTTP (TCP 80) | Enforce HTTPS for sensitive communication and retain HTTP only for approved requirements |
| File Server | FTP (TCP 21) | Evaluate migration to SFTP or FTPS and restrict unnecessary file transfer services |
| Mail Server | SMTP (TCP 25) | Review mail delivery requirements, STARTTLS configuration, relay restrictions, and applicable encryption policies |

Remediation decisions should consider business requirements, service dependencies, compatibility, and potential operational disruption.

Approved changes should be followed by service availability testing, security configuration validation, and authorized reassessment.

These recommended measures were not implemented during the training exercise.

## Skills Demonstrated

- Simulated Nmap command execution
- Network reconnaissance
- TCP port enumeration
- Hostname and IPv4 address identification
- Port-based network service identification
- System role assessment
- Security policy compliance analysis
- Insecure protocol recognition
- Network attack surface assessment
- Critical interpretation of network scan results

## Video Evidence

| Attribute | Details |
|---|---|
| Filename | `09-nmap-server-role-and-security-assessment.mp4` |
| Duration | 2 minutes, 44 seconds |
| Format | MP4 |

The recording documents the simulated Nmap scanning exercise, interpretation of network service information, identification of system roles and non-compliant ports, and successful final assessment.

## Scope and Limitations

This project was completed within a guided cybersecurity training environment using a simulated Nmap command-line interface.

The exercise demonstrates network scan interpretation, service enumeration, system role identification, and security policy compliance assessment.

The displayed scan results were generated by the training environment rather than collected from independently deployed network infrastructure.

System roles were determined using the supplied reference table and associated network service information.

The listed port combinations do not establish a comprehensive inventory of every available TCP or UDP service.

The exercise did not involve live vulnerability scanning, exploitation, service configuration changes, firewall modifications, or post-remediation validation.

The assessment confirms the correctness of the submitted findings within the training scenario rather than independently establishing the security posture of real network systems.

The supplementary technical considerations, Nmap commands, and remediation recommendations provide professional context rather than representing additional actions performed during the recorded exercise.
