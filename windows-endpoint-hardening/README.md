# Windows Endpoint Hardening

## Project Overview

A practical endpoint security hardening project performed on a personal Windows 10 Pro workstation.

While investigating Ethernet connectivity instability, I conducted a proactive security configuration review to identify unnecessary network exposure, unused services, legacy name-resolution protocols, and unnecessary firewall exceptions.

This project demonstrates the practical application of endpoint security, system hardening, firewall administration, and risk reduction concepts covered in CompTIA Security+ and CySA+.

This project is separate from the 14 guided cybersecurity training exercises in this repository.

## Objectives

- Review existing Windows security configurations.
- Identify unnecessary network listeners and services.
- Review Windows Defender Firewall rules.
- Reduce exposure to legacy name-resolution protocols.
- Restrict unnecessary inbound network traffic.
- Disable unused Windows services and sharing functionality.
- Preserve existing virtual network adapter configurations.
- Verify security configuration changes locally.
- Document the security rationale and operational limitations of each change.

## Environment and Tools

| Component | Description |
|---|---|
| Operating System | Windows 10 Pro |
| Environment | Personal workstation |
| PowerShell | System, service, network, and firewall inspection |
| Windows Defender Firewall | Firewall configuration and traffic restrictions |
| Windows Services | Service inspection and configuration |
| Windows Policy Settings | Security and update delivery configuration |
| Oracle VirtualBox | Existing virtualization environment |

## Hardening Methodology

1. Review TCP listeners and UDP endpoints.
2. Inspect existing firewall rules and running services.
3. Identify unnecessary network-facing functionality.
4. Back up the existing firewall configuration.
5. Apply targeted security configuration changes.
6. Verify firewall rules, service states, and listening ports locally.
7. Document security rationale, operational considerations, and verification limitations.

## Security Controls

| Control | Action |
|---|---|
| Remote Desktop Protocol (RDP) | Verified Remote Desktop was already disabled |
| Link-Local Multicast Name Resolution (LLMNR) | Disabled by policy and disabled matching firewall exceptions |
| NetBIOS over TCP/IP | Disabled on the physical Ethernet adapter |
| Server Message Block (SMB) | Blocked inbound TCP 445 on Ethernet |
| Simple Service Discovery Protocol (SSDP) | Stopped and disabled the discovery service |
| Universal Plug and Play (UPnP) | Stopped and disabled UPnP Device Host |
| Multicast DNS (mDNS) | Blocked inbound UDP 5353 |
| Web Services Discovery (WS-Discovery) | Blocked inbound UDP 3702 and related WSD service traffic on TCP 5357–5358 |
| Print Spooler | Stopped and disabled |
| AllJoyn Router | Stopped and disabled |
| Casting and Wireless Display | Disabled matching firewall exceptions |
| Wi-Fi Direct Discovery and DIAL | Disabled matching firewall exceptions |
| Nearby Sharing | Disabled matching firewall exceptions |
| Delivery Optimization | Disabled peer-to-peer update distribution using policy mode 0 |

## Security Rationale

The configuration changes were intended to reduce exposure to:

- Name-resolution poisoning
- NTLM credential capture
- SMB exploitation and lateral movement
- Unnecessary network discovery
- Unused remote access functionality
- Vulnerabilities affecting unnecessary Windows services
- Unnecessary device-sharing and casting permissions

The controls were selected according to the workstation's intended use rather than applied as a universal Windows security baseline.

## Verification and Operational Considerations

Post-hardening verification included reviewing local firewall rules, service states, and network listeners.

The firewall configuration was backed up before changes were applied.

The existing virtual network adapter settings were left unchanged. However, full homelab functionality was not independently retested.

Disabling the Print Spooler prevents normal printing, including Microsoft Print to PDF.

Normal Windows Update delivery was retained by design, but update functionality was not independently tested.

Disabling UPnP Device Host on the workstation did not modify UPnP settings on the network router.

Blocking inbound SMB on Ethernet did not explicitly block outbound SMB traffic.

Standard DNS resolution was not disabled as part of the name-resolution hardening measures.

A locally listening port does not necessarily indicate that the corresponding service is externally reachable.

## Project Documentation

[Windows Endpoint Hardening Documentation](./windows-endpoint-hardening.docx)

The supporting document provides:

- Project overview
- Applied security controls
- Relevant network protocols and port numbers
- Technical rationale for each control
- Operational considerations
- Verification scope and limitations

## Skills Demonstrated

- Windows endpoint security
- PowerShell-based system inspection
- Windows Defender Firewall administration
- Network listener analysis
- Windows service management
- Security configuration review
- Attack surface reduction
- Network protocol security
- Preventive security hardening
- Technical documentation
- Security risk identification and mitigation

## Scope and Limitations

This project represents practical preventive security hardening performed on a personal workstation.

The security hardening was not a confirmed resolution of the original Ethernet connectivity issue, nor was the connectivity issue established as evidence of a cyberattack.

Verification was limited to local configuration inspection. External port reachability, Windows Update functionality, and complete homelab functionality were not independently tested.

The supporting document summarizes the performed activities and does not include raw PowerShell output or screenshots.

This project does not represent enterprise-wide endpoint deployment, professional incident response, or formal security compliance certification.

## Project Status

| Component | Status |
|---|---|
| Initial security configuration review | Completed |
| Firewall configuration backup | Completed |
| Targeted endpoint hardening | Completed |
| Local configuration verification | Completed |
| Technical documentation | Completed |
| External reachability testing | Not independently verified |
| Full functional regression testing | Not independently verified |
