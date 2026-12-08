# Week 2 – Cybersecurity Department Architecture: GRC, SOC, SOAR, and Security Teams

**Training:** VIPER Academy – Cybersecurity Training  
**Week:** 2  
**Topic:** GRC, Cybersecurity Departments, Security Teams, SOC, and SOAR

---

## Table of Contents

1. Governance, Risk, and Compliance (GRC)
2. Information Systems Auditing Process
3. Information Security Standards and Frameworks
4. IT Governance and Security Policies
5. Cybersecurity Department
6. Cybersecurity Teams
   - Red Team
   - Blue Team
   - Purple Team
   - Yellow Team
   - Orange Team
   - Green Team
7. Security Operations Center (SOC)
8. Security Orchestration, Automation, and Response (SOAR)
9. Difference Between SOC and SOAR
10. Real-World Cybersecurity Incident Example
11. Key Takeaways
12. Quick Revision

---

# 1. Governance, Risk, and Compliance (GRC)

## What is GRC?

GRC stands for **Governance, Risk, and Compliance**.

GRC is an organizational approach that ensures an organization operates according to its objectives, manages risks effectively, and complies with applicable laws, regulations, standards, and policies.

GRC combines three important functions:

- Governance
- Risk Management
- Compliance

These functions work together to maintain organizational security, accountability, and regulatory compliance.

## 1.1 Governance

### Definition

Governance refers to the policies, processes, frameworks, and management structures used to direct and control an organization.

It ensures that IT and cybersecurity activities support the organization's business objectives.

### Responsibilities

- Establish organizational security policies.
- Define security roles and responsibilities.
- Develop security strategies.
- Ensure accountability.
- Establish decision-making processes.
- Align IT security with business objectives.
- Monitor security performance.

### Example

An organization establishes a policy requiring Multi-Factor Authentication (MFA) for all employees accessing sensitive systems.

Governance ensures that this policy is approved, implemented, and monitored.

## 1.2 Risk Management

### Definition

Risk Management is the process of identifying, analyzing, evaluating, and treating risks that may negatively affect an organization's assets, operations, or objectives.

### Responsibilities

- Identify organizational assets.
- Identify threats and vulnerabilities.
- Analyze likelihood and impact.
- Evaluate risk levels.
- Develop risk treatment plans.
- Monitor existing risks.

### Risk Treatment Options

| Treatment | Description |
|---|---|
| Risk Mitigation | Reduce the likelihood or impact of a risk |
| Risk Avoidance | Eliminate the activity causing the risk |
| Risk Transfer | Transfer some risk consequences to another party |
| Risk Acceptance | Accept a risk within approved limits |

### Example

A company identifies that its web server is running outdated software.

The risk management team evaluates the vulnerability and recommends patching the server to reduce the risk of exploitation.

## 1.3 Compliance

### Definition

Compliance ensures that an organization follows applicable laws, regulations, industry standards, contractual requirements, and internal policies.

### Responsibilities

- Ensure compliance with security standards.
- Monitor regulatory requirements.
- Conduct compliance assessments.
- Maintain documentation and evidence.
- Identify compliance gaps.
- Support internal and external audits.

### Example

A bank must comply with PCI DSS requirements when storing, processing, or transmitting payment card data within the applicable scope.

## Relationship Between GRC

<escape>
Governance
    |
    v
Establishes Policies and Direction
    |
    v
Risk Management
    |
    v
Identifies and Reduces Risks
    |
    v
Compliance
    |
    v
Ensures Requirements Are Followed
</escape>

**Key Point:** GRC helps an organization manage security systematically rather than relying only on technical security tools.

---

# 2. Information Systems Auditing Process

## Definition

Information Systems Auditing is the systematic examination and evaluation of an organization's IT systems, security controls, processes, and relevant business operations to determine whether they follow established standards, policies, and requirements.

An IT audit checks whether systems are properly managed, secured, and controlled.

Audits may also examine non-IT processes that affect information security.

## Objectives of Information Systems Auditing

- Evaluate the effectiveness of IT security controls.
- Verify compliance with standards and regulations.
- Identify security weaknesses.
- Examine access control mechanisms.
- Evaluate data protection practices.
- Assess IT infrastructure security.
- Verify the accuracy and integrity of information.
- Recommend corrective actions.

## Information Systems Audit Process

### Step 1: Audit Planning

Determine the purpose, objectives, scope, and resources required for the audit.

### Step 2: Scope Definition

Identify the systems, departments, applications, processes, and assets to be audited.

### Step 3: Evidence Collection

Collect evidence through:

- Interviews
- Documentation reviews
- System configuration reviews
- Log analysis
- Security testing
- Observation

### Step 4: Control Testing

Evaluate whether security controls are implemented and operating effectively.

### Step 5: Findings and Analysis

Identify weaknesses, non-compliance, and control failures.

### Step 6: Audit Reporting

Document the findings, risks, evidence, and recommendations.

### Step 7: Remediation Follow-up

Verify whether the organization has implemented the required corrective actions.

## Example

An IT auditor reviews a company's user accounts and discovers that former employees still have active accounts.

The auditor documents the finding and recommends disabling those accounts immediately.

---

# 3. Information Security Standards and Frameworks

Information security standards and frameworks provide structured requirements and guidance for protecting organizational information and managing security risks.

They help organizations establish consistent security practices.

## 3.1 PCI DSS

### Full Form

Payment Card Industry Data Security Standard

### Definition

PCI DSS is a security standard designed to protect payment card data and secure environments that store, process, or transmit cardholder information.

### Purpose

- Protect payment card information.
- Reduce payment card fraud.
- Secure payment systems.
- Establish security requirements for cardholder data environments.

### Example

An online payment company implements access controls, encryption, and security monitoring to protect payment card data.

## 3.2 ISO/IEC 27001

### Full Form

International Organization for Standardization / International Electrotechnical Commission 27001

### Definition

ISO/IEC 27001 is an international standard that specifies requirements for establishing, implementing, maintaining, and continually improving an Information Security Management System (ISMS).

### Purpose

- Establish an organized information security management system.
- Identify and manage information security risks.
- Implement appropriate security controls.
- Protect information confidentiality, integrity, and availability.
- Improve information security continuously.

### Important Concept: ISMS

ISMS stands for Information Security Management System.

An ISMS is a structured system of policies, procedures, processes, and controls used to manage information security risks.

## 3.3 NIST

### Full Form

National Institute of Standards and Technology

### Definition

NIST is a United States government organization that develops standards, guidelines, and publications related to technology, cybersecurity, and risk management.

### Common NIST Cybersecurity Framework Functions

The NIST Cybersecurity Framework 2.0 defines six core functions:

| Function | Description |
|---|---|
| Govern | Establish cybersecurity strategy, policies, and oversight |
| Identify | Understand assets, risks, and vulnerabilities |
| Protect | Implement safeguards |
| Detect | Identify cybersecurity events |
| Respond | Take action against cybersecurity incidents |
| Recover | Restore affected systems and operations |

## 3.4 HIPAA

### Full Form

Health Insurance Portability and Accountability Act

### Definition

HIPAA is a United States law that establishes requirements related to protecting certain health information.

The HIPAA Security Rule establishes safeguards for electronic protected health information (ePHI).

### Purpose

- Protect sensitive health information.
- Maintain patient privacy.
- Prevent unauthorized access to health records.
- Establish security safeguards for electronic health information.

### Example

A hospital restricts access to electronic patient records to authorized healthcare personnel.

## Comparison of Information Security Standards and Frameworks

| Standard / Framework | Main Focus |
|---|---|
| PCI DSS | Payment card data security |
| ISO/IEC 27001 | Information Security Management System |
| NIST CSF | Cybersecurity risk management |
| HIPAA | Protection of certain health information in the US |

**Important:** PCI DSS and ISO/IEC 27001 are standards. NIST provides standards and frameworks. HIPAA is a US law.

---

# 4. IT Governance and Security Policies

## Definition

IT Governance is the framework used to direct, control, and manage an organization's IT activities to ensure they support business objectives and manage risks effectively.

Security policies establish the rules and requirements that employees and systems must follow to maintain organizational security.

## Responsibilities

- Establish IT security policies.
- Define organizational security requirements.
- Assign security responsibilities.
- Ensure accountability.
- Manage IT-related risks.
- Ensure compliance.
- Align IT operations with business objectives.

## Security Policy

A Security Policy is a formal document that defines an organization's security rules, requirements, and expectations.

### Examples of Security Policies

- Information Security Policy
- Password Policy
- Access Control Policy
- Acceptable Use Policy
- Incident Response Policy
- Data Classification Policy
- Remote Access Policy

## Policy, Standard, Guideline, and Procedure

| Term | Meaning |
|---|---|
| Policy | Defines what must be followed |
| Standard | Defines mandatory specific requirements |
| Guideline | Provides recommended practices |
| Procedure | Explains how to perform a task step by step |

### Example

**Policy:** Employees must use MFA when accessing sensitive systems.

**Standard:** Only approved MFA methods may be used.

**Guideline:** Employees should prefer phishing-resistant MFA where available.

**Procedure:** Instructions for enrolling an account in MFA.

---

# 5. Cybersecurity Department

## Definition

A Cybersecurity Department is responsible for protecting an organization's IT assets, digital infrastructure, systems, networks, and information from unauthorized access, cyberattacks, and security threats.

Its objective is to prevent, detect, analyze, respond to, and recover from cybersecurity incidents.

## Main Responsibilities

- Protect organizational IT assets.
- Prevent unauthorized access.
- Monitor security events.
- Detect cyber threats.
- Perform vulnerability assessments.
- Conduct penetration testing.
- Investigate security incidents.
- Implement security controls.
- Maintain security monitoring systems.
- Support digital forensic investigations.

## Major Cybersecurity Functions

- Offensive Security
- Defensive Security
- Security Operations
- Incident Response
- Digital Forensics
- Threat Intelligence
- Security Engineering
- Vulnerability Management

---

# 6. Cybersecurity Teams

Cybersecurity teams may use different approaches to test, defend, and improve an organization's security.

The following team color model is commonly used in security training. Exact definitions for Yellow, Orange, and Green teams may vary between organizations and training frameworks.

## 6.1 Red Team – Offensive Security

### Definition

The Red Team simulates real-world attackers to evaluate the effectiveness of an organization's security controls.

Red Team members perform authorized attacks to identify weaknesses in people, processes, systems, and infrastructure.

### Responsibilities

- Conduct penetration testing.
- Perform reconnaissance.
- Identify vulnerabilities.
- Validate attack paths.
- Test security controls.
- Simulate adversary techniques.
- Assess the organization's defensive capabilities.
- Document findings and recommendations.

### Common Tools

- Kali Linux
- Nmap
- Burp Suite
- Metasploit
- Gobuster
- BloodHound

### Example

A Red Team performs an authorized assessment of a company's web application to determine whether its security controls can prevent unauthorized access.

---

## 6.2 Blue Team – Defensive Security

### Definition

The Blue Team is responsible for defending an organization's systems, networks, and information against cyber threats.

It focuses on prevention, detection, response, and recovery.

### Responsibilities

- Monitor security events.
- Detect suspicious activities.
- Investigate alerts.
- Configure defensive security controls.
- Manage firewalls and endpoint protection.
- Perform threat hunting.
- Respond to security incidents.
- Improve defensive capabilities.

### Common Tools

- Splunk
- Wazuh
- Microsoft Defender
- Wireshark
- IBM QRadar
- SIEM platforms

### Example

The Blue Team detects suspicious login attempts, investigates the activity, and blocks unauthorized access.

---

## 6.3 Purple Team – Collaboration Between Red and Blue Teams

### Definition

The Purple Team facilitates collaboration between the Red Team and Blue Team to improve the organization's security capabilities.

Purple Teaming is often a collaborative activity rather than a separate permanent team.

### Responsibilities

- Coordinate offensive and defensive activities.
- Share attack findings with defenders.
- Improve detection rules.
- Validate security controls.
- Identify gaps in detection and response.
- Improve threat detection capabilities.
- Support continuous security improvement.

### Example

The Red Team simulates a known attack technique.

The Blue Team attempts to detect it.

The Purple Team analyzes the results and helps improve the detection rules.

---

## 6.4 Yellow Team – Security Builders and Testing Environments

### Definition

In the training model used here, the Yellow Team focuses on building and configuring environments used for security testing.

Yellow Team members may support the creation of test systems, applications, and environments.

### Responsibilities

- Build testing environments.
- Configure test applications.
- Prepare systems for security exercises.
- Support security testing infrastructure.
- Ensure test environments are suitable for exercises.

### Example

A Yellow Team builds a vulnerable web application in a controlled lab environment so the Red Team can test it safely.

**Note:** Yellow Team terminology is not universally standardized. In some models, it refers to developers or application builders who work with security teams.

---

## 6.5 Orange Team – Attacker-Based Builders

### Definition

In the training model, the Orange Team builds or develops environments and scenarios based on attacker techniques and perspectives.

The objective is to create realistic attack scenarios that can be used for security testing and learning.

### Responsibilities

- Develop attacker-inspired testing scenarios.
- Design simulated attack environments.
- Create realistic adversary exercises.
- Support offensive security testing.
- Help prepare environments for Red Team exercises.

### Example

An Orange Team designs a simulated environment containing realistic attacker paths and weaknesses for an authorized penetration testing exercise.

**Note:** Orange Team terminology varies between security training models and organizations.

---

## 6.6 Green Team – Defender-Based Builders

### Definition

In the training model, the Green Team builds and configures environments based on defensive security requirements.

It focuses on preparing defensive infrastructure and systems for security monitoring and protection.

### Responsibilities

- Build defensive testing environments.
- Configure security monitoring systems.
- Prepare defensive infrastructure.
- Implement security controls in test environments.
- Support Blue Team exercises.
- Develop defensive security scenarios.

### Example

A Green Team prepares a lab environment containing firewalls, log collection, endpoint monitoring, and SIEM integration for the Blue Team.

**Note:** Green Team terminology is not universally standardized. In some organizations, Green Team can have different meanings.

---

## Cybersecurity Teams Comparison

| Team | Main Role |
|---|---|
| Red Team | Simulates attackers and tests security |
| Blue Team | Defends systems and detects threats |
| Purple Team | Improves collaboration between Red and Blue |
| Yellow Team | Builds testing environments in this training model |
| Orange Team | Builds attacker-based scenarios in this training model |
| Green Team | Builds defender-based environments in this training model |

---

# 7. Security Operations Center (SOC)

## Definition

A Security Operations Center (SOC) is a centralized security team or function responsible for continuously monitoring, detecting, analyzing, and responding to cybersecurity threats.

Many SOCs provide 24/7 monitoring, although coverage depends on the organization's requirements and operating model.

## Main Responsibilities

- Monitor security events.
- Detect suspicious activities.
- Investigate security alerts.
- Analyze system and network logs.
- Identify potential security incidents.
- Coordinate incident response.
- Monitor endpoints and network infrastructure.
- Document security investigations.

## SOC Monitoring Sources

A SOC may monitor logs and events from:

- Firewalls
- Servers
- Endpoints
- Authentication systems
- Network devices
- Applications
- Cloud environments
- Email security systems

## SOC Analyst Levels

| Level | Responsibilities |
|---|---|
| SOC L1 | Alert monitoring, triage, initial investigation |
| SOC L2 | Detailed investigation and incident analysis |
| SOC L3 | Advanced threat hunting and complex investigations |
| SOC Manager | Team management and operational oversight |

## SOC Tools

- Splunk
- IBM QRadar
- Microsoft Sentinel
- Wazuh
- Wireshark
- Microsoft Defender

## Example

A SOC detects repeated failed login attempts followed by a successful login from an unusual location.

The SOC analyst investigates the alert, determines whether the account is compromised, and coordinates appropriate response actions.

---

# 8. Security Orchestration, Automation, and Response (SOAR)

## Definition

SOAR stands for Security Orchestration, Automation, and Response.

SOAR is a security technology platform that integrates different security tools, automates repetitive tasks, and coordinates incident response workflows.

It helps security teams respond to threats faster and more consistently.

**Important:** SOAR is not an advanced version of the SOC. SOC is a team or operational function, while SOAR is a technology platform that supports security operations.

## Components of SOAR

### 8.1 Security Orchestration

Orchestration connects different security tools and systems so they can work together.

Examples:

- SIEM
- EDR
- Firewalls
- Threat Intelligence Platforms
- Ticketing Systems
- Email Security Systems

### 8.2 Security Automation

Automation performs predefined tasks automatically without requiring an analyst to execute every step manually.

Examples:

- Enriching suspicious IP addresses.
- Checking file hashes against threat intelligence.
- Creating incident tickets.
- Collecting endpoint information.
- Sending security notifications.

### 8.3 Security Response

Response coordinates actions taken to handle security incidents.

Examples:

- Blocking malicious IP addresses.
- Isolating compromised endpoints.
- Disabling compromised accounts.
- Quarantining phishing emails.
- Notifying security teams.

These actions should follow approved policies and playbooks.

## SOAR Example: Phishing Detection

1. A phishing email is reported.
2. The SIEM generates an alert.
3. SOAR receives the alert.
4. SOAR extracts URLs, sender information, and file hashes.
5. SOAR checks indicators against threat intelligence sources.
6. SOAR creates an incident ticket.
7. An approved playbook may quarantine the email.
8. The SOC analyst reviews the incident.
9. The incident is documented and closed.

## SOAR Benefits

- Reduces repetitive manual tasks.
- Improves incident response speed.
- Integrates multiple security tools.
- Standardizes response procedures.
- Reduces human error.
- Improves SOC efficiency.

## Common SOAR Platforms

- Splunk SOAR
- Palo Alto Cortex XSOAR
- IBM Security SOAR

---

# 9. Difference Between SOC and SOAR

| SOC | SOAR |
|---|---|
| Security Operations Center | Security Orchestration, Automation, and Response |
| A team or operational function | A technology platform |
| Monitors and investigates threats | Automates and coordinates security workflows |
| Analysts perform investigations | Playbooks execute predefined tasks |
| Uses SIEM and other security tools | Integrates SIEM, EDR, firewalls, and other tools |
| Human-led security operations | Automation-assisted security operations |

### Simple Explanation

**SOC = The security team that monitors and investigates threats.**

**SOAR = The technology that helps the SOC automate and coordinate its response.**

SOAR supports SOC analysts; it does not replace them.

---

# 10. Real-World Cybersecurity Incident Example

## Scenario: A Phishing Attack Against an Organization

An employee receives a phishing email containing a malicious link.

### Incident Workflow

```text
Phishing Email
      |
      v
Email Security Detection
      |
      v
SIEM Generates Alert
      |
      v
SOC Analyst Investigates
      |
      v
SOAR Executes Approved Playbook
      |
      v
Email Quarantined / Account Secured
      |
      v
Incident Response and Investigation
      |
      v
Digital Forensics if Required
      |
      v
Recovery and Documentation
      |
      v
Security Improvements
```

### Team Responsibilities

| Team | Responsibility |
|---|---|
| SOC | Detects and investigates the phishing alert |
| Blue Team | Defends systems and improves security controls |
| Red Team | Tests phishing defenses through authorized simulations |
| Purple Team | Improves detection using Red Team findings |
| SOAR | Automates approved response actions |
| GRC | Ensures policies and compliance requirements are followed |
| Digital Forensics | Examines evidence if an incident requires investigation |

---

# 11. Key Takeaways

- GRC combines Governance, Risk Management, and Compliance.
- Information Systems Auditing evaluates IT systems, controls, and processes against requirements.
- PCI DSS focuses on payment card data security.
- ISO/IEC 27001 specifies requirements for an ISMS.
- NIST provides cybersecurity standards and frameworks.
- HIPAA is a US law that includes protections for certain health information.
- IT Governance establishes organizational direction, accountability, and security policies.
- The Cybersecurity Department protects organizational IT assets from unauthorized access and cyber threats.
- Red Teams simulate attackers.
- Blue Teams defend organizational systems.
- Purple Teams improve cooperation between Red and Blue Teams.
- Yellow, Orange, and Green Team meanings can vary between training models.
- SOC monitors, detects, investigates, and responds to cybersecurity threats.
- SOAR integrates security tools and automates incident response workflows.

---

# 12. Quick Revision

| Term | Full Form | Main Purpose |
|---|---|---|
| GRC | Governance, Risk, and Compliance | Manage organizational governance, risks, and compliance |
| PCI DSS | Payment Card Industry Data Security Standard | Protect payment card information |
| ISO/IEC 27001 | Information Security Management System Standard | Manage information security systematically |
| NIST | National Institute of Standards and Technology | Develop cybersecurity standards and frameworks |
| HIPAA | Health Insurance Portability and Accountability Act | Protect certain health information in the US |
| SOC | Security Operations Center | Monitor and investigate security threats |
| SOAR | Security Orchestration, Automation, and Response | Automate and coordinate security response |
| SIEM | Security Information and Event Management | Collect and analyze security logs |
| Red Team | Offensive Security Team | Simulate attackers |
| Blue Team | Defensive Security Team | Defend systems and networks |
| Purple Team | Red and Blue Team Collaboration | Improve security detection and defense |
| GRC Team | Governance, Risk, and Compliance Team | Manage policies, risks, and compliance |

---

## Learning Resources

- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)
- [NIST Computer Security Resource Center](https://csrc.nist.gov/)
- [ISO/IEC 27001](https://www.iso.org/isoiec-27001-information-security.html)
- [PCI Security Standards Council](https://www.pcisecuritystandards.org/)
- [HHS HIPAA](https://www.hhs.gov/hipaa/)
- [MITRE ATT&CK](https://attack.mitre.org/)

---

**Training:** VIPER Academy – Cybersecurity Training  
**Topic:** GRC, Cybersecurity Teams, SOC, and SOAR

*Learn • Practice • Document • Secure*
