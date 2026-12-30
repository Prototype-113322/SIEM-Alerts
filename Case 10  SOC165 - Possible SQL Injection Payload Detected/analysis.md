# Case 10: SOC165 - Possible SQL Injection Payload Detected

---

## Event Details

- **Event ID:** 115
- **Event Time:** 2022-02-25 11:34:32 (UTC+03:00)
- **Rule:** SOC165 - Possible SQL Injection Payload Detected
- **Role:** Security Analyst
- **Alert Type:** Web Attack
- **Difficulty:** Medium

---

## Attack Information

- **MITRE ATT&CK:** [T1190](https://attack.mitre.org/techniques/T1190/) – Exploit Public-Facing Application
- **Alert Trigger Reason:** Requested URL Contains `OR 1 = 1`
- **HTTP Request Method:** GET
- **Requested URL:** `https://172.16.17.18/search/?q=%22%20OR%201%20%3D%201%20--%20-`

---

## Network Information

- **Source IP Address:** 167.99.169.17
- **Destination IP Address:** 172.16.17.18
- **Hostname:** WebServer1001

---

## Device Information

- **User-Agent:** `Mozilla/5.0 (Windows NT 6.1; WOW64; rv:40.0) Gecko/20100101 Firefox/40.1`
- **Device Action:** Allowed

### When did alert occur?

2022-02-25 13:34:32

### Flow of the request?

From Internet to Server

### What's the IP address of the attacker?

167.99.169.17

### What's the IP address of the victim?

172.16.17.18

### What's the Hostname of victim?

WebServer1001

![alt text](image.png)

There are six logs between attacker and server.

### First Log:

```text
2022-02-25 13:30:15

User-Agent: Mozilla/5.0 (Windows NT 6.1; WOW64; rv:40.0) Gecko/20100101 Firefox/40.1

Request URL: https://172.16.17.18/
Device Action: Permitted
Request Method: GET
HTTP Response Size:: 3547
HTTP Response Status: 200
```

### Second Log:

```text
2022-02-25 13:32:31

User-Agent: Mozilla/5.0 (Windows NT 6.1; WOW64; rv:40.0) Gecko/20100101 Firefox/40.1

Request URL: https://172.16.17.18/search/?q=%27%20OR%20%271
Device Action: Permitted
Request Method: GET
HTTP Response Size:: 948
HTTP Response Status: 500
```

### Third Log:

```text
2022-02-25 13:32:55

User-Agent: Mozilla/5.0 (Windows NT 6.1; WOW64; rv:40.0) Gecko/20100101 Firefox/40.1

Request URL: https://172.16.17.18/search/?q=%27
Device Action: Permitted
Request Method: GET
HTTP Response Size:: 948
HTTP Response Status: 500
```

### Fourth Log:

```text
2022-02-25 13:33:12

User-Agent: Mozilla/5.0 (Windows NT 6.1; WOW64; rv:40.0) Gecko/20100101 Firefox/40.1

Request URL: https://172.16.17.18/search/?q=%27%20OR%20%27x%27%3D%27x
Device Action: Permitted
Request Method: GET
HTTP Response Size:: 948
HTTP Response Status: 500
```

### Fifth Log:

```text
2022-02-25 13:33:51

User-Agent: Mozilla/5.0 (Windows NT 6.1; WOW64; rv:40.0) Gecko/20100101 Firefox/40.1

Request URL: https://172.16.17.18/search/?q=1%27%20ORDER%20BY%203--%2B
Device Action: Permitted
Request Method: GET
HTTP Response Size:: 948
HTTP Response Status: 500
```

### Sixth Log:

```text
2022-02-25 13:34:32

User-Agent: Mozilla/5.0 (Windows NT 6.1; WOW64; rv:40.0) Gecko/20100101 Firefox/40.1

Request URL: https://172.16.17.18/search/?q=%22%20OR%201%20%3D%201%20--%20-
Device Action: Permitted
Request Method: GET
HTTP Response Size:: 948
HTTP Response Status: 500
```

Whenever attacker tried to use sql vulnerability. Server respond with Internal Server Error, which indicates that the attacker attempt of sql injection failed.

Checked a webserver, It doesn't run any attacker payload on server.

There is no communication of attacker with any other devices except server.

Analysis of Attacker IP using threat intelligence.

### VirusTotal: Detection - 2/92 (Status: Neutral)

### AbuseIPdb:

Activity: Neutral

- **ISP:** DigitalOcean, LLC
- **Usage Type:** Data Center / Web Hosting / Transit
- **ASN:** [AS14061](https://www.abuseipdb.com/check/AS14061)
- **Hostname:** `api.ecreaup.pro`
- **Domain Name:** digitalocean.com
- **Country:** United States
- **City:** Santa Clara, California

### CiscoTalos:

- Sender IP Reputation Neutral

---

## Verdict:

- True Positive - SQL Injection Attack
- Attacker didn't retrieve any data using sql injection.
- No evidence of successful SQL injection or unauthorized database access was identified during the server investigation
- No need for server containment.
- No need to block ip address, Monitor it for a while.
