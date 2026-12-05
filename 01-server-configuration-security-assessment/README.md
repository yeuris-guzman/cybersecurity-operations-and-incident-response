
# Server Configuration Security Assessment

## Project Overview

A guided cybersecurity training exercise focused on evaluating application server configurations, identifying deviations from supplied security requirements, and recommending appropriate system hardening measures.

- **Project ID:** 01
- **Completion Date:** November 14, 2026
- **Classification:** Guided Cybersecurity Training
- **Security Domain:** System Hardening and Configuration Assessment
- **Assessment Result:** 100% (5/5)

## Objectives

- Evaluate application server configurations against a supplied security baseline.
- Identify software version compliance issues.
- Assess web server transport security configurations.
- Identify non-compliant service port configurations.
- Recommend appropriate corrective security measures.

## Technologies and Security Concepts

| Technology or Concept | Application |
|---|---|
| Apache HTTP Server (HTTPD) | Software version and web server configuration assessment |
| Transport Layer Security (TLS) | Secure communication configuration assessment |
| Network Service Ports | Service exposure and configuration review |
| Security Baselines | Identification of configuration deviations |
| System Hardening | Selection of corrective security measures |
| Remediation Planning | Evaluation of appropriate configuration improvements |

## Assessment Methodology

1. Reviewed the supplied application server configuration information.
2. Compared observed configurations against the exercise security requirements.
3. Identified software version, transport security, and service port configuration deviations.
4. Selected appropriate corrective actions for the affected servers.
5. Submitted the recommendations for assessment validation.

## Findings and Recommendations

| Affected Server | Identified Issue | Selected Recommendation |
|---|---|---|
| APPSERV2 | Apache version non-compliance | Upgrade Apache |
| APPSERV2 | HTTPD security configuration non-compliance | Restrict to TLS 1.2 |
| APPSERV3 | HTTPD security configuration non-compliance | Restrict to TLS 1.2 |
| APPSERV3 | Non-default service ports | Remove non-default ports |
| APPSERV4 | Non-default service ports | Remove non-default ports |

The recommendations above reflect the security requirements established by the training scenario.

## Assessment Results

All five submitted recommendations were marked correct by the training assessment.

- **Correct Recommendations:** 5/5
- **Assessment Score:** 100%
- **Assessment Status:** Completed Successfully

The results demonstrate successful identification of configuration deviations and selection of corrective security measures according to the supplied security baseline.

## Technical Considerations

- **Software Version Management:** Apache upgrades should target supported releases and include compatibility testing and post-upgrade validation. Version non-compliance alone does not establish the presence of a specific exploitable vulnerability.
- **TLS Configuration:** Restricting HTTPD to TLS 1.2 was an exercise-specific requirement. Modern deployments should generally support TLS 1.2 and/or TLS 1.3 according to organizational security requirements, compatibility needs, and applicable standards.
- **Service Port Configuration:** Non-default ports are not inherently insecure. Security decisions should consider service necessity, network exposure, access controls, and organizational requirements.
- **Remediation Validation:** Recommended configuration changes should undergo appropriate testing and verification before and after implementation.

## Skills Demonstrated

- Server configuration analysis
- Security baseline compliance assessment
- Software version compliance review
- TLS configuration assessment
- Network service port analysis
- System hardening recommendations
- Remediation planning
- Assessment result interpretation

## Video Evidence

| Attribute | Details |
|---|---|
| Filename | `01-server-configuration-security-assessment.mp4` |
| Duration | 4 minutes, 51 seconds |
| Format | MP4 |

The recording documents the configuration assessment process, corrective recommendation selections, and successful final assessment.

## Scope and Limitations

This project was completed within a guided cybersecurity training environment using supplied application server configuration information.

The exercise demonstrates configuration assessment, security baseline interpretation, and remediation planning. Configuration changes were recommended rather than implemented on live servers.

The assessment score reflects the correctness of the submitted recommendations, not independent verification of deployed security controls or remediation effectiveness.
