# Case 06: SOC169 - Possible IDOR Attack Detected

---

## Event Details

- **Event ID:** 119
- **Event Time:** 2022-02-28 22:48:05 (UTC+03:00)
- **Rule:** SOC169 - Possible IDOR Attack Detected
- **Role:** Security Analyst
- **Alert Type:** Web Attack
- **Difficulty:** Medium

---

## Attack Information

- **MITRE ATT&CK:** [T1190](https://attack.mitre.org/techniques/T1190/) – Exploit Public-Facing Application
- **Alert Trigger Reason:** Consecutive requests to the same page
- **HTTP Request Method:** POST
- **Requested URL:** [https://172.16.17.15/get_user_info/](https://172.16.17.15/get_user_info/)

---

## Network Information

- **Source IP Address:** 134.209.118.137
- **Destination IP Address:** 172.16.17.15
- **Hostname:** WebServer1005

---

## Device Information

- **User-Agent:** `Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; .NET CLR 1.1.4322)`
- **Device Action:** Allowed

https://172.16.17.15/get_user_info/

Attacker tried to get user information by manipulating webpage content - Insecure Direct Object Reference (IDOR)

![alt text](image.png)

There are 5 logs related to attacker source IP

### When did the attacker attempt?

2022-03-01 00:48:01

### What is the source IP of attacker?

134.209.118.137

### What is the destination IP of Server?

172.16.17.15

### First Log Data:

```text
User-Agent: Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; .NET CLR 1.1.4322)

Request URL: https://172.16.17.15/get_user_info/
Device Action: Permitted
Request Method: POST
POST Parameters: ?user_id=5
HTTP Response Size:: 267
HTTP Response Status: 200

Date Time: 2022-03-01 00:48:01
```

### Second Log Data:

```text
User-Agent: Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; .NET CLR 1.1.4322)

Request URL: https://172.16.17.15/get_user_info/
Device Action: Permitted
Request Method: POST
POST Parameters: ?user_id=4
HTTP Response Size:: 158
HTTP Response Status: 200

Date Time: 2022-03-01 00:47:37
```

### Third Log Data:

```text
User-Agent: Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; .NET CLR 1.1.4322)

Request URL: https://172.16.17.15/get_user_info/
Device Action: Permitted
Request Method: POST
POST Parameters: ?user_id=3
HTTP Response Size:: 351
HTTP Response Status: 200

Date Time: 2022-03-01 00:46:14
```

### Fourth Log Data:

```text
User-Agent: Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; .NET CLR 1.1.4322)

Request URL: https://172.16.17.15/get_user_info/
Device Action: Permitted
Request Method: POST
POST Parameters: ?user_id=1
HTTP Response Size:: 188
HTTP Response Status: 200

Date Time: 2022-03-01 00:45:43
```

### Fifth Log Data:

```text
User-Agent: Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; .NET CLR 1.1.4322)

Request URL: https://172.16.17.15/get_user_info/
Device Action: Permitted
Request Method: POST
POST Parameters: ?user_id=2
HTTP Response Size:: 253
HTTP Response Status: 200

Date Time: 2022-03-01 00:45:00
```

Alert fired after 5th attempt

---

## HTTP Response Code: 200. Which means that status ok. It didnt decline the request or showing internal server error

---

## HTTP Response Size is also different in all request which means that server response is different on each request.

### Now Investigate Web Server 1005 from EDR (Endpoint Security)

There is no info in it.

But we should do containment on the Web Server 1005 in order to do a full scan.

### Analyzing attacker IP:

134.209.118.137

### CiscoTalos: Sender IP Reputation: Poor

### VirusTotal: 0/92 (Neutral)

### AbuseIPdb: Neutral Activity

---

## Verdict:

True Positive\
Malicious Activity\
HTTP response size is different in all requests, Potential unauthorized data access – requires further validation.\
There is no need to block IP. It has a neutral status. Monitor activity from this IP.\
Also check if you can access info from just writing this request to verify vulnerability -> https://172.16.17.15/get_user_info/ and change valuse in a POST Parameters: ?user_id=n\
If vulnerability occurs then contain the webserver. also update security.
