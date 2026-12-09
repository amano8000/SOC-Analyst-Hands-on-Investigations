BOTS v1 – Q101: Scanner IP Identification

Objective

Identify the likely IPv4 address associated with the Po1s0n1vy group scanning imreallynotbatman.com for web application vulnerabilities.

Environment

SIEM: Splunk Enterprise

Dataset: Boss of the SOC (BOTS) v1

Log source: HTTP network traffic

Target: imreallynotbatman.com

Investigation

SPL Query

index=botsv1 sourcetype="stream:http"
imreallynotbatman.com
| stats count by src_ip
| sort - count

Investigation Methodology

Filtered HTTP traffic related to the target domain.

Grouped events by source IPv4 address.

Compared request volumes from different source addresses.

Investigated suspicious source addresses and their HTTP User-Agent information.

Identified the likely vulnerability scanner source.

Finding

Suspected source IPv4: [INSERT YOUR IP ADDRESS]

Supporting evidence: [INSERT THE EVIDENCE YOU OBSERVED IN SPLUNK]

MITRE ATT&CK Mapping

Tactic: Reconnaissance

Technique: T1595.002 – Vulnerability Scanning

Skills Practiced

Splunk SPL

HTTP traffic analysis

Source IP investigation

Network log analysis

MITRE ATT&CK mapping

Conclusion

Investigated HTTP traffic in the BOTS v1 dataset to identify the likely source IP associated with vulnerability scanning activity against the target web application.
