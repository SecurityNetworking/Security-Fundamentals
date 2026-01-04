# Module 09: Security Frameworks

## 🎯 Learning Objectives

- Understand NIST Cybersecurity Framework
- Learn MITRE ATT&CK framework
- Know CIS Controls
- Understand how frameworks guide SOC operations

---

## 1. Why Frameworks Matter

### Purpose of Frameworks

- **Standardization:** Common language, processes
- **Best Practices:** Proven security practices
- **Compliance:** Meet regulatory requirements
- **Maturity:** Measure security program maturity
- **Communication:** Communicate security to management

### How SOC Uses Frameworks

- **Detection:** Map alerts to frameworks (MITRE ATT&CK)
- **Response:** Follow framework procedures (NIST IR)
- **Prioritization:** Focus on framework controls (CIS)
- **Reporting:** Report using framework terminology

---

## 2. NIST Cybersecurity Framework

### Overview

**NIST CSF =** Framework for managing cybersecurity risk

### Five Core Functions

#### 1. Identify

**Understand your environment and risks**

- **Asset Management:** Inventory systems, data, people
- **Business Environment:** Understand business context
- **Governance:** Policies, procedures, roles
- **Risk Assessment:** Identify and assess risks
- **Risk Management Strategy:** How to manage risks

**SOC Role:** Know what assets you're protecting, understand risks

#### 2. Protect

**Implement safeguards**

- **Access Control:** Limit access to authorized users
- **Awareness & Training:** Security training for users
- **Data Security:** Protect data (encryption, backups)
- **Protective Technology:** Security tools (firewalls, EDR)
- **Maintenance:** Keep systems updated, patched

**SOC Role:** Monitor protective controls, ensure they're working

#### 3. Detect

**Identify security events**

- **Anomalies & Events:** Detect unusual activity
- **Security Continuous Monitoring:** Ongoing monitoring
- **Detection Processes:** Procedures for detection

**SOC Role:** THIS IS YOUR PRIMARY FUNCTION - detect threats

#### 4. Respond

**Respond to security incidents**

- **Response Planning:** IR procedures
- **Communications:** Internal/external communication
- **Analysis:** Investigate incidents
- **Mitigation:** Contain and eradicate threats
- **Improvements:** Learn from incidents

**SOC Role:** Respond to incidents, follow IR procedures

#### 5. Recover

**Restore capabilities and services**

- **Recovery Planning:** Recovery procedures
- **Improvements:** Learn from incidents
- **Communications:** Communicate recovery status

**SOC Role:** Monitor recovery, verify security

### NIST CSF Implementation Tiers

- **Tier 1 (Partial):** Ad-hoc, reactive
- **Tier 2 (Risk Informed):** Risk-aware, but not formal
- **Tier 3 (Repeatable):** Formal policies, repeatable processes
- **Tier 4 (Adaptive):** Continuous improvement, threat-informed

**SOC Context:** Most organizations aim for Tier 3-4

---

## 3. MITRE ATT&CK Framework

### Overview

**MITRE ATT&CK =** Knowledge base of adversary tactics and techniques

### Why It Matters for SOC

- **Common Language:** Industry standard for describing attacks
- **Detection:** Map alerts to ATT&CK techniques
- **Hunting:** Hunt for specific techniques
- **Reporting:** Report using ATT&CK terminology
- **Interview:** Very common in interviews

### ATT&CK Structure

#### Tactics (High-Level Goals)

1. **Reconnaissance:** Gathering information
2. **Resource Development:** Establishing infrastructure
3. **Initial Access:** Getting into network
4. **Execution:** Running malicious code
5. **Persistence:** Maintaining access
6. **Privilege Escalation:** Gaining higher privileges
7. **Defense Evasion:** Avoiding detection
8. **Credential Access:** Stealing credentials
9. **Discovery:** Learning about environment
10. **Lateral Movement:** Moving through network
11. **Collection:** Gathering data
12. **Command and Control:** Communicating with C2
13. **Exfiltration:** Stealing data
14. **Impact:** Disrupting operations

#### Techniques (How Tactics Are Achieved)

- **Format:** T#### (e.g., T1055)
- **Example:** T1055 = Process Injection
- **Description:** How technique works
- **Procedures:** Specific implementations

#### Procedures (Specific Examples)

- **Real-world examples** of techniques
- **Malware samples** using techniques
- **APT groups** known to use techniques

### Common ATT&CK Techniques (Must Know)

#### Initial Access

- **T1566:** Phishing (sending malicious emails)
- **T1078:** Valid Accounts (using legitimate credentials)
- **T1190:** Exploit Public-Facing Application

#### Execution

- **T1059:** Command and Scripting Interpreter (PowerShell, bash)
- **T1106:** Native API (using Windows APIs)

#### Persistence

- **T1547:** Boot or Logon Autostart Execution
- **T1053:** Scheduled Task/Job
- **T1543:** Create or Modify System Process

#### Privilege Escalation

- **T1548:** Abuse Elevation Control Mechanism
- **T1055:** Process Injection

#### Defense Evasion

- **T1070:** Indicator Removal (deleting logs)
- **T1027:** Obfuscated Files or Information
- **T1562:** Impair Defenses (disabling security tools)

#### Credential Access

- **T1003:** OS Credential Dumping
- **T1110:** Brute Force
- **T1555:** Credentials from Password Stores

#### Lateral Movement

- **T1021:** Remote Services (RDP, SSH, SMB)
- **T1078:** Valid Accounts (using stolen credentials)

#### Command and Control

- **T1071:** Application Layer Protocol (HTTP, HTTPS, DNS)
- **T1095:** Non-Application Layer Protocol (raw sockets)

#### Exfiltration

- **T1041:** Exfiltration Over C2 Channel
- **T1048:** Exfiltration Over Alternative Protocol

### Using MITRE ATT&CK in SOC

#### Alert Mapping

- **Map alerts to techniques:** "This alert indicates T1055 (Process Injection)"
- **Understand context:** Know what technique means
- **Hunt for related techniques:** If you see T1055, look for T1070

#### Threat Hunting

- **Hunt by technique:** "Hunt for T1021 (Remote Services)"
- **Use ATT&CK data sources:** Know what logs to check
- **Understand procedures:** Know how techniques are implemented

#### Reporting

- **Use ATT&CK terminology:** "Attack used T1566 (Phishing) for initial access"
- **Map to tactics:** "Attack progressed through Initial Access → Execution → Persistence"
- **Provide context:** Explain what techniques mean

**Interview Tip:** Know MITRE ATT&CK. Very common question: "What's your favorite ATT&CK technique?"

---

## 4. CIS Controls

### Overview

**CIS Controls =** Prioritized set of security best practices

### Implementation Groups

- **IG1:** Basic cyber hygiene (essential)
- **IG2:** Foundational security (good)
- **IG3:** Advanced security (comprehensive)

### CIS Controls (Top 18)

#### Basic (IG1)

1. **Inventory and Control of Enterprise Assets**
2. **Inventory and Control of Software Assets**
3. **Data Protection**
4. **Secure Configuration of Enterprise Assets and Software**
5. **Account Management**
6. **Access Control Management**
7. **Continuous Vulnerability Management**
8. **Audit Log Management**
9. **Email and Web Browser Protections**
10. **Malware Defenses**
11. **Data Recovery**
12. **Network Infrastructure Management**
13. **Network Monitoring and Defense**
14. **Security Awareness and Skills Training**
15. **Service Provider Management**
16. **Application Software Security**
17. **Incident Response Management**
18. **Penetration Testing**

### SOC Relevance

#### Control 6: Access Control Management

- **SOC Role:** Monitor access logs, detect unauthorized access

#### Control 8: Audit Log Management

- **SOC Role:** Collect, analyze logs (your primary function)

#### Control 10: Malware Defenses

- **SOC Role:** Monitor EDR, detect malware

#### Control 13: Network Monitoring and Defense

- **SOC Role:** Monitor network traffic, detect threats

#### Control 17: Incident Response Management

- **SOC Role:** Respond to incidents, follow IR procedures

---

## 5. NIST SP 800-53 (Security Controls)

### Overview

**NIST SP 800-53 =** Security and privacy controls for federal systems

### Control Families

- **AC:** Access Control
- **AU:** Audit and Accountability
- **CA:** Security Assessment and Authorization
- **CM:** Configuration Management
- **CP:** Contingency Planning
- **IA:** Identification and Authentication
- **IR:** Incident Response
- **MA:** Maintenance
- **MP:** Media Protection
- **PE:** Physical and Environmental Protection
- **PL:** Planning
- **PS:** Personnel Security
- **RA:** Risk Assessment
- **SA:** System and Services Acquisition
- **SC:** System and Communications Protection
- **SI:** System and Information Integrity

### SOC Relevance

- **AU (Audit):** Logging, monitoring (SOC primary function)
- **IR (Incident Response):** IR procedures (SOC follows)
- **SI (System Integrity):** Malware detection, monitoring

---

## 6. ISO/IEC 27001

### Overview

**ISO 27001 =** Information security management system (ISMS)

### Key Components

- **Risk Assessment:** Identify and assess risks
- **Controls:** Implement security controls
- **Monitoring:** Monitor and measure effectiveness
- **Continuous Improvement:** Improve security program

### SOC Relevance

- **Monitoring:** SOC provides continuous monitoring
- **Incident Response:** SOC responds to incidents
- **Compliance:** SOC helps meet ISO 27001 requirements

---

## 7. PCI-DSS (Payment Card Industry)

### Overview

**PCI-DSS =** Security standard for organizations handling credit cards

### Key Requirements

- **Requirement 10:** Track and monitor network access (SOC role)
- **Requirement 11:** Regularly test security systems
- **Requirement 12:** Maintain security policy

### SOC Role

- **Log Monitoring:** Monitor access to cardholder data
- **Incident Response:** Respond to security incidents
- **Compliance:** Help meet PCI-DSS requirements

---

## 8. HIPAA (Health Insurance Portability)

### Overview

**HIPAA =** Security and privacy requirements for healthcare data

### Key Requirements

- **Administrative Safeguards:** Policies, procedures
- **Physical Safeguards:** Physical security
- **Technical Safeguards:** Access control, audit logs, encryption

### SOC Role

- **Audit Logs:** Monitor access to PHI (Protected Health Information)
- **Access Control:** Monitor who accesses PHI
- **Incident Response:** Respond to breaches (breach notification required)

---

## 9. Using Frameworks in Daily Work

### Detection

- **Map alerts to frameworks:** "Alert maps to MITRE ATT&CK T1055"
- **Understand context:** Know what framework says about technique
- **Hunt based on frameworks:** "Hunt for T1021 (Remote Services)"

### Response

- **Follow framework procedures:** NIST IR lifecycle
- **Use framework terminology:** Report using ATT&CK
- **Prioritize based on frameworks:** Focus on CIS Controls

### Reporting

- **Use framework language:** "Attack used T1566 for initial access"
- **Map to frameworks:** "Incident aligns with NIST CSF Detect function"
- **Show compliance:** "Monitoring meets PCI-DSS Requirement 10"

### Communication

- **Speak management's language:** Use frameworks to communicate
- **Show maturity:** Demonstrate understanding of frameworks
- **Justify actions:** "Following NIST IR procedures"

---

## 10. Framework Comparison

| Framework        | Focus                   | SOC Use                       |
| ---------------- | ----------------------- | ----------------------------- |
| **NIST CSF**     | Risk management         | Overall security program      |
| **MITRE ATT&CK** | Attack techniques       | Detection, hunting, reporting |
| **CIS Controls** | Security best practices | Prioritization, controls      |
| **NIST 800-53**  | Federal controls        | Government/compliance         |
| **ISO 27001**    | ISMS                    | Management system             |
| **PCI-DSS**      | Payment cards           | Compliance                    |
| **HIPAA**        | Healthcare              | Compliance                    |

---

## 11. Practical Exercise

### Scenario

Alert: "Suspicious PowerShell execution detected"

**Framework Analysis:**

1. **MITRE ATT&CK:**

   - **Technique:** T1059.001 (PowerShell)
   - **Tactic:** Execution
   - **Hunt for:** Related techniques (T1055, T1070)

2. **NIST CSF:**

   - **Function:** Detect
   - **Category:** Anomalies and Events

3. **CIS Controls:**

   - **Control 8:** Audit Log Management (monitoring)
   - **Control 10:** Malware Defenses

4. **Response:**
   - Follow NIST IR lifecycle
   - Investigate using ATT&CK data sources
   - Document using ATT&CK terminology

**Report:**
"Alert indicates MITRE ATT&CK T1059.001 (PowerShell) execution. Investigation revealed process injection (T1055) and log deletion (T1070). Incident contained per NIST IR procedures."

---

## 📝 Key Takeaways

✅ NIST CSF: 5 functions (Identify, Protect, Detect, Respond, Recover)
✅ MITRE ATT&CK: Tactics, techniques, procedures (T####)
✅ CIS Controls: 18 prioritized security controls
✅ Frameworks provide common language and best practices
✅ SOC uses frameworks for detection, response, reporting
✅ Know MITRE ATT&CK - very common in interviews
✅ Map alerts to frameworks for context

---

## 🔗 Next Module

**Module 10:** Common Attacks & Defenses - Malware, phishing, DDoS, mitigation
