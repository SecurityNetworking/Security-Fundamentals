# Module 10: Common Attacks & Defenses

## 🎯 Learning Objectives

- Understand common attack types
- Learn how attacks work
- Know detection methods
- Understand defense strategies

---

## 1. Malware

### Types of Malware

#### Virus

- **What:** Self-replicating code that attaches to files
- **Spread:** Requires user action (opening file)
- **Detection:** Antivirus, EDR
- **Defense:** Antivirus, user education, application whitelisting

#### Trojan

- **What:** Malicious software disguised as legitimate
- **Spread:** User downloads/executes
- **Detection:** EDR, behavioral analysis
- **Defense:** User education, application whitelisting, sandboxing

#### Ransomware

- **What:** Encrypts files, demands payment
- **Impact:** Data loss, business disruption
- **Detection:** File encryption patterns, EDR
- **Defense:** Backups, EDR, user education, patch management
- **SOC Alert:** "Ransomware detected on host"

#### Spyware

- **What:** Collects information without user knowledge
- **Purpose:** Steal credentials, personal information
- **Detection:** Network monitoring, EDR
- **Defense:** Antivirus, network monitoring

#### Rootkit

- **What:** Hides presence on system
- **Purpose:** Maintain persistent access
- **Detection:** Memory analysis, behavioral detection
- **Defense:** EDR, system integrity monitoring

#### Botnet

- **What:** Network of compromised devices
- **Purpose:** DDoS, spam, cryptocurrency mining
- **Detection:** Network monitoring, C2 communication
- **Defense:** Network monitoring, EDR, patch management

### Malware Detection Methods

- **Signature-Based:** Known malware hashes
- **Behavioral:** Unusual process behavior
- **Heuristic:** Suspicious patterns
- **Sandboxing:** Execute in isolated environment

### SOC Response to Malware

1. **Isolate:** Quarantine infected endpoint
2. **Identify:** Determine malware type, variant
3. **Scope:** Check for other infected systems
4. **Contain:** Block C2 communication, remove malware
5. **Recover:** Restore from backups if needed
6. **Document:** IOCs, timeline, lessons learned

---

## 2. Phishing

### What is Phishing?

**Social engineering attack** using email to trick users into:

- Clicking malicious links
- Downloading malicious attachments
- Entering credentials
- Transferring money

### Phishing Types

#### Email Phishing

- **What:** Generic phishing emails to many users
- **Example:** "Your account will be closed, click here"
- **Detection:** Email security gateway, user reports
- **Defense:** Email security, user training

#### Spear Phishing

- **What:** Targeted phishing to specific individuals
- **Example:** Email to CFO requesting wire transfer
- **Detection:** Email security, behavioral analysis
- **Defense:** Email security, user training, MFA

#### Whaling

- **What:** Phishing targeting executives
- **Purpose:** High-value targets
- **Detection:** Email security, executive monitoring
- **Defense:** Executive-specific training, email security

#### Business Email Compromise (BEC)

- **What:** Impersonating executive to request money transfer
- **Impact:** Financial loss (often $100K+)
- **Detection:** Email security, behavioral analysis
- **Defense:** Multi-person approval for transfers, email security

### Phishing Indicators

- **Suspicious Sender:** Unknown sender, spoofed domain
- **Urgency:** "Act now or account closed"
- **Links:** Hover to see real URL (often different)
- **Attachments:** Unexpected attachments (.exe, .zip)
- **Grammar:** Poor spelling, grammar

### SOC Response to Phishing

1. **Identify:** Determine if phishing or legitimate
2. **Scope:** Check if users clicked, entered credentials
3. **Contain:** Block malicious URLs, remove emails
4. **Reset:** Reset compromised credentials
5. **Educate:** User training, awareness
6. **Document:** Phishing campaign details

---

## 3. DDoS (Distributed Denial of Service)

### What is DDoS?

**Overwhelming target with traffic** to make it unavailable

### DDoS Types

#### Volumetric

- **What:** Overwhelm with high volume of traffic
- **Example:** UDP flood, ICMP flood
- **Detection:** Network monitoring, traffic spikes
- **Defense:** DDoS protection service (Cloudflare, Akamai)

#### Protocol-Based

- **What:** Exploit protocol weaknesses
- **Example:** SYN flood, TCP reset
- **Detection:** Network monitoring, connection tracking
- **Defense:** Firewall rules, DDoS protection

#### Application-Layer

- **What:** Target application layer (Layer 7)
- **Example:** HTTP flood, slowloris
- **Detection:** Application monitoring, request patterns
- **Defense:** WAF, rate limiting, DDoS protection

### DDoS Detection

- **Traffic Spikes:** Unusual high volume
- **Source IPs:** Many different source IPs
- **Geographic:** Traffic from unexpected locations
- **Protocol:** Unusual protocol usage

### SOC Response to DDoS

1. **Detect:** Identify DDoS attack
2. **Verify:** Confirm it's DDoS (not legitimate traffic)
3. **Mitigate:** Enable DDoS protection, block source IPs
4. **Monitor:** Track attack, verify mitigation working
5. **Document:** Attack details, duration, impact

---

## 4. SQL Injection

### What is SQL Injection?

**Injecting malicious SQL code** into database queries

### How It Works

1. **Vulnerable Application:** Application doesn't validate input
2. **Malicious Input:** Attacker sends SQL code in input
3. **Execution:** Database executes malicious SQL
4. **Result:** Data theft, data modification, system compromise

### Example

```
Normal: SELECT * FROM users WHERE username = 'admin'
Injected: SELECT * FROM users WHERE username = 'admin' OR '1'='1'
Result: Returns all users (bypasses authentication)
```

### Detection

- **WAF:** Web Application Firewall detects SQL injection attempts
- **Application Logs:** Unusual database queries
- **Database Logs:** Failed queries, errors

### Defense

- **Input Validation:** Validate and sanitize all input
- **Parameterized Queries:** Use prepared statements
- **WAF:** Web Application Firewall
- **Least Privilege:** Database users with minimal privileges

### SOC Response

1. **Detect:** WAF alert, application log anomaly
2. **Verify:** Check if injection was successful
3. **Contain:** Block source IP, patch vulnerability
4. **Investigate:** Check if data was accessed
5. **Remediate:** Fix vulnerable code, patch

---

## 5. Cross-Site Scripting (XSS)

### What is XSS?

**Injecting malicious scripts** into web pages viewed by others

### XSS Types

#### Stored XSS

- **What:** Malicious script stored in database
- **Example:** Comment with script, executed when viewed
- **Impact:** Steal cookies, session hijacking

#### Reflected XSS

- **What:** Malicious script reflected in response
- **Example:** URL parameter with script, executed in response
- **Impact:** Phishing, session hijacking

#### DOM-Based XSS

- **What:** Malicious script in DOM manipulation
- **Example:** Client-side script injection
- **Impact:** Client-side attacks

### Detection

- **WAF:** Detects XSS attempts
- **Application Logs:** Unusual script patterns
- **User Reports:** Users report suspicious behavior

### Defense

- **Input Validation:** Validate and sanitize input
- **Output Encoding:** Encode output to prevent execution
- **Content Security Policy (CSP):** Restrict script execution
- **WAF:** Web Application Firewall

### SOC Response

1. **Detect:** WAF alert, user report
2. **Verify:** Check if XSS was successful
3. **Contain:** Block source, patch vulnerability
4. **Investigate:** Check if users were affected
5. **Remediate:** Fix vulnerable code

---

## 6. Brute Force Attacks

### What is Brute Force?

**Automated password guessing** to gain access

### Brute Force Types

#### Credential Stuffing

- **What:** Using leaked credentials from breaches
- **Method:** Automated login attempts with known credentials
- **Detection:** Multiple failed logins, successful logins from new IPs

#### Password Spraying

- **What:** Trying common passwords against many accounts
- **Method:** Few attempts per account to avoid lockouts
- **Detection:** Many accounts with same failed password

#### Traditional Brute Force

- **What:** Many password attempts against one account
- **Method:** Automated password guessing
- **Detection:** Many failed logins from same IP

### Detection

- **Failed Logins:** Many failed login attempts
- **Source IP:** Same IP attempting multiple logins
- **Timing:** Rapid login attempts
- **Patterns:** Common passwords, sequential attempts

### Defense

- **Account Lockout:** Lock account after failed attempts
- **Rate Limiting:** Limit login attempts per IP
- **MFA:** Multi-factor authentication
- **Strong Passwords:** Enforce password complexity
- **CAPTCHA:** Prevent automated attempts

### SOC Response

1. **Detect:** Multiple failed logins alert
2. **Identify:** Source IP, target account
3. **Block:** Block source IP, lock account
4. **Investigate:** Check if successful login occurred
5. **Monitor:** Continue monitoring for recurrence

---

## 7. Man-in-the-Middle (MITM)

### What is MITM?

**Intercepting communication** between two parties

### MITM Types

#### ARP Spoofing

- **What:** Redirecting traffic through attacker
- **Method:** Sending fake ARP messages
- **Detection:** Network monitoring, ARP anomalies

#### SSL/TLS Stripping

- **What:** Downgrading HTTPS to HTTP
- **Method:** Intercepting and modifying traffic
- **Detection:** Unusual protocol downgrades

#### Rogue Access Point

- **What:** Fake Wi-Fi access point
- **Method:** Attacker creates access point with similar name
- **Detection:** Network monitoring, user reports

### Detection

- **Network Monitoring:** Unusual traffic patterns
- **Certificate Warnings:** SSL/TLS certificate issues
- **ARP Anomalies:** Duplicate MAC addresses

### Defense

- **Encryption:** Use HTTPS, VPN
- **Certificate Pinning:** Pin certificates in applications
- **Network Monitoring:** Monitor for MITM indicators
- **User Education:** Don't connect to unknown Wi-Fi

### SOC Response

1. **Detect:** Network anomaly, certificate warning
2. **Verify:** Confirm MITM attack
3. **Contain:** Block attacker, isolate network
4. **Investigate:** Check if data was intercepted
5. **Remediate:** Fix network configuration

---

## 8. Insider Threats

### What are Insider Threats?

**Security risks from people inside organization**

### Insider Threat Types

#### Malicious Insider

- **What:** Intentional harmful actions
- **Examples:** Data theft, sabotage, fraud
- **Detection:** Unusual data access, off-hours activity

#### Negligent Insider

- **What:** Unintentional security mistakes
- **Examples:** Clicking phishing links, weak passwords
- **Detection:** Security policy violations

#### Compromised Insider

- **What:** Legitimate user account compromised
- **Examples:** Credential theft, account takeover
- **Detection:** Unusual user behavior

### Detection

- **UEBA:** User Entity Behavior Analytics
- **Data Access:** Unusual data access patterns
- **Off-Hours Activity:** Activity outside normal hours
- **Privilege Escalation:** Unauthorized privilege changes

### Defense

- **Access Control:** Least privilege, regular access reviews
- **Monitoring:** Monitor user activity, data access
- **Training:** Security awareness training
- **DLP:** Data Loss Prevention

### SOC Response

1. **Detect:** UEBA alert, unusual activity
2. **Investigate:** Review user activity, data access
3. **Contain:** Disable account, restrict access
4. **Escalate:** Involve HR, legal if needed
5. **Document:** Document findings, actions taken

---

## 9. Zero-Day Exploits

### What is Zero-Day?

**Exploiting unknown vulnerability** (no patch available)

### Characteristics

- **Unknown:** Vendor doesn't know about vulnerability
- **No Patch:** No fix available
- **High Risk:** Can't be patched immediately
- **Targeted:** Often used in APT attacks

### Detection

- **Behavioral:** Unusual system behavior
- **Network:** Unusual network traffic
- **EDR:** Endpoint detection of exploitation

### Defense

- **Defense-in-Depth:** Multiple security layers
- **Network Segmentation:** Limit lateral movement
- **Application Whitelisting:** Only allow known applications
- **Monitoring:** Enhanced monitoring for unknown threats

### SOC Response

1. **Detect:** Behavioral anomaly, exploitation indicators
2. **Investigate:** Determine if zero-day exploit
3. **Contain:** Isolate affected systems
4. **Mitigate:** Apply workarounds, network segmentation
5. **Monitor:** Enhanced monitoring until patch available

---

## 10. Defense Strategies

### Defense-in-Depth

- **Multiple Layers:** Don't rely on single control
- **Layers:** Network, host, application, data
- **Principle:** If one layer fails, others protect

### Least Privilege

- **Minimum Access:** Users get minimum access needed
- **Regular Reviews:** Review access regularly
- **SOC Role:** Monitor for privilege escalation

### Network Segmentation

- **Isolate:** Separate network segments
- **Limit Movement:** Prevent lateral movement
- **SOC Role:** Monitor for lateral movement

### Monitoring & Detection

- **SIEM:** Centralized log monitoring
- **EDR:** Endpoint monitoring
- **Network:** Network traffic monitoring
- **SOC Role:** Continuous monitoring, detection

### Incident Response

- **Preparation:** Be ready to respond
- **Detection:** Identify incidents quickly
- **Containment:** Stop incidents from spreading
- **Recovery:** Restore systems
- **SOC Role:** Detect, analyze, respond

---

## 11. Attack Lifecycle (Defense Perspective)

### Stage 1: Reconnaissance

- **Attack:** Gathering information
- **Defense:** Limit public information, monitor for scanning
- **SOC Detection:** Port scans, information gathering

### Stage 2: Initial Access

- **Attack:** Getting into network
- **Defense:** Email security, patch management, access control
- **SOC Detection:** Phishing, exploitation, unauthorized access

### Stage 3: Execution

- **Attack:** Running malicious code
- **Defense:** Application whitelisting, EDR
- **SOC Detection:** Suspicious process execution

### Stage 4: Persistence

- **Attack:** Maintaining access
- **Defense:** Monitor for persistence mechanisms
- **SOC Detection:** Scheduled tasks, service creation

### Stage 5: Privilege Escalation

- **Attack:** Gaining higher privileges
- **Defense:** Least privilege, monitor for escalation
- **SOC Detection:** Privilege escalation events

### Stage 6: Lateral Movement

- **Attack:** Moving through network
- **Defense:** Network segmentation, monitor for movement
- **SOC Detection:** Unusual network connections, logins

### Stage 7: Data Exfiltration

- **Attack:** Stealing data
- **Defense:** DLP, network monitoring
- **SOC Detection:** Large outbound transfers, unusual destinations

---

## 12. Practical Exercise

### Scenario

Multiple alerts: "Phishing email detected", "User clicked link", "Unusual outbound connection"

**Analysis:**

1. **Phishing:** User received phishing email, clicked link
2. **Malware:** Likely downloaded malware from link
3. **C2 Communication:** Unusual outbound connection = C2

**Response:**

1. **Contain:** Isolate affected endpoint, block C2 IP
2. **Investigate:** Check EDR for malware, review network logs
3. **Scope:** Check for other affected users
4. **Remediate:** Remove malware, reset credentials
5. **Educate:** User training on phishing
6. **Document:** Phishing campaign, IOCs, response

---

## 📝 Key Takeaways

✅ Malware: Virus, trojan, ransomware, spyware, rootkit, botnet
✅ Phishing: Email, spear phishing, whaling, BEC
✅ DDoS: Volumetric, protocol-based, application-layer
✅ Web Attacks: SQL injection, XSS
✅ Brute Force: Credential stuffing, password spraying
✅ MITM: ARP spoofing, SSL stripping, rogue AP
✅ Insider Threats: Malicious, negligent, compromised
✅ Zero-Day: Unknown vulnerabilities, high risk
✅ Defense: Defense-in-depth, least privilege, monitoring
✅ Attack Lifecycle: Understand stages to defend effectively

---

## 🔗 Next Module

**Module 11:** Interview Preparation - Common questions, scenarios, resume tips
