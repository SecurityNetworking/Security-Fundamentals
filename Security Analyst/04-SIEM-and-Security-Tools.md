# Module 04: SIEM and Security Tools

## 🎯 Learning Objectives

- Understand what SIEM is and how it works
- Learn major SIEM platforms (Splunk, QRadar, Sentinel)
- Know EDR, firewalls, and other security tools
- Understand how to use tools in SOC operations

---

## 1. SIEM Basics

### What is SIEM?

**SIEM = Security Information and Event Management**

- **Purpose:** Collect, aggregate, analyze security logs from multiple sources
- **Function:** Centralized security monitoring and alerting
- **SOC Role:** Your primary tool - you'll spend most time here

### How SIEM Works

1. **Collection:** Gathers logs from firewalls, servers, endpoints, applications
2. **Normalization:** Converts different log formats to standard format
3. **Correlation:** Links related events across systems
4. **Alerting:** Generates alerts based on rules
5. **Dashboards:** Visualizes security metrics

### Why SIEM is Critical

- **Single Pane of Glass:** See all security events in one place
- **Correlation:** Connect dots across systems
- **Compliance:** Required for many regulations (PCI-DSS, HIPAA)
- **Forensics:** Historical log data for investigations

---

## 2. Major SIEM Platforms

### Splunk

- **Market Position:** Very popular, especially in large enterprises
- **Strengths:** Powerful search, flexible, good for large data volumes
- **Search Language:** SPL (Search Processing Language)
- **Example Query:**
  ```
  index=security sourcetype=windows:security EventCode=4625
  | stats count by src_ip, user
  | where count > 5
  ```
- **SOC Use:** Daily monitoring, threat hunting, investigations

### IBM QRadar

- **Market Position:** Enterprise-focused, IBM ecosystem
- **Strengths:** Good correlation engine, built-in threat intelligence
- **Features:** Offenses (alerts), rules, custom properties
- **SOC Use:** Alert triage, incident investigation

### Microsoft Sentinel

- **Market Position:** Growing, especially for Microsoft shops
- **Strengths:** Cloud-native, integrates with Microsoft 365, Azure
- **Features:** KQL (Kusto Query Language), workbooks, playbooks
- **Example Query:**
  ```
  SecurityEvent
  | where EventID == 4625
  | summarize count() by Account, IPAddress
  | where count_ > 5
  ```
- **SOC Use:** Cloud security monitoring, Microsoft 365 security

### Other SIEMs

- **ArcSight:** HP Enterprise (legacy, still used)
- **LogRhythm:** Mid-market focus
- **Rapid7 InsightIDR:** Cloud SIEM
- **Elastic Security:** Open-source option

**Interview Tip:** Know at least one SIEM well. Splunk is most common in job postings.

---

## 3. SIEM Components

### Data Sources

- **Network:** Firewall logs, IDS/IPS, NetFlow
- **Endpoints:** EDR, antivirus, host logs
- **Servers:** Windows Event Logs, Linux syslog, application logs
- **Cloud:** AWS CloudTrail, Azure Activity Logs, GCP Audit Logs
- **Identity:** Active Directory, SSO, MFA logs
- **Email:** Email security gateway logs

### Log Types

- **Structured:** JSON, CSV (easy to parse)
- **Unstructured:** Plain text logs (harder to parse)
- **Semi-structured:** Syslog, Windows Event Logs

### Parsing & Normalization

- **Purpose:** Convert different formats to common schema
- **Fields:** Common fields (src_ip, dst_ip, user, timestamp, action)
- **SOC Note:** Understanding log structure helps with searches

---

## 4. SIEM Alerting & Rules

### Detection Rules

- **Purpose:** Define what constitutes a security event
- **Types:**
  - **Signature-based:** Known attack patterns
  - **Anomaly-based:** Unusual behavior
  - **Behavioral:** User/entity behavior analytics (UEBA)

### Rule Examples

- "10+ failed logins from same IP in 5 minutes" → Brute force
- "User accessing file share at 2 AM" → Anomalous behavior
- "Process execution from temp directory" → Potential malware
- "Outbound connection to known malicious IP" → C2 communication

### Alert Triage Process

1. **Receive Alert:** SIEM generates alert
2. **Initial Review:** Check alert details, severity
3. **Investigation:** Query logs, check threat intel
4. **Decision:** False positive or real threat?
5. **Action:** Escalate, close, or document

---

## 5. EDR (Endpoint Detection & Response)

### What EDR Does

- **Monitors:** Processes, network connections, file activity, registry changes
- **Detects:** Malware, suspicious behavior, attacks
- **Responds:** Can isolate endpoints, kill processes, block network

### Major EDR Platforms

#### CrowdStrike Falcon

- **Market Leader:** Very popular in enterprise
- **Strengths:** Cloud-native, lightweight agent, good detection
- **SOC Use:** Investigate endpoint alerts, search for IOCs

#### SentinelOne

- **Strengths:** Strong AI/ML, good ransomware protection
- **SOC Use:** Endpoint investigations, threat hunting

#### Microsoft Defender for Endpoint

- **Strengths:** Good Microsoft integration, cost-effective
- **SOC Use:** Windows-focused environments

#### Carbon Black (VMware)

- **Strengths:** Good for VMware environments
- **SOC Use:** Endpoint monitoring

### EDR Alerts

- "Suspicious process execution"
- "Process injection detected"
- "Unusual network connection"
- "File modification in system directory"
- "Registry modification"

---

## 6. Firewalls & Network Security Tools

### Next-Gen Firewalls (NGFW)

- **Vendors:** Palo Alto, Fortinet, Check Point, Cisco
- **Features:** Application awareness, IPS, threat intelligence
- **SOC Role:** Review firewall logs, blocked connections

### Web Application Firewall (WAF)

- **Purpose:** Protects web applications
- **Vendors:** Cloudflare, AWS WAF, Azure WAF, F5
- **SOC Alert:** Blocked SQL injection, XSS attempts

### IDS/IPS

- **IDS:** Intrusion Detection System (monitors, alerts)
- **IPS:** Intrusion Prevention System (monitors, blocks)
- **Vendors:** Snort (open-source), Suricata, commercial solutions
- **SOC Use:** Network-based threat detection

---

## 7. Threat Intelligence Platforms

### What is Threat Intelligence?

- **IOCs:** Indicators of Compromise (IPs, domains, hashes)
- **TTPs:** Tactics, Techniques, Procedures (how attackers operate)
- **Context:** Who is attacking, why, what they want

### Threat Intel Sources

- **Commercial:** Recorded Future, ThreatConnect, Anomali
- **Open Source:** Abuse.ch, AlienVault OTX, MISP
- **Government:** CISA, FBI InfraGard

### How SOC Uses Threat Intel

1. **Enrichment:** Add threat intel to alerts (is IP known malicious?)
2. **Hunting:** Search for known IOCs in logs
3. **Blocking:** Add IOCs to firewall/blocklists
4. **Context:** Understand attack campaigns

---

## 8. Vulnerability Management Tools

### Vulnerability Scanners

- **Nessus:** Popular commercial scanner
- **OpenVAS:** Open-source alternative
- **Qualys:** Cloud-based scanning
- **Rapid7 InsightVM:** Vulnerability management platform

### How SOC Uses Vulnerability Data

- **Prioritization:** Focus on critical vulnerabilities
- **Correlation:** Link exploits to vulnerability scans
- **Verification:** Check if patches were applied

---

## 9. Email Security Tools

### Email Security Gateways

- **Proofpoint:** Market leader
- **Mimecast:** Strong email security
- **Microsoft Defender for Office 365:** For Microsoft 365
- **Barracuda:** Mid-market option

### SOC Alerts from Email Security

- "Malicious email blocked"
- "Phishing email detected"
- "Email with malicious attachment"
- "Suspicious link in email"

### Investigation Steps

1. Check email headers
2. Analyze attachment (sandbox)
3. Check if user clicked link
4. Review user's email activity
5. Check if credentials were entered

---

## 10. Cloud Security Tools

### AWS Security

- **CloudTrail:** API logging
- **GuardDuty:** Threat detection
- **Security Hub:** Centralized security findings
- **VPC Flow Logs:** Network traffic logs

### Azure Security

- **Azure Monitor:** Logging and monitoring
- **Azure Security Center:** Security management
- **Azure Sentinel:** SIEM (covered above)
- **Activity Logs:** Azure resource activity

### GCP Security

- **Cloud Audit Logs:** GCP API logging
- **Security Command Center:** Security management
- **VPC Flow Logs:** Network traffic

**SOC Note:** Cloud security is growing. Know basics of cloud logging.

---

## 11. Security Tool Integration

### How Tools Work Together

```
Firewall → SIEM → Analyst
EDR → SIEM → Analyst
Email Gateway → SIEM → Analyst
```

- **SIEM is Central:** Most tools send logs to SIEM
- **Correlation:** SIEM correlates events from multiple tools
- **Single View:** Analyst sees everything in SIEM

### Integration Challenges

- **Log Formats:** Different tools use different formats
- **Parsing:** SIEM must parse different log types
- **Volume:** Large amounts of data
- **False Positives:** Many alerts, few real threats

---

## 12. Practical SIEM Usage

### Common SIEM Tasks

#### Search for Failed Logins

```
Splunk: index=security EventCode=4625 | stats count by src_ip
QRadar: SELECT sourceip, COUNT(*) FROM events WHERE eventname='Failed Login' GROUP BY sourceip
Sentinel: SecurityEvent | where EventID == 4625 | summarize count() by IPAddress
```

#### Find Unusual Outbound Connections

```
Splunk: index=network action=allowed dst_ip=* | stats count by dst_ip | sort -count
```

#### Track User Activity

```
Splunk: index=security user="john.doe" | stats count by action, src_ip
```

#### Correlate Events

```
Splunk:
index=security (EventCode=4624 OR EventCode=4625) src_ip=192.168.1.100
| stats count by EventCode, user
```

### Alert Investigation Workflow

1. **Open Alert:** Review details, severity, time
2. **Check Context:** What happened before/after?
3. **Query Logs:** Search for related events
4. **Threat Intel:** Is IOC known malicious?
5. **Endpoint Check:** Review EDR for that host
6. **Network Check:** Review firewall/proxy logs
7. **Decision:** False positive or escalate?

---

## 13. Tool Selection for SOC

### Factors to Consider

- **Budget:** Commercial vs. open-source
- **Scale:** Data volume, number of sources
- **Integration:** What tools do you already have?
- **Skills:** Team's expertise
- **Compliance:** Regulatory requirements

### Common Tool Stacks

- **Enterprise:** Splunk + CrowdStrike + Palo Alto
- **Mid-Market:** QRadar + SentinelOne + Fortinet
- **Microsoft Shop:** Sentinel + Defender for Endpoint + Azure
- **Budget-Conscious:** ELK Stack + Wazuh + pfSense

---

## 14. Practical Exercise

### Scenario

SIEM Alert: "Multiple failed SSH login attempts"

**Investigation Steps:**

1. Open alert in SIEM, note source IP and target host
2. Query SIEM for all events from that IP in last 24 hours
3. Check threat intel: Is IP known malicious?
4. Check EDR: Any suspicious activity on target host?
5. Check firewall: Are connections from that IP still allowed?
6. Review successful logins: Did attacker eventually succeed?
7. Document findings and recommend action (block IP, investigate host)

**Tools Used:**

- SIEM (alert source)
- Threat intel platform
- EDR console
- Firewall management

---

## 📝 Key Takeaways

✅ SIEM = central tool for SOC analysts
✅ Know at least one SIEM well (Splunk most common)
✅ EDR provides endpoint visibility
✅ Firewalls, email security, cloud tools all feed SIEM
✅ Threat intel enriches alerts
✅ Tool integration is critical
✅ Practice SIEM queries daily

---

## 🔗 Next Module

**Module 05:** Threat Detection & Analysis - Detection rules, threat hunting, IOC analysis
