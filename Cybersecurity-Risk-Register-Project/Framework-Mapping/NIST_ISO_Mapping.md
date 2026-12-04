NIST CSF 2.0 and ISO/IEC 27001:2022 Control Mapping

1. Overview

This document maps the eight cybersecurity risks identified during the simulated risk assessment of **NorthBridge Financial Services Ltd.** to relevant cybersecurity framework outcomes and information security controls.

The mapping uses the following frameworks:

- NIST Cybersecurity Framework (CSF) 2.0
- ISO/IEC 27001:2022 Annex A

The purpose is to demonstrate how identified cybersecurity risks relate to recognised security practices and how relevant framework outcomes and controls can guide risk treatment, control selection and security improvement.

NIST CSF 2.0 provides cybersecurity outcomes that organisations can use to understand, assess, prioritise and manage cybersecurity risks. ISO/IEC 27001:2022 Annex A provides a reference set of information security controls that can be considered when determining appropriate risk treatments.

2. Framework Mapping Summary

| Risk ID | Identified Risk | NIST CSF 2.0 Reference | ISO/IEC 27001:2022 Annex A Reference |
|---|---|---|---|
| R001 | Former employees retain active system accounts | PR.AA-01, PR.AA-05 | A.5.18, A.6.5 |
| R002 | Employees fall victim to phishing attacks | PR.AT-01 | A.6.3 |
| R003 | Sensitive customer data exposed through AWS S3 misconfiguration | PR.DS-01, PR.AA-05 | A.5.15, A.5.23, A.8.3 |
| R004 | Ransomware disrupts banking operations | PR.PS-05, RS.MA-01 | A.8.7, A.5.24 |
| R005 | Security incidents go undetected due to inadequate monitoring | PR.PS-04, DE.CM-01, DE.AE-02 | A.8.15, A.8.16 |
| R006 | Third-party payment processor exposes customer information | GV.SC-05, GV.SC-06, GV.SC-07 | A.5.19, A.5.20, A.5.21, A.5.22 |
| R007 | Backups are unavailable or unusable during recovery | PR.DS-11, RC.RP-01 | A.8.13, A.5.30 |
| R008 | Unpatched vulnerabilities allow attackers to compromise systems | ID.RA-01, PR.PS-02 | A.8.8 |

3. Detailed Control Mapping and Rationale

 R001 – Inadequate Employee Offboarding and Access Management

Identified Risk: Former employees may retain active system accounts after leaving the organisation, potentially allowing unauthorised access to business systems and sensitive information.

NIST CSF 2.0 Reference

- PR.AA-01 – Identities and Credentials: Addresses the management of identities and credentials for authorised users, services and hardware.
- PR.AA-05 – Access Permissions and Authorisations: Addresses the definition, management, enforcement and review of access permissions, including least privilege and removal of unnecessary access.

ISO/IEC 27001:2022 Annex A References

- A.5.18 – Access Rights: Supports the provision, review, modification and removal of access rights.
- A.6.5 – Responsibilities After Termination or Change of Employment:** Addresses information security responsibilities that remain applicable following employment termination or a change in role.

Mapping Rationale

These references support effective identity lifecycle management, periodic access reviews and timely revocation of system privileges when employees leave the organisation or change roles.

R002 – Phishing Attacks and Inadequate Security Awareness

Identified Risk: Employees may fall victim to phishing attacks, potentially exposing credentials, sensitive information and organisational systems to compromise.

NIST CSF 2.0 Reference

- PR.AT-01 – Awareness and Training: Addresses cybersecurity awareness and training for personnel so they can recognise and manage common cybersecurity risks.

**ISO/IEC 27001:2022 Annex A Reference

- A.6.3 – Information Security Awareness, Education and Training: Addresses the provision of appropriate information security awareness, education and training to personnel.

Mapping Rationale

These references support employee awareness of phishing, social engineering, suspicious communications and safe security practices.

They also support ongoing security awareness programmes, including training, phishing simulations and evaluation of employee understanding.

### R003 – Misconfigured Cloud Storage Permissions and Data Exposure

Identified Risk: Sensitive customer information stored in AWS S3 may be exposed to unauthorised users due to public access settings, excessive permissions or misconfigured bucket policies.

NIST CSF 2.0 References

- PR.DS-01 – Data-at-Rest Protection:** Addresses protection of the confidentiality, integrity and availability of stored information.
- PR.AA-05 – Access Permissions and Authorisations:** Addresses the management and review of access permissions, including least privilege and appropriate authorisation.

ISO/IEC 27001:2022 Annex A References

- A.5.15 – Access Control: Supports the establishment and implementation of rules for controlling access to information and associated assets.
- A.5.23 – Information Security for Use of Cloud Services: Addresses security processes for acquiring, using, managing and exiting cloud services.
 -A.8.3 – Information Access Restriction: Supports restriction of access to information and other associated assets according to established access control requirements.

Mapping Rationale

These references support the protection of customer information stored in cloud environments.

They provide a basis for reviewing AWS S3 bucket configurations, public access restrictions, access policies, permissions and the security responsibilities associated with cloud services.

R004 – Ransomware Attacks and Malware Exposure

Identified Risk: Ransomware may compromise organisational systems, encrypt critical information and disrupt banking operations.

NIST CSF 2.0 References

- PR.PS-05 – Protection Against Unauthorised Software:** Addresses the prevention of unauthorised software installation and execution.
- RS.MA-01 – Incident Response Plan Execution:** Addresses execution of the incident response plan in coordination with relevant third parties once an incident is declared.

ISO/IEC 27001:2022 Annex A References

- A.8.7 – Protection Against Malware:** Addresses protection against malware through appropriate detection, prevention and recovery measures.
- A.5.24 – Information Security Incident Management Planning and Preparation:** Addresses the planning and preparation required to manage information security incidents, including defined processes, roles and responsibilities.

Mapping Rationale

These references support malware prevention, security incident preparedness, and the organisation's ability to coordinate an appropriate response to ransomware incidents.

Relevant measures include endpoint protection, malware detection, incident response procedures and ransomware response exercises.

R005 – Inadequate Security Logging and Monitoring

Identified Risk: Security incidents may remain undetected due to inadequate security logging, monitoring, alerting and review processes.

NIST CSF 2.0 References

- PR.PS-04 – Log Generation: Addresses the generation and availability of log records for continuous monitoring.
- DE.CM-01 – Network Monitoring: Addresses monitoring of networks and network services to identify potentially adverse events.
- DE.AE-02 – Adverse Event Analysis:  Addresses the analysis of potentially adverse events to understand associated activities.

ISO/IEC 27001:2022 Annex A References

- A.8.15 – Logging: Addresses the generation, storage, protection and analysis of relevant logs.
- A.8.16 – Monitoring Activities: Addresses monitoring of networks, systems and applications for anomalous behaviour and potential security incidents.

Mapping Rationale

These references support security event visibility, centralised log collection, continuous monitoring, alert investigation and timely escalation.

They provide a basis for evaluating SIEM configurations, log coverage, detection rules and documented security log review procedures.

R006 – Third-Party Payment Processor and Supplier Security Risk

Identified Risk: A third-party payment processor may expose customer information or introduce security weaknesses that affect the confidentiality, integrity, and availability of payment information.

IST CSF 2.0 References

- GV.SC-05 – Supplier Security Requirements:** Addresses the establishment and integration of cybersecurity requirements into supplier contracts and agreements.
- GV.SC-06 – Supplier Due Diligence:** Addresses planning and due diligence to reduce risks before entering into formal supplier or third-party relationships.
- GV.SC-07 – Ongoing Supplier Risk Management:** Addresses the identification, assessment, prioritisation, response and monitoring of risks throughout the supplier relationship.

ISO/IEC 27001:2022 Annex A References

- A.5.19 – Information Security in Supplier Relationships:** Addresses management of information security risks associated with supplier products and services.
- A.5.20 – Addressing Information Security Within Supplier Agreements:** Addresses the establishment and agreement of relevant information security requirements with suppliers.
- A.5.21 – Managing Information Security in the ICT Supply Chain:** Addresses information security risks associated with the ICT products and services supply chain.
- A.5.22 – Monitoring, Review and Change Management of Supplier Services:** Addresses ongoing monitoring, review, evaluation and management of changes in supplier security practices and service delivery.

Mapping Rationale

These references support third-party due diligence, supplier security assessments, contractual security obligations and ongoing vendor monitoring.

They are particularly relevant where an external payment processor handles customer information or provides services that are critical to the organisation's business operations.

R007 – Backup and Disaster Recovery Failures

Identified Risk: Critical organisational data and services may become unavailable following a system failure, cyberattack or disaster because backups are inadequate, inaccessible or cannot be restored successfully.

NIST CSF 2.0 References

- PR.DS-11 – Backup Protection and Testing: Addresses the creation, protection, maintenance and testing of data backups.
- RC.RP-01 – Recovery Plan Execution: Addresses execution of the recovery portion of the incident response plan when recovery is initiated.

ISO/IEC 27001:2022 Annex A References

- A.8.13 – Information Backup: Addresses the maintenance and testing of backup copies of information, software and systems.
- A.5.30 – ICT Readiness for Business Continuity: Addresses ICT readiness to support business continuity objectives and requirements.

Mapping Rationale

These references support backup governance, backup protection, restoration testing and disaster recovery preparedness.

They provide a basis for assessing whether critical data and services can be restored within defined Recovery Time Objectives (RTO) and Recovery Point Objectives (RPO).

R008 – Unpatched System Vulnerabilities

Identified Risk:Known vulnerabilities may remain unaddressed because of missing security patches, delayed software updates or ineffective vulnerability management processes.

NIST CSF 2.0 References

- ID.RA-01 – Vulnerability Identification:** Addresses the identification, validation and recording of vulnerabilities in organisational assets.
- PR.PS-02 – Software Maintenance:** Addresses the maintenance, replacement and removal of software in accordance with assessed risk.

ISO/IEC 27001:2022 Annex A Reference

- A.8.8 – Management of Technical Vulnerabilities:** Addresses the identification, assessment and management of technical vulnerabilities in organisational systems.

Mapping Rationale

These references support vulnerability identification, severity assessment, patch management, remediation prioritisation and follow-up verification.

They provide a basis for evaluating vulnerability scan reports, patch deployment records, remediation tracking and vulnerability management procedures.

4. Mapping Limitations and Assumptions

The mappings in this document are indicative and intended for educational and professional portfolio demonstration.

The following limitations apply:

1. A framework reference does not automatically mean that an organisation has implemented or complied with the corresponding outcome or control.
2. NIST CSF 2.0 references describe cybersecurity outcomes and should not be interpreted as a direct certification checklist.
3. ISO/IEC 27001:2022 Annex A controls should be considered in the context of organisational risks, requirements and the information security risk treatment process.
4. Not every referenced control will necessarily be applicable to every organisation. Applicability must be assessed and documented through the risk treatment process and, where relevant, the Statement of Applicability (SoA).
5. Actual control effectiveness can only be evaluated through appropriate evidence collection, interviews, configuration reviews, testing and other relevant assessment procedures.
6. The mappings should be reviewed against the official framework and standard before being used in an actual audit or compliance assessment.

5. Conclusion

Mapping cybersecurity risks to recognised frameworks helps organisations connect risk identification with appropriate security controls and risk treatment activities.

For this simulated assessment, NIST CSF 2.0 provides a structured way to identify relevant cybersecurity outcomes, while ISO/IEC 27001:2022 Annex A provides a reference set of information security controls that can support the treatment of identified risks.

Together, these frameworks help demonstrate how governance, access management, security awareness, cloud security, incident response, monitoring, supplier risk management, business continuity and vulnerability management contribute to an organisation's overall security posture.

6. References

1. National Institute of Standards and Technology (NIST). (2024). *The NIST Cybersecurity Framework (CSF) 2.0*. NIST Cybersecurity White Paper 29. https://doi.org/10.6028/NIST.CSWP.29
2. International Organization for Standardization (ISO). (2022). *ISO/IEC 27001:2022 – Information security management systems – Requirements*. https://www.iso.org/standard/27001
3. National Institute of Standards and Technology (NIST). (2024). *NIST Cybersecurity Framework 2.0: Quick-Start Guide for Cybersecurity Supply Chain Risk Management*. NIST SP 1305. https://doi.org/10.6028/NIST.SP.1305

7. Disclaimer

NorthBridge Financial Services Ltd. is a fictional organisation created for this educational portfolio project.

All risks, control mappings, scenarios and assessment activities are simulated. This document does not represent an actual organisational audit, independent control assessment, ISO/IEC 27001 certification or verified compliance status.
