# Case 07: SOC167 - LS Command Detected in Requested URL

---

## Event Details

- **Event ID:** 117
- **Event Time:** 2022-02-27 00:36:04 (UTC+03:00)
- **Rule:** SOC167 - LS Command Detected in Requested URL
- **Role:** Security Analyst
- **Alert Type:** Web Attack
- **Difficulty:** Easy

---

## Attack Information

- **MITRE ATT&CK:** [T1190](https://attack.mitre.org/techniques/T1190/) – Exploit Public-Facing Application
- **Alert Trigger Reason:** URL Contains LS
- **HTTP Request Method:** GET
- **Requested URL:** [https://letsdefend.io/blog/?s=skills](https://letsdefend.io/blog/?s=skills)

---

## Network Information

- **Source IP Address:** 172.16.17.46
- **Destination IP Address:** 188.114.96.15
- **Hostname:** EliotPRD

---

## Device Information

- **User-Agent:** `Mozilla/5.0 (X11; Ubuntu; Linux i686; rv:24.0) Gecko/20100101 Firefox/24.0`
- **Device Action:** Allowed

### Web Parameter Tampering

### What is the source IP Address?

Source IP Address:\*\* 172.16.17.46 // Private IP

### Who owns this Private IP in our company?

Elliot, Hostname: EliotPRD

### What's the destination IP Address?

188.114.96.15

### Direction of this Alert?

Going from company to internet.

### Checking if Elliot has malicious recent activity?

![alt text](image.png)

### Web Browsing History

| **Timestamp**    | **Requested URL**                                                         |
| ---------------- | ------------------------------------------------------------------------- |
| 2022-02-27 00:37 | https://letsdefend.io/blog/soc-analyst-career-without-a-degree/           |
| 2022-02-27 00:36 | https://letsdefend.io/blog/?s=skills                                      |
| 2022-02-27 00:35 | https://letsdefend.io/blog/how-to-prepare-soc-analyst-resume/             |
| 2022-02-27 00:23 | https://letsdefend.io/blog/red-team-vs-blue-team-learn-the-difference/    |
| 2022-02-27 00:13 | https://letsdefend.io/blog/how-to-analyze-rtf-template-injection-attacks/ |
| 2022-02-27 00:05 | https://letsdefend.io/blog/how-to-become-a-soc-analyst/                   |
| 2022-02-27 00:01 | https://letsdefend.io/blog/                                               |

Elliot's browsing history is consistent with research into SOC analyst careers and cybersecurity topics. No malicious intent was established\
Trying to learn, how to carry attacks.

### Doing an analysis on log related to this event

![alt text](image-1.png)

Elliot makes a request to the server

```text
User-Agent: Mozilla/5.0 (X11; Ubuntu; Linux i686; rv:24.0) Gecko/20100101 Firefox/24.0
Request URL: https://letsdefend.io/blog/?s=skills
Device Action: Permitted
Request Method: GET
HTTP Response Size:: 2577
HTTP Response Status: 200
```

![alt text](image-2.png)

Server accepted a request and send a response (200 - OK)

Response Message:

![alt text](image-3.png)

---

## Verdict:

False Positive\
There is no suspicious activity. Webpage is all about what skills letsdefend are providing.\
But It should be check if the server is following all security policies related to manipulating parameters in terms of getting access.\
Remind employees to conduct security testing only within authorized environments and approved testing platforms
