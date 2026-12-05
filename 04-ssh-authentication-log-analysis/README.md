
# SSH Authentication Log Analysis

## Project Overview

A guided cybersecurity training exercise focused on interpreting SSH authentication logs, identifying patterns consistent with brute-force authentication attempts, and correlating repeated failed login attempts with a subsequent successful authentication event.

- **Project ID:** 04
- **Completion Date:** October 29, 2026
- **Classification:** Guided Cybersecurity Training
- **Security Domain:** Security Monitoring and Authentication Analysis
- **Assessment Result:** 100% (2/2)

## Objectives

- Interpret SSH authentication log entries.
- Differentiate successful and failed authentication events.
- Identify patterns consistent with brute-force authentication attempts.
- Correlate authentication events using source IP addresses, usernames, and timestamps.
- Identify the source IP address and timestamp associated with a suspicious successful authentication event.

## Technologies and Security Concepts

| Technology or Concept | Application |
|---|---|
| Secure Shell (SSH) | Remote authentication activity analysis |
| SSH Daemon (sshd) | Interpretation of server authentication events |
| Authentication Logs | Identification of successful and failed authentication attempts |
| Brute-Force Attacks | Recognition of repeated password-guessing patterns |
| Password-Based Authentication | Investigation of potentially compromised credentials |
| Security Log Correlation | Identification of related authentication events |
| Incident Timeline Analysis | Reconstruction of suspicious event sequences |

## Investigation Methodology

1. Reviewed the supplied authentication logs following a simulated security alert.
2. Differentiated successful and failed SSH authentication events.
3. Identified repeated failed password attempts originating from a common source IP address.
4. Examined the usernames targeted during the authentication attempts.
5. Correlated the failed authentication events with a subsequent successful authentication from the same source.
6. Extracted the source IP address and timestamp associated with the suspicious successful authentication.
7. Submitted the findings for assessment validation.

## Investigation Findings

| Parameter | Identified Finding |
|---|---|
| Affected Server | `serverA` |
| Authentication Service | SSH |
| Suspicious Source IP | `192.168.50.10` |
| Targeted Usernames | `testuser`, `admin`, `root`, `user1`, `user2` |
| Initial Observed Suspicious Activity | October 27, 09:32:05 |
| Suspicious Successful Authentication | October 27, 09:32:15 |
| Successfully Authenticated Account | `user1` |
| Authentication Method | Password |
| Client Source Port | 4133 |
| SSH Daemon PID | 3466 |
| Suspected Attack | Brute-force authentication attack |

The supplied authentication logs contain repeated failed password attempts targeting multiple usernames from the same source IP address.

A subsequent successful password authentication from that address supports the scenario's identification of a potentially successful brute-force authentication attack.

## Incident Timeline

| Timestamp | Recorded Event |
|---|---|
| Oct 27 09:30:01 | Successful password authentication for `user1` from `10.0.0.5` |
| Oct 27 09:31:15 | SSH service status check recorded through sudo for `user1` |
| Oct 27 09:32:05 | Failed authentication attempt targeting `testuser` from `192.168.50.10` |
| Oct 27 09:32:06 | Failed authentication attempt targeting `admin` from `192.168.50.10` |
| Following failed attempts | Additional authentication attempts targeting multiple usernames |
| Oct 27 09:32:15 | Successful password authentication for `user1` from `192.168.50.10` |

The suspicious successful authentication occurred 10 seconds after the first identified failed authentication attempt from the same source IP address.

The timestamps are reproduced as supplied by the training environment. The log entries do not establish a year or time zone.

## Authentication Log Analysis

The following log entry records the successful authentication associated with the suspicious source IP address:

```text
Oct 27 09:32:15 serverA sshd[3466]: Accepted password for user1 from 192.168.50.10 port 4133 ssh2
```

### Log Entry Interpretation

| Log Component | Meaning |
|---|---|
| `Oct 27 09:32:15` | Recorded authentication timestamp |
| `serverA` | Host recording the authentication event |
| `sshd[3466]` | SSH daemon process and associated process ID |
| `Accepted password` | Successful password-based authentication |
| `user1` | Authenticated account |
| `192.168.50.10` | Recorded client source IP address |
| `port 4133` | Recorded client source port |
| `ssh2` | SSH protocol version 2 |

The successful authentication originated from the same IP address associated with the preceding failed authentication attempts.

This correlation provides evidence consistent with the simulated brute-force authentication attack.

The log entry establishes successful password authentication but does not independently establish what actions occurred afterward.

## Assessment Results

Both submitted findings were marked correct by the training assessment.

| Assessment Component | Submitted Answer |
|---|---|
| Suspicious Source IP Address | `192.168.50.10` |
| Successful Authentication Timestamp | `Oct 27 09:32:15` |

- **Correct Selections:** 2/2
- **Assessment Score:** 100%
- **Assessment Status:** Completed Successfully

The results demonstrate successful identification of suspicious authentication activity and correlation of failed and successful authentication events.

## Technical Considerations

- **Brute-Force Detection:** Repeated failed authentication attempts within a short timeframe can indicate password guessing or automated authentication activity.
- **Attack Classification:** Attempts targeting multiple usernames may be consistent with password spraying or other credential attack techniques. The supplied logs do not reveal the attempted passwords, so the precise technique cannot be independently established.
- **Successful Authentication:** A successful authentication following repeated failures is a significant investigative indicator but does not independently prove unauthorized account access.
- **Source IP Correlation:** Matching source IP addresses support event correlation but do not conclusively identify an individual attacker. The use of a private IPv4 address also does not independently establish the attacker's physical location or identity.
- **Source Port Interpretation:** Port 4133 represents the recorded client source port, not the SSH server's listening port.
- **Post-Authentication Investigation:** Additional session records, command execution logs, process activity, and file modification evidence would help determine the impact of the suspicious authentication.
- **Authentication Hardening:** Potential defensive measures include SSH public-key authentication, appropriately configured multifactor authentication (MFA), authentication rate limiting, and restrictions on password-based access.

## Skills Demonstrated

- SSH authentication log interpretation
- Failed and successful authentication event identification
- Brute-force attack pattern recognition
- Source IP address and username correlation
- Authentication timestamp analysis
- Incident timeline reconstruction
- Suspicious account activity identification
- Security alert investigation

## Video Evidence

| Attribute | Details |
|---|---|
| Filename | `04-ssh-authentication-log-analysis.mp4` |
| Duration | Approximately 13 seconds |
| Format | MP4 |

The recording documents the authentication log analysis exercise, identification of the suspicious successful authentication event, and successful final assessment.

## Scope and Limitations

This project was completed within a guided cybersecurity training environment using supplied SSH authentication logs.

The exercise demonstrates authentication log interpretation, attack pattern recognition, and security event correlation.

The authentication logs were supplied by the training environment rather than collected from live infrastructure.

The exercise did not involve conducting a brute-force attack, implementing authentication controls, or performing live incident containment.

The assessment score reflects the correctness of the submitted findings within the training scenario, not independent confirmation of a real-world account compromise.
