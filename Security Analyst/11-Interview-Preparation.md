# Module 11: Interview Preparation

## 🎯 Learning Objectives
- Prepare for SOC analyst interviews
- Know common interview questions
- Understand technical scenarios
- Learn resume and portfolio tips

---

## 1. Interview Types

### Phone Screen
- **Duration:** 15-30 minutes
- **Focus:** Basic qualifications, salary expectations
- **Questions:** Experience, why security, availability
- **Tip:** Be concise, professional

### Technical Interview
- **Duration:** 45-60 minutes
- **Focus:** Technical knowledge, problem-solving
- **Questions:** Security concepts, tools, scenarios
- **Tip:** Explain your thought process

### Behavioral Interview
- **Duration:** 30-45 minutes
- **Focus:** Past experiences, teamwork, communication
- **Questions:** STAR method (Situation, Task, Action, Result)
- **Tip:** Prepare stories using STAR method

### Panel Interview
- **Duration:** 60-90 minutes
- **Focus:** Multiple interviewers, various topics
- **Questions:** Mix of technical and behavioral
- **Tip:** Address each interviewer, maintain eye contact

---

## 2. Common Technical Questions

### Security Fundamentals

#### "Explain the CIA Triad"
**Answer:**
- **Confidentiality:** Data only accessible to authorized users (encryption, access controls)
- **Integrity:** Data hasn't been altered (hashing, digital signatures)
- **Availability:** Systems/data accessible when needed (redundancy, backups)
- **Example:** In SOC, we balance all three - security controls shouldn't break availability

#### "What is defense-in-depth?"
**Answer:**
- Multiple security layers (network, host, application, data)
- If one layer fails, others protect
- Example: Firewall (network) + EDR (host) + WAF (application) + Encryption (data)
- In SOC, we monitor alerts from all layers

#### "Explain the difference between IDS and IPS"
**Answer:**
- **IDS (Intrusion Detection System):** Monitors, alerts (passive)
- **IPS (Intrusion Prevention System):** Monitors, blocks (active)
- **Trade-off:** IPS can block legitimate traffic (false positives)
- **SOC Use:** IDS for monitoring, IPS for blocking known threats

### Networking

#### "What ports should I be concerned about?"
**Answer:**
- **22/TCP:** SSH (brute force attacks)
- **80/443:** HTTP/HTTPS (web attacks, C2)
- **3389/TCP:** RDP (brute force, unauthorized access)
- **445/TCP:** SMB (lateral movement, ransomware)
- **53/UDP:** DNS (DNS tunneling, C2)
- **Unusual ports:** Non-standard ports = suspicious

#### "Explain the difference between TCP and UDP"
**Answer:**
- **TCP:** Connection-oriented, reliable, ordered (web, email)
- **UDP:** Connectionless, unreliable, faster (DNS, streaming)
- **Security:** Malware often uses UDP (harder to track)
- **SOC:** Monitor both, but TCP more common in attacks

### Windows Security

#### "What Windows Event IDs are most important?"
**Answer:**
- **4624:** Successful logon (track access)
- **4625:** Failed logon (brute force detection)
- **4688:** New process created (malware execution)
- **4672:** Special privileges assigned (privilege escalation)
- **1102:** Security log cleared (red flag - attacker covering tracks)
- **SOC Use:** These are daily bread for SOC analysts

#### "How would you detect lateral movement?"
**Answer:**
- Monitor Event ID 4624 (successful logons) across multiple hosts
- Same user logging into multiple systems
- Unusual network connections (SMB, RDP, SSH)
- Check for privilege escalation (4672)
- Correlate with network logs (firewall, proxy)

### SIEM & Tools

#### "What SIEM have you used?"
**Answer:**
- **If experienced:** "I've used [Splunk/QRadar/Sentinel]. I used it for [specific tasks]."
- **If not experienced:** "I'm learning Splunk. I understand it's used for log aggregation, correlation, and alerting. I've practiced with [labs/courses]."
- **Tip:** Be honest, show willingness to learn

#### "How do you reduce false positives?"
**Answer:**
- **Tune rules:** Adjust thresholds, refine conditions
- **Whitelist:** Known good IPs, processes, users
- **Context:** Add more context to rules
- **Feedback loop:** Learn from closed alerts
- **Example:** "If a rule has 90% false positives, I'd review the conditions and adjust thresholds."

### Threat Detection

#### "How would you investigate a malware alert?"
**Answer:**
1. **Verify alert:** Check EDR console, confirm malware
2. **Isolate:** Quarantine endpoint immediately
3. **Collect IOCs:** File hash, process name, network connections
4. **Scope:** Hunt for IOCs in environment (other infected hosts?)
5. **Investigate:** Review logs, timeline, how it got in
6. **Contain:** Block C2 communication, remove malware
7. **Document:** IOCs, timeline, lessons learned

#### "What is MITRE ATT&CK?"
**Answer:**
- Knowledge base of adversary tactics and techniques
- **Tactics:** High-level goals (Initial Access, Execution, Persistence)
- **Techniques:** How tactics are achieved (T####, e.g., T1055)
- **SOC Use:** Map alerts to techniques, hunt for specific techniques
- **Example:** "T1055 is Process Injection. I'd hunt for process injection by monitoring for CreateRemoteThread API calls."

### Incident Response

#### "Walk me through the incident response lifecycle"
**Answer:**
- **NIST Framework:** Prepare → Detect → Contain → Eradicate → Recover → Post-Incident
- **Prepare:** IR plan, team, tools ready
- **Detect:** Identify incidents (SIEM alerts, user reports)
- **Contain:** Stop incident from spreading (isolate, block)
- **Eradicate:** Remove threat (clean systems, patch)
- **Recover:** Restore systems to normal
- **Post-Incident:** Lessons learned, improve

#### "How would you contain a ransomware incident?"
**Answer:**
1. **Immediate:** Isolate affected systems (EDR quarantine, disconnect network)
2. **Scope:** Check for other infected hosts (hunt for IOCs)
3. **Block C2:** Block known C2 domains/IPs
4. **Disable accounts:** If credentials compromised
5. **Prevent spread:** Network segmentation, disable file shares
6. **Document:** Timeline, scope, impact

---

## 3. Scenario-Based Questions

### Scenario 1: Brute Force Attack
**"You see multiple failed login attempts from IP 192.168.1.100. What do you do?"**

**Answer:**
1. **Verify:** Check logs (Event ID 4625), confirm brute force pattern
2. **Assess:** How many attempts? Which account? Timeframe?
3. **Threat Intel:** Check if IP is known malicious
4. **Check Success:** Did attacker eventually succeed? (Event ID 4624)
5. **Contain:** Block IP at firewall, lock account if needed
6. **Investigate:** Review other activity from that IP
7. **Document:** Findings, actions taken

### Scenario 2: Phishing Incident
**"A user reports receiving a phishing email and clicked the link. What's your response?"**

**Answer:**
1. **Verify:** Check email security logs, confirm phishing
2. **Assess Impact:** Did user enter credentials? Download file?
3. **Contain:** Block malicious URL, isolate user's endpoint
4. **Investigate:** Check EDR for malware, review user activity
5. **Reset:** Reset user's credentials if compromised
6. **Scope:** Check for other users who received email
7. **Remediate:** Remove email from mailboxes, block domain
8. **Educate:** User training on phishing
9. **Document:** Phishing campaign, IOCs, response

### Scenario 3: Suspicious Process
**"EDR alerts on suspicious process execution from temp directory. How do you investigate?"**

**Answer:**
1. **Verify:** Check EDR console, confirm alert
2. **Collect IOCs:** Process name, hash, command line, parent process
3. **Network:** Check for outbound connections (C2?)
4. **File System:** Check for files created/modified
5. **Threat Intel:** Check hash in VirusTotal, threat intel
6. **Scope:** Hunt for IOCs in environment
7. **Contain:** Isolate endpoint, kill process if needed
8. **Investigate:** How did it get there? (email, download, exploit?)
9. **Document:** IOCs, timeline, root cause

---

## 4. Behavioral Questions (STAR Method)

### STAR Method
- **Situation:** Set the context
- **Task:** What you needed to do
- **Action:** What you did
- **Result:** Outcome, what you learned

### Example Questions

#### "Tell me about a time you handled a security incident"
**Answer (STAR):**
- **Situation:** "During my internship, I received an alert for multiple failed logins."
- **Task:** "I needed to determine if it was a real attack or false positive."
- **Action:** "I checked Windows Event Logs, confirmed brute force pattern, checked threat intel, and blocked the IP. I also verified no successful login occurred."
- **Result:** "I successfully contained the attack. I learned the importance of quick response and thorough investigation."

#### "Describe a time you worked under pressure"
**Answer (STAR):**
- **Situation:** "During a security incident, I had multiple alerts coming in."
- **Task:** "I needed to prioritize and investigate efficiently."
- **Action:** "I triaged alerts by severity, focused on critical ones first, and documented findings as I went."
- **Result:** "I successfully handled all alerts. I learned to stay calm and prioritize effectively."

#### "Give an example of when you had to learn something new quickly"
**Answer (STAR):**
- **Situation:** "I needed to learn Splunk for a project."
- **Task:** "I had to become proficient in Splunk queries quickly."
- **Action:** "I took online courses, practiced with labs, and built sample queries. I also asked experienced colleagues for help."
- **Result:** "I became comfortable with Splunk within two weeks. I learned that hands-on practice is key."

---

## 5. Resume Tips

### Key Sections

#### Professional Summary
- **2-3 sentences:** Experience, skills, career goals
- **Example:** "Cybersecurity professional with foundational knowledge in security operations, SIEM, and incident response. Seeking SOC Analyst role to apply skills in threat detection and analysis."

#### Technical Skills
- **SIEM:** Splunk, QRadar, Sentinel (if known)
- **Tools:** Wireshark, EDR tools, threat intel platforms
- **OS:** Windows, Linux
- **Networking:** TCP/IP, protocols, network security
- **Frameworks:** NIST, MITRE ATT&CK, CIS Controls

#### Experience
- **Format:** Company, Role, Dates, Bullet points
- **Focus:** Security-related tasks, even if not security role
- **Example:** "Monitored network traffic for anomalies" (even if IT role)

#### Education
- **Degree:** BSc CSIT (or equivalent)
- **Relevant Courses:** Security, networking, systems
- **Certifications:** Security+, CySA+ (if you have them)

#### Projects
- **Home Lab:** "Built home lab with SIEM, EDR, firewalls"
- **Security Projects:** "Analyzed malware samples, created detection rules"
- **GitHub:** Link to security projects (if you have)

### Resume Tips
- **Tailor:** Customize for each job
- **Keywords:** Use job description keywords
- **Quantify:** Use numbers when possible ("Reduced false positives by 30%")
- **Action Verbs:** Started with action verbs (Analyzed, Detected, Investigated)
- **Length:** 1-2 pages max
- **Format:** Clean, professional, ATS-friendly

---

## 6. Portfolio & Labs

### Home Lab Ideas
- **SIEM:** Set up Splunk free tier, ELK stack
- **EDR:** Try free EDR tools, Windows Defender
- **Network:** Set up pfSense, Wireshark
- **VMs:** Windows, Linux VMs for testing
- **Document:** Blog about your lab setup, what you learned

### Free Resources
- **TryHackMe:** SOC analyst path, blue team rooms
- **CyberDefenders:** Blue team challenges
- **Blue Team Labs:** Practical exercises
- **Splunk Boss of the SOC:** Splunk challenges

### GitHub Portfolio
- **Detection Rules:** YARA rules, SIEM rules
- **Scripts:** Python scripts for log analysis
- **Documentation:** Write-ups of investigations
- **Projects:** Security-related projects

---

## 7. Questions to Ask Interviewer

### Good Questions
- "What does a typical day look like for a SOC analyst?"
- "What SIEM and security tools does the team use?"
- "How is the SOC team structured? (Tier 1, Tier 2, etc.)"
- "What opportunities are there for growth and learning?"
- "How does the team handle false positives?"
- "What's the biggest security challenge the organization faces?"

### Questions to Avoid
- Salary/benefits (save for later)
- Vacation time (save for later)
- "What does your company do?" (should already know)

---

## 8. Interview Preparation Checklist

### Before Interview
- [ ] Research company (website, news, security posture)
- [ ] Review job description (understand requirements)
- [ ] Prepare answers to common questions
- [ ] Prepare STAR stories (3-5 stories)
- [ ] Review technical concepts (CIA, networking, Windows, SIEM)
- [ ] Practice explaining concepts out loud
- [ ] Prepare questions to ask interviewer
- [ ] Test technology (video call, internet connection)

### During Interview
- [ ] Be on time (5-10 minutes early)
- [ ] Dress professionally
- [ ] Maintain eye contact
- [ ] Listen carefully, ask clarifying questions
- [ ] Explain your thought process
- [ ] Be honest about what you don't know
- [ ] Show enthusiasm and willingness to learn
- [ ] Take notes (if appropriate)

### After Interview
- [ ] Send thank-you email (within 24 hours)
- [ ] Follow up if no response (after 1-2 weeks)
- [ ] Reflect on what went well, what to improve

---

## 9. Common Mistakes to Avoid

### Technical Mistakes
- ❌ **Pretending to know:** It's okay to say "I don't know, but I'd research..."
- ❌ **Not explaining thought process:** Show how you think
- ❌ **Giving up too quickly:** Work through problems
- ❌ **Not asking questions:** Ask clarifying questions

### Behavioral Mistakes
- ❌ **Not using STAR method:** Structure your answers
- ❌ **Being too brief:** Provide enough detail
- ❌ **Being negative:** Don't badmouth previous employers
- ❌ **Not showing enthusiasm:** Show you're excited about the role

### General Mistakes
- ❌ **Not researching company:** Know what they do
- ❌ **Being late:** Plan ahead, be early
- ❌ **Poor body language:** Maintain eye contact, sit up straight
- ❌ **Not asking questions:** Show interest, ask questions

---

## 10. Salary Expectations (US Market)

### Entry-Level SOC Analyst
- **Range:** $50,000 - $75,000 (varies by location)
- **Factors:** Location, company size, experience
- **Tip:** Research on Glassdoor, Salary.com, LinkedIn

### Mid-Level SOC Analyst
- **Range:** $75,000 - $100,000
- **Factors:** Experience, certifications, skills

### Senior SOC Analyst
- **Range:** $100,000 - $130,000+
- **Factors:** Experience, leadership, specialized skills

### Negotiation Tips
- **Research:** Know market rate for your location
- **Wait:** Don't discuss salary until offer
- **Consider:** Total compensation (salary, benefits, PTO)
- **Be Reasonable:** Don't ask for unrealistic amounts

---

## 11. Certifications to Consider

### Entry-Level
- **Security+:** CompTIA (good foundation, widely recognized)
- **CySA+:** CompTIA (security analyst focused)

### Mid-Level
- **GSEC:** SANS (comprehensive, expensive)
- **GCIH:** SANS (incident handling)
- **CEH:** EC-Council (ethical hacking, less respected)

### Advanced
- **GCIH:** SANS (incident handling)
- **GCFA:** SANS (forensics)
- **CISSP:** ISC2 (management-focused, requires experience)

### Note
- **Not Required:** Certifications help but not always required
- **Experience > Certs:** Real experience is more valuable
- **Start with Security+:** Good foundation, affordable

---

## 12. Final Tips

### Continuous Learning
- **Stay Updated:** Follow security news, blogs
- **Practice:** Set up labs, practice skills
- **Network:** Join security communities, LinkedIn
- **Learn Tools:** Get hands-on with SIEM, EDR tools

### Mindset
- **Be Curious:** Ask questions, investigate
- **Be Persistent:** Don't give up on difficult problems
- **Be Humble:** Admit what you don't know, learn
- **Be Professional:** Maintain professionalism always

### Remember
- **You're Learning:** It's okay not to know everything
- **Show Willingness:** Demonstrate eagerness to learn
- **Be Yourself:** Authenticity matters
- **Practice:** Practice makes perfect

---

## 📝 Key Takeaways

✅ Prepare for different interview types (technical, behavioral, panel)
✅ Know common technical questions (CIA, networking, Windows, SIEM)
✅ Practice scenario-based questions (brute force, phishing, malware)
✅ Use STAR method for behavioral questions
✅ Tailor resume with keywords, quantify achievements
✅ Build portfolio (home lab, GitHub, projects)
✅ Research company, prepare questions to ask
✅ Be honest, show willingness to learn
✅ Practice, practice, practice!

---

## 🎯 You're Ready!

You've completed all modules. You now have:
- ✅ Core security fundamentals
- ✅ Networking knowledge
- ✅ OS security understanding
- ✅ SIEM and tool knowledge
- ✅ Threat detection skills
- ✅ Incident response knowledge
- ✅ Log analysis skills
- ✅ Framework understanding
- ✅ Attack/defense knowledge
- ✅ Interview preparation

**Good luck with your job search! You've got this!** 🚀

