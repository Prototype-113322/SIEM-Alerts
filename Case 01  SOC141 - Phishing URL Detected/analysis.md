# Case 01: SOC141 - Phishing URL Detected

---

## Event Details

- **Event ID:** 86
- **Event Time:** 2021-03-22 21:23:12 (UTC+03:00)
- **Rule:** SOC141 - Phishing URL Detected
- **Role:** Security Analyst
- **Alert Type:** Proxy
- **Difficulty:** Beginner

---

## User & Device Information

- **Username:** ellie
- **Hostname:** EmilyComp
- **Source IP:** 172.16.17.49
- **User Agent:**
  `Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/79.0.3945.88 Safari/537.36`

---

## Network Information

- **Destination IP:** 91.189.114.8
- **Destination Hostname:** mogagrocol.ru
- **Device Action:** Allowed

---

## Suspicious URL

`http://mogagrocol.ru/wp-content/plugins/akismet/fv/index.php?email=ellie@letsdefend.io`

![alt text](image.png)

---

## Analysis:

### Create Investigation Ticket

![alt text](image-1.png)

### Alert Type: Proxy

### Start using Playbook

### Collection Data

Please check alert details for belows.

Source Address\
Destination Address\
User-Agent

### Look at the log management:

We have these info from alert:

- **Username:** ellie
- **Hostname:** EmilyComp
- **Source IP:** 172.16.17.49
- **Destination IP:** 91.189.114.8

Filter -> Source Address contains: 172.16.17.49, Destination Address contains: 91.189.114.8

![alt text](image-2.png)

We get two logs in result\
Now analyze both logs

### Proxy Log

- **Timestamp:** 2021-03-22 23:23:54
- **Log Type:** Proxy
- **Source IP:** 172.16.17.49
- **Source Port:** 55662
- **Destination IP:** 91.189.114.8
- **Destination Port:** 80
- **Request URL: http://mogagrocol.ru/wp-content/plugins/akismet/fv/index.php?email=ellie@letsdefend.io**

### Firewall Log

- **Timestamp:** 2021-03-22 23:23:16
- **Log Type:** Firewall
- **Source IP:** 172.16.17.49
- **Source Port:** 55662
- **Destination IP:** 91.189.114.8
- **Destination Port:** 80

### Now analyze the Url that was requested by virustotal, ciscotalos, hybrid analysis, anyrun, abuseipdb

-- VirusTotal = 11/93

### VirusTotal: Threat Intelligence Results

| **Security Vendor**     | **Detection / Classification** |
| ----------------------- | ------------------------------ |
| alphaMountain.ai        | Phishing                       |
| BitDefender             | Business                       |
| Sophos                  | Phishing and Fraud             |
| Webroot                 | Phishing and Other Frauds      |
| Forcepoint ThreatSeeker | Business and Economy           |

**Summary:** Multiple security vendors flag the domain as phishing-related, indicating potential malicious activity.

![alt text](image-3.png)

### Hybrid Analysis

Threat Score = 100/100\
AV Detection = 1/6

![alt text](image-4.png)

Phishing\
Malicious domain detected

### URLhaus Threat Intelligence Report

- **ID:** 3428388
- **URL:** [http://mogagrocol.ru/wp-content/plugins/akismet/fv/index.php?email=121212@letsdefend.io](http://mogagrocol.ru/wp-content/plugins/akismet/fv/index.php?email=121212@letsdefend.io)
- **URL Status:** Offline
- **Host:** [mogagrocol.ru](https://urlhaus.abuse.ch/host/mogagrocol.ru/)
- **Date Added:** 2025-02-05 06:43:34 UTC
- **Threat Type:** Malware Download
- **Source:** URLhaus (abuse.ch)

### CiscoTalos Web Reputation

-- Web Reputation Untrusted
-- Threat Category: Malware
Malicious Sites

### Verdict of URL:

Malicious

### Has Anyone Accessed IP/URL/Domain?

Check with Log Management whether there is a device that can access these addresses from devices in the network. Also Find answers to the following questions

Raw Log contains: http://mogagrocol.ru

![alt text](image-7.png)

### Is there any access to URL?

Yes (In log Management)

### When was it accessed?

2021-03-22 23:23:54 (Proxy Log Timestamp)

### What is the source address?

172.16.17.49

### What is the destination address?

91.189.114.8

### Which user tried to access?

Ellie

### What is User Agent?

Chrome 79 on Windows 7 (Windows NT 6.1)

### Is the request blocked?

No, the device action was Allowed.

### Is there any access to URL?

Yes, the proxy log records the HTTP request.

### Contained the Employee Machine

Done

![alt text](image-6.png)

---

## Verdict:

True Positive
