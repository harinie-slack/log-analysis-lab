## Issue 1
**Log Entries:**

```plaintext
2023-02-17 09:34:09 127.0.0.1 127.0.0.1 TCP 3000 Allow 57289
```

**Description of log entries:** Localhost traffic on an unusual port (3000).

**Reason for concern:** Potential rogue process or misconfiguration.

**Potential impact:** Could indicate data exfiltration or unauthorized access.

**Possible explanations:** Misconfiguration, command and control attack, or legitimate service.

## Issue 2
**Log Entries:**
```plaintext
2023-02-17 09:34:14 192.168.1.49 216.109.119.63 TCP 25 Allow 7421
```
**Description of log entries:** Allowed mail relay on port 25

**Reason for concern:** Port 25 used for SMTP, vulnerable to phishing

**Potential impact:** Breach of sensitive information to uknown receivers

**Possible explanations:** Phishing attack

## Issue 3
**Log Entries:**
```plaintext
2023-02-17 09:36:07 192.168.1.61 217.23.2.15 TCP 21 Allow 3629

2023-02-17 09:36:15 192.168.1.61 141.98.10.195 TCP 21 Allow 2745
```
**Description of log entries:** File transfer allowed for other network device

**Reason for concern:** Port 21 used for FTP, SFTP should be used for secure transfers. Receiver on outside network.

**Potential impact:** Could be an unknown receiver wanting access to files

**Possible explanations:** Command and control attack or legitimate service

## Issue 4
**Log Entries:**
```plaintext
2023-02-17 09:34:50 fdf8:f53b:82e4::53 fdf8:f53b:82e4:0:1652:14ff:fe0b:b71c TCP 22 Deny 0
```
**Description of log entries:** Connection attempt to ipv6 address on port 22 was denied 

**Reason for concern:** Packet size of 0 to ipv6 address indicates a probing attempt

**Potential impact:** Could result in a data breach is passwords are retrieved

**Possible explanations:** Misfugured client, internal attempt or brute force attempt

## Issue 5
**Log Entries:**
```plaintext
2023-02-17 09:38:24 192.168.1.72 111.221.29.254 TCP 443 Deny 0
2023-02-17 09:38:31 192.168.1.72 111.221.29.254 TCP 443 Deny 0
2023-02-17 09:38:39 192.168.1.72 111.221.29.254 TCP 443 Deny 0
```
**Description of log entries:** Multiple denied attempts from internal to IP to external IP on HTTPS port

**Reason for concern:** User could be attempting to bypass firewall on a restricted device. Multiple attempts could also indicate that it could be a phishing attack by clicking on an unknown link.

**Potential impact:** Compromisation of information

**Possible explanations:** Misfigured application or command and control attempt

## Issue 6
**Log Entries:**
```plaintext
2023-02-17 09:34:35 192.168.1.31 8.8.8.8 TCP 53 Allow 435
2023-02-17 09:34:36 192.168.1.31 8.8.4.4 UDP 53 Allow 289
```
**Description of log entries:** Allowed connections to Google's public DNS

**Reason for concern:** One entry is via UDP and the other is TCP. It is also using a public DNS which could be questioning

**Potential impact:** If the user is restricted to only accessing the internal DNS, company information could be compromised if public DNS is used

**Possible explanations:** Legitimate activity or going against company protocols to use a public DNS

## Issue 7
**Log Entries:**
```plaintext
2023-02-17 09:37:09 192.168.1.229 255.255.255.255 UDP 443 Allow 6273
```
**Description of log entries:** HTTPS traffic on UDP

**Reason for concern:** HTTPS usual goes through TCP, going through UDP is very unusual

**Potential impact:** Seeing it go through UDP could imply that the connection is used for something malicious

**Possible explanations:** Misconfigured application or legitimate activity

## Issue 8
**Log Entries:**
```plaintext
2023-02-17 09:39:03 192.168.1.19 40.94.31.197 TCP 1433 Allow 37419
2023-02-17 09:39:08 192.168.1.19 40.94.25.38 TCP 1433 Allow 32780
2023-02-17 09:39:11 192.168.1.19 40.94.28.182 TCP 1433 Allow 41935
```
**Description of log entries:** Allowing multiple attempts to outbound servers on Microsoft SQL port

**Reason for concern:** Allowing outbound database connections to external IP addresses can be risky

**Potential impact:** Large amounts data could be transferred to unknown receivers

**Possible explanations:** Misfigured application and data infiltration 

## Issue 9
**Log Entries:**
```plaintext
2023-02-17 09:36:49 192.168.1.101 192.168.1.255 UDP 137 Allow 78
```
**Description of log entries:** NBNS from source to broadcast allowed on port 78

**Reason for concern:** If many attempts are made it could be a sign of malware

**Potential impact:** Malware could be spread to a Windows machine

**Possible explanations:** Legitimate connection or malware

## Issue 10
**Log Entries:**
```plaintext
2023-02-17 09:36:29 192.168.1.119 104.244.42.1 TCP 80 Allow 55713
```
**Description of log entries:** Large volume of outbound traffice on port 80 which is HTTP

**Reason for concern:** Secure transfers should be sent via HTTPS on port 443

**Potential impact:** Information could be comprised over the web if the connection is not secure and multiple attempts are made

**Possible explanations:** Legitimate activity or data loss during transfer