# Commands and Payloads

Listed in the order they appear in the article. Targets are not included in the article's commands, and IP addresses are replaced with placeholders. Entries holding only an option or script name are not full commands.

## 1. ARP host discovery

Finds live hosts on the local subnet using ARP requests, without a port scan.

```bash
sudo nmap -PR -sn
```

## 2. UDP host discovery

Finds live hosts using UDP probes, without a port scan.

```bash
sudo nmap -PU -sn
```

## 3. FIN scan option

Sends a standalone FIN segment.

```text
-sF
```

## 4. Null scan option

Sends a segment with no control flags set.

```text
-sN
```

## 5. Xmas scan option

Sets the FIN, PSH and URG flags.

```text
-sX
```

## 6. TCP connect scan

Checks TCP ports by completing full connections.

```bash
nmap -sT
```

## 7. UDP scan

Checks UDP ports.

```bash
sudo nmap -sU
```

## 8. HTTP request payload

Request shown in the article's NSE section.

```http
POST / HTTP/1.1
Host: <SECOND_HOST_IP>
User-Agent: Nmap NSE Script Engine
```

## 9. NSE http-date script

Runs a SYN scan without DNS resolution and reads the web server's date.

```bash
nmap -sS -n --script "http-date"
```

## 10. SSH algorithm script

NSE script that lists the SSH server's key exchange and encryption algorithms.

```text
ssh2-enum-algos
```

## 11. SSH hardening (`/etc/ssh/sshd_config`)

Limits SSH to the listed ciphers and key exchange algorithm.

```text
# Enforce strong, modern cipher selections
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com
KexAlgorithms curve25519-sha256@libssh.org
```

## 12. Nginx hardening

Removes the Nginx version number from headers.

```nginx
# Hide exact application versions in Nginx headers
server_tokens off;
```
