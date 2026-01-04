# Module 03: OS Security (Windows & Linux)

## 🎯 Learning Objectives

- Understand Windows security architecture
- Learn Linux security fundamentals
- Know how to analyze OS logs
- Understand common OS-level attacks

---

## 1. Windows Security Architecture

### Windows Security Components

#### Active Directory (AD)

- **Purpose:** Centralized user/computer management
- **Components:**
  - **Domain Controller (DC):** Manages authentication
  - **Domain:** Group of computers/users
  - **Forest:** Collection of domains
- **SOC Role:** Monitor AD logs for suspicious logins, privilege escalations

#### Windows Event Logs

- **Security Log:** Authentication, authorization, policy changes
- **System Log:** System events, driver issues
- **Application Log:** Application-specific events
- **SOC Analyst:** Security log is your primary source

#### Windows Services

- **Purpose:** Background processes
- **Security:** Disable unnecessary services (attack surface reduction)
- **SOC Note:** Malware often creates services for persistence

#### Windows Registry

- **Purpose:** Configuration database
- **Security:** Malware modifies registry for persistence
- **Common Keys:**
  - `HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\Run` (startup)
  - `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run`

---

## 2. Windows Authentication & Authorization

### Authentication Methods

- **NTLM:** Legacy (still used internally)
- **Kerberos:** Modern (ticket-based, more secure)
- **SOC Note:** Monitor for NTLM usage (potential downgrade attack)

### Authorization

- **Access Control Lists (ACLs):** File/folder permissions
- **User Rights:** What users can do (log on locally, change time, etc.)
- **Privileges:** Admin rights, service accounts

### Account Types

- **Local Accounts:** Machine-specific
- **Domain Accounts:** Managed by AD
- **Service Accounts:** For services/applications
- **SOC Alert:** Service account used for interactive login = suspicious

---

## 3. Windows Event IDs (Critical for SOC)

### Authentication Events

- **4624:** Successful logon
- **4625:** Failed logon attempt
- **4648:** Logon with explicit credentials
- **4672:** Special privileges assigned
- **SOC Use:** Track brute force (many 4625), privilege escalation (4672)

### Account Management

- **4720:** User account created
- **4728:** User added to security-enabled group
- **4732:** User added to local group
- **SOC Alert:** Unauthorized account creation/modification

### Process Events

- **4688:** New process created
- **4689:** Process exited
- **SOC Use:** Track what processes run (malware execution)

### Network Events

- **5156:** Windows Firewall allowed connection
- **5157:** Windows Firewall blocked connection
- **SOC Use:** Monitor firewall activity

### Other Important

- **7045:** Service installed
- **1102:** Security log cleared (red flag!)
- **SOC Alert:** Log clearing = attacker covering tracks

**Interview Tip:** Know Event ID 4624, 4625, 4688, 1102. Common in interviews.

---

## 4. Windows Security Tools (Built-in)

### PowerShell

- **Purpose:** Command-line automation
- **Security:** Attackers use it (living off the land)
- **SOC Note:** Monitor PowerShell execution (often used by malware)

### Windows Defender

- **Purpose:** Built-in antivirus
- **SOC Integration:** EDR solutions (CrowdStrike, SentinelOne) replace/enhance it

### Windows Firewall

- **Purpose:** Host-based firewall
- **SOC Role:** Review firewall logs

### Task Manager / Process Explorer

- **Purpose:** View running processes
- **SOC Use:** Identify suspicious processes

---

## 5. Linux Security Fundamentals

### File Permissions

```
-rwxrwxrwx
-  rwx  rwx  rwx
   |    |    |
   |    |    └─ Others (read, write, execute)
   |    └────── Group (read, write, execute)
   └─────────── Owner (read, write, execute)
```

- **Read (r):** 4
- **Write (w):** 2
- **Execute (x):** 1
- **Example:** `chmod 755` = rwxr-xr-x (owner: full, group/others: read+execute)

### User Management

- **Root:** Superuser (UID 0)
- **Regular Users:** UID 1000+
- **Service Accounts:** UID < 1000
- **SOC Alert:** Unauthorized root access, new users

### Sudo (Superuser Do)

- **Purpose:** Execute commands as another user (usually root)
- **Security:** Logs all sudo usage
- **SOC Note:** Monitor sudo logs for privilege escalation

---

## 6. Linux Logs (Critical for SOC)

### Syslog Locations

- **/var/log/auth.log** (Debian/Ubuntu): Authentication events
- **/var/log/secure** (RHEL/CentOS): Authentication events
- **/var/log/syslog**: System messages
- **/var/log/messages**: General system logs

### Important Log Entries

- **Failed SSH logins:** `Failed password for user from IP`
- **Successful logins:** `Accepted password for user from IP`
- **Sudo usage:** `user : TTY=pts/0 ; PWD=/home/user ; USER=root ; COMMAND=/usr/bin/apt update`
- **SOC Use:** Track brute force, privilege escalation

### Log Rotation

- **logrotate:** Manages log file rotation
- **Purpose:** Prevents logs from filling disk
- **SOC Note:** Missing logs = potential tampering

---

## 7. Linux Security Tools

### SSH (Secure Shell)

- **Purpose:** Remote access
- **Security:** Use key-based auth, disable password auth
- **SOC Alert:** Failed SSH attempts = brute force

### iptables/firewalld

- **Purpose:** Linux firewall
- **SOC Role:** Review firewall rules and logs

### SELinux/AppArmor

- **Purpose:** Mandatory access control (MAC)
- **Security:** Restricts what processes can do
- **SOC Note:** Disabled SELinux = security risk

### Auditd (Linux Auditing)

- **Purpose:** System call auditing
- **Logs:** File access, process execution, network connections
- **SOC Use:** Track what users/processes do

---

## 8. Common OS-Level Attacks

### Windows Attacks

#### Pass-the-Hash

- **What:** Steal NTLM hash, use it to authenticate
- **Detection:** Monitor for unusual authentication patterns
- **Mitigation:** Disable NTLM, use Kerberos

#### DLL Hijacking

- **What:** Replace legitimate DLL with malicious one
- **Detection:** Monitor DLL loads, file integrity
- **Mitigation:** Code signing, secure DLL search order

#### Scheduled Tasks

- **What:** Malware creates scheduled tasks for persistence
- **Detection:** Monitor scheduled task creation (Event ID 4698)
- **Mitigation:** Restrict who can create tasks

#### WMI (Windows Management Instrumentation)

- **What:** Attackers use WMI for persistence, execution
- **Detection:** Monitor WMI event logs
- **SOC Alert:** Unusual WMI activity

### Linux Attacks

#### SSH Brute Force

- **What:** Automated password guessing
- **Detection:** Multiple failed login attempts
- **Mitigation:** Fail2ban, key-based auth, rate limiting

#### Privilege Escalation

- **What:** Gain root access from regular user
- **Detection:** Monitor sudo usage, setuid binaries
- **Mitigation:** Least privilege, regular patching

#### Cron Job Abuse

- **What:** Malware adds cron jobs for persistence
- **Detection:** Monitor /etc/crontab, /var/spool/cron
- **Mitigation:** Restrict cron access

---

## 9. OS Hardening (Security Best Practices)

### Windows Hardening

- Disable unnecessary services
- Enable Windows Firewall
- Keep Windows updated
- Use least privilege
- Enable Windows Defender (or EDR)
- Disable default accounts
- Enable audit logging

### Linux Hardening

- Disable root SSH login
- Use key-based SSH auth
- Keep system updated (`apt update && apt upgrade`)
- Use firewall (iptables/firewalld)
- Disable unnecessary services
- Use SELinux/AppArmor
- Regular security audits

---

## 10. Log Analysis in SOC

### Windows Log Analysis

1. **Filter by Event ID:** Focus on security events (4624, 4625, 4688)
2. **Time Correlation:** Look for events around alert time
3. **User Correlation:** Track specific user activity
4. **Process Tracking:** Follow process execution chain
5. **Network Correlation:** Match with network logs

### Linux Log Analysis

1. **grep for keywords:** `grep "Failed password" /var/log/auth.log`
2. **Time filtering:** `grep "2024-01-15" /var/log/syslog`
3. **User tracking:** `grep "user" /var/log/auth.log`
4. **Sudo monitoring:** `grep "sudo" /var/log/auth.log`

### Common Patterns

- **Brute Force:** Many failed logins from same IP
- **Privilege Escalation:** Regular user → admin/root
- **Lateral Movement:** User logging into multiple systems
- **Data Access:** Unusual file access patterns

---

## 11. EDR (Endpoint Detection & Response)

### What EDR Does

- Monitors endpoints (workstations, servers)
- Detects suspicious behavior
- Provides visibility into processes, network, file activity
- Can isolate/quarantine endpoints

### Popular EDR Tools

- **CrowdStrike Falcon:** Market leader
- **SentinelOne:** Strong AI/ML detection
- **Microsoft Defender for Endpoint:** Good for Microsoft shops
- **Carbon Black:** VMware-owned
- **SOC Role:** Investigate EDR alerts, analyze endpoint data

### EDR Alerts You'll See

- "Suspicious process execution"
- "Unusual network connection"
- "File modification in system directory"
- "Process injection detected"

---

## 12. Practical Exercise

### Scenario

Alert: "Multiple failed logon attempts on Windows server"

**Investigation Steps:**

1. Check Security Event Log for Event ID 4625 (failed logins)
2. Identify source IP and target username
3. Check if IP is known malicious (threat intel)
4. Review successful logins (Event ID 4624) around same time
5. Check if account was locked out
6. Review network logs for connections from that IP
7. Check EDR for any process execution from that user

**Documentation:**

- IP address
- Username targeted
- Time range
- Number of attempts
- Outcome (blocked, account locked, etc.)

---

## 📝 Key Takeaways

✅ Windows Event IDs: 4624, 4625, 4688, 1102 (must know)
✅ Linux logs: /var/log/auth.log, /var/log/secure
✅ Monitor authentication, privilege escalation, process execution
✅ EDR tools provide endpoint visibility
✅ OS hardening reduces attack surface
✅ Log analysis = core SOC skill

---

## 🔗 Next Module

**Module 04:** SIEM and Security Tools - Splunk, QRadar, Sentinel, EDR
