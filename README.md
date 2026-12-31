# Harbourside Logistics SOC investigation lab

Four weeks of realistic security logs (2 to 29 November 2026) from **Harbourside Logistics Ltd**, a fictional UK haulage company. Students on the Course2Career Cyber Security Projects course use them to investigate incidents with **KQL (Kusto Query Language)**, the query language used in Microsoft Sentinel and Microsoft Defender, and with Wireshark and a spreadsheet.

Everything here is fictional: the company, the people, the domains (`.example`) and the IP addresses (documentation ranges). Do not use any of it as real threat intelligence.

## Tables

| Table | What it contains | Rows |
|---|---|---|
| SigninLogs | Microsoft 365 sign-ins: user, IP, location, app, result code, MFA detail | 12,868 |
| EmailEvents | Inbound, outbound and internal email with SPF, DKIM and DMARC results | 8,412 |
| DeviceProcessEvents | Processes started on laptops and servers, with command lines | 15,362 |
| WebProxy | Web traffic from the proxy: destination, method, bytes sent and received | 19,194 |
| SecurityEvent | Windows security events from the servers (4624, 4625, 4720, 4732, 1102 and more) | 7,879 |
| OfficeActivity | SharePoint file activity and Exchange mailbox actions such as inbox rules | 8,544 |
| W3CIISLog | Web server logs for the customer portal | 18,518 |
| Users | Staff directory: department, job title, laptop name, leaving date | 150 |
| KnownNetworks | Harbourside's own internet and VPN addresses | 4 |
| SysmonEvent | Sysmon events from six laptops: process creation, network connections, file creation, registry changes and DNS queries | 1,680 |
| CloudAudit | Cloud audit log in the style of AWS CloudTrail | 923 |
| VulnScan | Monthly vulnerability scan findings with CVSS, exploit status and asset details (finding IDs are fictional) | 283 |
| ADUsers | Active Directory account export joined to the HR leavers list | 163 |

Also in `data`: **harbourside-capture.pcap**, 25 minutes of fictional network traffic to open in Wireshark. It contains no malware.

## Loading the data into a free Azure Data Explorer cluster

1. Create a free cluster at https://dataexplorer.azure.com/freecluster with a database called `Harbourside`.
2. Open **Query**, select the database, and run the setup script from the course page (it uses `externaldata` to load each CSV from this repository).
3. Backup method: download this repository as a ZIP and use **Get data > Local file** to upload each CSV into a table with the same name as the file.

The investigation cases, hints and answers are on the course page, not in this repository.

## Copyright

© 2026 Course Correct Ltd (Course2Career). All rights reserved. For personal learning by enrolled Course2Career students only. Not for redistribution, republishing or use in any other course or product. See [LICENSE](LICENSE).
