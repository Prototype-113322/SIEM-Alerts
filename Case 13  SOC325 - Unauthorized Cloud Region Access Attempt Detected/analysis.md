# Case 13: SOC325 - Unauthorized Cloud Region Access Attempt Detected

---

## Event Details

- **Event ID:** 303
- **Event Time:** 2024-09-24T08:21:15+03:00
- **Rule:** SOC325 - Unauthorized Cloud Region Access Attempt Detected
- **Role:** Security Analyst
- **Alert Type:** Web Attack
- **Difficulty:** Easy
- **MITRE ATT&CK:** T1586, T1078, T1133, T1535
- **Username:** test@letsdefend.io
- **Request URL:** POST /accounts/login HTTP/1.1 403 512
- **Device Action:** Blocked
- **Source Address:** 134.209.145.73
- **Destination Address:** 52.15.206.21
- **Trigger Reason:** Too many access attempts with the same user were detected in a short period of time from an unauthorized (configured as “unused” or “unsupported”) cloud region.

### When did the attack happened that caused an alert?

2024-09-24 10:21:11

### What's the source IP Address?

134.209.145.73

### What's the destination IP Address?

52.15.206.21 (Cloud Server)

### What's the username that was used to attempt login in cloud?

test@letsdefend.io

There are more than 50 logs between attacker and server.

All proxy log contains 403 code (Forbidden). Access Denied

All firewall logs tell us that it block the action to the request POST /accounts/login and denied access.

Attacker only communicates with a cloud server.

First attack happen at: 2024-09-24 09:25:12

### Firewall Log:

```text
msg: Suspicious activity from unused cloud region detected, connection blocked

url: /accounts/login
date: 2024-09-25
user: test@letsdefend.io
action: blocked
domain: app.letsdefend.io
dst_ip: 52.15.206.21
method: POST
reason: access_denied
src_ip: 134.209.145.73
subtype: webfilter
dst_port: 443
policyid: 1
severity: critical
src_port: 50231
```

### Proxy Log:

```text
date: 25/Sep/2024

referer: -
request: [object Object]
user_id: -
ip_address: 134.209.145.73
user_agent: Mozilla/5.0
response_code: 403
response_size: 512
client_identity: -
warning_message: Suspicious request from unused cloud region (134.209.145.73)
```

Now look for more info in AWS Endpoint.

There is no info related about any successful attempt made by attacker

### IP Analysis:

134.209.145.73

### VirusTotal:

5/92 (Verdict: Phishing)

![alt text](image.png)

Network - 134.209.0.0/16\
Autonomous System Number - 14061\
Autonomous System Label - DigitalOcean, LLC\
Regional Internet Registry - APNIC\
Country IN\
Continent AS

### CiscoTalos:

Sender IP Reputation - Neutral\
Web Reputation - Questionable

### AbuseIPDB:

100% Critical\
9,371 reports about being a malicious (Attempting SSH Vulnerability on servers)

![alt text](image-1.png)

---

## Verdict:

- True Positive.
- There was no successful login attempt by attacker.
- Block the Malicious IP Address.
- Attacker only communicate with cloud server.
- There is no need to contain the cloud server.
