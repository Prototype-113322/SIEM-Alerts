# Case 04: SOC114 - Malicious Attachment Detected - Phishing Alert

---

## Event Details

- **Event ID:** 45
- **Event Time:** 2021-01-31 15:48:30 (UTC+03:00)
- **Rule:** SOC114 - Malicious Attachment Detected - Phishing Alert
- **Role:** Security Analyst
- **Alert Type:** Exchange
- **Difficulty:** Beginner

---

## Email Information

- **Email Subject:** Invoice
- **Sender Address:** accounting@cmail.carleton.ca
- **Recipient Address:** richard@letsdefend.io
- **SMTP Address:** 49.234.43.39

---

## Security Information

- **MITRE ATT&CK:** [T1598.001](https://attack.mitre.org/techniques/T1598/001/) – Spearphishing Service
- **Device Action:** Allowed

![alt text](image.png)

### When was it sent?

2021-01-31 17:48:30

### What is the email's SMTP address?

49.234.43.39

### What is the sender address?

accounting@cmail.carleton.ca

### What is the recipient address?

richard@letsdefend.io

### Is the mail content suspicious?

Dear customer, Your invoice for the shopping you have done is attached. Regards.

Generic Greeting. No info about what was purchased.

### Are there any attachment?

Yes

---

## Analysis

### File Analysis:

### VirusTotal 9/62

![alt text](image-1.png)

- Contacted URLs from the file being studied.

| 2026-12-09 | 0/93 security vendors flagged as malicious (Clean) | 400 | [roaming.svc.cloud.microsoft](https://roaming.svc.cloud.microsoft/rs/RoamingSoapService.svc) |
| 2026-10-20 | 8/93 security vendors flagged as malicious | 401 | [andaluciabeach.net](http://andaluciabeach.net/image/network.exe) |
| 2026-12-01 | 0/93 security vendors flagged as malicious (Clean) | 401 | [www.andaluciabeach.net](http://www.andaluciabeach.net/) |

- Other files stored inside the file being studied.

44e65a641fb970031c5efed324676b5018803e0a768608d3e186152102615795.xlsx

Detection 34/59

SHA 256: 44e65a641fb970031c5efed324676b5018803e0a768608d3e186152102615795

MALWARE, EXPLOIT, SPREADER

![alt text](image-2.png)

### Hybrid Analysis

Threat Score 100/100\
Detection: 9/25\
Status: Malicious

![alt text](image-3.png)

### URLHaus

Not Found

### IP Analysis:

### 49.234.43.39

- Cisco Talos: IP Reputation - Poor

![alt text](image-4.png)

### Abuse IP

Status: Neutral Activity

- **ISP:** Tencent Cloud Computing (Beijing) Co., Ltd.
- **Usage Type:** Data Center / Web Hosting / Transit
- **ASN:** [AS45090](https://www.abuseipdb.com/check/AS45090)
- **Domain Name:** tencentcloud.com
- **Country:** China
- **City:** Shanghai, Shanghai

---

## Verdict:

- The investigation confirms that the email contains a malicious attachment. Multiple security intelligence sources identified malicious indicators associated with the attachment and its embedded files.

---

## Recommended Remediation Actions

- Block the Sender Domain: Block cmail.carleton.ca after validating the domain's involvement and checking for legitimate business impact.

- Block Malicious URLs: Add identified malicious URLs, particularly andaluciabeach.net/image/network. exe, to the organization's blocklist.

- Quarantine/Delete Email: Remove the phishing email from the recipient's mailbox and check for other recipients.

- Endpoint Investigation: Verify that the recipient did not open or execute the attachment. Check endpoint telemetry for related execution, file creation, and network activity.

- Monitor Network Activity: Search for connections to the identified malicious infrastructure and investigate any matching activity.

- Device Action: Although the email was allowed by the security device, the user did not access the malicious attachment, according to the investigation findings.
