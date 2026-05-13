# CIS 3360 – Security in Computing
**University of Central Florida | Summer 2025 | 3 Credits**

> Core cybersecurity course covering cryptography, operating system security, network security protocols, and exploit techniques. Taught by Professor Michael McAlpin.

---

## 📋 Course Overview

CIS 3360 is the flagship security course in UCF's IT program. It covers both theoretical foundations and practical skills across three major security domains: cryptography, operating systems security, and network/internet security.

---

## 🗂 Modules & Topics

### Module 1 – Symmetric Encryption & Cryptographic Foundations
- **Classical Ciphers:** Caesar cipher, Vigenère cipher, Rail Fence, Hill cipher (matrix multiplication over GF(26))
- **Modern Symmetric Encryption:** DES (Data Encryption Standard), Triple-DES, AES (Advanced Encryption Standard)
- **Block vs Stream Ciphers:** ECB, CBC, CFB, OFB, CTR modes
- **Hashing:** SHA-1, SHA-256, MD5 — collision resistance, birthday paradox
- **Message Authentication Codes (MACs):** HMAC construction

### Module 2 – Public-Key Cryptography & PKI
- **RSA:** Key generation, encryption/decryption, digital signatures; modular arithmetic, Euler's totient
- **Diffie-Hellman:** Key exchange protocol, discrete log problem
- **Elliptic Curve Cryptography (ECC):** ECDH, ECDSA
- **Digital Certificates & PKI:** X.509, certificate chains, CAs, HTTPS/TLS handshake
- **Key Management:** symmetric vs asymmetric tradeoffs, hybrid encryption

### Module 3 – Operating System & Network Security
- **OS Security:** Unix permissions, setuid/setgid, access control lists, principle of least privilege
- **Buffer Overflow Attacks:** Stack smashing, NOP sleds, shellcode injection, return-to-libc
- **Firewalls:** Packet filtering, stateful inspection, application-layer gateways
- **Intrusion Detection/Prevention Systems (IDS/IPS):** Signature-based vs anomaly-based
- **Network Protocols:** TLS/SSL, IPSec, VPNs, SSH
- **Wireless Security:** WEP vulnerabilities, WPA2, 802.1X authentication
- **Malware:** Viruses, worms, trojans, ransomware — lifecycle and mitigation

---

## 💻 Projects & Assignments

### PA01 – Checksum Calculator (C) | Score: 100/100
**Description:** Implemented a checksum calculation program in C that reads binary files and computes various checksum algorithms. The program handled both fixed-size and variable-size inputs, performed bitwise operations, and correctly processed edge cases including empty files and maximum-size inputs.

**Skills demonstrated:**
- C programming: file I/O, bitwise operations, command-line argument parsing
- Understanding of data integrity verification
- Memory management without dynamic allocation

**Key implementation details:**
- Read input from stdin or file arguments
- Computed 8-bit, 16-bit, and 32-bit checksums
- Handled endianness correctly for multi-byte checksums
- Output formatted as hexadecimal strings

```c
// Core checksum logic (conceptual)
uint32_t checksum = 0;
while (fread(&byte, 1, 1, fp) == 1) {
    checksum += byte;
}
printf("%08X\n", checksum & 0xFFFFFFFF);
```

---

### PA02x – Hill Cipher Implementation (C) | Score: 100/100
**Description:** Implemented the Hill cipher — a polygraphic substitution cipher based on linear algebra — in C. The program performed matrix multiplication over the modular arithmetic field (mod 26), supporting both encryption and decryption. Decryption required computing the modular matrix inverse.

**Skills demonstrated:**
- Matrix multiplication and modular inverse in C
- Cryptographic algorithm implementation
- Handling of alphabetic-only input (stripping non-alpha characters)
- Two's complement arithmetic

**Key implementation details:**
- Supported configurable key matrix size (2×2 and 3×3)
- Read key matrix and plaintext from input file
- Computed `C = (K × P) mod 26` for encryption
- Computed modular inverse using extended Euclidean algorithm for decryption
- Output ciphertext as uppercase alphabetic string

```c
// Matrix-vector multiplication mod 26
for (int i = 0; i < n; i++) {
    result[i] = 0;
    for (int j = 0; j < n; j++) {
        result[i] = (result[i] + key[i][j] * plaintext[j]) % 26;
    }
}
```

---

### Wireshark Lab – Network Traffic Analysis | Score: 100/100
**Description:** Used Wireshark to capture and analyze live network traffic. Identified protocols (TCP, UDP, HTTP, HTTPS, DNS, ARP), inspected packet headers, analyzed a TCP three-way handshake, and examined TLS certificate exchange in an HTTPS session.

**Skills demonstrated:**
- Network packet capture and filtering
- Protocol analysis at multiple OSI layers
- Identifying plaintext vs encrypted traffic
- Reading TCP sequence/acknowledgment numbers

**Lab deliverables:**
- Annotated screenshots of packet captures
- Written analysis of identified protocols
- TCP handshake trace with SYN/SYN-ACK/ACK sequence numbers
- DNS query/response pair analysis

---

### Research Paper (RP1) | Score: 85/100
**Description:** Research paper on a current cybersecurity topic (social engineering attacks and phishing defense mechanisms). Covered attack taxonomy, psychological principles exploited, real-world case studies, and technical + non-technical countermeasures.

---

## 🛠 Tools & Technologies Used
- **C programming language** — all projects
- **Wireshark** — packet analysis lab
- **Cisco AnyConnect VPN** — secure lab access
- **LaTeX** — technical report writing
- **Linux/Unix** — development environment

---

## 📚 Key Concepts for Interviews
- Explain AES vs RSA and when to use each
- How does TLS work? (handshake → certificate → key exchange → symmetric encryption)
- What is a buffer overflow and how is it mitigated? (ASLR, stack canaries, DEP/NX bit)
- Difference between IDS and IPS
- How does Diffie-Hellman allow two parties to establish a shared secret over a public channel?

---

## 🎯 Career Relevance
This course directly maps to: **CompTIA Security+**, **CompTIA CySA+**, and foundational knowledge for **OSCP** (Offensive Security). The buffer overflow and cryptography content is tested in virtually every cybersecurity certification and technical interview.

---

*UCF Information Technology Program | Professor Michael McAlpin*
