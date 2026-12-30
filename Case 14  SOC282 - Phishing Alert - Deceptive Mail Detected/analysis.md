# Case 14: SOC282 - Phishing Alert - Deceptive Mail Detected

---

## Event Details

- **Event ID:** 257
- **Event Time:** 2024-05-13T09:22:00+03:00
- **Rule:** SOC282 - Phishing Alert - Deceptive Mail Detected
- **Role:** Security Analyst
- **Alert Type:** Exchange
- **Difficulty:** Medium
- **MITRE ATT&CK:** T1566, T1566.002, T1059, T1204
- **SMTP Address:** 103.80.134.63
- **Device Action:** Allowed
- **E-mail Subject:** Free Coffee Voucher
- **Source Address:** free@coffeeshooop.com
- **Destination Address:** Felix@letsdefend.io

![alt text](image.png)

### When did email was sent?

2024-05-13 11:22:00

### What's the sender email address?

free@coffeeshooop.com

### What's the recipient email address?

Felix@letsdefend.io

### What's the subject of the email?

Free Coffee and GTA 6 Voucher

### What's the IP of SMTP Server?

103.80.134.63

### Email Content:

Dear Felix,

Start your day off right with a complimentary cup of coffee and free copy of GTA 6 at our café! Just click the link below to redeem your GTA 6 voucher.

Redeem Now\
Hurry, this offer expires soon!

Best regards,

Sense of Urgency. Generic scam email content, Attachment was attached on Redeem Now Button, Sender email address also indicates scam email (free@coffeeshooop.com). Providing free copy of GTA 6 is also scam.

Sender only sent this email to Felix.

### URL Analysis:

gta6cyberleek.com

### VirusTotal:

Detection: 13/92\
Verdict: Malicious/Phishing/Fraud

![alt text](image-1.png)

### HybridAnalysis

Threat Score: 100/100\
Verdict: Malicious

### IP Analysis

103.80.134.63

### AbuseIPDB: Status - Neutral

ISP - HDTIDC LIMITED\
Usage Type - Fixed Line ISP\
ASN - AS3786\
Domain Name -allcloud.cc\
Country - 🇰🇷 Korea (the Republic of)\
City - Incheon, Incheon

### CiscoTalos:

Sender IP Reputation - Poor\
Web Reputation - Untrusted

### VirusTotal:

Detection: 8/92 (Phishing)

### Did felix Open the link?

After analyzing EDR, Felix didn't open any link

![alt text](image-2.png)

---

## Verdict:

- True Positive - Phishing Email
- Email contains malicious url attachment on a redeem button.

- There is no need to block IP 103.80.134.63. Monitor this IP for a while.
- Only felix machine received the phishing email.
- Block the sender free@coffeeshooop.com
