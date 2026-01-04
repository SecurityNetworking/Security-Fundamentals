# Module 08: Log Analysis

## 🎯 Learning Objectives

- Understand different log types and formats
- Learn how to read and interpret logs
- Know log correlation techniques
- Master log analysis for investigations

---

## 1. Log Fundamentals

### What are Logs?

**Logs =** Records of events that occurred in systems, applications, or networks

### Why Logs Matter for SOC

- **Detection:** Identify security events
- **Investigation:** Understand what happened
- **Forensics:** Evidence for investigations
- **Compliance:** Required for many regulations
- **Audit:** Track user and system activity

### Log Characteristics

- **Timestamp:** When event occurred
- **Source:** What system/application generated log
- **Event Type:** What happened (login, file access, etc.)
- **Details:** Additional information (user, IP, action)

---

## 2. Common Log Types

### Authentication Logs

- **Windows:** Security Event Log (Event ID 4624, 4625)
- **Linux:** /var/log/auth.log, /var/log/secure
- **Active Directory:** Authentication events
- **SOC Use:** Track logins, failed attempts, privilege escalation

### Network Logs

- **Firewall:** Allowed/blocked connections
- **Proxy:** Web traffic (URLs, domains)
- **DNS:** DNS queries and responses
- **NetFlow:** Network flow statistics
- **SOC Use:** Track network connections, C2, data exfiltration

### System Logs

- **Windows:** System Event Log, Application Log
- **Linux:** /var/log/syslog, /var/log/messages
- **SOC Use:** System events, service status, errors

### Application Logs

- **Web Servers:** Apache, IIS, Nginx access logs
- **Databases:** SQL Server, MySQL audit logs
- **Email:** Exchange, Office 365 logs
- **SOC Use:** Application-specific security events

### Security Tool Logs

- **SIEM:** Aggregated logs from all sources
- **EDR:** Endpoint activity, detections
- **IDS/IPS:** Intrusion detection/prevention events
- **SOC Use:** Primary source for security monitoring

---

## 3. Log Formats

### Syslog (Linux/Network Devices)

```
Jan 15 10:30:45 server01 sshd[1234]: Failed password for user from 192.168.1.100
```

- **Format:** Timestamp Hostname Service[PID]: Message
- **Common:** Linux, network devices, firewalls

### Windows Event Log

```
Event ID: 4625
Time: 2024-01-15 10:30:45
Source: Microsoft-Windows-Security-Auditing
User: N/A
Computer: WIN-SERVER01
Description: An account failed to log on.
  Account Name: admin
  Account Domain: CORP
  Logon Type: 3
  Source Network Address: 192.168.1.100
```

- **Format:** Structured XML/structured data
- **Fields:** Event ID, timestamp, source, details

### JSON Logs

```json
{
  "timestamp": "2024-01-15T10:30:45Z",
  "source_ip": "192.168.1.100",
  "destination_ip": "10.0.0.50",
  "action": "allowed",
  "protocol": "TCP",
  "port": 443
}
```

- **Format:** Structured JSON
- **Common:** Modern applications, APIs, cloud services

### CSV/TSV Logs

```
2024-01-15 10:30:45,192.168.1.100,10.0.0.50,443,TCP,allowed
```

- **Format:** Comma/tab-separated values
- **Common:** Exports, reports

---

## 4. Reading Windows Event Logs

### Critical Event IDs

#### Authentication Events

- **4624:** Successful logon
  - **Fields:** Account Name, Logon Type, Source Network Address
  - **SOC Use:** Track successful logins, lateral movement
- **4625:** Failed logon attempt
  - **Fields:** Account Name, Failure Reason, Source Network Address
  - **SOC Use:** Detect brute force attacks
- **4648:** Logon with explicit credentials
  - **Fields:** Account Name, Target Server
  - **SOC Use:** Track credential usage, lateral movement
- **4672:** Special privileges assigned
  - **Fields:** Account Name, Privileges
  - **SOC Use:** Detect privilege escalation

#### Process Events

- **4688:** New process created
  - **Fields:** Process Name, Command Line, Parent Process
  - **SOC Use:** Track process execution, malware
- **4689:** Process exited
  - **Fields:** Process Name, Exit Code
  - **SOC Use:** Track process lifecycle

#### Account Management

- **4720:** User account created
- **4728:** User added to security-enabled group
- **4732:** User added to local group
- **SOC Use:** Detect unauthorized account changes

#### Other Important

- **7045:** Service installed
- **1102:** Security log cleared (RED FLAG!)
- **SOC Use:** Detect log tampering, persistence

### Analyzing Windows Logs

1. **Filter by Event ID:** Focus on security events
2. **Time Range:** Narrow to incident timeframe
3. **User/Computer:** Filter by specific user or host
4. **Correlate:** Link related events

---

## 5. Reading Linux Logs

### Authentication Logs

**Location:** /var/log/auth.log (Debian/Ubuntu) or /var/log/secure (RHEL/CentOS)

#### Failed SSH Login

```
Jan 15 10:30:45 server01 sshd[1234]: Failed password for user from 192.168.1.100 port 54321 ssh2
```

- **What:** Failed password attempt
- **Fields:** Timestamp, hostname, service, message
- **SOC Use:** Detect brute force attacks

#### Successful SSH Login

```
Jan 15 10:31:20 server01 sshd[1234]: Accepted publickey for user from 192.168.1.100 port 54321 ssh2
```

- **What:** Successful login
- **SOC Use:** Track access, verify legitimate

#### Sudo Usage

```
Jan 15 10:32:10 server01 sudo: user : TTY=pts/0 ; PWD=/home/user ; USER=root ; COMMAND=/usr/bin/apt update
```

- **What:** User executed command with sudo
- **Fields:** User, command, target user (root)
- **SOC Use:** Track privilege escalation

### System Logs

**Location:** /var/log/syslog or /var/log/messages

#### Process Execution

```
Jan 15 10:33:00 server01 systemd[1]: Started /usr/bin/python3 /tmp/suspicious.py
```

- **What:** Process started
- **SOC Use:** Track process execution, malware

### Analyzing Linux Logs

1. **grep:** Search for keywords
   ```bash
   grep "Failed password" /var/log/auth.log
   ```
2. **Time Filtering:** Filter by date/time
   ```bash
   grep "2024-01-15" /var/log/syslog
   ```
3. **User Tracking:** Track specific user
   ```bash
   grep "user" /var/log/auth.log
   ```

---

## 6. Network Log Analysis

### Firewall Logs

**Format:** Varies by vendor, but typically includes:

- Timestamp
- Source IP, Destination IP
- Source Port, Destination Port
- Protocol (TCP, UDP, ICMP)
- Action (allowed, blocked, denied)

**Example:**

```
2024-01-15 10:30:45,192.168.1.100,203.0.113.10,54321,4444,TCP,blocked
```

**SOC Analysis:**

- **Blocked Connections:** Why blocked? (port scan, malicious IP?)
- **Allowed Connections:** Unusual destinations? (C2 servers?)
- **Volume:** High volume = DDoS or scanning?

### Proxy Logs

**Format:** Typically includes:

- Timestamp
- Source IP
- Destination URL/domain
- Method (GET, POST)
- Status code (200, 403, etc.)
- User agent

**Example:**

```
2024-01-15 10:30:45,192.168.1.100,GET,https://malicious-site.com/payload.exe,200,Chrome/91.0
```

**SOC Analysis:**

- **Malicious Domains:** Known bad domains?
- **Suspicious Downloads:** .exe, .zip from unknown sites?
- **User Agents:** Malicious tools, botnets?

### DNS Logs

**Format:** Typically includes:

- Timestamp
- Source IP
- Query (domain name)
- Response (IP address)
- Record type (A, AAAA, MX, etc.)

**Example:**

```
2024-01-15 10:30:45,192.168.1.100,malicious-c2.com,203.0.113.10,A
```

**SOC Analysis:**

- **Malicious Domains:** Known C2 domains?
- **Unusual Queries:** Random subdomains (DGA)?
- **Volume:** High query volume = DNS tunneling?

---

## 7. Log Correlation

### What is Correlation?

**Linking related events** across different logs/systems to understand full picture

### Correlation Techniques

#### Time-Based Correlation

- **Same Timeframe:** Events around same time are related
- **Example:** Failed login (10:30) → Successful login (10:31) → File access (10:32)
- **SOC Use:** Build timeline of attack

#### User-Based Correlation

- **Same User:** All activity by specific user
- **Example:** User login → Process execution → Network connection → File access
- **SOC Use:** Track user activity, insider threats

#### Host-Based Correlation

- **Same Host:** All activity on specific host
- **Example:** Network connection → Process execution → File modification
- **SOC Use:** Understand host compromise

#### IP-Based Correlation

- **Same IP:** All activity from/to specific IP
- **Example:** Firewall log → Proxy log → DNS log (all from same IP)
- **SOC Use:** Track attacker activity

#### Event-Based Correlation

- **Related Events:** Events that logically relate
- **Example:** Failed login → Account lockout → Password reset
- **SOC Use:** Understand attack progression

### Correlation Example

**Scenario:** Suspicious activity alert

**Correlation Steps:**

1. **Start with Alert:** Failed login from IP 192.168.1.100
2. **Check Firewall:** Connections from 192.168.1.100
3. **Check DNS:** DNS queries from affected host
4. **Check EDR:** Process execution on affected host
5. **Check Authentication:** Other login attempts from same IP
6. **Build Timeline:** Chronological sequence of events

---

## 8. Log Analysis Tools

### SIEM (Primary Tool)

- **Splunk:** Powerful search, good for large volumes
- **QRadar:** Good correlation engine
- **Sentinel:** Cloud-native, Microsoft integration
- **SOC Use:** Centralized log analysis, correlation

### Command-Line Tools (Linux)

- **grep:** Search for text patterns
- **awk:** Text processing
- **sed:** Text editing
- **sort/uniq:** Sort and find unique values
- **SOC Use:** Quick log analysis, one-off searches

### Log Viewers

- **Windows Event Viewer:** Native Windows tool
- **Log Parser:** Microsoft tool for Windows logs
- **SOC Use:** Quick log viewing, basic analysis

### Specialized Tools

- **Wireshark:** Network packet analysis
- **Volatility:** Memory forensics
- **SOC Use:** Deep analysis, forensics

---

## 9. Common Log Analysis Patterns

### Brute Force Attack

**Pattern:** Multiple failed logins from same IP

```
Windows: Many Event ID 4625 from same source IP
Linux: Multiple "Failed password" from same IP
```

**Analysis:**

- Count failed attempts
- Check if successful login occurred
- Identify target username
- Check if account was locked

### Lateral Movement

**Pattern:** User logging into multiple systems

```
Windows: Event ID 4624 on multiple hosts, same user
Linux: Successful SSH logins to multiple hosts
```

**Analysis:**

- Track user across systems
- Check for privilege escalation
- Identify accessed resources

### Data Exfiltration

**Pattern:** Large outbound data transfers

```
Firewall: Large data transfer to external IP
Proxy: Large file uploads to external sites
```

**Analysis:**

- Identify data volume
- Check destination (known malicious?)
- Identify source (what data?)
- Check timing (off-hours?)

### Malware Execution

**Pattern:** Suspicious process execution

```
Windows: Event ID 4688, process from temp directory
Linux: Process execution from /tmp
EDR: Suspicious process behavior
```

**Analysis:**

- Identify process name, path
- Check parent process
- Check network connections
- Check file modifications

---

## 10. Log Analysis Best Practices

### Start with Time

- **Narrow Timeframe:** Focus on incident timeframe
- **Expand if Needed:** Look before/after if needed
- **SOC Tip:** Most incidents happen in short timeframes

### Use Filters

- **Event ID:** Filter by specific event types
- **User/Host:** Filter by specific user or host
- **IP Address:** Filter by source/destination IP
- **SOC Tip:** Start broad, then narrow

### Correlate Events

- **Don't Look at One Log:** Check multiple log sources
- **Build Timeline:** Chronological sequence
- **SOC Tip:** One log tells part of story, correlation tells full story

### Document Findings

- **Take Notes:** Document what you find
- **Screenshots:** Capture important log entries
- **SOC Tip:** You'll need this for incident reports

### Verify with Multiple Sources

- **Don't Trust One Source:** Verify with other logs
- **Cross-Reference:** Check SIEM, EDR, firewall logs
- **SOC Tip:** False positives happen, verify before escalating

---

## 11. Log Analysis Queries (Examples)

### Find Failed Logins (Splunk)

```
index=windows EventCode=4625
| stats count by src_ip, user
| where count > 5
```

### Find Unusual Outbound Connections (Splunk)

```
index=firewall action=allowed dst_ip=*
| stats count by src_ip, dst_ip
| where count < 5 AND dst_ip != "10.*" AND dst_ip != "192.168.*"
```

### Find Process Execution from Temp (Splunk)

```
index=windows EventCode=4688
| search "*temp*" OR "*tmp*"
| stats count by ProcessName, ComputerName
```

### Find Lateral Movement (Splunk)

```
index=windows EventCode=4624
| stats count by user, ComputerName
| where count > 3
```

### Find DNS Queries to Suspicious Domain (Splunk)

```
index=dns query="*malicious*"
| stats count by src_ip, query
```

---

## 12. Practical Exercise

### Scenario

Alert: "Suspicious activity on host WIN-USER01"

**Investigation Steps:**

1. **Check Windows Event Logs:**

   - Filter: Computer = WIN-USER01, last 24 hours
   - Look for: Failed logins (4625), process execution (4688), account changes

2. **Check Network Logs:**

   - Filter: Source IP = WIN-USER01 IP
   - Look for: Unusual destinations, high volume, known malicious IPs

3. **Check DNS Logs:**

   - Filter: Source IP = WIN-USER01 IP
   - Look for: Suspicious domains, high query volume

4. **Check EDR:**

   - Filter: Host = WIN-USER01
   - Look for: Suspicious processes, file modifications, network connections

5. **Correlate:**

   - Build timeline of events
   - Identify attack chain
   - Determine if real threat or false positive

6. **Document:**
   - Findings, timeline, IOCs
   - Recommendation (escalate or close)

---

## 📝 Key Takeaways

✅ Logs are records of events (authentication, network, system, application)
✅ Know log formats: Syslog, Windows Event Log, JSON
✅ Critical Windows Event IDs: 4624, 4625, 4688, 1102
✅ Linux logs: /var/log/auth.log, /var/log/secure
✅ Correlation: Link related events across logs
✅ Analysis patterns: Brute force, lateral movement, data exfiltration
✅ Use filters, narrow timeframe, correlate, document

---

## 🔗 Next Module

**Module 09:** Security Frameworks - NIST, MITRE ATT&CK, CIS Controls
