# Module 06: Incident Response

## 🎯 Learning Objectives

- Understand incident response lifecycle
- Learn IR procedures and best practices
- Know how to contain and remediate incidents
- Understand documentation and reporting

---

## 1. Incident Response Fundamentals

### What is an Incident?

**Security incident =** Unauthorized access, data breach, malware infection, DDoS attack, or any security event that impacts confidentiality, integrity, or availability

### Incident vs. Event

- **Event:** Any observable occurrence (can be normal)
- **Incident:** Event that has negative security impact
- **SOC Role:** Determine if event is incident

### Types of Incidents

- **Malware:** Virus, trojan, ransomware
- **Unauthorized Access:** Hacked account, privilege escalation
- **Data Breach:** Data exfiltration, unauthorized access to data
- **DDoS:** Denial of service attack
- **Insider Threat:** Malicious insider activity
- **Phishing:** Successful phishing attack
- **Advanced Persistent Threat (APT):** Sophisticated, long-term attack

---

## 2. Incident Response Lifecycle (NIST)

### Phase 1: Preparation

**Goal:** Be ready to respond

#### Preparation Activities

- **IR Plan:** Documented procedures
- **IR Team:** Defined roles and responsibilities
- **Tools:** SIEM, EDR, forensics tools ready
- **Communication:** Contact lists, escalation procedures
- **Training:** Regular IR drills, tabletop exercises
- **Legal:** Know legal requirements (breach notification)

**SOC Analyst Role:** Know IR plan, your role, escalation procedures

### Phase 2: Detection & Analysis

**Goal:** Identify and understand incident

#### Detection Sources

- **SIEM Alerts:** Automated detection
- **EDR Alerts:** Endpoint detection
- **User Reports:** Users report suspicious activity
- **Threat Intel:** Known IOCs found
- **External:** Law enforcement, vendors notify you

#### Analysis Steps

1. **Initial Assessment:** What happened? When? Who/what affected?
2. **Severity Assessment:** How severe? (Critical, High, Medium, Low)
3. **Scope:** How many systems/users affected?
4. **Timeline:** When did it start? Is it ongoing?
5. **Impact:** What's the business impact?
6. **Attribution:** Who is the attacker? (if known)

**SOC Analyst Role:** This is YOUR primary role - detect and analyze

### Phase 3: Containment

**Goal:** Stop the incident from spreading

#### Containment Strategies

##### Short-Term Containment

- **Immediate:** Isolate affected systems
- **Quick Actions:** Disconnect from network, disable accounts
- **Goal:** Stop immediate threat
- **Trade-off:** May impact business operations

##### Long-Term Containment

- **Thorough:** Proper isolation, forensics
- **Actions:** Full system isolation, account suspension
- **Goal:** Complete containment
- **Consideration:** Business continuity

#### Containment Actions

- **Network:** Block IPs, isolate network segments
- **Endpoint:** Isolate/quarantine endpoints (EDR)
- **Accounts:** Disable compromised accounts
- **Services:** Shut down affected services
- **DNS:** Block malicious domains

**SOC Analyst Role:** Execute containment (or escalate to IR team)

### Phase 4: Eradication

**Goal:** Remove threat from environment

#### Eradication Steps

1. **Identify Root Cause:** How did attacker get in?
2. **Remove Malware:** Clean infected systems
3. **Patch Vulnerabilities:** Fix exploited vulnerabilities
4. **Change Credentials:** Reset compromised passwords
5. **Remove Persistence:** Delete backdoors, scheduled tasks
6. **Verify:** Confirm threat is removed

**SOC Analyst Role:** Assist with eradication, verify removal

### Phase 5: Recovery

**Goal:** Restore systems to normal operations

#### Recovery Steps

1. **Restore Systems:** From backups or rebuild
2. **Verify Security:** Ensure systems are secure
3. **Monitor:** Increased monitoring for recurrence
4. **Gradual Restoration:** Restore in phases
5. **User Communication:** Notify users, provide guidance

**SOC Analyst Role:** Monitor for recurrence, verify security

### Phase 6: Post-Incident Activity

**Goal:** Learn and improve

#### Activities

- **Lessons Learned:** What went well? What didn't?
- **Documentation:** Complete incident report
- **Improvements:** Update IR plan, detection rules
- **Training:** Train team on lessons learned
- **Metrics:** Track IR metrics (MTTR, MTTD)

**SOC Analyst Role:** Participate in lessons learned, document findings

---

## 3. Incident Severity Levels

### Critical

- **Examples:** Active data breach, ransomware, APT
- **Response Time:** Immediate (minutes)
- **Escalation:** CISO, executive team
- **Business Impact:** High

### High

- **Examples:** Successful malware infection, unauthorized access
- **Response Time:** Within 1 hour
- **Escalation:** Security manager, IR team
- **Business Impact:** Medium-High

### Medium

- **Examples:** Suspicious activity, potential threat
- **Response Time:** Within 4 hours
- **Escalation:** SOC lead
- **Business Impact:** Low-Medium

### Low

- **Examples:** False positives, minor anomalies
- **Response Time:** Within 24 hours
- **Escalation:** None (SOC handles)
- **Business Impact:** Minimal

---

## 4. IR Team Roles

### SOC Analyst (Tier 1)

- **Role:** Initial detection, triage, basic analysis
- **Actions:** Triage alerts, initial investigation, escalate

### SOC Analyst (Tier 2)

- **Role:** Deep analysis, threat hunting
- **Actions:** Advanced investigation, correlation, containment

### Incident Responder

- **Role:** Lead incident response
- **Actions:** Coordinate response, containment, eradication

### Forensics Analyst

- **Role:** Deep forensics investigation
- **Actions:** Disk imaging, memory analysis, timeline reconstruction

### Threat Intelligence Analyst

- **Role:** Provide threat context
- **Actions:** IOC research, attribution, campaign analysis

### Legal/Compliance

- **Role:** Legal requirements, breach notification
- **Actions:** Determine notification requirements, coordinate with legal

### Management

- **Role:** Decision making, business impact
- **Actions:** Approve containment actions, communicate to executives

---

## 5. Containment Strategies

### Network Containment

- **Firewall Rules:** Block malicious IPs, domains
- **Network Segmentation:** Isolate affected network segments
- **DNS Blocking:** Block malicious domains
- **Proxy Rules:** Block malicious URLs

### Endpoint Containment

- **EDR Isolation:** Quarantine endpoints (CrowdStrike, SentinelOne)
- **Disable Accounts:** Disable compromised user accounts
- **Kill Processes:** Terminate malicious processes
- **Block Execution:** Prevent further execution

### Service Containment

- **Shut Down Services:** Disable affected services
- **Disable Features:** Turn off vulnerable features
- **Access Control:** Restrict access to services

### Data Containment

- **Encrypt Data:** Encrypt sensitive data
- **Access Control:** Restrict data access
- **DLP:** Use DLP to prevent exfiltration

---

## 6. Evidence Collection

### Why Collect Evidence?

- **Investigation:** Understand what happened
- **Legal:** May need for legal proceedings
- **Lessons Learned:** Improve security
- **Compliance:** Regulatory requirements

### Types of Evidence

- **Logs:** SIEM logs, application logs, system logs
- **Network:** Packet captures, NetFlow data
- **Endpoint:** Memory dumps, disk images, process lists
- **Email:** Email headers, attachments
- **Screenshots:** Visual evidence

### Evidence Handling

- **Chain of Custody:** Document who handled evidence, when
- **Preservation:** Don't modify evidence
- **Documentation:** Document collection process
- **Storage:** Secure storage of evidence

**SOC Analyst Role:** Collect logs, screenshots, basic evidence (forensics team does deep forensics)

---

## 7. Communication During Incidents

### Internal Communication

- **IR Team:** Regular updates, status calls
- **Management:** Executive briefings, status reports
- **IT Team:** Coordinate technical response
- **Business Units:** Impact assessment, recovery timeline

### External Communication

- **Law Enforcement:** If criminal activity suspected
- **Vendors:** If vendor systems involved
- **Customers:** If customer data affected (breach notification)
- **Regulators:** If required by law (HIPAA, GDPR)

### Communication Best Practices

- **Clear:** Use clear, non-technical language for management
- **Timely:** Regular updates, don't wait
- **Accurate:** Only communicate confirmed facts
- **Documented:** Document all communications

---

## 8. Incident Documentation

### Incident Report Components

1. **Executive Summary:** High-level overview
2. **Timeline:** Chronological events
3. **Impact:** Business, technical impact
4. **Root Cause:** How incident occurred
5. **Containment:** What was done to contain
6. **Remediation:** How threat was removed
7. **Lessons Learned:** What to improve
8. **Recommendations:** Security improvements

### Documentation Best Practices

- **Real-Time:** Document as you go, not after
- **Detailed:** Include all relevant information
- **Accurate:** Only document facts
- **Organized:** Use templates, consistent format

**SOC Analyst Role:** Document your findings, contribute to incident report

---

## 9. Common Incident Scenarios

### Ransomware Incident

1. **Detection:** User reports encrypted files, EDR alert
2. **Containment:** Isolate affected systems, disconnect from network
3. **Analysis:** Identify ransomware variant, scope
4. **Eradication:** Remove ransomware, restore from backups
5. **Recovery:** Restore systems, verify security
6. **Lessons Learned:** How did it get in? (phishing, RDP, etc.)

### Phishing Incident

1. **Detection:** User reports phishing email, email security alert
2. **Containment:** Block malicious URLs, disable user account if clicked
3. **Analysis:** Check if user entered credentials, accessed malicious site
4. **Eradication:** Reset passwords, remove email from mailboxes
5. **Recovery:** User education, verify no compromise
6. **Lessons Learned:** User training, email security improvements

### Data Breach

1. **Detection:** Unusual data access, data exfiltration alert
2. **Containment:** Isolate systems, disable accounts, block IPs
3. **Analysis:** What data was accessed? When? How?
4. **Eradication:** Remove attacker access, patch vulnerabilities
5. **Recovery:** Restore systems, monitor for recurrence
6. **Legal:** Breach notification (if required)
7. **Lessons Learned:** How to prevent future breaches

---

## 10. IR Metrics (KPIs)

### Mean Time to Detect (MTTD)

- **What:** Average time to detect incident
- **Goal:** Lower is better (minutes to hours)
- **Improvement:** Better detection rules, monitoring

### Mean Time to Respond (MTTR)

- **What:** Average time to respond to incident
- **Goal:** Lower is better (hours to days)
- **Improvement:** Faster containment, better processes

### Mean Time to Contain (MTTC)

- **What:** Average time to contain incident
- **Goal:** Lower is better
- **Improvement:** Better containment procedures

### Mean Time to Resolve (MTTR - Resolution)

- **What:** Average time to fully resolve incident
- **Goal:** Lower is better
- **Improvement:** Better eradication, recovery processes

**SOC Analyst Role:** Your actions impact these metrics. Fast detection and response = better metrics.

---

## 11. IR Playbooks

### What are Playbooks?

**Step-by-step procedures** for common incident types

### Playbook Components

1. **Trigger:** When to use playbook
2. **Steps:** Detailed response steps
3. **Tools:** What tools to use
4. **Contacts:** Who to contact
5. **Escalation:** When to escalate

### Example Playbook: Malware Detection

1. **Trigger:** EDR alert for malware
2. **Step 1:** Verify alert (check EDR console)
3. **Step 2:** Isolate endpoint (EDR quarantine)
4. **Step 3:** Collect IOCs (file hash, process name)
5. **Step 4:** Hunt for IOCs in environment
6. **Step 5:** Escalate to IR team if widespread
7. **Step 6:** Document findings

**SOC Analyst Role:** Follow playbooks, know when to escalate

---

## 12. Practical Exercise

### Scenario

Alert: "Ransomware detected on workstation WIN-USER01"

**Response Steps:**

1. **Detection & Analysis:**

   - Verify alert in EDR console
   - Check if files are encrypted
   - Identify ransomware variant
   - Assess scope (one host or multiple?)

2. **Containment:**

   - Immediately isolate WIN-USER01 (EDR quarantine)
   - Disconnect from network if needed
   - Check for lateral movement (other infected hosts)
   - Block C2 domains/IPs if known

3. **Eradication:**

   - Remove ransomware (EDR can help)
   - Check for persistence mechanisms
   - Verify no backdoors

4. **Recovery:**

   - Restore from backups (if available)
   - Verify system is clean
   - Reconnect to network
   - Monitor for recurrence

5. **Documentation:**
   - Document timeline
   - Root cause (how did it get in?)
   - Impact assessment
   - Lessons learned

---

## 📝 Key Takeaways

✅ IR Lifecycle: Prepare → Detect → Contain → Eradicate → Recover → Post-Incident
✅ Severity Levels: Critical, High, Medium, Low
✅ Containment: Stop incident from spreading (network, endpoint, service)
✅ Documentation: Document everything, real-time
✅ Communication: Clear, timely, accurate
✅ Metrics: MTTD, MTTR, MTTC (lower is better)
✅ Playbooks: Follow step-by-step procedures

---

## 🔗 Next Module

**Module 08:** Log Analysis - Reading logs, correlation, analysis techniques
