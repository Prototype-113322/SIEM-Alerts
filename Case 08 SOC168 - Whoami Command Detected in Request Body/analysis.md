# Case 08: SOC168 - Whoami Command Detected in Request Body

---

## Event Details

- **Event ID:** 118
- **Event Time:** 2022-02-28 04:12:45 (UTC+03:00)
- **Rule:** SOC168 - Whoami Command Detected in Request Body
- **Role:** Security Analyst
- **Alert Type:** Web Attack
- **Difficulty:** Easy

---

## Attack Information

- **MITRE ATT&CK:** [T1190](https://attack.mitre.org/techniques/T1190/) – Exploit Public-Facing Application
- **Alert Trigger Reason:** Request Body Contains `whoami` string
- **HTTP Request Method:** POST
- **Requested URL:** [https://172.16.17.16/video/](https://172.16.17.16/video/)

---

## Network Information

- **Source IP Address:** 61.177.172.87
- **Destination IP Address:** 172.16.17.16
- **Hostname:** WebServer1004

---

## Device Information

- **User-Agent:** `Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; SV1)`
- **Device Action:** Allowed

![alt text](image.png)

### When did the whoami command run?

2022-02-28 06:12:00

![alt text](image-1.png)

Traffic flows from Internet to Server

### Source IP of attacker?

61.177.172.87

### Destination IP of Server?

172.16.17.16 (WebServer1004)

There are six logs between Attacker and Server

### First Log:

```text
DateTime = 2022-02-28 06:11:06

User-Agent: Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; SV1)

Request URL: https://172.16.17.16/video/
Device Action: Permitted
Request Method: POST
POST Parameters: ?c=ls
HTTP Response Size:: 1021
HTTP Response Status: 200
```

### Second Log:

```text
DateTime = 2022-02-28 06:12:00

User-Agent: Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; SV1)

Request URL: https://172.16.17.16/video/
Device Action: Permitted
Request Method: POST
POST Parameters: ?c=whoami
HTTP Response Size:: 912
HTTP Response Status: 200
```

### Third Log:

```text
DateTime = 2022-02-28 06:13:37

User-Agent: Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; SV1)

Request URL: https://172.16.17.16/video/
Device Action: Permitted
Request Method: POST
POST Parameters: ?c=uname
HTTP Response Size:: 910
HTTP Response Status: 200
```

### Fourth Log:

```text
DateTime = 2022-02-28 06:14:09

User-Agent: Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; SV1)

Request URL: https://172.16.17.16/video/
Device Action: Permitted
Request Method: POST
POST Parameters: ?c=cat /etc/passwd
HTTP Response Size:: 1321
HTTP Response Status: 200
```

### Fifth Log:

```text
User-Agent: Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; SV1)

Request URL: https://172.16.17.16/video/
Device Action: Permitted
Request Method: POST
POST Parameters: ?c=cat /etc/shadow
HTTP Response Size:: 1501
HTTP Response Status: 200
```

Attacker is using server-vulnerability in terms of retrieving data by using POST Method to run commands in a server machine

Each request has a Status 200 (OK) and also having different reponse size in each one.

Checking terminal history of WebServer1004.

These commands were run on WebServer.

![alt text](image-2.png)

Containment of the WebServer for further analysis.

### Now analysis of Attacker IP:

### CiscoTalos:

Sender IP Reputation - Poor\
Web Reputation - Untrusted\
Classification - malicious

![alt text](image-3.png)

### AbuseIPdb:

61.177.172.87 has been reported 84,982 times. The most recent report is from 3 months ago.\
Status - Neutral

### VirusTotal:

![alt text](image-4.png)

Detection: 2/92 - Malicious

### WHOIS

```text
inetnum: 61.177.0.0 - 61.177.255.255
netname: CHINANET-JS
descr: CHINANET jiangsu province network
descr: China Telecom
descr: A12,Xin-Jie-Kou-Wai Street
descr: Beijing 100088
country: CN
```

---

## Verdict:

True Positive - Confirmed Command Execution

- WebServer1004 has been compromised.
- AttackerIP only communicate with webserver.
- Attacker was using commands in order to retrieve data.
- WebServer has been contained.
- Attacker IP has bad reputation but It's not enough to block it. It would be better to monitor that IP.
- Write those command on webserver to check what data attacker retrieves.
- Fixing unsafe command execution in the web application.
- Validating and sanitizing user input.
- Reviewing application permissions and access to sensitive files.
- Checking for persistence or other signs of compromise.
