# Case 02: SOC140 - Phishing Mail Detected - Suspicious Task Scheduler

---

## Event Details

- **Event ID:** 82
- **Event Time:** 2021-03-21 12:26:57 (UTC+03:00)
- **Rule:** SOC140 - Phishing Mail Detected - Suspicious Task Scheduler
- **Role:** Security Analyst
- **Alert Type:** Exchange
- **Difficulty:** Beginner

---

## Email Information

- **Email Subject:** COVID19 Vaccine
- **Sender Address:** aaronluo@cmail.carleton.ca
- **Recipient Address:** mark@letsdefend.io
- **SMTP Address:** 189.162.189.159

---

## Security Information

- **Device Action:** Blocked

---

## Analysis:

Create Ticket

Go to Email Security

![alt text](image-1.png)

Sender Mail: aaronluo@cmail.carleton.ca

Destination Mail: mark@letsdefend.io

### When was it sent?

2021-03-21 14:26:57 --> Destination mark@letsdefend.io

### What is the email's SMTP address?

189.162.189.159

### What is the sender address?

aaronluo@cmail.carleton.ca

### What is the recipient address?

mark@letsdefend.io\
nicolas@letsdefend.io

### Is the mail content suspicious?

Yes\
Email Content: Hey, did you read breaking news about Covid-19. Open it now!\
Sense of urgency. There is no greeting. Link is hiding a orginal content

### Are there any attachment?

Yes

Attachment Analysis.

Download file in a sandbox\
Analyze it using security tools

### VirusTotal: 0/61

![alt text](image-2.png)

SHA-256 - 60541635bdb3c008a9cfa15d8df82d45ec742131c9b4ad1858b558ef7df2af38

Other files stored inside the file being studied.

SHA-256\
39fb927c32221134a423760c5d1f58bca4cbbcc87c891c79e390a22b63608eb4\
Date Bundled\
2021-03-21 09:12:20\
File Size\
350.14 KB

Detection - 33/63

![alt text](image-3.png)

Contacted Domain:\
a.pomf.cat Detection - 6/92 (Flagged as Spyware and Malware)

![alt text](image-4.png)

### HybridAnalysis:

File Scan --> Detection: 0/26, Threat Score 100/100

Bundled File --> 39fb927c32221134a423760c5d1f58bca4cbbcc87c891c79e390a22b63608eb4 (Malicious)

Going deep investigation on bundled file:

9/26 flagged as Malware

File Name: Material.pdf.zip

![alt text](image-5.png)

### Checking SHA256 on Abuse Database

Not Found

### Verdict of File

Malicious. Content bundled in a file are malware.

### Analysis of SMTP Server:

189.162.189.159

VirusTotal: 0/92 (Safe)\
AbuseIpdb: Neutral\
Domain Name: uninet.net.mx\
Country: Mexico\
CiscoTalos: Sender IP Reputation - Poor

Verdict of SMTP Server: No independent evidence currently justifies blocking the SMTP IP solely based on its reputation. Continue monitoring and consider the IP in the context of the confirmed phishing incident.

![alt text](image-7.png)

### Check if Mail delivered to user?

Not Delivered - **Device Action:** Blocked

![alt text](image-6.png)

---

## Verdict of Alert:

True Positive. Email contains malicious file in its content. It has been blocked
