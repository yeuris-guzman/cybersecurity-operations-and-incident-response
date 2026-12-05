
# Suspicious Login and Log Correlation

## Project Overview

A guided cybersecurity training exercise focused on investigating suspicious account activity, correlating security evidence, identifying potentially unauthorized file modification, and recommending appropriate incident containment measures.

- **Project ID:** 02
- **Completion Date:** November 14, 2026
- **Classification:** Guided Cybersecurity Training
- **Security Domain:** Security Monitoring and Incident Analysis
- **Assessment Result:** Completed Successfully

## Objectives

- Analyze Secure File Transfer Protocol (SFTP) authentication and file activity logs.
- Interpret network connection information.
- Correlate suspicious authentication events with file modification activity.
- Identify the source IP address associated with the suspected security incident.
- Identify an indicator of compromise (IoC).
- Recommend appropriate incident containment measures.

## Technologies and Security Concepts

| Technology or Concept | Application |
|---|---|
| SFTP | Authentication and file activity analysis |
| SSH | Encrypted communication and service identification |
| Netstat | Network connection and process ID interpretation |
| HTTP Access Logs | Supplementary web activity evidence |
| Security Log Correlation | Identification of related security events |
| File Integrity | Investigation of suspicious file modification |
| Indicators of Compromise (IoCs) | Identification of potential security incident evidence |
| Incident Containment | Selection of measures to restrict unauthorized access |

## Investigation Methodology

1. Reviewed the supplied SFTP authentication and file activity logs.
2. Examined successful and failed authentication events.
3. Identified the account and source IP address associated with suspicious activity.
4. Correlated authentication events with subsequent directory access and file modification.
5. Examined supplied `netstat -ano` output for matching network indicators.
6. Identified the suspicious modification of a web server file as the scenario's indicator of compromise.
7. Selected appropriate account and network access containment measures.
8. Submitted the findings and recommendations for assessment validation.

## Investigation Findings

| Parameter | Identified Finding |
|---|---|
| Suspicious Source IP | `41.21.18.102` |
| Associated Account | `sjames` |
| Relevant Protocol | SFTP |
| Accessed Directory | `/var/www` |
| Modified File | `index.html` |
| Indicator of Compromise | Suspicious modification of `index.html` |
| Suspected Incident | Unauthorized account activity and web content modification |

The supplied SFTP logs associate the suspicious source IP address with a successful authentication event followed by directory access and file modification.

## Incident Timeline

The following events were identified in the supplied SFTP logs.

| Date | Time | Recorded Event |
|---|---|---|
| April 1, 2022 | 23:01:50 | Successful login from `41.21.18.102` using the `sjames` account |
| April 1, 2022 | 23:01:54 | Access to the `/var/www` directory |
| April 1, 2022 | 23:02:25 | `index.html` written |
| April 1, 2022 | 23:03:18 | Logout from `41.21.18.102` using the `sjames` account |

The recorded sequence supports the scenario's identification of suspicious account activity associated with web content modification.

The timestamps are reproduced as supplied by the training environment. No time zone was established.

## Network Connection Analysis

The supplied `netstat -ano` output contains the following relevant connection entry.

| Parameter | Observed Value |
|---|---|
| Protocol | TCP |
| Local Endpoint | `127.0.0.1:38666` |
| Remote Endpoint | `41.21.18.102:22` |
| Connection State | ESTABLISHED |
| Process ID (PID) | 4940 |

The remote IP address matches the suspicious source IP address identified in the SFTP logs.

TCP port 22 is commonly associated with SSH, which provides the underlying transport for SFTP.

The matching IP address provides supplementary evidence within the training scenario. However, the connection entry does not independently establish malicious activity, identify the associated executable, or prove that it corresponds to the specific file modification event.

### Evidence Anomaly

The supplied network connection entry displays the IPv4 loopback address `127.0.0.1` as the local endpoint of a connection to an external IP address.

This is inconsistent with ordinary externally routed TCP communication. The original values are retained for documentation accuracy, but the entry should be treated as simulated training data rather than independently validated network telemetry.

## Recommended Corrective Actions

| Selected Action | Security Objective |
|---|---|
| Change the password associated with the `sjames` account | Reduce the risk of continued unauthorized password-based access |
| Block external SFTP access | Restrict external access to the affected file transfer service |

Both corrective actions were marked correct by the training assessment.

## Assessment Results

The training assessment confirmed the correct identification of:

- The suspicious source IP address.
- The modified `index.html` file as the scenario's indicator of compromise.
- The account password change recommendation.
- The external SFTP access restriction recommendation.

**Assessment Status:** Completed Successfully

The results demonstrate successful interpretation of supplied security evidence and selection of containment measures according to the training scenario.

## Technical Considerations

- **Authentication Analysis:** A successful login does not independently establish unauthorized access. Authentication events should be correlated with expected account behavior, source information, authorized activity, and subsequent events.
- **File Integrity:** File modification is not inherently malicious. Unexpected changes should be investigated using authorized change records, file hashes, known-good backups, and additional security evidence.
- **Network Connection Analysis:** An established TCP connection or the use of port 22 does not independently establish compromise. Process ownership, connection direction, and associated activity require further investigation.
- **SFTP Security:** SFTP provides encrypted file transfer over SSH. Restricting external access addresses service exposure and access control rather than a lack of protocol encryption.
- **Account Containment:** Password changes do not necessarily terminate existing sessions or invalidate SSH keys. Additional measures may include session termination, credential revocation, SSH key review, and authentication policy improvements.
- **Access Restrictions:** External SFTP restrictions should account for legitimate business requirements and approved administrative access methods.
- **Evidence Preservation:** Relevant logs and file evidence should be preserved where feasible while balancing the need for timely incident containment.
- **IP Address Attribution:** The identified public IP address is supplied scenario evidence and has not been independently verified as a malicious endpoint.

## Skills Demonstrated

- Security log analysis
- Authentication event investigation
- Network connection interpretation
- Security event correlation
- Indicator of compromise identification
- Incident timeline reconstruction
- Suspicious account activity analysis
- Incident containment planning
- Security evidence interpretation

## Video Evidence

| Attribute | Details |
|---|---|
| Filename | `02-suspicious-login-and-log-correlation.mp4` |
| Duration | Approximately 44 seconds |
| Format | MP4 |

The recording documents the review of supplied security evidence, identification of suspicious activity, selection of corrective actions, and successful final assessment.

## Scope and Limitations

This project was completed within a guided cybersecurity training environment using supplied authentication logs, network connection information, and web activity evidence.

The exercise demonstrates security evidence interpretation, incident investigation, and containment planning.

The network connection output was supplied by the training environment rather than generated through live command execution. Password changes and network access restrictions were recommended rather than implemented on live infrastructure.

The assessment result reflects the correctness of the submitted findings and recommendations, not independent confirmation of a real-world security incident or the effectiveness of deployed containment measures.
