# Google Cybersecurity Portfolio

A collection of practical cybersecurity projects completed as part of the **Google Cybersecurity Professional Certificate** and related self-directed incident response labs.

The portfolio documents work across security governance, compliance, risk assessment, access control, network analysis, threat investigation, incident response, and security automation. Each exercise includes its own project page and, where available, a supporting PDF.

## Portfolio projects

### Security governance, audit and risk management

#### [01 — Security Control & Compliance Audit](./01-Security-Control-Compliance-Audit/README.md)

A simulated internal IT audit of a retail organization, reviewing access controls, asset management, data protection, security governance, and disaster recovery. Identifies control gaps and recommends remediation aligned with NIST CSF, GDPR, PCI DSS, and SOC control concepts.

#### [03 — Security Risk Assessment & Network Hardening Recommendations](./03-Security-Risk-Assessment-and-Network-Hardening-Recommendations/)

A security risk assessment and network hardening exercise. The project directory contains the supporting report; its current README appears to duplicate the description of Project 02, so the report itself should be treated as the primary project artifact.

#### [04 — Botium Toys Organizational Risk Assessment](./04-Botium-Toys-Organizational-Risk-Assessment/README.md)

A governance-focused assessment of a fictional retail organization, examining asset management, access governance, data protection, business continuity, and regulatory exposure. Maps risks and recommendations to the NIST Cybersecurity Framework, GDPR, and PCI DSS.

#### [11 — Asset Management & Risk Classification](./11-Asset-Management-And-Risk-Classification/)

An exercise focused on identifying and classifying organizational assets to support risk-based protection. The directory includes the supporting PDF; its current README appears to duplicate Project 10, so consult the report for the specific exercise details.

#### [12 — Cybersecurity Risk Assessment & Risk Register](./12-Cybersecurity-Risk-Assessment-And-Risk-Register/README.md)

A structured risk assessment for a commercial banking scenario. Identifies threats to critical assets, evaluates likelihood and severity, prioritizes risks, and records findings and mitigation needs in a risk register.

#### [13 — Data Leak Assessment & Least-Privilege Analysis](./13-Data-Leak-Assessment-And-Least-Privilege-Analysis/README.md)

An assessment of a data exposure incident caused by excessive permissions. Reviews access governance, applies the principle of least privilege and NIST SP 800-53 AC-6, and recommends RBAC, periodic access reviews, and stronger monitoring.

#### [16 — USB Device Threat Assessment & Security Controls](./16-USB-Device-Threat-Assessment-And-Security-Controls/README.md)

A threat assessment based on an unknown USB device discovered at a hospital. Examines USB baiting, potential exposure of personal and operational information, social engineering risks, and administrative, technical, and operational safeguards.

#### [17 — Threat Modeling with the PASTA Framework](./17-Threat-Modeling-With-The-PASTA-Framework/)

A threat-modeling exercise using the PASTA framework. The folder contains the supporting report; its current README appears to duplicate Project 16, so consult the report for the project-specific analysis.

### Security incidents, threat investigation and network analysis

#### [02 — Web Application Security Incident Investigation](./02-Web-Application-Security-Incident-Investigation/README.md)

A simulated investigation of a web application compromise involving brute-force access to default administrative credentials and malicious code injection. Reviews DNS and HTTP traffic, identifies root cause and impact, and recommends stronger identity, monitoring, and application security controls.

#### [05 — DNS Service Incident & Network Traffic Analysis](./05-DNS-Service-Incident-And-Network-Traffic-Analysis/)

A DNS service incident and network traffic analysis exercise. The directory contains the supporting report; its current README appears to duplicate Project 04, so consult the report for the specific incident analysis.

#### [06 — Web Server Availability Incident & SYN Flood Analysis](./06-Web-Server-Availability-Incident-And-SYN-Flood-Analysis/README.md)

An investigation of a web server availability incident involving abnormal TCP SYN traffic. Analyzes packet captures and handshake behavior, assesses service impact, and considers mitigation through filtering, rate limiting, and DoS protections.

#### [07 — Network Security Incident Analysis Using NIST CSF](./07-Network-Security-Incident-Analysis-Using-NIST-CSF/README.md)

An ICMP flood incident analysis structured around the five NIST CSF functions: Identify, Protect, Detect, Respond, and Recover. Evaluates firewall weaknesses, monitoring, containment, recovery, and resilience improvements.

#### [18 — Incident Handler’s Journal: Ransomware Incident Analysis](./18-Incident-Handlers-Journal-Ransomware-Incident-Analysis/README.md)

An analysis of a ransomware incident affecting a healthcare organization. Uses the 5 W’s framework to document incident context, attack approach, operational impact, lessons learned, and prevention recommendations.

#### [19 — Network Traffic Analysis: Wireshark vs. tcpdump](./19-Network-Traffic-Analysis-Wireshark-vs-tcpdump/README.md)

A practical comparison of graphical and command-line packet analysis. Uses Wireshark and tcpdump to inspect network traffic, filter relevant communications, and support security investigations.

#### [20 — Malware Analysis & Indicator of Compromise Investigation](./20-Malware-Anlysis-And-Indicator-Of-Compromise-IoC-Investigation/README.md)

A malware investigation exercise focused on identifying and validating indicators of compromise (IoCs), interpreting threat intelligence, and documenting findings relevant to security monitoring and incident response.

#### [21 — Phishing Incident Investigation](./21-Phishing-Incident-Investigation/README.md)

An investigation of a phishing alert involving a suspicious email attachment. Reviews sender details and email characteristics, validates a malicious file hash, assesses severity and business impact, and documents escalation through SOC procedures.

#### [22 — Incident Handler’s Journal: Incident Detection & Response](./22-Incident-Handlers-Journal-Incident-Detection%20and%20Response/README.md)

A collection of incident documentation and investigation activities. Covers the incident response lifecycle, PCAP review with Wireshark, traffic capture with tcpdump, hash reputation checks with VirusTotal, and structured recording of IoCs and findings.

### Technical security controls, access management and automation

#### [08 — Linux File Management](./08-Linux-File-Management/README.md)

A Linux permissions exercise covering file and directory inspection, ownership and permission review, and changes intended to reduce unnecessary access and support least-privilege security.

#### [09 — Linux Access Control & Authorization](./09-Linux-Access-Control-And-Authorization/README.md)

A practical exercise in Linux authorization and permission management. Reviews user, group, file, and directory permissions and applies least-privilege controls to restrict unauthorized access.

#### [10 — SQL Security Log Investigation & Filtering](./10-SQL-Secuirty-Log-Investigation-And-Filtering/README.md)

Uses SQL queries and logical operators such as AND, OR, NOT, and LIKE to filter login attempts and employee records. Demonstrates time-, date-, and location-based review to support security investigations.

#### [14 — Access Control Investigation & Unauthorized Account Review](./14-Access-Control-Investigation-And-Unauthorized-Account-Reviewed/README.md)

An investigation of unauthorized payroll changes linked to an inactive contractor account that retained privileged access. Reviews logs, authorization, IAM and offboarding weaknesses, and recommends deprovisioning, access reviews, MFA, and least privilege.

#### [15 — Vulnerability Assessment of Publicly Accessible Database Infrastructure](./15-Vulnerability-Assessment-Of-Publicly-Accessible-Database-Infrastructure/)

A vulnerability assessment exercise focused on publicly accessible database infrastructure. The directory contains the supporting report; its current README appears to duplicate Project 14, so consult the report for the specific findings and recommendations.

#### [23 — Access Control Automation with Python](./23-Access-Control-Automation-With-Python/README.md)

A Python automation exercise that compares an approved IP allow list with a removal list and updates the list to remove addresses that are no longer authorized. Demonstrates file handling, data processing, and repeatable access administration.

#### [24 — Exploring Cybersecurity Career Paths & Professional Development](./24-Exploring-Cybersecurity-Career-Paths-And-Professional-Development/README.md)

A research and self-assessment exercise exploring cybersecurity specializations, transferable skills, professional communities, and development pathways. Identifies GRC, information security governance, risk management, data protection, and security awareness as areas of interest.

### Additional incident response labs

#### [25 — Suspicious VPN Login Investigation](./25-Incident-Response-Lab-01-Suspicious-VPN-Login/README.md)

A fictional, scenario-based incident response case study covering authentication log triage, potential credential attacks, MFA verification, VPN session investigation, proportionate containment, evidence gaps, incident documentation, and preliminary MITRE ATT&CK mapping.

> This is a self-directed educational simulation using fictional data. It is not professional incident-response experience or hands-on work in a production SIEM.

#### [26 — Suspicious Benefits Email Investigation](./26-Incident-Response-Lab-02-Suspicious-Phishing-Email/README.md)

A fictional phishing triage exercise covering email headers and authentication results, safe URL analysis, IoCs, preliminary MITRE ATT&CK mapping, severity assessment, response recommendations, and a concise incident report. The scenario uses inert training data and makes no claim of production experience.

## Skills and tools represented

- **Governance, risk and compliance:** security and compliance audits, risk identification and prioritization, risk registers, control evaluation, NIST CSF, GDPR, and PCI DSS concepts.
- **Identity and access management:** least privilege, RBAC, privileged access review, account lifecycle management, Linux permissions, and access-list automation.
- **Incident response and threat investigation:** incident triage, root cause analysis, phishing and malware analysis, ransomware documentation, IoCs, and incident reporting.
- **Network and technical analysis:** Wireshark, tcpdump, DNS, HTTP, TCP/IP, DoS indicators, Linux, SQL, and Python.

## Portfolio note

Projects completed as part of the Google Cybersecurity Professional Certificate are educational exercises. Labs 25 and 26 are self-directed simulations using fictional or inert training data. The portfolio demonstrates learning and practical application in controlled exercises; it does not claim professional production incident-response experience or real client engagements.
