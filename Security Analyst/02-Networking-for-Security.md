# Module 02: Networking for Security Analysts

## 🎯 Learning Objectives

- Understand TCP/IP stack and OSI model
- Know common protocols and ports
- Learn network security concepts
- Understand how to analyze network traffic

---

## 1. OSI Model (7 Layers)

**Remember:** "All People Seem To Need Data Processing"

| Layer | Name         | Example                | Security Focus           |
| ----- | ------------ | ---------------------- | ------------------------ |
| 7     | Application  | HTTP, HTTPS, DNS, SMTP | Application attacks, DLP |
| 6     | Presentation | SSL/TLS encryption     | Encryption, data format  |
| 5     | Session      | Session management     | Session hijacking        |
| 4     | Transport    | TCP, UDP               | Port scanning, DDoS      |
| 3     | Network      | IP, ICMP               | Routing, IP spoofing     |
| 2     | Data Link    | Ethernet, MAC          | MAC address spoofing     |
| 1     | Physical     | Cables, Wi-Fi          | Physical security        |

**SOC Analyst:** You'll work mostly at Layers 3-7 (Network to Application).

---

## 2. TCP/IP Model (4 Layers)

**Simpler than OSI - what you'll use in practice:**

1. **Application Layer:** HTTP, HTTPS, DNS, SMTP, FTP
2. **Transport Layer:** TCP, UDP
3. **Internet Layer:** IP, ICMP
4. **Network Access Layer:** Ethernet, Wi-Fi

---

## 3. TCP vs UDP

### TCP (Transmission Control Protocol)

- **Connection-oriented:** Establishes connection first
- **Reliable:** Guarantees delivery, retransmits lost packets
- **Ordered:** Packets arrive in order
- **Use Cases:** Web (HTTP), email (SMTP), file transfer (FTP)
- **Ports:** Well-known ports (0-1023), registered (1024-49151)

### UDP (User Datagram Protocol)

- **Connectionless:** No connection established
- **Unreliable:** No guarantee of delivery
- **Faster:** Lower overhead
- **Use Cases:** DNS, streaming, gaming
- **SOC Note:** Malware often uses UDP (harder to track)

---

## 4. Common Ports & Protocols (Must Know)

### Web Traffic

- **80/TCP:** HTTP (unencrypted - red flag in modern networks)
- **443/TCP:** HTTPS (encrypted web traffic)
- **8080/TCP:** HTTP alternate (often used by proxies)

### Email

- **25/TCP:** SMTP (mail server to mail server)
- **587/TCP:** SMTP (submission - encrypted)
- **110/TCP:** POP3 (email retrieval)
- **143/TCP:** IMAP (email access)
- **993/TCP:** IMAPS (encrypted IMAP)

### Remote Access

- **22/TCP:** SSH (secure remote access)
- **23/TCP:** Telnet (unencrypted - security risk)
- **3389/TCP:** RDP (Windows Remote Desktop)
- **5900/TCP:** VNC (remote desktop)

### File Transfer

- **21/TCP:** FTP (unencrypted - security risk)
- **22/TCP:** SFTP (secure file transfer over SSH)
- **989-990/TCP:** FTPS (FTP over SSL)

### DNS

- **53/UDP:** DNS queries
- **53/TCP:** DNS zone transfers

### Database

- **1433/TCP:** Microsoft SQL Server
- **3306/TCP:** MySQL
- **5432/TCP:** PostgreSQL
- **27017/TCP:** MongoDB

### Other Important

- **135/TCP:** Windows RPC
- **139/TCP:** NetBIOS
- **445/TCP:** SMB (Windows file sharing)
- **161/UDP:** SNMP (network monitoring)
- **514/UDP:** Syslog

**SOC Analyst Tip:** Unusual ports = suspicious. Example: HTTP on port 4444 might be malware C2.

---

## 5. IP Addressing Basics

### IPv4

- **Format:** 192.168.1.1 (4 octets, 32 bits)
- **Private Ranges:**
  - 10.0.0.0/8 (10.0.0.0 - 10.255.255.255)
  - 172.16.0.0/12 (172.16.0.0 - 172.31.255.255)
  - 192.168.0.0/16 (192.168.0.0 - 192.168.255.255)
- **Public IPs:** Everything else (routable on internet)

### IPv6

- **Format:** 2001:0db8:85a3:0000:0000:8a2e:0370:7334
- **Adoption:** Growing, but IPv4 still dominant
- **Security:** Different attack vectors

**SOC Context:** Most alerts show IP addresses. Know if it's internal (private) or external (public).

---

## 6. Subnetting & CIDR (Quick Reference)

### CIDR Notation

- **192.168.1.0/24:** 256 IPs (192.168.1.0 - 192.168.1.255)
- **192.168.1.0/25:** 128 IPs
- **10.0.0.0/8:** 16.7 million IPs

**SOC Use:** Understanding network segmentation. /24 is common for office networks.

---

## 7. DNS (Domain Name System)

### How DNS Works

1. User types "google.com"
2. Computer queries DNS server
3. DNS returns IP (142.250.191.14)
4. Computer connects to IP

### DNS Record Types

- **A:** IPv4 address
- **AAAA:** IPv6 address
- **CNAME:** Alias (points to another domain)
- **MX:** Mail server
- **TXT:** Text records (often used for verification, SPF)

### DNS Security Issues

- **DNS Tunneling:** Malware uses DNS to exfiltrate data
- **DNS Poisoning:** Redirecting DNS queries to malicious servers
- **Fast Flux:** Rapidly changing IPs (botnets)

**SOC Analyst:** Monitor DNS queries. Suspicious domains = malware C2.

---

## 8. HTTP/HTTPS

### HTTP (Hypertext Transfer Protocol)

- **Unencrypted:** Anyone can read traffic
- **Port 80**
- **Security Risk:** Credentials in plaintext

### HTTPS (HTTP Secure)

- **Encrypted:** Uses TLS/SSL
- **Port 443**
- **Certificate:** Validates server identity
- **SOC Note:** Can't see content, but can see metadata (domains, timing)

---

## 9. Network Security Concepts

### Firewall

- **Purpose:** Controls traffic based on rules
- **Types:**
  - **Stateful:** Tracks connections (allows return traffic)
  - **Stateless:** No connection tracking
  - **Next-Gen (NGFW):** Application-aware, IPS built-in
- **SOC Role:** Review firewall logs for blocked connections

### IDS/IPS

- **IDS (Intrusion Detection System):** Monitors, alerts (passive)
- **IPS (Intrusion Prevention System):** Monitors, blocks (active)
- **Detection Methods:**
  - **Signature-based:** Known attack patterns
  - **Anomaly-based:** Unusual behavior
  - **Behavioral:** Machine learning patterns

### Network Segmentation

- **Concept:** Divide network into zones
- **Example:** DMZ (public), Internal (private), Management (restricted)
- **Benefit:** Limit lateral movement if breached

### VLAN (Virtual LAN)

- **Purpose:** Logical network separation on same physical network
- **Security:** Isolate traffic between departments

---

## 10. Network Traffic Analysis (SOC Skills)

### What to Look For

1. **Unusual Ports:** Traffic on non-standard ports
2. **High Volume:** DDoS, data exfiltration
3. **Geographic Anomalies:** Traffic to/from unexpected countries
4. **Protocol Anomalies:** HTTP on non-80/443 ports
5. **Timing:** Off-hours traffic (2 AM connections)

### Tools

- **Wireshark:** Deep packet inspection (free)
- **tcpdump:** Command-line packet capture
- **SIEM:** Network logs aggregation (Splunk, QRadar)
- **NetFlow/sFlow:** Network flow data

### Common Indicators

- **Beaconing:** Regular connections to C2 server (every 60 seconds)
- **Data Exfiltration:** Large outbound transfers
- **Port Scanning:** Multiple connection attempts to different ports
- **Lateral Movement:** Internal host connecting to many internal hosts

---

## 11. Network Protocols Deep Dive

### ICMP (Internet Control Message Protocol)

- **Purpose:** Network diagnostics (ping, traceroute)
- **Security:** Can be used for reconnaissance, DDoS (ping flood)
- **SOC Note:** Excessive ICMP = potential scanning

### ARP (Address Resolution Protocol)

- **Purpose:** Maps IP to MAC address
- **Attack:** ARP spoofing (man-in-the-middle)
- **SOC Note:** Monitor for ARP anomalies

### DHCP (Dynamic Host Configuration Protocol)

- **Purpose:** Assigns IP addresses automatically
- **Attack:** Rogue DHCP server
- **SOC Note:** Unauthorized DHCP servers = security risk

---

## 12. VPN & Remote Access

### VPN Types

- **Site-to-Site:** Connects offices
- **Remote Access:** Users connect to corporate network
- **Protocols:** IPsec, SSL/TLS VPN

### Security Considerations

- **Encryption:** All traffic encrypted
- **Authentication:** MFA recommended
- **SOC Role:** Monitor VPN logs for suspicious access

---

## 13. Network Monitoring in SOC

### What SOC Monitors

1. **Firewall Logs:** Blocked/allowed connections
2. **Proxy Logs:** Web traffic (URLs, domains)
3. **DNS Logs:** DNS queries (domains resolved)
4. **NetFlow:** Network flow statistics
5. **Packet Captures:** Deep inspection when needed

### Alert Examples

- "Multiple failed connection attempts to port 22 (SSH)"
- "Outbound connection to known malicious IP"
- "Unusual DNS query to suspicious domain"
- "Large data transfer to external IP"

---

## 14. Practical Exercise

### Scenario

Alert: "Host 192.168.1.50 connecting to external IP 203.0.113.10 on port 4444"

**Investigation Steps:**

1. Check if 203.0.113.10 is known malicious (threat intel)
2. Port 4444 is non-standard (suspicious)
3. Check what process on 192.168.1.50 initiated connection
4. Review DNS logs - did host resolve a domain to this IP?
5. Check firewall logs - was this allowed or blocked?
6. Look for other connections from this host

**This is network analysis in SOC.**

---

## 📝 Key Takeaways

✅ Know OSI 7 layers and TCP/IP 4 layers
✅ Memorize common ports (22, 80, 443, 3389, etc.)
✅ TCP = reliable, UDP = fast
✅ Private IP ranges (10.x, 172.16-31.x, 192.168.x)
✅ DNS, HTTP/HTTPS, SSH are critical protocols
✅ Firewalls, IDS/IPS are key security controls
✅ Network traffic analysis = core SOC skill

---

## 🔗 Next Module

**Module 03:** OS Security - Windows & Linux security essentials for analysts
