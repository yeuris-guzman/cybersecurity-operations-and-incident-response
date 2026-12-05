
# Phishing Log Correlation and Incident Scope Analysis

## Project Overview

A guided cybersecurity training exercise focused on investigating a simulated phishing campaign, interpreting security logs from multiple infrastructure components, correlating network and endpoint activity, and determining the scope of a malware-related security incident.

- **Project ID:** 11
- **Completion Date:** November 14, 2026
- **Classification:** Guided Cybersecurity Training
- **Security Domain:** Security Monitoring, Log Analysis, and Incident Response
- **Assessment Result:** Both submitted incident scope answers correct

## Scenario

A simulated organization received a phishing email impersonating its internal IT department.

The email claimed that unauthorized account access attempts had been detected and instructed employees to verify their credentials through an external website.

The message threatened account suspension if employees failed to update their credentials within 24 hours.

The investigation required reviewing the phishing email, network topology, email server logs, proxy server logs, and Security Information and Event Management (SIEM) logs.

The primary objectives were to determine the number of employees who interacted with the phishing link, identify the number of infected workstations, and identify the executable associated with the malware infection.

## Objectives

- Identify common phishing and social engineering indicators.
- Interpret email server log information.
- Analyze proxy server records for suspicious web requests.
- Interpret Windows security events within supplied SIEM logs.
- Correlate timestamps, usernames, IP addresses, process identifiers, and executable names.
- Identify potentially suspicious process execution.
- Determine the scope of phishing interactions and workstation infections.
- Distinguish suspicious activity from confirmed compromise.

## Technologies and Security Concepts

| Technology or Concept | Application |
|---|---|
| Email Server Logs | Interpretation of email-related activity |
| Proxy Server Logs | Analysis of web requests |
| SIEM | Interpretation and correlation of security events |
| Windows Security Events | Analysis of process creation and permitted network connections |
| Windows Filtering Platform (WFP) | Interpretation of permitted connection events |
| Network Topology | Identification of infrastructure components and workstation networks |
| Phishing | Investigation of deceptive email communication |
| Social Engineering | Recognition of impersonation, urgency, and coercion |
| Credential Harvesting | Recognition of potential credential theft attempts |
| Process Analysis | Interpretation of executable and process information |
| Process Masquerading | Recognition of potential impersonation of legitimate executables |
| Event Correlation | Association of related activity across multiple log sources |
| Incident Scoping | Determination of affected users and infected workstations |

## Investigation Methodology

1. Reviewed the supplied phishing email and investigation requirements.
2. Examined the sender information, subject line, message content, and embedded URL.
3. Identified social engineering techniques used in the message.
4. Reviewed the supplied network topology.
5. Examined email server logs for activity associated with the phishing campaign.
6. Reviewed proxy server logs for potentially related web requests.
7. Examined SIEM logs containing Windows process creation and permitted connection events.
8. Evaluated usernames, workstation addresses, timestamps, process identifiers, and executable names.
9. Determined the scope of phishing interactions and workstation infections.
10. Submitted the incident scope findings and reviewed their assessment validation.
11. Reviewed the supplied answer explanation identifying the malware executable.

## Phishing Email Analysis

| Attribute | Observed Value |
|---|---|
| Sender | `suspicious@external.com` |
| Recipient | `allstaff@company.com` |
| Subject | URGENT: Update your credentials immediately |
| Date | July 25, 2018 |
| Time | 8:32:06 PM |
| Claimed Sender Identity | Internal IT Security Team |
| Requested Action | Verify account credentials through an embedded link |
| Threatened Consequence | Account suspension within 24 hours |
| Displayed URL | `hxxps://secure-credential-update[.]company-portal[.]com` |

The displayed URL has been defanged to prevent accidental navigation.

The email date represents the simulated incident date rather than the exercise completion date.

### Identified Phishing Indicators

- Displayed external sender address claiming to represent the internal IT department.
- Urgent subject line requesting immediate action.
- Generic greeting rather than personalized communication.
- Unverified claims of unauthorized account access.
- Request to verify account credentials through an embedded link.
- Threat of account suspension within a specified deadline.
- Domain name designed to resemble a legitimate organizational portal.

The combination of impersonation, urgency, fear, and credential verification requests is consistent with common phishing techniques.

Credential harvesting is a potential objective suggested by the message content.

The supplied email does not independently establish that credentials were successfully submitted or stolen.

## Network Environment

The supplied network topology includes the following infrastructure components.

| Component | Investigative Relevance |
|---|---|
| Email Server | Email delivery and message-related evidence |
| File Server | Internal organizational infrastructure |
| SIEM | Centralized security event information |
| Internal Router | Internal network connectivity |
| Proxy Server | Web request monitoring |
| Workstation Network | User activity and potentially affected endpoints |
| Firewall | Network traffic control |
| Internet | External communication |

| Network Component | Displayed Address |
|---|---|
| Internal Router | `192.168.0.1` |
| Proxy Server | `192.168.0.50` |
| Workstation Network | `192.168.0.0/24` |

The topology provides context for understanding the relationship between email delivery, user web activity, endpoint events, and external communication.

## Security Log Analysis

### Email Server Logs

The supplied email server logs contain information associated with email communication within the simulated organization.

The displayed records include timestamps, network addresses, ports, and email address information.

These records provide investigative context for identifying activity associated with the phishing campaign.

The training answer explanation attributes the count of 25 employees who clicked the phishing link to the email server logs.

In a live environment, conventional email delivery logs do not ordinarily establish whether a recipient clicked an embedded link unless additional click-tracking or email security telemetry is available.

Email delivery or receipt does not independently establish that a recipient opened the message, clicked its link, or submitted credentials.

### Proxy Server Logs

The supplied proxy server logs contain web request information involving internal systems and external destinations.

The displayed records include network addresses, destination ports, URLs, timestamps, and HTTP request methods.

Proxy records can support identification of requests associated with a phishing URL.

However, a logged request does not necessarily establish deliberate user interaction because automated security scanners, browser prefetching, redirects, and other mechanisms may also generate web requests.

The visibility of complete HTTPS URLs and request methods depends on the proxy architecture, logging capabilities, and whether application-layer information is available.

Additional evidence would be required to independently attribute each request to a specific user action in a live environment.

### SIEM Logs

The supplied SIEM logs contain Windows security events associated with process creation and permitted network connections.

The displayed records include the following fields:

- Event timestamp.
- Windows event identifier.
- Workstation IP address.
- Username.
- Process identifier.
- Process name.
- Event description.

These fields support correlation of endpoint activity with network communication and potential malware execution.

## Windows Security Event Analysis

| Event ID | Event Description | Investigative Application |
|---:|---|---|
| 4688 | A new process has been created | Identify process creation and investigate potentially suspicious executables |
| 5156 | The Windows Filtering Platform has permitted a connection | Identify permitted network communication associated with endpoint activity |

### Event ID 4688 — Process Creation

Windows Security Event ID 4688 records process creation when the corresponding audit policy is enabled.

Depending on the Windows version and auditing configuration, the original event may provide additional information such as:

- New process identifier.
- Executable path.
- Creator process information.
- Associated security principal.
- Process command line, when configured.

The supplied simulated logs present a simplified representation of this event.

A process creation event does not independently establish malicious behavior or successful completion of the process's intended actions.

### Event ID 5156 — Permitted Connection

Windows Security Event ID 5156 records a connection permitted by the Windows Filtering Platform when the relevant auditing is enabled.

Depending on the original event information, this may include:

- Process identifier.
- Application path.
- Connection direction.
- Source and destination addresses.
- Source and destination ports.
- Network protocol.

A permitted connection event does not independently establish a completed TCP handshake, successful application communication, or successful data transfer.

## Representative SIEM Event Correlation

The following entries were observed in the supplied SIEM log display.

| Time | Event ID | Workstation IP | Username | Process ID | Process |
|---|---:|---|---|---:|---|
| 8:41:42 PM | 4688 | `192.168.0.117` | `tmorgan` | 4312 | `firefox.exe` |
| 8:41:54 PM | 5156 | `192.168.0.117` | `tmorgan` | 4312 | `firefox.exe` |
| 8:42:06 PM | 4688 | `192.168.0.117` | `tmorgan` | 4458 | `svchost.exe` |
| 8:42:20 PM | 4688 | `192.168.0.118` | `acooper` | 5112 | `chrome.exe` |
| 8:42:32 PM | 5156 | `192.168.0.118` | `acooper` | 5112 | `chrome.exe` |
| 8:43:12 PM | 4688 | `192.168.0.119` | `rbaker` | 4768 | `chrome.exe` |
| 8:43:24 PM | 5156 | `192.168.0.119` | `rbaker` | 4768 | `chrome.exe` |
| 8:43:36 PM | 4688 | `192.168.0.119` | `rbaker` | 4892 | `svchost.exe` |

All entries in this table are dated July 25, 2018.

The timestamps, usernames, workstation addresses, process identifiers, and executable names are retained from the supplied training information.

### Workstation 192.168.0.117

| Time | Observed Event | Elapsed Time |
|---|---|---:|
| 8:41:42 PM | Firefox process created, PID 4312 | 0 seconds |
| 8:41:54 PM | Firefox connection permitted, PID 4312 | 12 seconds |
| 8:42:06 PM | `svchost.exe` process created, PID 4458 | 24 seconds |

The displayed sequence contains browser process creation, a permitted connection involving the same browser process, and subsequent creation of a process named `svchost.exe`.

The `svchost.exe` process creation event occurred 12 seconds after the permitted browser connection.

### Workstation 192.168.0.118

| Time | Observed Event | Elapsed Time |
|---|---|---:|
| 8:42:20 PM | Chrome process created, PID 5112 | 0 seconds |
| 8:42:32 PM | Chrome connection permitted, PID 5112 | 12 seconds |

The displayed sequence establishes a temporal association between browser process creation and a permitted connection involving the same process identifier.

No corresponding `svchost.exe` creation event is present for this workstation in the representative excerpt.

This does not establish that the workstation was unaffected or that no additional relevant events exist elsewhere in the dataset.

### Workstation 192.168.0.119

| Time | Observed Event | Elapsed Time |
|---|---|---:|
| 8:43:12 PM | Chrome process created, PID 4768 | 0 seconds |
| 8:43:24 PM | Chrome connection permitted, PID 4768 | 12 seconds |
| 8:43:36 PM | `svchost.exe` process created, PID 4892 | 24 seconds |

The displayed sequence contains browser process creation, a permitted connection involving the same browser process, and subsequent creation of a process named `svchost.exe`.

The `svchost.exe` process creation event occurred 12 seconds after the permitted browser connection.

### Correlation Summary

| Observed Pattern | Result |
|---|---:|
| Representative Workstations | 3 |
| Displayed Process Creation Events | 5 |
| Displayed Permitted Connection Events | 3 |
| Browser Process Creation and Connection Pairs | 3 |
| Subsequent `svchost.exe` Creation Events | 2 |
| Total Representative Events | 8 |
| Browser Creation to Permitted Connection Interval | 12 seconds |
| Permitted Connection to Subsequent `svchost.exe` Creation Interval | 12 seconds |

The representative events demonstrate how process identifiers, workstation addresses, usernames, and timestamps can be used to associate related endpoint activity.

The two displayed `svchost.exe` creation events provide investigative leads because the training answer explanation identifies that executable name as associated with the malware.

However, the displayed event sequences do not independently establish:

- That the browser connections accessed the phishing URL.
- That the browser processes created the subsequent `svchost.exe` processes.
- That the displayed `svchost.exe` instances were malicious.
- That malware was downloaded or installed through those specific connections.

The supplied excerpt does not include sufficient parent process information, executable paths, destination details, or file identification evidence to establish these relationships conclusively.

## Suspicious Executable Identification

The training answer explanation identifies `svchost.exe` as the executable associated with the malware infection.

On legitimate Windows systems, `svchost.exe` is the Service Host process used to host Windows services.

Multiple legitimate instances of `svchost.exe` may run simultaneously.

Malicious executables may imitate legitimate Windows process names, and malicious activity may also involve legitimate processes through other techniques.

The supplied evidence does not establish the specific mechanism used in this scenario.

The filename alone does not establish that an executable or running process is malicious.

Additional investigation in a live environment would require examining:

- Full executable path.
- Digital signature and publisher information.
- Cryptographic file hashes.
- Parent process and process creation information.
- Process command-line arguments.
- Associated Windows services.
- Network connections.
- Endpoint security detections.
- Observed process behavior.

Legitimate Windows Service Host processes should not be terminated or removed solely because their names match the executable identified by the training scenario.

## Cross-Source Evidence Correlation

| Evidence Source | Investigative Question |
|---|---|
| Phishing Email | What deceptive message and URL initiated the investigation? |
| Email Server Logs | What email-related activity is associated with the campaign? |
| Proxy Server Logs | Which web requests may be associated with the phishing URL? |
| SIEM Process Events | Which processes were created on potentially affected endpoints? |
| SIEM Connection Events | Which processes were associated with permitted network connections? |
| Network Topology | How are the relevant systems and infrastructure components connected? |
| Assessment Explanation | What incident scope and executable findings are established by the training scenario? |

Correlating these evidence sources can help reconstruct a potential sequence of activity from email delivery to user interaction, network communication, and subsequent process creation.

A complete causal relationship requires sufficient supporting evidence across the relevant log sources.

Temporal proximity alone does not establish that one event caused another.

## Incident Scope Assessment

The final assessment validated the following incident scope findings.

| Assessment Component | Confirmed Scenario Finding |
|---|---:|
| Users Who Clicked the Phishing Link | 25 |
| Infected Workstations | 15 |

The training answer explanation additionally identifies `svchost.exe` as the malware executable.

The number of affected users and infected workstations represent distinct incident metrics.

A user may interact with a phishing link without becoming infected, and multiple users may interact with a phishing link from the same workstation.

The aggregate counts do not independently establish a one-to-one relationship between users and infected endpoints.

Dividing the number of infected workstations by the number of users who clicked the link would not establish a reliable infection rate because the values represent different populations.

The total number of employees and workstations within the organization is not established by these assessment results.

Consequently, organization-wide phishing click rates and workstation infection rates cannot be reliably calculated from these values alone.

## Assessment Results

The final assessment displayed correct validation for both submitted incident scope answers.

| Assessment Component | Finding | Validation |
|---|---|---|
| Infected Workstations | 15 | Correct |
| Users Who Clicked the Phishing Link | 25 | Correct |
| Malware Executable | `svchost.exe` | Identified in supplied answer explanation |

- **Correct Submitted Incident Scope Answers:** 2/2
- **Malware Executable:** Confirmed by the training answer explanation

The assessment confirms successful identification of both required incident scope values.

The malware executable is documented separately because the displayed answer explanation identifies it without showing a separately graded executable submission.

These findings represent the expected results within the simulated training environment rather than independently validated findings from live enterprise infrastructure.

## Evidence Limitations

### Email Click Attribution

The training answer explanation attributes the count of 25 employees who clicked the phishing link to the email server logs.

In a live investigation, additional click-tracking, proxy, browser, or endpoint telemetry would generally be required to establish deliberate user interaction.

### Process Attribution

The representative SIEM events show browser activity followed by creation of processes named `svchost.exe` on two workstations.

The displayed information does not establish a parent-child process relationship or independently confirm malicious executable identity.

### Incident Scope Validation

The complete underlying log dataset was not available for independent event counting, deduplication, or reconstruction of every affected user's activity.

The incident scope values are therefore retained as validated training assessment findings.

### Timestamp Correlation

The displayed event intervals can be calculated directly from the supplied timestamps.

However, the available information does not establish synchronized time references across every log source.

Cross-source timeline reconstruction would require consideration of time zones, clock synchronization, and potential collection delays.

## Technical Considerations

- **Phishing Indicators:** Sender impersonation, urgency, credential requests, and deceptive domain names provide important investigative indicators.
- **Email Attribution:** A displayed sender address does not independently establish the actual sender's identity. Full message headers and email authentication results provide additional evidence.
- **Email Delivery:** Successful message delivery does not establish that a recipient opened the email or interacted with its contents.
- **Proxy Log Interpretation:** Web requests should be correlated with user identity, workstation information, request context, and endpoint activity.
- **HTTPS Visibility:** Proxy visibility into HTTPS request details depends on the monitoring architecture and available application-layer telemetry.
- **HTTPS Security:** An HTTPS URL does not establish that a website is trustworthy. TLS protects communication when correctly implemented but does not guarantee legitimate website ownership or intent.
- **Windows Event ID 4688:** Process creation events provide evidence of process creation but do not independently establish malicious execution.
- **Windows Event ID 5156:** Permitted connection events do not independently establish successful connection establishment, application communication, or data transfer.
- **Process Identification:** Executable names should be evaluated alongside file paths, digital signatures, cryptographic hashes, process relationships, and observed behavior.
- **Process Correlation:** Process identifiers should be correlated with workstation identity and execution timestamps because identifiers may be reused.
- **Windows Service Host:** Multiple legitimate `svchost.exe` instances are normal on Windows systems.
- **Timestamp Correlation:** Log sources should use synchronized time references, with time zones and clock differences considered during incident reconstruction.
- **Incident Scoping:** Phishing recipients, users who interacted with a link, compromised accounts, and infected endpoints should be tracked separately.
- **Evidence Validation:** Suspicious activity should be corroborated across relevant evidence sources before concluding that a system is compromised.

## Potential Follow-Up Investigation

The following measures represent supplementary recommendations for a comparable live security incident.

| Recommended Action | Investigative Purpose |
|---|---|
| Preserve the original phishing email | Retain message headers, embedded URLs, and relevant artifacts |
| Review email authentication results | Evaluate SPF, DKIM, and DMARC information |
| Identify message recipients | Establish the potential exposure population |
| Search proxy and DNS logs | Identify requests associated with the suspicious domain |
| Correlate usernames and workstation addresses | Associate network activity with potentially affected users |
| Deduplicate relevant user and endpoint events | Establish more reliable incident scope counts |
| Review Windows process creation events | Identify suspicious process creation activity |
| Examine process ancestry and command lines | Establish relationships between browser and subsequent process activity |
| Review endpoint network connection events | Correlate processes with network destinations |
| Validate suspicious executable identity | Examine file paths, signatures, hashes, and process behavior |
| Review authentication logs | Identify potential credential misuse |
| Isolate compromised or high-risk endpoints when warranted | Limit further compromise and malicious communication |
| Reset affected credentials and revoke sessions when warranted | Reduce continued unauthorized access |
| Validate endpoint recovery | Confirm that affected systems can safely return to operation |

Containment, evidence collection, eradication, and recovery should follow approved incident response procedures.

Relevant evidence should be preserved before destructive remediation whenever operationally feasible.

These recommendations provide additional professional context and were not implemented against live systems during the recorded exercise.

## Skills Demonstrated

- Phishing email analysis
- Social engineering indicator recognition
- Email server log interpretation
- Proxy server log interpretation
- SIEM event interpretation
- Windows security event recognition
- Network and endpoint evidence correlation
- Process creation event interpretation
- Permitted connection event interpretation
- Suspicious executable identification
- Incident scope assessment
- Security monitoring fundamentals
- Critical evaluation of simulated security evidence

## Video Evidence

| Attribute | Details |
|---|---|
| Filename | `11-phishing-log-correlation-and-incident-scope-analysis.mp4` |
| Duration | Approximately 1 minute, 30 seconds |
| Format | MP4 |

The recording documents phishing email review, network topology examination, interpretation of email server, proxy server, and SIEM logs, successful validation of both submitted incident scope findings, and review of the supplied malware executable answer.

## Scope and Limitations

This project was completed within a guided cybersecurity training environment using simulated email, network, proxy, and endpoint security information.

The exercise demonstrates phishing investigation, security log interpretation, evidence correlation, and incident scoping.

The supplied logs were generated by the training environment rather than collected from independently deployed enterprise infrastructure.

The exercise did not involve configuring a live SIEM platform, collecting production security logs, executing malware, or performing independent static or dynamic malware analysis.

The complete underlying log dataset was not available for independent event counting, deduplication, or reconstruction of every affected user's activity.

The validated incident scope values and malware executable identification reflect the expected findings within the training scenario.

The exercise does not independently establish successful credential theft, unauthorized data transfer, or real-world system compromise.

The supplementary event interval calculations, technical considerations, evidence limitations, and incident response recommendations provide professional context rather than representing additional actions performed during the recorded exercise.
