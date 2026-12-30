# Technical Case Study: Advanced Network Reconnaissance & Service Fingerprinting

> **Legal disclaimer:** This project and accompanying documentation are intended strictly for educational and authorized security research purposes within controlled, isolated lab environments. No real-world infrastructure or production systems were targeted. All sensitive data, IP addresses, session tokens, and identifiers have been completely sanitized or redacted. This content is provided to demonstrate network mapping methodologies, command-line reconnaissance tools, and defensive analysis for application security learning purposes only.

## Overview

This case study analyzes enterprise network environments using layer-2 discovery, specialized packet scanning, and the Nmap Scripting Engine (NSE). Missing structural segregation and verbose application headers quickly give a threat actor a clear blueprint of target systems.

## Objectives

- Document how varying TCP flags, custom UDP probes, and cryptographic service enumeration reveal infrastructure configurations.
- Dissect target topologies and verify internal listening sockets.
- Implement security engineering fixes.

## Tools and Environment

| Item | Detail |
|---|---|
| Assessment phase | Active reconnaissance and service fingerprinting |
| Methodologies | Stealth SYN mapping, layer-2 ARP auditing, UDP service discovery, custom TCP scan flags, cryptographic engine enumeration |
| Tools | Nmap, Netcat (`nc`), Wireshark packet capture analysis |
| Environment | Controlled, isolated lab |
| Remediation priority | High (cryptographic hardening and port obfuscation) |

## Method

IP addresses are replaced with placeholders. All commands are collected in [commands.md](commands.md).

### 1. Host discovery with ARP

Target availability is verified before deeper port work. On the same layer-2 broadcast domain, endpoint policies often drop ICMP ping requests, so Nmap was set to send ARP queries instead:

```bash
sudo nmap -PR -sn
```

ARP is required for local network communication, so these queries reliably bypass local operating system firewalls. A 256-address range was checked in 3.12 seconds, identifying active hosts without more intrusive layer-4 scans.

### 2. Host discovery with UDP probes

For targets across routing boundaries, UDP probes to closed ports trigger ICMP Type 3, Code 3 (Port Unreachable) responses from active hosts:

```bash
sudo nmap -PU -sn
```

### 3. Custom TCP scan flags

Understanding the TCP header lets an analyst craft non-standard packets and see how firewalls statefully monitor connections.

```text
0                   1                   2                   3
  0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
 +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
 |           Source Port         |          Destination Port     |
 +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
 |                        Sequence Number                        |
 +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
 |                    Acknowledgment Number                      |
 +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
 |  Data |           |U|A|P|R|S|F|                               |
 | Offset| Reserved  |R|C|S|H|Y|I|            Window             |
 |       |           |G|K|H|T|N|N|                               |
 +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

| Scan | Option | Behaviour |
|---|---|---|
| FIN | `-sF` | Sends a standalone FIN segment. Open ports should ignore it; closed ports return an immediate RST. |
| Null | `-sN` | Sends a segment with no control flags set. |
| Xmas | `-sX` | Sets the FIN, PSH, and URG flags together. |

FIN and Null scans tested whether perimeter controls handled non-standard flag combinations. These scans rely on raw socket responses to find services behind legacy or poorly configured filters.

### 4. Port state identification

A multi-port audit of the primary target (`<TARGET_IP>`) confirmed several externally accessible services:

```bash
nmap -sT
```

### 5. UDP audit

UDP is connectionless and returns no handshake, so scanning it needs structured timeouts. A UDP scan of the target was analyzed alongside a live Wireshark capture:

```bash
sudo nmap -sU
```

### 6. Nmap Scripting Engine

Lua scripts from NSE were run to automate service auditing. The article shows this request:

```http
POST / HTTP/1.1
Host: <SECOND_HOST_IP>
User-Agent: Nmap NSE Script Engine
```

The `http-date` script was used to check the server's internal time:

```bash
nmap -sS -n --script "http-date"
```

### 7. SSH cryptographic audit

An exposed SSH endpoint must be hardened against brute-force attacks and cryptographic weaknesses. The `ssh2-enum-algos` script extracted its supported key exchange and encryption algorithms.

## Results

- The firewall allowed several FIN and Null probes to reach internal services, indicating incomplete stateful inspection.
- The UDP capture showed Destination Unreachable replies for closed ports.
- RPCBind was externally accessible, including over UDP. This gives attackers service mapping information; impact depends on exposure, trust boundaries, and the services registered through RPC.
- SSH exposed multiple algorithms that should be reviewed against organizational hardening standards.

### Service fingerprint

```text
PORT    STATE SERVICE VERSION
22/tcp  open  ssh     OpenSSH 9.2p1 Debian 2+deb12u3 (protocol 2.0)
53/tcp  open  domain  ISC BIND 9.18.28-1-deb12u2 (Debian Linux)
|_dns-nsid: bind.version: 9.18.28-1-deb12u2-Debian
80/tcp  open  http    nginx 1.22.1
|_http-server-header: nginx/1.22.1
|_http-title: Welcome to nginx on Debian!
110/tcp open  pop3    Dovecot pop3d
111/tcp open  rpcbind 2-4 (RPC #100000)
```

### Findings summary

| Finding | Severity | Description | Impact |
|---|---|---|---|
| Verbose service version disclosure | Medium-High | Public-facing services exposed exact software versions through headers and banners (nginx 1.22.1, OpenSSH 9.2p1, ISC BIND 9.18). | Attackers can rapidly identify known vulnerabilities for those releases. |
| RPCBind exposure | Medium-High | RPCBind was reachable from the network perimeter. | Enumeration details may assist later reconnaissance. |
| Cryptographic configuration review required | Medium-High | SSH exposed multiple algorithms that should be validated against organizational standards. | Weak or deprecated algorithms may increase the risk of downgrade attacks. |

## Remediation

- **Restrict RPCBind (port 111):** bind it to localhost or trusted internal networks, apply host-based firewall rules, and disable it where not required.
- **Harden SSH:** update `/etc/ssh/sshd_config` to disable legacy key formats and enforce modern ciphers.

  ```text
  # Enforce strong, modern cipher selections
  Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com
  KexAlgorithms curve25519-sha256@libssh.org
  ```

- **Hide server versions:** update the Nginx configuration.

  ```nginx
  # Hide exact application versions in Nginx headers
  server_tokens off;
  ```

- **Deploy stateful firewalls:** drop invalid TCP flag combinations, including standalone FIN or Null packets, before they reach internal endpoints.

## Lessons Learned

- **Information over-exposure:** default profiles expose detailed operating system information, such as Debian and Dovecot version strings.
- **Cipher suite gaps:** unhardened SSH cryptography exposes management interfaces to potential downgrade attacks.
- **Scan flag resilience:** standard packet filtering often fails to detect or block Null or FIN scans, so stateful inspection is needed.

## Original Article

[Technical Case Study: Advanced Network Reconnaissance & Service Fingerprinting](https://medium.com/@abiodun475/technical-case-study-advanced-network-reconnaissance-service-fingerprinting-feec823646cb)
