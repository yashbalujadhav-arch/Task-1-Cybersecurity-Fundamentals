# 📚 Cybersecurity Fundamentals Notes — Task 1

---

## 1. The CIA Triad
* **Confidentiality:** Guarantees data is accessible only to authorized users.
  * *Examples:* Encryption (AES), Access Control Lists (ACLs), Multi-Factor Authentication (MFA).
* **Integrity:** Ensures data remains accurate, complete, and untampered with.
  * *Examples:* Cryptographic Hash Functions (SHA-256, MD5), Digital Signatures.
* **Availability:** Ensures systems and data are reliable and accessible when needed.
  * *Examples:* System Redundancy, Backups, DDoS Mitigation, Load Balancers.

---

## 2. Common Threat Types & Attack Vectors
* **Phishing:** Social engineering attacks via deceptive communications to steal credentials or sensitive information.
* **Malware:** Software built to compromise systems (Trojans, Ransomware, Spyware, Worms).
* **SQL Injection (SQLi):** Inserting malicious SQL queries into application inputs to manipulate database execution.
* **Brute Force:** Testing combination after combination until credentials match.
* **Denial of Service (DoS/DDoS):** Flooding services with traffic to make them unavailable to legitimate users.

---

## 3. Networking Essentials
* **OSI Model Overview:**
  1. *Physical* — Cables, physical media
  2. *Data Link* — MAC addresses, switches
  3. *Network* — IP addresses, routing
  4. *Transport* — TCP/UDP, ports
  5. *Session* — Connection sessions
  6. *Presentation* — Data encryption, formatting
  7. *Application* — HTTP/HTTPS, DNS, SSH, FTP
* **Core Protocols:**
  * **TCP:** Connection-oriented, reliable (uses 3-way handshake: SYN, SYN-ACK, ACK).
  * **UDP:** Connectionless, fast transmission without delivery guarantees.
  * **DNS (Port 53):** Resolves hostnames to IP addresses.
  * **HTTP / HTTPS (Port 80 / 443):** Web traffic protocols (unencrypted vs TLS-encrypted).

---

## 4. Cryptography Fundamentals
* **Symmetric Encryption:** Single shared key for both encryption and decryption (e.g., AES).
* **Asymmetric Encryption:** Public key encrypts; private key decrypts (e.g., RSA).
* **Hashing:** One-way mathematical function producing a fixed-size string (e.g., SHA-256).

---

## 5. Key Security Tools
* **Wireshark:** Network packet analyzer for traffic inspection.
* **Nmap:** Port scanner for host discovery and auditing.
* **Burp Suite:** Intercepting proxy for web application testing.
* **Netcat:** CLI utility for network debugging and banner grabbing.
