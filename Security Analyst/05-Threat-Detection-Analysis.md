# Module 05: Threat Detection & Analysis

## 🎯 Learning Objectives

- Understand threat detection methodologies
- Learn how to analyze security alerts
- Know threat hunting techniques
- Understand IOC analysis and enrichment

---

## 1. Threat Detection Fundamentals

### Detection Types

#### Signature-Based Detection

- **What:** Matches known attack patterns
- **Example:** Specific malware hash, known malicious IP
- **Pros:** Low false positives, fast
- **Cons:** Misses new/unknown threats
- **SOC Use:** First line of defense, quick identification

#### Anomaly-Based Detection

- **What:** Identifies unusual behavior
- **Example:** User logging in at 2 AM, unusual data transfer
- **Pros:** Catches unknown threats
- **Cons:** Higher false positives
- **SOC Use:** UEBA (User Entity Behavior Analytics)

#### Behavioral Detection

- **What:** Learns normal behavior, flags deviations
- **Example:** User accessing new file share, unusual process execution
- **Pros:** Adaptive, catches insider threats
- **Cons:** Requires baseline, tuning needed
- **SOC Use:** Advanced threat detection

#### Heuristic Detection

- **What:** Uses rules/patterns to identify suspicious activity
- **Example:** Process from temp directory, encoded PowerShell
- **Pros:** Catches variants of known attacks
- **Cons:** Can be bypassed
- **SOC Use:** Detection rules in SIEM

---

## 2. Detection Rules & Logic

### Rule Components

1. **Trigger:** What event starts the rule
2. **Conditions:** What must be true (AND/OR logic)
3. **Time Window:** How long to look back
4. **Threshold:** How many events needed
5. **Action:** Alert, block, or log

### Example Detection Rule

```
Rule: Brute Force Detection
Trigger: Failed login attempt
Conditions:
  - Same source IP
  - Same target user/host
  - Within 5 minutes
Threshold: 5+ failed attempts
Action: Generate high-severity alert
```

### Rule Tuning

- **False Positives:** Adjust thresholds, refine conditions
- **False Negatives:** Lower thresholds, add conditions
- **Performance:** Optimize queries, limit time windows
- **SOC Task:** Continuously tune rules based on results

---

## 3. Alert Triage Process

### Triage Steps

1. **Receive Alert:** SIEM/EDR generates alert
2. **Initial Assessment:** Severity, source, time
3. **Context Gathering:** Related events, threat intel
4. **Investigation:** Deep dive into logs, endpoints
5. **Decision:** False positive, true positive, or needs more info
6. **Action:** Close, escalate, or document

### Alert Severity Levels

- **Critical:** Active breach, data exfiltration, ransomware
- **High:** Successful attack, privilege escalation
- **Medium:** Suspicious activity, potential threat
- **Low:** Informational, minor anomalies

### Triage Questions

- What happened? (Event details)
- When did it happen? (Timeline)
- Who/what was involved? (User, host, IP)
- Where did it come from? (Source IP, location)
- Why is it suspicious? (Context, threat intel)
- What's the impact? (Data, systems, users)

---

## 4. IOC (Indicator of Compromise) Analysis

### What are IOCs?

**IOC = Indicator of Compromise** - Evidence of security breach

### IOC Types

#### Network IOCs

- **IP Addresses:** Malicious C2 servers, scanning IPs
- **Domains:** Malicious domains, typosquatting
- **URLs:** Phishing links, malware download sites
- **User Agents:** Malicious tools, botnets

#### Host IOCs

- **File Hashes:** MD5, SHA-1, SHA-256 of malicious files
- **File Names:** Malware filenames, suspicious names
- **Registry Keys:** Persistence mechanisms
- **Process Names:** Malicious processes

#### Behavioral IOCs

- **TTPs:** Tactics, Techniques, Procedures
- **Patterns:** Unusual network traffic, file access
- **Timing:** Off-hours activity, rapid execution

### IOC Analysis Process

1. **Receive IOC:** From threat intel, alert, investigation
2. **Enrich:** Check threat intel feeds, reputation services
3. **Search:** Hunt for IOC in logs (SIEM, EDR)
4. **Correlate:** Find related events, timeline
5. **Assess:** Determine if IOC is present in environment
6. **Respond:** Block IOC, investigate affected systems

### IOC Enrichment Tools

- **VirusTotal:** File hash, URL, IP reputation
- **AbuseIPDB:** IP reputation
- **URLhaus:** Malicious URL database
- **ThreatConnect:** Commercial threat intel platform
- **AlienVault OTX:** Open threat intelligence

---

## 5. Threat Hunting

### What is Threat Hunting?

**Proactive search for threats** (not waiting for alerts)

### Hunting vs. Alerting

- **Alerting:** Reactive (respond to alerts)
- **Hunting:** Proactive (search for threats)
- **SOC Role:** Both - respond to alerts AND hunt for threats

### Hunting Methodologies

#### Hypothesis-Based Hunting

1. **Form Hypothesis:** "APT group X uses technique Y"
2. **Create Query:** Search for technique Y in logs
3. **Analyze Results:** Review findings
4. **Refine:** Adjust query, search more
5. **Document:** Findings, new detection rules

#### IOC-Based Hunting

1. **Get IOCs:** From threat intel, reports
2. **Search Environment:** Hunt for IOCs in logs
3. **Investigate Matches:** Deep dive on findings
4. **Expand:** Look for related activity

#### Anomaly-Based Hunting

1. **Identify Baseline:** Normal behavior
2. **Find Anomalies:** Deviations from baseline
3. **Investigate:** Why is it anomalous?
4. **Determine:** Threat or benign?

### Common Hunting Queries

#### Find PowerShell Execution

```
Splunk: index=windows EventCode=4688 Process="powershell.exe"
```

#### Find Unusual Outbound Connections

```
Splunk: index=network action=allowed dst_ip=* | stats count by src_ip, dst_ip | where count < 5
```

#### Find File Execution from Temp

```
Splunk: index=windows Process="*.exe" | search "*temp*" OR "*tmp*"
```

#### Find Lateral Movement

```
Splunk: index=windows EventCode=4624 | stats count by src_ip, dst_ip | where count > 10
```

---

## 6. Attack Chain Analysis

### Cyber Kill Chain (Lockheed Martin)

1. **Reconnaissance:** Gathering information
2. **Weaponization:** Creating malware
3. **Delivery:** Sending malware (email, USB, etc.)
4. **Exploitation:** Exploiting vulnerability
5. **Installation:** Installing malware
6. **Command & Control (C2):** Establishing communication
7. **Actions on Objectives:** Data theft, destruction, etc.

**SOC Use:** Understand where attacker is in kill chain, respond accordingly

### MITRE ATT&CK Framework

- **Tactics:** High-level goals (Initial Access, Execution, Persistence)
- **Techniques:** How tactics are achieved
- **Procedures:** Specific implementations
- **SOC Use:** Map alerts to ATT&CK, understand attack patterns

### Common ATT&CK Techniques

- **T1078:** Valid Accounts (using legitimate credentials)
- **T1055:** Process Injection (injecting into legitimate process)
- **T1021:** Remote Services (RDP, SSH, SMB)
- **T1566:** Phishing (initial access)
- **T1071:** Application Layer Protocol (C2 communication)

**Interview Tip:** Know MITRE ATT&CK. Very common in interviews.

---

## 7. Malware Analysis Basics

### Static Analysis

- **What:** Analyze file without executing
- **Tools:** VirusTotal, strings, file hashes
- **SOC Use:** Quick triage, IOC extraction

### Dynamic Analysis

- **What:** Execute in sandbox, observe behavior
- **Tools:** Any.run, Cuckoo Sandbox, Joe Sandbox
- **SOC Use:** Understand malware behavior, extract IOCs

### Indicators to Look For

- **Network:** C2 IPs, domains, ports
- **File System:** Files created, modified
- **Registry:** Keys created, modified (Windows)
- **Processes:** Processes spawned
- **Behavior:** Data exfiltration, encryption (ransomware)

### SOC Analyst Role

- **Not Deep Malware Analysis:** That's for malware analysts
- **Triage:** Determine if file is malicious
- **IOC Extraction:** Pull IOCs for hunting
- **Impact Assessment:** What did malware do?

---

## 8. Log Analysis Techniques

### Time-Based Analysis

- **Timeline:** Build timeline of events
- **Correlation:** Link events by time
- **SOC Use:** Understand attack progression

### User-Based Analysis

- **Track User:** All activity by specific user
- **Anomalies:** Unusual user behavior
- **SOC Use:** Insider threat detection, account compromise

### Host-Based Analysis

- **Track Host:** All activity on specific host
- **Process Tree:** Process execution chain
- **SOC Use:** Malware investigation, lateral movement

### Network-Based Analysis

- **Traffic Patterns:** Unusual connections, volumes
- **Protocol Analysis:** Unusual protocols, ports
- **SOC Use:** C2 detection, data exfiltration

### Pattern Recognition

- **Beaconing:** Regular connections (every 60 seconds)
- **Data Staging:** Large data transfers before exfiltration
- **SOC Use:** Identify attack patterns

---

## 9. False Positive Management

### Why False Positives Happen

- **Overly Broad Rules:** Rules too sensitive
- **Legitimate Activity:** Looks suspicious but isn't
- **Misconfiguration:** Tools not configured correctly
- **Baseline Issues:** Don't know what's normal

### Reducing False Positives

1. **Tune Rules:** Adjust thresholds, refine conditions
2. **Whitelist:** Known good IPs, processes, users
3. **Context:** Add more context to rules
4. **Machine Learning:** Use ML to reduce FPs
5. **Feedback Loop:** Learn from closed alerts

### False Positive vs. True Positive

- **False Positive:** Alert that's not a real threat
- **True Positive:** Real security incident
- **SOC Challenge:** High false positive rate is common (80-90%)

---

## 10. Threat Intelligence Integration

### How Threat Intel Helps

- **Enrichment:** Add context to alerts
- **Hunting:** Search for known IOCs
- **Blocking:** Add IOCs to blocklists
- **Context:** Understand attack campaigns

### Threat Intel Sources

- **Commercial:** Recorded Future, ThreatConnect, Anomali
- **Open Source:** Abuse.ch, AlienVault OTX, MISP
- **Government:** CISA, FBI InfraGard
- **Industry:** ISACs (Information Sharing and Analysis Centers)

### Using Threat Intel in SOC

1. **Alert Enrichment:** Is IP/domain known malicious?
2. **IOC Hunting:** Search for IOCs in environment
3. **Campaign Tracking:** Link alerts to known campaigns
4. **Proactive Blocking:** Block known malicious IOCs

---

## 11. Detection Rule Writing

### Rule Components

- **Name:** Descriptive name
- **Description:** What it detects
- **Logic:** Conditions, thresholds
- **Severity:** Alert severity level
- **Response:** What to do when triggered

### Example Rule (Pseudocode)

```
Rule Name: Suspicious PowerShell Execution
Description: Detects PowerShell with encoded commands
Trigger: Process execution
Conditions:
  - Process name = powershell.exe
  - Command line contains "-encodedcommand" OR "-enc"
  - NOT in whitelist
Severity: High
Response: Alert SOC analyst, collect process details
```

### Best Practices

- **Start Broad, Then Narrow:** Begin with broad detection, refine
- **Test Rules:** Test before deploying
- **Document:** Document what rule detects, why
- **Review Regularly:** Review rule effectiveness
- **Collaborate:** Get feedback from team

---

## 12. Practical Exercise

### Scenario

Threat Intel: "APT group using T1055 (Process Injection) with specific tool"

**Hunting Steps:**

1. **Research Technique:** Understand T1055, how it works
2. **Create Query:** Search for process injection indicators
   ```
   Splunk: index=windows EventCode=4688
   | search "CreateRemoteThread" OR "WriteProcessMemory"
   ```
3. **Review Results:** Analyze findings
4. **Investigate Matches:** Deep dive on suspicious processes
5. **Check EDR:** Review EDR for process injection alerts
6. **Correlate:** Look for related activity (network, file)
7. **Document:** Findings, IOCs, recommendations

**Outcome:** Either find nothing (good) or find suspicious activity (investigate)

---

## 📝 Key Takeaways

✅ Detection types: Signature, anomaly, behavioral, heuristic
✅ Alert triage: Assess, investigate, decide, act
✅ IOCs: Network, host, behavioral indicators
✅ Threat hunting: Proactive search for threats
✅ MITRE ATT&CK: Common framework, know it
✅ Log analysis: Time, user, host, network-based
✅ False positives: Common, need tuning
✅ Threat intel: Enriches alerts, enables hunting

---

## 🔗 Next Module

**Module 06:** Incident Response - IR lifecycle, containment, documentation
