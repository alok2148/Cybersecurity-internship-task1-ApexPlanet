# Task 1 – Foundation & Environment Setup Notes

**Internship:** Cybersecurity & Ethical Hacking Internship – ApexPlanet Software Pvt. Ltd.
**Author:** Alok Kumar
**Timeline:** Days 1–12

## 1. Cybersecurity Basics

**CIA Triad**
- **Confidentiality** – keeping data private (e.g. encryption at rest/in transit).
- **Integrity** – ensuring data isn't tampered with (e.g. checksums, hashing).
- **Availability** – ensuring systems stay up and accessible (e.g. redundancy, backups).

**Common Threat Types**
- **Phishing** – tricking users into revealing credentials via fake emails/sites.
- **Malware** – malicious software (viruses, trojans, worms) that damages or spies on systems.
- **DDoS** – overwhelming a service with traffic to take it offline.
- **SQL Injection** – injecting malicious SQL through input fields to manipulate a database.
- **Brute Force** – repeatedly guessing passwords until one works.
- **Ransomware** – encrypts a victim's files and demands payment for the decryption key.

**Attack Vectors**
- **Social Engineering** – manipulating people (not systems) into giving up access.
- **Wireless Attacks** – exploiting weak Wi-Fi security (e.g. WEP cracking, evil twin APs).
- **Insider Threats** – malicious or careless actions by someone with legitimate access.

## 2. Lab Environment Setup

- Installed **VirtualBox** as the hypervisor.
- Imported **Kali Linux** as the attacker machine.
- Set up **Metasploitable2** and **DVWA** as vulnerable target machines.
- Configured all VMs on a **Host-Only Adapter** so the lab network is isolated from the internet and my main network.

This gives a safe, repeatable environment for scanning, exploitation, and defense practice through the rest of the internship.

## 3. Linux Fundamentals

| Command | Purpose |
|---|---|
| `cd` | Change directory |
| `ls` | List files in a directory |
| `pwd` | Print current working directory |
| `chmod` | Change file/directory permissions |
| `chown` | Change file/directory owner |
| `apt` | Install/manage packages (Debian-based) |
| `dpkg` | Low-level package management |
| `ifconfig` | View/configure network interfaces |
| `ping` | Test connectivity to a host |
| `netstat` | Show network connections/ports |
| `traceroute` | Trace the network path to a host |

## 4. Networking Basics

- **OSI Model** – 7 layers (Physical, Data Link, Network, Transport, Session, Presentation, Application) describing how data moves across a network.
- **TCP/IP Suite** – the real-world protocol stack that implements networking (IP for addressing, TCP/UDP for transport).
- **DNS** – resolves domain names to IP addresses.
- **HTTP vs HTTPS** – HTTPS adds TLS encryption on top of HTTP, protecting data in transit.
- **IP Addressing, Subnetting, NAT** – how devices get addresses, how networks are divided into subnets, and how NAT lets private IPs share a public one.

## 5. Cryptography Basics

- **Symmetric Encryption** – same key for encryption and decryption (fast, e.g. AES).
- **Asymmetric Encryption** – public/private key pair (slower, e.g. RSA), used for secure key exchange.
- **Hashing** – one-way function (MD5, SHA256) used to verify integrity, not to encrypt.
- **SSL/TLS & Digital Certificates** – certificates prove identity and enable encrypted web traffic.

**Hands-on: OpenSSL encryption/decryption**
```
openssl enc -aes-256-cbc -salt -in message.txt -out message.enc
openssl enc -d -aes-256-cbc -in message.enc -out decrypted.txt
```

## 6. Tool Familiarization

- **Wireshark** – captures and inspects network packets.
- **Nmap** – scans networks for open ports and running services (`nmap -sV <target-IP>`).
- **Burp Suite** – intercepting web proxy for analyzing/modifying HTTP requests.
- **Netcat** – simple tool for reading/writing data across network connections (`nc -lvp 4444`).

## Deliverables Completed

- [x] Lab Setup Report with screenshots (Kali Linux, Metasploitable2, Wireshark capture)
- [x] GitHub repo with notes and Linux cheat-sheet
- [x] 5-minute video walkthrough of lab setup
