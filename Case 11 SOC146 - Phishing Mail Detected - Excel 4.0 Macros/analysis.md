# Case 11: SOC146 - Phishing Mail Detected - Excel 4.0 Macros

---

## Event Details

- **Event ID:** 93
- **Event Time:** 2021-06-13 14:13:28 (UTC+03:00)
- **Rule:** SOC146 - Phishing Mail Detected - Excel 4.0 Macros
- **Role:** Security Analyst
- **Alert Type:** Exchange
- **Difficulty:** Easy

---

## Email Information

- **Email Subject:** RE: Meeting Notes
- **Sender Address:** trenton@tritowncomputers.com
- **Recipient Address:** lars@letsdefend.io
- **SMTP Address:** 24.213.228.54

---

## Security Information

- **MITRE ATT&CK:** [T1566](https://attack.mitre.org/techniques/T1566/) – Phishing
- **Device Action:** Allowed

### When did the alert happen?

2021-06-13 16:11:18

### What's the sender email address?

trenton@tritowncomputers.com

### What's the recipient email address?

lars@letsdefend.io

### What's the SMTP IP address?

24.213.228.54

### What's the subject of the email?

RE: Meeting Notes

### Does Email body seems safe or not?

Hello! Please inspect your docs as one document that you can find through the attachment.

Generic Greeting. Sense of urgency, There is a file attachment.

Not safe at all

### Email Attachment Analysis

### Hybrid Analysis:

Threat Score 100/100\
AV Detection: 2/6\
Zip contains 3 malicious files.\
Verdict: Trojan

![alt text](image.png)

![alt text](image-1.png)

### File Hash Analysis

| **SHA256 Hash**                                                    | **Filename**              | **Verdict**   |
| ------------------------------------------------------------------ | ------------------------- | ------------- |
| `055b9e9af987aec9ba7adb0eef947f39b516a213d663cc52a71c7f0af146a946` | `iroto.dll`               | **Malicious** |
| `1df68d55968bb9d2db4d0d18155188a03a442850ff543c8595166ac6987df820` | `research-1646684671.xls` | **Malicious** |
| `e05c717b43f7e204f315eb8c298f9715791385516335acd8f20ec9e26c3e9b0b` | `iroto1.dll`              | **Malicious** |

Excel File Analysis:

| **Security Vendor** | **Detection Verdict** | **Detection Name**                                 |
| ------------------- | --------------------- | -------------------------------------------------- |
| Antiy               | Malicious             | Trojan[Downloader]/Macro.Agent                     |
| Aurora              | Malicious             | Malware\_-6                                        |
| Avira               | Malicious             | XF/Agent.B2                                        |
| Bitdefender         | Malicious             | Trojan.GenericKD.46481356                          |
| CMC                 | Malicious             | TrojanDownloader_O97M_EncDoc_PMJ_MTB               |
| Emsisoft            | Malicious             | Trojan.GenericKD.46481356 (B)                      |
| ESET                | Malicious             | A variant of VBA/TrojanDownloader.Agent.WEH trojan |
| K7                  | Malicious             | Trojan (0057936c1)                                 |
| Trellix             | Malicious             | X97M/Downloader.iu                                 |
| Varist              | Malicious             | XF/DownldrX.A.gen!Eldorado                         |
| Vir.IT eXplorer     | Malicious             | X97M.Dwnldr.IB                                     |
| Xcitium             | Malicious             | Malware                                            |

Excel macro vulnerability happens when attackers abuse Excel macros (or formula/CSV injection) to run unauthorized code, drop malware, or steal data

![alt text](image-4.png)

### VirusTotal:

![alt text](image-3.png)

Detection 26/68 (Verdict Malicious)

![alt text](image-2.png)

### Bundled Files

| **Scanned Date** | **Detections** | **File Type** | **Filename**                           | **SHA-256**                                                        |
| ---------------- | -------------- | ------------- | -------------------------------------- | ------------------------------------------------------------------ |
| 2026-12-23       | 12/61          | ZIP           | `11f44531fb088d31307d87b01e8eabff.zip` | `6cec2bf8e5bde0a9d885ca6276d5a3d77affe4225824836a762984e7ecdc8a40` |

### Dropped Files

| **Scanned Date** | **Detections** | **File Type**        | **Filename**                                                       |
| ---------------- | -------------- | -------------------- | ------------------------------------------------------------------ |
| 2026-12-19       | 26/68          | Win32 DLL            | `iroto.dll`                                                        |
| 2026-12-17       | 41/62          | MS Excel Spreadsheet | `research-1646684671.xls`                                          |
| 2026-12-23       | 12/61          | ZIP                  | `11f44531fb088d31307d87b01e8eabff.zip`                             |
| Unknown          | Unknown        | File                 | `9a3a991449ebab834bed91f636552de087b777cff9d8259b8a17e5a7ca2f0e9e` |
| 2026-11-07       | 25/71          | Win32 DLL            | `iroto1.dll`                                                       |
| Unknown          | Unknown        | File                 | `e23c698baa95639c0aaf8d5cdf94339119d6d1eda42db1bf2dde0a252ef6f297` |
| Unknown          | Unknown        | File                 | `fe5349d0495391c9255f6dcbe44f7badcdb3d8ca04270e5ed0ec6538588bb74b` |

### Attachment Verdict:

Malicious

### IP Analysis:

24.213.228.54

### AbuseIPdb:

Neutral activity

IP 24.213.228.54\
Abuse Confidence Score 0%\
ISP Charter Communications LLC\
Usage Type Fixed Line ISP\
ASN AS11351\
Hostname(s) syn-024-213-228-054.biz.spectrum.com\
Domain Name charter.com\
Country United States of America\
City Syracuse, New York\
Source https://www.abuseipdb.com/check/24.213.228.54?utm_source=abuseipdb&utm_medium=copy-summary&utm_content=summary

### CiscoTalos:

Sender Reputation: Neutral

### VirusTotal

Detection: 0/92 (Neutral)

---

## Final Verdict:

- True Positive - Email Contains Malicious Attachment
- Excel file contains macro vulnerability.
- Attacker didn't communicate with others except victim.
- Block sender domain tritowncomputers.com
- Victim didn't access the email.
- There is no need to block IP. Keep monitoring it.
