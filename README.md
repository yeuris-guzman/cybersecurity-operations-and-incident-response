# Cybersecurity Operations & Incident Response

## Project Overview

A hands-on cybersecurity portfolio focused on security operations, incident investigation, vulnerability management, threat analysis, network traffic analysis, endpoint security, and security remediation planning.

The portfolio consists of two complementary components:

- 14 completed guided cybersecurity training exercises with individual technical documentation and video evidence.
- A practical Windows endpoint hardening project performed on a personal Windows 10 Pro workstation.

The guided exercises were completed during preparation for the CompTIA Cybersecurity Analyst (CySA+) CS0-003 certification.

The Windows endpoint hardening project demonstrates the practical application of security configuration review, firewall administration, service management, and preventive security controls outside the guided training environment.

The portfolio demonstrates applied security analysis, structured investigation, evidence-based reasoning, system hardening, and technical documentation skills relevant to Network Operations Center (NOC), Security Operations Center (SOC), technical support, and IT infrastructure roles.

## Core Competencies

### Security Operations and Incident Response

- Security incident identification and analysis
- Security log interpretation and correlation
- Incident timeline analysis
- Indicators of compromise (IOC) identification
- Incident scope assessment
- Phishing investigation
- Malware-related evidence interpretation
- Security control evaluation
- Incident response planning

### Vulnerability Management

- Vulnerability scan report interpretation
- CVSS severity interpretation
- CVE reference validation
- Risk-based vulnerability prioritization
- Remediation policy interpretation
- Patch management planning
- Software lifecycle risk assessment
- Compensating control evaluation
- Remediation verification planning

### Network Security and Traffic Analysis

- Network traffic and packet interpretation
- Suspicious network connection identification
- TCP/IP communication analysis
- Network service and port identification
- Firewall log interpretation
- SSH authentication log analysis
- Potential command-and-control communication identification
- Potential data exfiltration assessment

### System and Application Security

- Server security configuration assessment
- Windows process analysis
- Authentication security analysis
- System hardening assessment
- Least privilege evaluation
- Web server security assessment
- HTTP and HTTPS security analysis
- HTTP cookie security assessment
- TLS certificate trust and lifecycle analysis

### Windows Endpoint Security and Hardening

- PowerShell-based system and network inspection
- Windows Defender Firewall administration
- Firewall configuration backup
- TCP listener and UDP endpoint analysis
- Windows service inspection and management
- Legacy name-resolution protocol hardening
- Inbound network traffic restrictions
- Unnecessary service and discovery functionality reduction
- Windows security policy configuration
- Local security configuration verification
- Security risk identification and mitigation

## Technologies and Tools

| Technology or Tool | Application |
|---|---|
| Wireshark | Interpretation of network traffic and packet information |
| Nmap | Simulated network service and server role assessment |
| Netstat | Network connection and listening port analysis |
| Windows Command-Line Utilities | Process and system activity interpretation |
| Linux and SSH | Authentication and system security analysis |
| Firewall Logs | Network communication and security event interpretation |
| SIEM Log Data | Security event correlation and incident scope analysis |
| File Integrity Monitoring (FIM) | Interpretation of potentially unauthorized file changes |
| Vulnerability Scan Reports | Vulnerability identification and prioritization |
| Threat Intelligence | Interpretation of suspicious network and malware indicators |
| CVSS | Vulnerability severity interpretation |
| CVE and NVD | Vulnerability reference identification and supplementary validation |
| HTTP and HTTPS | Web application communication security assessment |
| TLS and X.509 Certificates | Certificate trust and expiration assessment |
| Windows 10 Pro | Practical endpoint security configuration and hardening |
| PowerShell | System, network, firewall, and service inspection |
| Windows Defender Firewall | Firewall configuration backup and traffic restrictions |
| Windows Services | Service inspection and configuration |
| Windows Policy Settings | Security and update delivery configuration |

The guided exercises include tool-related activities and interpretation of simulated tool output supplied by the training environment.

The inclusion of a technology or tool does not necessarily indicate independent deployment, configuration, or administration of that technology.

The Windows endpoint hardening project involved direct inspection and configuration of a personal Windows workstation.

## Guided Cybersecurity Exercise Directory

| ID | Exercise | Primary Focus |
|---|---|---|
| 01 | [Server Configuration Security Assessment](./01-server-configuration-security-assessment/) | System hardening and security configuration |
| 02 | [Suspicious Login and Log Correlation](./02-suspicious-login-and-log-correlation/) | Authentication analysis and security event correlation |
| 03 | [Windows Process and Network Connection Analysis](./03-windows-process-and-network-connection-analysis/) | Process identification and network activity analysis |
| 04 | [SSH Authentication Log Analysis](./04-ssh-authentication-log-analysis/) | Authentication events and suspicious SSH activity |
| 05 | [Netstat Suspicious Connection Analysis](./05-netstat-suspicious-connection-analysis/) | Network connection and process analysis |
| 06 | [Risk-Based Vulnerability Prioritization](./06-risk-based-vulnerability-prioritization/) | Vulnerability severity and remediation prioritization |
| 07 | [Suspicious Outbound Network Traffic Analysis](./07-suspicious-outbound-network-traffic-analysis/) | Packet interpretation and potential malicious communication |
| 08 | [IT Help Desk Security Incident Analysis](./08-it-help-desk-security-incident-analysis/) | System resource analysis and incident investigation |
| 09 | [Nmap Server Role and Security Assessment](./09-nmap-server-role-and-security-assessment/) | Service identification and security policy compliance |
| 10 | [Phishing Incident and Malware Investigation](./10-phishing-incident-and-malware-investigation/) | Phishing analysis and malware-related incident scope |
| 11 | [Phishing Log Correlation and Incident Scope Analysis](./11-phishing-log-correlation-and-incident-scope-analysis/) | Security log correlation and affected system identification |
| 12 | [Security Incident Evidence and Control Analysis](./12-security-incident-evidence-and-control-analysis/) | Evidence interpretation and defensive security controls |
| 13 | [Vulnerability Remediation Planning](./13-vulnerability-remediation-planning/) | Remediation policies, software lifecycle risk, and CVE validation |
| 14 | [Web Server Vulnerability and Remediation Assessment](./14-web-server-vulnerability-and-remediation-assessment/) | Session security, HTTP cookies, and TLS certificates |

Each guided exercise directory contains its individual README and corresponding video recording.

## Practical Security Projects

### [Windows Endpoint Hardening](./windows-endpoint-hardening/)

A practical preventive security hardening project performed on a personal Windows 10 Pro workstation.

While investigating Ethernet connectivity instability, I conducted a proactive security configuration review to identify unnecessary network exposure, unused services, legacy name-resolution protocols, and unnecessary firewall exceptions.

The project includes:

- PowerShell-based inspection of network listeners, firewall rules, and running services.
- Firewall configuration backup before applying changes.
- Verification that Remote Desktop was already disabled.
- Link-Local Multicast Name Resolution (LLMNR) hardening.
- NetBIOS over TCP/IP restrictions on the physical Ethernet adapter.
- Inbound Server Message Block (SMB) traffic restrictions.
- Multicast DNS (mDNS) and Web Services Discovery (WS-Discovery) traffic restrictions.
- Disabling unnecessary Windows discovery and printing services.
- Restricting unused device-sharing and casting firewall exceptions.
- Disabling peer-to-peer Windows Update distribution through Delivery Optimization policy.
- Post-hardening local configuration verification.

The configuration changes were intended to reduce unnecessary network exposure and attack surface while accounting for the workstation's intended use.

The project documentation explains the security rationale, relevant protocols and port numbers, operational considerations, and verification limitations.

The security hardening was preventive and was not established as a resolution of the original Ethernet connectivity issue or a response to a confirmed cyberattack.

**Project resources:**

- [Project README](./windows-endpoint-hardening/README.md)
- [Windows Endpoint Hardening Documentation](./windows-endpoint-hardening/windows-endpoint-hardening.docx)

This project is separate from the 14 guided cybersecurity training exercises.

## Investigation and Analysis Methodology

The guided exercises collectively demonstrate a structured approach to security investigation and vulnerability assessment:

1. Review the scenario and establish the investigation objectives.
2. Identify relevant security evidence and information sources.
3. Examine logs, network records, vulnerability findings, or system information.
4. Identify suspicious activity, security weaknesses, and relevant indicators.
5. Correlate available evidence across applicable information sources.
6. Evaluate potential security impact and incident scope.
7. Identify appropriate defensive controls or remediation actions.
8. Compare findings and assessment selections against the supplied evidence.
9. Document technical findings, conclusions, and evidence limitations.
10. Identify supplementary recommendations for comparable production environments.

The specific methodology varies according to the objectives and available evidence of each exercise.

### Endpoint Hardening Methodology

The practical Windows endpoint hardening project followed a separate configuration review and mitigation process:

1. Review TCP listeners and UDP endpoints.
2. Inspect existing firewall rules and running services.
3. Identify unnecessary network-facing functionality.
4. Back up the existing firewall configuration.
5. Apply targeted security configuration changes.
6. Verify firewall rules, service states, and listening ports locally.
7. Document security rationale, operational considerations, and verification limitations.

## Documentation Standards

Each guided exercise includes applicable sections covering:

- Exercise overview and scenario
- Investigation objectives
- Technologies and security concepts
- Investigation methodology
- Evidence analysis
- Identified findings
- Assessment results
- Technical considerations
- Supplementary recommendations
- Skills demonstrated
- Video evidence information
- Scope and limitations

The documentation distinguishes between directly observed evidence, accepted training assessment answers, technical interpretations, and supplementary professional recommendations.

Where technical discrepancies or oversimplifications were identified in the training material, additional explanations are provided to distinguish the expected assessment answers from appropriate real-world security practices.

The practical endpoint hardening project includes separate documentation describing the performed configuration changes, security rationale, operational considerations, and local verification scope.

## Supplementary Technical Analysis

The guided cybersecurity exercises extend beyond recording the accepted training assessment answers by examining the technical accuracy, limitations, and practical applicability of the supplied material.

Examples include:

- Distinguishing suspicious network communication from confirmed command-and-control activity.
- Distinguishing malware-related indicators from independently verified malware behavior.
- Evaluating the limitations of email filtering, least privilege, IP blocklisting, and disk-level encryption.
- Identifying inconsistencies between vulnerability remediation policies and accepted assessment answers.
- Validating supplied CVE references against the National Vulnerability Database (NVD).
- Distinguishing certificate expiration and trust failures from the absence of transport encryption.
- Evaluating HTTP cookie security attributes within their application context.
- Distinguishing remediation recommendations from successfully implemented and verified remediation.

These supplementary analyses are identified within the individual exercise documentation and are not presented as additional activities performed during the recorded exercises.

## Evidence and Validation

### Guided Cybersecurity Exercises

The guided training component is supported by individual exercise documentation and recorded guided training exercises.

The recordings document the interpretation of supplied security evidence, selection of assessment answers, and completion of the corresponding exercises.

Assessment results are documented individually within their respective exercise directories.

The supplementary documentation review addresses technical terminology, evidence interpretation, security control limitations, and vulnerability reference accuracy where applicable.

Diagnostic command examples and proposed remediation procedures are explicitly distinguished from activities performed during the recorded exercises.

Video evidence for all 14 completed guided cybersecurity training exercises is available within the corresponding exercise directories.

### Practical Windows Endpoint Hardening

The Windows endpoint hardening project is supported by a dedicated README and technical Word document.

The supporting documentation summarizes the performed security configuration review, applied hardening controls, technical rationale, and local configuration verification.

Verification included reviewing local firewall rules, service states, and network listeners.

External port reachability, Windows Update functionality, and complete homelab functionality were not independently tested.

The supporting documentation does not include raw PowerShell output or screenshots.

## Training and Certifications

The guided cybersecurity exercises were completed as part of cybersecurity training and preparation for the CompTIA Cybersecurity Analyst (CySA+) CS0-003 certification.

The practical Windows endpoint hardening project applies security concepts covered in CompTIA Security+ and CySA+.

### CompTIA Certifications Earned

- CompTIA A+
- CompTIA Network+
- CompTIA Security+
- CompTIA Cybersecurity Analyst (CySA+)

**CySA+ certification earned:** November 30, 2026.

## Professional Relevance

This portfolio demonstrates technical and analytical skills relevant to:

- Network Operations Center (NOC) Technician or Analyst
- Technical Support Engineer
- IT Infrastructure Support
- Security Operations Center (SOC) Analyst
- Cybersecurity Analyst
- Vulnerability Management Support
- Endpoint Security Support

The portfolio emphasizes structured investigation, evidence-based reasoning, security risk awareness, preventive system hardening, technical documentation, and appropriate remediation planning.

## Related Portfolio Projects

This cybersecurity portfolio complements two additional hands-on IT infrastructure projects.

### Network Infrastructure & Troubleshooting

A networking homelab focused on Linux networking, Cisco routing and switching, Wireshark packet analysis, network diagnostics, and structured troubleshooting tickets.

Repository: `network-infrastructure-and-troubleshooting`

### Linux System Administration

An Ubuntu Server homelab focused on Linux administration, remote access, system services, user and group management, file permissions, and structured troubleshooting.

Repository: `linux-system-administration`

## Project Status

| Component | Status |
|---|---|
| Guided cybersecurity training exercises | 14 completed |
| Individual exercise documentation | 14 completed |
| Supplementary technical analysis | Included where applicable |
| Video evidence | 14 recordings published |
| Practical Windows endpoint hardening project | Completed |
| Endpoint hardening documentation | Published |
| Endpoint hardening local configuration verification | Completed |
| Endpoint hardening external reachability testing | Not independently verified |
| Endpoint hardening full functional regression testing | Not independently verified |
| Repository organization | Current portfolio content organized |

The portfolio is an ongoing professional development project and will continue to expand as additional practical security exercises and technical projects are completed.

## Scope and Limitations

### Guided Cybersecurity Exercises

The guided exercises were completed within cybersecurity training environments using simulated security scenarios, supplied evidence, and assessment-based exercises.

The guided exercises do not represent professional incident response engagements, independently deployed enterprise security infrastructure, or production vulnerability remediation.

Some exercises involve interpreting supplied tool output rather than directly operating the corresponding security tools.

Supplementary technical recommendations, remediation plans, and diagnostic command examples provide professional context and are not presented as independently executed activities.

Successful training assessment results demonstrate completion of the supplied exercises rather than independent validation of production security control effectiveness.

### Practical Windows Endpoint Hardening

The endpoint hardening project represents preventive security configuration changes performed on a personal workstation.

The project does not represent enterprise-wide endpoint deployment, professional incident response, or formal security compliance certification.

The security hardening was not a confirmed resolution of the original Ethernet connectivity issue, nor was the connectivity issue established as evidence of a cyberattack.

Verification was limited to local configuration inspection. External port reachability, Windows Update functionality, and complete homelab functionality were not independently tested.

The applied controls were selected according to the workstation's intended use rather than applied as a universal Windows security baseline.
