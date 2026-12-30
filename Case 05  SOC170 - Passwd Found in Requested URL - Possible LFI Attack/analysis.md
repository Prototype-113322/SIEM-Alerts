# Case 05: SOC170 - Passwd Found in Requested URL - Possible LFI Attack

---

## Event Details

- **Event ID:** 120
- **Event Time:** 2022-03-01 10:10:41 (UTC+03:00)
- **Rule:** SOC170 - Passwd Found in Requested URL - Possible LFI Attack
- **Role:** Security Analyst
- **Alert Type:** Web Attack
- **Difficulty:** Easy

---

## Attack Information

- **MITRE ATT&CK:** [T1190](https://attack.mitre.org/techniques/T1190/) – Exploit Public-Facing Application
- **Alert Trigger Reason:** URL Contains passwd
- **HTTP Request Method:** GET
- **Requested URL:** [https://172.16.17.13/?file=../../../../etc/passwd](https://172.16.17.13/?file=../../../../etc/passwd)

---

## Network Information

- **Source IP Address:** 106.55.45.162
- **Destination IP Address:** 172.16.17.13
- **Hostname:** WebServer1006

---

## Device Information

- **User-Agent:** `Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; .NET CLR 1.1.4322)`
- **Device Action:** Allowed

### Alert triggered because of path tranversal vulnerability

Attacker is trying to extract private information from server ../../../../etc/passwd

![alt text](image.png)

![alt text](image-1.png)

---

## HTTP Request Details

- **User-Agent:** `Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; .NET CLR 1.1.4322)`
- **Request URL:** [https://172.16.17.13/?file=../../../../etc/passwd](https://172.16.17.13/?file=../../../../etc/passwd)
- **Request Method:** GET
- **Device Action:** Permitted

---

## HTTP Response Details

- **HTTP Response Status:** 500 (Internal Server Error)
- **HTTP Response Size:** 0 bytes

### When did attacker attempt?

2022-03-01 12:10:26

### What is the source ip address of attacker?

106.55.45.162 (Public IP)

### What is the destination ip address of server?

172.16.17.13 (Private IP)

### Source Port?

49028

### Destination Port?

443

### Was attacker request was allowed or blocked?

Allowed

### What was the status from server?

500 (Internal Server Error)

### Did attacker make any other request after this?

No

### Analysis of Attacker IP:

106.55.45.162

### Cisco Talos:

![alt text](image-2.png)

- IP Reputation = Neutral

### VirusTotal

![alt text](image-3.png)

- Detection: 0/92

### AbuseIPdb

- Neutral Activity

### IP Address & Network Intelligence

- **Network Range:** 106.52.0.0/14
- **Autonomous System Number (ASN):** AS45090
- **Autonomous System Label:** Shenzhen Tencent Computer Systems Company Limited
- **Regional Internet Registry (RIR):** APNIC
- **Country:** China (CN)
- **Continent:** Asia (AS)

---

## Verdict

- True Positive.
- Exploitation Status: No successful exploitation was established. The server returned HTTP 500 with an empty response.
- Attacker didn't attempt other requests.
- A neutral IP reputation doesn't mean the activity itself is benign.

---

## Recommended Actions:

- Review the application's file-handling mechanisms for path traversal vulnerabilities.
- Monitor the source IP for additional suspicious activity.
- Review application logs for any evidence of unauthorized file access.
