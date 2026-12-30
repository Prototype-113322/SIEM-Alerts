# Case 03: SOC120 - Phishing Mail Detected - Internal to Internal

---

## Event Details

- **Event ID:** 52
- **Event Time:** 2021-02-07 04:24:09 (UTC+03:00)
- **Rule:** SOC120 - Phishing Mail Detected - Internal to Internal
- **Role:** Security Analyst
- **Alert Type:** Exchange
- **Difficulty:** Beginner

---

## Email Information

- **Email Subject:** Meeting
- **Sender Address:** john@letsdefend.io
- **Recipient Address:** susie@letsdefend.io
- **SMTP Address:** 172.16.20.3

---

## Security Information

- **Device Action:** Allowed

---

## Analysis:

![alt text](image.png)

### When was it sent?

2021-02-07 06:24:09

### What is the email's SMTP address?

**SMTP Address:** 172.16.20.3

### What is the sender address?

john@letsdefend.io

### What is the recipient address?

susie@letsdefend.io

### Is the mail content suspicious?

No

### Are there any attachment?

No

### Email Body

Hi Susie, Can we arrange a meeting today if you are available?

![alt text](image-1.png)

---

## Verdict:

- The email was identified as legitimate internal communication between two organizational email accounts.

- The message contained a routine meeting request, with no suspicious content or attachments identified.

- No additional suspicious activity was established through the available telemetry.

- Recommended Action: No containment or blocking action is required based on the available evidence.

- Classification: False Positive - Legitimate Internal Communication.
