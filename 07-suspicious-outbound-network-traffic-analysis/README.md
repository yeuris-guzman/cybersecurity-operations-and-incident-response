
# Suspicious Outbound Network Traffic Analysis

## Project Overview

A guided cybersecurity training exercise focused on investigating a simulated security alert, interpreting packet capture information, identifying suspicious outbound network communication, and recognizing potential command-and-control and data exfiltration indicators.

- **Project ID:** 07
- **Completion Date:** November 14, 2026
- **Classification:** Guided Cybersecurity Training
- **Security Domain:** Network Traffic Analysis and Threat Detection
- **Assessment Result:** Completed Successfully

## Scenario

A simulated Security Information and Event Management (SIEM) system generated an alert indicating unusual outbound network traffic originating from a user workstation.

The reported communication involved an external destination address and an unexpected destination port, raising concerns about potential command-and-control (C2) activity or data exfiltration.

The exercise required interpreting supplied packet capture information and identifying the network communication associated with the security alert.

## Objectives

- Interpret simulated Wireshark-style packet capture information.
- Differentiate expected network communication from potentially suspicious activity.
- Analyze source and destination IP addresses.
- Interpret TCP source and destination ports.
- Examine TCP flags, sequence numbers, and acknowledgment numbers.
- Identify the packet associated with the suspicious outbound communication.
- Extract relevant network indicators for further investigation.

## Technologies and Security Concepts

| Technology or Concept | Application |
|---|---|
| SIEM | Interpretation of a simulated security alert |
| Wireshark | Interpretation of simulated packet analysis output |
| Dynamic Host Configuration Protocol (DHCP) | Recognition of network configuration traffic |
| Domain Name System (DNS) | Interpretation of domain name resolution activity |
| Transmission Control Protocol (TCP) | Connection establishment and data transfer analysis |
| Transport Layer Security (TLS) | Recognition of encrypted application traffic |
| TCP Flags | Interpretation of SYN, ACK, and PSH flags |
| TCP Sequence and Acknowledgment Numbers | Interpretation of TCP communication behavior |
| Protocol Data Unit (PDU) Reassembly | Interpretation of segmented application-layer communication |
| Command and Control (C2) | Recognition of potential malicious communication indicators |
| Data Exfiltration | Investigation of potentially unauthorized outbound data transfers |

## Investigation Methodology

1. Reviewed the simulated SIEM alert and affected workstation information.
2. Examined the nine entries in the supplied packet capture table.
3. Reviewed source addresses, destination addresses, protocols, reported packet lengths, and packet information.
4. Identified DHCP, DNS, TCP connection establishment, and TLS application traffic.
5. Isolated the outbound TCP communication matching the unexpected destination address and port.
6. Examined the TCP flags, sequence information, and subsequent acknowledgment associated with the suspicious communication.
7. Extracted the source IP address, destination IP address, and destination port.
8. Submitted the findings and reviewed the final assessment explanation.

## Network Environment

| Component | IP Address | Observed Role |
|---|---|---|
| Affected Workstation | `192.168.1.100` | Source of suspicious outbound communication |
| DHCP Server | `192.168.1.1` | Source of DHCP acknowledgment |
| DNS Resolver | `8.8.8.8` | DNS query and response communication |
| Web Service Endpoint | `142.250.1.1` | TCP port 443 and TLS communication |
| Suspicious Destination | `203.0.113.50` | Simulated destination associated with the security alert |

The addresses and associated roles are based on the supplied training scenario and do not represent independently verified network infrastructure.

## Packet Capture Analysis

The simulated packet capture table contains nine packet entries spanning 10.6 seconds.

| Packet | Relative Time (s) | Source | Destination | Protocol | Reported Length (Bytes) | Observed Activity |
|---:|---:|---|---|---|---:|---|
| 1 | 0.000000 | `192.168.1.1` | `192.168.1.100` | DHCP | 342 | DHCP ACK |
| 2 | 0.123456 | `192.168.1.100` | `8.8.8.8` | DNS | 75 | DNS A record query for `www.google.com` |
| 3 | 0.150123 | `8.8.8.8` | `192.168.1.100` | DNS | 162 | DNS response containing IPv4 address `142.250.1.1` |
| 4 | 0.200000 | `192.168.1.100` | `142.250.1.1` | TCP | 66 | SYN to destination port 443 |
| 5 | 0.205678 | `142.250.1.1` | `192.168.1.100` | TCP | 66 | SYN, ACK response |
| 6 | 0.205700 | `192.168.1.100` | `142.250.1.1` | TCP | 54 | ACK completing the displayed TCP handshake |
| 7 | 10.550123 | `192.168.1.100` | `203.0.113.50` | TCP | 1514 | Suspicious outbound PSH, ACK communication to port 4444 |
| 8 | 10.555678 | `203.0.113.50` | `192.168.1.100` | TCP | 54 | ACK associated with the suspicious communication |
| 9 | 10.600000 | `192.168.1.100` | `142.250.1.1` | TLSv1.2 | 150 | TLS application data |

The reported lengths, timestamps, addresses, and protocol classifications are retained as displayed in the supplied simulated packet table.

Reported packet lengths should not be interpreted as application payload sizes.

## Suspicious Packet Identification

Packet 7 was identified as the primary packet associated with the simulated security alert.

| Parameter | Observed Value |
|---|---|
| Packet Number | 7 |
| Relative Timestamp | 10.550123 seconds |
| Source IP Address | `192.168.1.100` |
| Destination IP Address | `203.0.113.50` |
| Transport Protocol | TCP |
| Source Port | 49153 |
| Destination Port | 4444 |
| TCP Flags | PSH, ACK |
| Displayed Sequence Number | 1 |
| Displayed Acknowledgment Number | 1 |
| Displayed Window Value | 64240 |
| Reported Packet Length | 1514 bytes |
| Packet Annotation | TCP segment of a reassembled PDU |

The packet was identified as suspicious because its destination address and destination port matched the unusual outbound communication described in the simulated SIEM alert.

The communication differs from the displayed DNS and web-related activity and warrants further investigation within the training scenario.

## TCP Communication Analysis

### Expected Connection Establishment

Packets 4 through 6 display a TCP three-way handshake between the workstation and the web service endpoint.

| Packet | Direction | Source Port | Destination Port | TCP Flags |
|---:|---|---:|---:|---|
| 4 | Workstation to web endpoint | 49152 | 443 | SYN |
| 5 | Web endpoint to workstation | 443 | 49152 | SYN, ACK |
| 6 | Workstation to web endpoint | 49152 | 443 | ACK |

The displayed sequence is consistent with normal TCP connection establishment.

Packet 9 subsequently displays TLS 1.2 application data involving the same pair of IP addresses.

However, the supplied table does not include the complete TLS handshake or sufficient session information to independently establish that packet 9 belongs to the same TCP connection or validate the TLS session.

### Suspicious Communication

Packets 7 and 8 display communication between the affected workstation and the suspicious destination.

| Packet | Direction | Source Port | Destination Port | TCP Flags | Displayed Seq | Displayed Ack |
|---:|---|---:|---:|---|---:|---:|
| 7 | Workstation to suspicious destination | 49153 | 4444 | PSH, ACK | 1 | 1 |
| 8 | Suspicious destination to workstation | 4444 | 49153 | ACK | 1 | 1501 |

Packet 8 follows packet 7 by approximately 5.555 milliseconds.

The reversed network endpoints and acknowledgment information are consistent with a TCP acknowledgment within the displayed communication flow.

However, the supplied packet table does not include the initial TCP handshake, complete stream history, or sufficient information to determine exactly which transmitted bytes were acknowledged.

## Evidence Discrepancy and Analysis Limitations

### TCP Acknowledgment and Reported Packet Length

Packet 7 displays a sequence number of 1, while packet 8 displays an acknowledgment number of 1501.

If interpreted as acknowledgment of packet 7 alone, using a consistent sequence numbering basis, this would suggest acknowledgment of 1500 bytes of TCP sequence space.

However, packet 7 has a reported total length of 1514 bytes.

Under conventional Ethernet II framing without an included frame check sequence, and assuming minimum IPv4 and TCP header lengths, the maximum TCP payload would be calculated as follows:

| Component | Length |
|---|---:|
| Reported Ethernet Frame | 1514 bytes |
| Ethernet II Header | 14 bytes |
| Minimum IPv4 Header | 20 bytes |
| Minimum TCP Header | 20 bytes |
| Maximum TCP Payload Under These Assumptions | 1460 bytes |

The displayed acknowledgment number therefore cannot be directly reconciled with acknowledgment of packet 7 alone under these assumptions.

TCP acknowledgments are cumulative and may acknowledge data beyond an individual displayed segment.

Because the complete TCP stream, capture format, actual header lengths, and sequence numbering context are unavailable, the discrepancy cannot be conclusively resolved.

The original values are retained for documentation accuracy. No definitive TCP payload size or transferred data volume is claimed.

### TCP Window Interpretation

Packet 7 displays a window value of 64240.

The supplied packet table does not establish whether TCP window scaling was negotiated or whether the displayed value represents a raw or calculated window value.

Consequently, the effective receive window cannot be independently established.

## Assessment Results

The final submitted findings matched the expected suspicious packet details.

| Assessment Component | Final Submitted Answer |
|---|---|
| Source IP Address | `192.168.1.100` |
| Destination IP Address | `203.0.113.50` |
| Destination Port | 4444 |

- **Identified Suspicious Packet:** Packet 7
- **Assessment Status:** Completed Successfully

The exercise demonstrated successful identification of suspicious outbound communication and extraction of the relevant network indicators.

## Technical Considerations

- **Port-Based Detection:** TCP port 4444 may be associated with remote access, security testing, or malicious communication. The port number alone does not establish the purpose or legitimacy of the connection.
- **Dynamic Source Ports:** Source port 49153 falls within the IANA dynamic and private port range of 49152–65535. Its presence is consistent with ordinary client-side port usage, although the allocation method is not established.
- **TCP PSH Flag:** The PSH flag indicates that the sender requests prompt delivery of data to the receiving application rather than unnecessary buffering. It is not inherently suspicious.
- **TCP ACK Flag:** The ACK flag indicates that the acknowledgment field is valid. TCP acknowledgment confirms receipt within TCP sequence space rather than successful application-level processing.
- **TCP Acknowledgment Behavior:** TCP acknowledgments are cumulative and generally indicate the next expected sequence number. An acknowledgment should not automatically be attributed to a single preceding packet.
- **PDU Reassembly:** A TCP segment associated with a reassembled PDU indicates that higher-layer data is being reconstructed across TCP segments. This is normal protocol behavior and does not independently establish IP fragmentation, malicious activity, or data exfiltration.
- **Packet Length:** A reported length of 1514 bytes is consistent with a conventional Ethernet II frame carrying a 1500-byte IP packet when the frame check sequence is excluded. Packet length alone does not establish payload size or total transferred data volume.
- **IP Address Interpretation:** The destination address `203.0.113.50` belongs to the TEST-NET-3 documentation range reserved by RFC 5737. It represents a simulated destination rather than a verified malicious internet endpoint.
- **DNS Interpretation:** The displayed DNS response associates a queried domain with an IPv4 address within the supplied scenario. It does not independently establish destination ownership, authorization, or trustworthiness.
- **Encrypted Traffic:** TLS application data is consistent with encrypted application communication. Encryption alone does not establish whether the underlying activity is legitimate or malicious.
- **Command-and-Control Detection:** Confirming C2 activity requires additional evidence, such as endpoint process information, communication patterns, threat intelligence, and packet payload analysis where available.
- **Data Exfiltration:** Confirming unauthorized data transfer requires additional evidence regarding transferred content, data volume, destination authorization, and organizational context.

## Potential Follow-Up Investigation

The following Wireshark display filters could support additional investigation if an actual packet capture were available.

| Display Filter | Investigative Purpose |
|---|---|
| `ip.src == 192.168.1.100` | Identify IPv4 traffic originating from the affected workstation |
| `ip.dst == 203.0.113.50` | Identify IPv4 traffic directed toward the suspicious destination |
| `ip.addr == 203.0.113.50` | Review bidirectional IPv4 communication involving the suspicious destination |
| `tcp.port == 4444` | Identify TCP communication involving source or destination port 4444 |
| `ip.src == 192.168.1.100 && ip.dst == 203.0.113.50 && tcp.dstport == 4444` | Isolate matching outbound TCP communication |
| `tcp.flags.push == 1 && tcp.flags.ack == 1` | Identify TCP segments with both PSH and ACK flags set |
| `tcp.len > 0` | Identify TCP segments containing payload data |
| `dns` | Review traffic recognized by Wireshark as DNS |
| `tls` | Review traffic recognized by Wireshark as TLS |

Additional investigative steps could include:

- Identifying and reviewing the complete TCP stream associated with the suspicious communication.
- Examining TCP payload lengths, sequence numbers, and acknowledgment progression.
- Correlating network connections with endpoint processes.
- Reviewing firewall, proxy, DNS, and endpoint security logs.
- Evaluating destination reputation and expected network activity.
- Examining communication frequency, duration, and transferred data volume.
- Determining whether incident containment is warranted.

These filters and investigative steps are supplementary recommendations and were not executed during the training exercise.

## Skills Demonstrated

- Network packet information interpretation
- Source and destination IP address analysis
- TCP source and destination port interpretation
- TCP flag interpretation
- TCP three-way handshake recognition
- DNS and TLS traffic recognition
- Suspicious outbound communication identification
- Security alert investigation
- Recognition of potential C2 and data exfiltration indicators
- Critical evaluation of simulated network evidence

## Video Evidence

| Attribute | Details |
|---|---|
| Filename | `07-suspicious-outbound-network-traffic-analysis.mp4` |
| Duration | Approximately 1 minute, 3 seconds |
| Format | MP4 |

The recording documents the review of simulated packet capture information, identification of the suspicious outbound packet, submission of the relevant network indicators, and final assessment explanation.

## Scope and Limitations

This project was completed within a guided cybersecurity training environment using a simulated packet capture table designed to resemble Wireshark output.

The exercise demonstrates packet information interpretation, suspicious network communication identification, and initial security alert investigation.

The simulated packet information was supplied by the training environment rather than collected through live network monitoring or Wireshark packet capture.

No raw PCAP file was available for independent packet decoding, TCP stream reconstruction, payload inspection, or protocol validation.

The exercise did not involve live malware analysis, network containment, or confirmation of actual command-and-control communication or data exfiltration.

The assessment result reflects the correctness of the final submitted findings within the training scenario rather than independent confirmation of a real-world security incident.
