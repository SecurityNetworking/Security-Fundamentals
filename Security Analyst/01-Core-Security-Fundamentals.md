# Module 01: Core Security Fundamentals

## 🎯 Learning Objectives

- Understand CIA Triad and security principles
- Learn defense-in-depth strategy
- Know security models and frameworks
- Understand risk management basics

---

## 1. CIA Triad (Core Security Model)

**CIA = Confidentiality, Integrity, Availability**

### Confidentiality

- **What:** Data is only accessible to authorized users
- **How:** Encryption, access controls, data classification
- **Example:** Encrypting customer PII in databases

### Integrity

- **What:** Data hasn't been altered unauthorized
- **How:** Hashing, digital signatures, checksums
- **Example:** Verifying file hasn't been tampered (SHA-256 hash)

### Availability

- **What:** Systems/data accessible when needed
- **How:** Redundancy, backups, DDoS protection
- **Example:** 99.9% uptime SLA for critical services

**Real-world:** SOC analysts balance all three. A security control shouldn't break availability.

---

## 2. Defense-in-Depth (Layered Security)

**Concept:** Multiple security layers, so if one fails, others protect.

### Layers (Outside → Inside)

1. **Perimeter:** Firewalls, WAFs, DDoS protection
2. **Network:** Segmentation, IDS/IPS, network monitoring
3. **Host:** EDR, antivirus, host firewalls
4. **Application:** Secure coding, WAF, input validation
5. **Data:** Encryption at rest/transit, DLP
6. **Identity:** MFA, SSO, least privilege

**SOC Analyst Role:** Monitor alerts from ALL layers. One alert might be false positive, but multiple alerts = real threat.

---

## 3. Security Models & Frameworks

### Zero Trust

- **Principle:** "Never trust, always verify"
- **Implementation:** Verify every access request, regardless of location
- **Tools:** Identity verification, micro-segmentation, continuous monitoring

### Least Privilege

- **Principle:** Users get minimum access needed for job
- **SOC Task:** Review access logs, flag privilege escalations

### Separation of Duties

- **Principle:** Critical tasks require multiple people
- **Example:** Person who approves access can't grant it

---

## 4. Risk Management Basics

### Risk Formula

```
Risk = Threat × Vulnerability × Impact
```

### Risk Assessment Steps

1. **Identify assets** (servers, data, applications)
2. **Identify threats** (malware, insider threat, DDoS)
3. **Identify vulnerabilities** (unpatched systems, weak passwords)
4. **Calculate risk** (High/Medium/Low)
5. **Mitigate** (patch, firewall rules, monitoring)

### Risk Treatment Options

- **Accept:** Risk is low, accept it
- **Mitigate:** Reduce risk (add controls)
- **Transfer:** Insurance, outsourcing
- **Avoid:** Don't do the risky activity

**SOC Analyst:** Your alerts help identify risks. High-severity alerts = high risk.

---

## 5. Security Controls Types

### Preventive Controls

- **Purpose:** Stop incidents before they happen
- **Examples:** Firewalls, antivirus, access controls
- **SOC Role:** Monitor if controls are working

### Detective Controls

- **Purpose:** Identify incidents after they occur
- **Examples:** SIEM, IDS, log monitoring
- **SOC Role:** This is YOUR main job - detect threats

### Corrective Controls

- **Purpose:** Fix issues after detection
- **Examples:** Incident response, patches, backups
- **SOC Role:** Escalate to IR team, provide evidence

### Deterrent Controls

- **Purpose:** Discourage attackers
- **Examples:** Warning banners, security policies

### Compensating Controls

- **Purpose:** Alternative when primary control fails
- **Example:** Manual review if automated tool breaks

---

## 6. Security Domains (Job Context)

### Network Security

- Firewalls, IDS/IPS, network segmentation
- **SOC Task:** Analyze network traffic alerts

### Endpoint Security

- EDR, antivirus, host-based firewalls
- **SOC Task:** Investigate endpoint alerts

### Cloud Security

- Cloud access security brokers (CASB), cloud monitoring
- **SOC Task:** Monitor cloud service logs (AWS, Azure, GCP)

### Identity & Access Management (IAM)

- SSO, MFA, privilege management
- **SOC Task:** Review access logs, flag suspicious logins

### Data Security

- DLP, encryption, data classification
- **SOC Task:** Alert on data exfiltration attempts

---

## 7. Key Security Terms (US Industry)

| Term                    | Meaning                              | SOC Context                             |
| ----------------------- | ------------------------------------ | --------------------------------------- |
| **IOC**                 | Indicator of Compromise              | Malicious IP, hash, domain you hunt for |
| **TTP**                 | Tactics, Techniques, Procedures      | How attackers operate (MITRE ATT&CK)    |
| **APT**                 | Advanced Persistent Threat           | Sophisticated, long-term attackers      |
| **CVE**                 | Common Vulnerabilities and Exposures | Vulnerability database (CVE-2024-XXXX)  |
| **CVSS**                | Common Vulnerability Scoring System  | Risk score (0-10) for CVEs              |
| **Threat Actor**        | Person/group conducting attacks      | Nation-state, cybercriminals, insiders  |
| **Threat Intelligence** | Info about threats                   | Feeds you use to enrich alerts          |
| **False Positive**      | Alert that's not a real threat       | Common in SOC - you'll see many         |
| **True Positive**       | Real security incident               | What you're hunting for                 |

---

## 8. Security Operations Center (SOC) Basics

### SOC Tiers

- **Tier 1 (L1):** Initial triage, basic analysis, escalate complex cases
- **Tier 2 (L2):** Deep analysis, threat hunting, correlation
- **Tier 3 (L3):** Advanced threats, malware analysis, IR leadership

### SOC Analyst Daily Tasks

1. Monitor SIEM dashboards
2. Triage alerts (false positive vs. real threat)
3. Investigate incidents (logs, network traffic, endpoints)
4. Document findings in tickets
5. Escalate to IR team if needed
6. Write detection rules (after gaining experience)

### Shift Work

- **24/7 SOC:** Rotating shifts (day/night/weekend)
- **Business Hours SOC:** 9-5, on-call for after-hours

---

## 9. Security Metrics (KPIs)

### Key Metrics SOC Tracks

- **MTTR:** Mean Time to Respond (lower is better)
- **MTTD:** Mean Time to Detect (lower is better)
- **Alert Volume:** Number of alerts per day
- **False Positive Rate:** % of alerts that are false positives
- **Incident Resolution Time:** How long to close incidents

**Interview Tip:** Know these metrics. Shows you understand SOC operations.

---

## 10. Practical Exercise

### Scenario

You see an alert: "Multiple failed login attempts from IP 192.0.2.100"

**Questions to Ask:**

1. Is this a real threat or false positive?
2. What logs should you check? (Authentication logs, firewall logs)
3. What's the impact? (Confidentiality - unauthorized access)
4. What's the risk level? (High if targeting admin accounts)
5. What's your response? (Block IP, investigate user accounts)

**This is what SOC analysts do daily.**

---

## 📝 Key Takeaways

✅ CIA Triad is the foundation of security
✅ Defense-in-depth uses multiple layers
✅ SOC analysts are detective controls
✅ Risk = Threat × Vulnerability × Impact
✅ Know industry terms (IOC, TTP, CVE, etc.)
✅ SOC has tiers (L1/L2/L3) with different responsibilities

---

## 🔗 Next Module

**Module 02:** Networking for Security Analysts - TCP/IP, protocols, network security
