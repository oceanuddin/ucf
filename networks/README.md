# CNT 3004 – Computer Network Concepts
**University of Central Florida | Fall 2024 | 3 Credits**

> Comprehensive networking course covering the full TCP/IP stack, subnetting, routing protocols, wireless networking, and network security. Foundational for all IT and cybersecurity roles.

---

## 📋 Course Overview

CNT 3004 provides a thorough grounding in computer networking using the layered model. The course follows the standard networking curriculum (based on Forouzan/Kurose & Ross) across 15 weeks, covering everything from physical transmission media to application-layer protocols and network security.

---

## 🗂 Weekly Topics

| Week | Topic |
|------|-------|
| 1 | Introduction to Data Communications; Transmission Media |
| 2 | Data Link Layer; Framing, Error Detection, Flow Control |
| 3 | MAC Sublayer; Ethernet, 802.11 Wireless |
| 4 | IP Addressing — IPv4 Classes, Subnetting, CIDR |
| 5 | IPv4 Continued; IPv6 Addressing |
| 6 | Network Layer — Routing Concepts, Forwarding Tables |
| 7 | Routing Protocols — RIP, OSPF, BGP |
| 8 | Transport Layer — TCP and UDP |
| 9 | TCP Congestion Control; Flow Control; Three-Way Handshake |
| 10 | Application Layer — DNS, HTTP, HTTPS, SMTP, FTP |
| 11 | Network Management — SNMP, ICMP |
| 12 | Network Security — Firewalls, VPNs, IPSec, TLS |
| 13 | Wireless Networks — 802.11 standards, WPA2, cellular |
| 14 | Emerging Topics — SDN, NFV, IoT networking |
| 15 | Review and Final Exam |

---

## 💻 Labs & Assignments

### Lab 1 – Network Topology Design | Score: 100/100
Designed a small office network with proper subnetting using CIDR notation. Created a network diagram showing router, switch, and host placement. Configured IP address ranges, default gateways, and subnet masks for each network segment.

**Skills:** Network diagramming, CIDR subnetting, IP address planning

### Lab 2 – IP Addressing & Subnetting | Score: 100/100
Given a Class C network, divided it into 6 subnets of varying sizes using Variable Length Subnet Masking (VLSM). Calculated network address, broadcast address, usable host range, and subnet mask for each subnet.

**Example VLSM calculation:**
```
Network: 192.168.10.0/24
Requirement: Sales(50 hosts), IT(25 hosts), HR(10 hosts), Mgmt(5 hosts)
Sales:  192.168.10.0/26   (62 usable hosts)
IT:     192.168.10.64/27  (30 usable hosts)
HR:     192.168.10.96/28  (14 usable hosts)
Mgmt:   192.168.10.112/29 (6 usable hosts)
```

### Lab 3 – TCP/IP Protocol Analysis | Score: 100/100
Analyzed TCP and UDP traffic using packet captures. Traced a full TCP connection lifecycle (SYN → SYN-ACK → ACK → data transfer → FIN → FIN-ACK → ACK). Identified sequence numbers, acknowledgment numbers, window sizes, and flags.

### Lab 4 – DNS & HTTP Analysis | Score: 100/100
Performed DNS lookups using `nslookup` and `dig`. Analyzed HTTP request/response headers. Identified GET vs POST methods, status codes (200, 301, 404, 500), cookie handling, and caching headers.

### Lab 5 – Network Security Concepts | Score: 100/100
Analyzed firewall rule sets — identified which traffic would be permitted/denied. Configured ACL rules for a simulated network. Described how a VPN tunnel is established using IPSec (IKE phase 1 and 2).

### Lab 6 – Routing Protocols | Score: 100/100
Traced routing table updates using RIP and OSPF. Calculated shortest path using Dijkstra's algorithm for an OSPF topology. Explained BGP path selection attributes (AS path, local preference, MED).

---

## 📊 Assessments
| Assessment | Score |
|-----------|-------|
| Lab 1 | 100/100 |
| Lab 2 | 100/100 |
| Lab 3 | 100/100 |
| Lab 4 | 100/100 |
| Lab 5 | 100/100 |
| Lab 6 | 100/100 |
| Discussion 1-10 | 8/8 each (all perfect) |
| Midterm Exam | 180/200 |
| Final Exam | 280/300 |
| **Overall** | See transcript |

---

## 🛠 Key Technical Concepts

### Subnetting Cheat Sheet (mastered)
```
/24 = 255.255.255.0   → 254 hosts
/25 = 255.255.255.128 → 126 hosts
/26 = 255.255.255.192 → 62 hosts
/27 = 255.255.255.224 → 30 hosts
/28 = 255.255.255.240 → 14 hosts
/29 = 255.255.255.248 → 6 hosts
/30 = 255.255.255.252 → 2 hosts
```

### OSI vs TCP/IP Model
```
OSI:        Application | Presentation | Session | Transport | Network | Data Link | Physical
TCP/IP:     Application                          | Transport | Internet | Network Access
```

### TCP vs UDP
| Feature | TCP | UDP |
|---------|-----|-----|
| Connection | Connection-oriented | Connectionless |
| Reliability | Guaranteed delivery | Best-effort |
| Order | In-order delivery | No ordering |
| Use cases | HTTP, SSH, FTP | DNS, VoIP, streaming |

---

## 🎯 Career Relevance
Networking knowledge is the foundation of all cybersecurity work. This course directly prepares for **CompTIA Network+** (exam N10-008) and provides the networking foundation needed for **Security+** and **CCNA**. Understanding TCP/IP, subnetting, and routing is tested in every SOC analyst, network engineer, and penetration tester technical interview.

---

*UCF Information Technology Program | Fall 2024*
