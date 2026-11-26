# Risk analysis and incident response

## Vulnerability and risk research
The academic portfolio reviewed the confidentiality, integrity and availability model, threat/risk analysis, responsible disclosure and CVE-2019-0708 (BlueKeep). The case highlights patch management, restricted remote desktop exposure and secure remote-access controls. No exploitation of BlueKeep is claimed.

## Fictional ransomware exercise
A simulated accounting-department ransomware incident was used to practice incident categorization, prioritization and response. It is a tabletop scenario, not a real customer incident.

| Phase | Proposed response |
| --- | --- |
| Triage | Confirm suspicious file changes and alerts, determine affected systems |
| Containment | Isolate the affected endpoint and disable compromised access |
| Investigation | Review logs, indicators and potential phishing origin |
| Eradication | Rebuild affected systems and address compromised credentials |
| Recovery | Restore verified backups and validate service integrity |
| Review | Improve awareness, isolation procedures and restore testing |

Any real incident would require appropriate evidence preservation and a case-specific privacy/breach assessment; absence of a known data leak alone does not determine notification obligations.

## Lessons
The exercise demonstrated the importance of clear ownership, prioritization, documented decisions and rehearsed recovery procedures.

## Qualitative risk assessment

The source includes a cloud-environment risk analysis and control selection exercise.

| Risk | Potential impact | Proposed control |
| --- | --- | --- |
| Excessive traffic | Service interruption | Rate limiting and capacity planning |
| Phishing and credential theft | Unauthorized account access | MFA, awareness and mail filtering |
| Sensitive-data disclosure | Confidentiality and business impact | Encryption, least privilege and access logging |
| Insider mistake | Accidental exposure or configuration error | Training, access review and data-loss prevention |
| Third-party failure | Dependency-related downtime | Redundancy and fallback procedures |

Controls were chosen by relating them to the asset and security property at risk. This was a qualitative classroom assessment, not an institutional security audit or evidence that the measures were deployed.

## Professional practice

The incident-response exercise defined response ownership and priority, then described isolation, investigation, recovery and post-incident improvement. It highlighted the difference between recovering service and establishing that a security incident is fully understood. The original portfolio also covered responsible disclosure and ethical testing boundaries: establish authorization and scope, protect sensitive evidence and report findings to the appropriate owner.

The BlueKeep exercise was vulnerability research and risk interpretation, while the ransomware example was a fictional response scenario. Both are distinguished from the hands-on configuration labs in this repository.
