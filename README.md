# SIEM Alert Triage (LetsDefend)

Investigation notes for 14 SOC alerts worked on the LetsDefend SIEM.

## Cases

| # | Alert | Verdict |
| --: | --- | --- |
| 01 | [SOC141 - Phishing URL Detected](Case%2001%20%20SOC141%20-%20Phishing%20URL%20Detected/analysis.md) | True Positive |
| 02 | [SOC140 - Phishing Mail Detected - Suspicious Task Scheduler](Case%2002%20SOC140%20-%20Phishing%20Mail%20Detected%20-%20Suspicious%20Task%20Scheduler/analysis.md) | True Positive |
| 03 | [SOC120 - Phishing Mail Detected - Internal to Internal](Case%2003%20SOC120%20-%20Phishing%20Mail%20Detected%20-%20Internal%20to%20Internal/analysis.md) | False Positive |
| 04 | [SOC114 - Malicious Attachment Detected - Phishing Alert](Case%2004%20SOC114%20-%20Malicious%20Attachment%20Detected%20-%20Phishing%20Alert/analysis.md) | Malicious attachment confirmed |
| 05 | [SOC170 - Passwd Found in Requested URL - Possible LFI Attack](Case%2005%20%20SOC170%20-%20Passwd%20Found%20in%20Requested%20URL%20-%20Possible%20LFI%20Attack/analysis.md) | True Positive |
| 06 | [SOC169 - Possible IDOR Attack Detected](Case%2006%20SOC169%20-%20Possible%20IDOR%20Attack%20Detected/analysis.md) | True Positive |
| 07 | [SOC167 - LS Command Detected in Requested URL](Case%2007%20%20SOC167%20-%20LS%20Command%20Detected%20in%20Requested%20URL/analysis.md) | False Positive |
| 08 | [SOC168 - Whoami Command Detected in Request Body](Case%2008%20SOC168%20-%20Whoami%20Command%20Detected%20in%20Request%20Body/analysis.md) | True Positive |
| 09 | [SOC166 - Javascript Code Detected in Requested URL](Case%2009%20SOC166%20-%20Javascript%20Code%20Detected%20in%20Requested%20URL/analysis.md) | True Positive |
| 10 | [SOC165 - Possible SQL Injection Payload Detected](Case%2010%20%20SOC165%20-%20Possible%20SQL%20Injection%20Payload%20Detected/analysis.md) | True Positive |
| 11 | [SOC146 - Phishing Mail Detected - Excel 4.0 Macros](Case%2011%20SOC146%20-%20Phishing%20Mail%20Detected%20-%20Excel%204.0%20Macros/analysis.md) | True Positive |
| 12 | [SOC335 - CVE-2024-49138 Exploitation Detected](Case%2012%20SOC335%20-%20CVE-2024-49138%20Exploitation%20Detected/analysis.md) | True Positive |
| 13 | [SOC325 - Unauthorized Cloud Region Access Attempt Detected](Case%2013%20%20SOC325%20-%20Unauthorized%20Cloud%20Region%20Access%20Attempt%20Detected/analysis.md) | True Positive |
| 14 | [SOC282 - Phishing Alert - Deceptive Mail Detected](Case%2014%20%20SOC282%20-%20Phishing%20Alert%20-%20Deceptive%20Mail%20Detected/analysis.md) | True Positive |

## Note on date and time in LetsDefend SIEM data

I ran into some date and time inconsistencies in the LetsDefend SIEM data. In many cases the alert's **Event Time** (labelled UTC+03:00) does not match the time shown in the logs or other views. Keep this in mind when reading the timelines.

| Case | Alert Event Time | Time recorded from logs or other views |
| --: | --- | --- |
| 01 | 2021-03-22 21:23:12 | 2021-03-22 23:23:54 (proxy log) |
| 05 | 2022-03-01 10:10:41 | 2022-03-01 12:10:26 |
| 06 | 2022-02-28 22:48:05 | 2022-03-01 00:48:01 (next day) |
| 12 | 2025-01-22 02:37:00 | 14:37:59 (endpoint), 16:35:50 (login log) |
| 13 | 2024-09-24 08:21:15 | 2024-09-25 (firewall and proxy log entries) |
