# Case 09: SOC166 - Javascript Code Detected in Requested URL

---

## Event Details

- **Event ID:** 116
- **Event Time:** 2022-02-26 18:56:46 (UTC+03:00)
- **Rule:** SOC166 - Javascript Code Detected in Requested URL
- **Role:** Security Analyst
- **Alert Type:** Web Attack
- **Difficulty:** Easy

---

## Attack Information

- **MITRE ATT&CK:** [T1190](https://attack.mitre.org/techniques/T1190/) – Exploit Public-Facing Application
- **Alert Trigger Reason:** Javascript code detected in URL
- **HTTP Request Method:** GET
- **Requested URL:** `https://172.16.17.17/search/?q=<$script>javascript:$alert(1)<$/script>`

---

## Network Information

- **Source IP Address:** 112.85.42.13
- **Destination IP Address:** 172.16.17.17
- **Hostname:** WebServer1002

---

## Device Information

- **User-Agent:** `Mozilla/5.0 (Windows NT 6.1; WOW64; rv:40.0) Gecko/20100101 Firefox/40.1`
- **Device Action:** Allowed

Attacker use javascript in url to retrieve data.

### When did the attack happen?

2022-02-26 20:56:55

### What's the source IP?

112.85.42.13

### What's the destination IP?

172.16.17.17

### What's the flow of this alert?

Internet ---> Server

### What's the hostname of victim?

WebServer1002

![alt text](image.png)

There are 8 logs of conversation between attacker and server.

### First Log:

```text
2022-02-26 20:34:34

User-Agent: Mozilla/5.0 (Windows NT 6.1; WOW64; rv:40.0) Gecko/20100101 Firefox/40.1

Request URL: https://172.16.17.17/
Device Action: Permitted
Request Method: GET
HTTP Response Size:: 1024
HTTP Response Status: 200
```

No malicious activity in this log

### Second Log:

```text
2022-02-26 20:35:10

User-Agent: Mozilla/5.0 (Windows NT 6.1; WOW64; rv:40.0) Gecko/20100101 Firefox/40.1

Request URL: https://172.16.17.17/about-us/
Device Action: Permitted
Request Method: GET
HTTP Response Size:: 3531
HTTP Response Status: 200
```

No malicious activity in this log

### Third Log:

```text
2022-02-26 20:45:43

User-Agent: Mozilla/5.0 (Windows NT 6.1; WOW64; rv:40.0) Gecko/20100101 Firefox/40.1

Request URL: https://172.16.17.17/search/?q=test
Device Action: Permitted
Request Method: GET
HTTP Response Size:: 885
HTTP Response Status: 200
```

Attacker uses a search query to retrieve some info.

### Fourth Log:

```text
2022-02-26 20:46:23

User-Agent: Mozilla/5.0 (Windows NT 6.1; WOW64; rv:40.0) Gecko/20100101 Firefox/40.1

Request URL: https://172.16.17.17/search/?q=<$img%20src%20=q%20onerror=prompt(8)$>
Device Action: Permitted
Request Method: GET
HTTP Response Size:: 0
HTTP Response Status: 302
```

0 response size indicates no data was sent from server

### Fifth Log:

```text
2022-02-26 20:46:36

User-Agent: Mozilla/5.0 (Windows NT 6.1; WOW64; rv:40.0) Gecko/20100101 Firefox/40.1

Request URL: https://172.16.17.17/search/?q=prompt(8)
Device Action: Permitted
Request Method: GET
HTTP Response Size:: 0
HTTP Response Status: 302
```

0 response size indicates no data was sent from server

### Sixth Log:

```text
2022-02-26 20:50:09

User-Agent: Mozilla/5.0 (Windows NT 6.1; WOW64; rv:40.0) Gecko/20100101 Firefox/40.1

Request URL: https://172.16.17.17/search/?q=<$script>$for((i)in(self))eval(i)(1)<$/script>
Device Action: Permitted
Request Method: GET
HTTP Response Size:: 0
HTTP Response Status: 302
```

0 response size indicates no data was sent from server

### Seventh Log:

```text
2022-02-26 20:53:40

User-Agent: Mozilla/5.0 (Windows NT 6.1; WOW64; rv:40.0) Gecko/20100101 Firefox/40.1

Request URL: https://172.16.17.17/search/?q=<$svg><$script%20?>$alert(1)
Device Action: Permitted
Request Method: GET
HTTP Response Size:: 0
HTTP Response Status: 302
```

0 response size indicates no data was sent from server

### Eight Log:

```text
2022-02-26 20:56:55

User-Agent: Mozilla/5.0 (Windows NT 6.1; WOW64; rv:40.0) Gecko/20100101 Firefox/40.1

Request URL: https://172.16.17.17/search/?q=<$script>javascript:$alert(1)
Device Action: Permitted
Request Method: GET
HTTP Response Size:: 0
HTTP Response Status: 302
```

0 response size indicates no data was sent from server

Analyzing server endpoint for any suspicious activity.

No activity found.

Analyzing Attacker IP by using ThreatIntel.

### CiscoTalos

- Sender IP Reputation = Poor

### AbuseIPdb:

- Neutral Activity
- **ISP:** China Unicom Jiangsu Province Network
- **Usage Type:** Fixed Line ISP
- **ASN:** [AS4837](https://www.abuseipdb.com/check/AS4837)
- **Domain Name:** chinaunicom.cn
- **Country:** China
- **City:** Nanjing, Jiangsu

### VirusTotal: 0/92 (Neutral)

---

## Verdict:

- True Positive.
- Attacker was using javascript code in order to access inside information but failed. This technique is known as Cross-Site Scripting (XSS) attack. Most of the request sent him a Zero Response Size which indicates there was no data retrieved from server. Only one search query gave attacker some information but it was not worth it.
- There is no communication between attacker and other devices.
- IP is Neutral. There is no need to block it. Monitoring the IP is a better solution.
- Inform pentester about this incident and ask him if there are security policies applied against insertion of javascript in url.
- No need for containment of webserver
- Check why javascript code on url provide http response 302(Found), when response size is zero. Server shouldn't even redirect and gave attacker anything.
