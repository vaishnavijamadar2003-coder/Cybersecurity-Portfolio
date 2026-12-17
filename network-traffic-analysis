# Cybersecurity Incident Report: Network Traffic Analysis

## Overview
This project documents an investigation into a website accessibility outage (`www.yummyrecipesforme.com`) using `tcpdump` packet capture logs. By analyzing UDP (DNS) and ICMP network traffic, the root cause was isolated to a DNS resolution failure on UDP port 53.

## Incident Details
* **Incident Time:** `13:24:32` (1:24:32 PM)
* **Source Host:** `192.51.100.15`
* **Target DNS Server:** `203.0.113.2`
* **Affected Service / Port:** DNS (UDP Port 53)
* **Tools Used:** `tcpdump`

## Key Findings
* The source host (`192.51.100.15`) sent three outgoing UDP DNS `A?` queries to `203.0.113.2` on port 53 (`domain`) to resolve `www.yummyrecipesforme.com`.
* Every query failed and returned an ICMP error: `"udp port 53 unreachable"`.
* This confirmed that DNS resolution failed before the browser could establish a connection to the web server.

## Likely Cause & Next Steps
* **Likely Cause:** The DNS service on `203.0.113.2` crashed or stopped listening on UDP port 53, or a firewall rule is blocking incoming UDP port 53 traffic.
* **Recommended Remediation:** Verify that the DNS service is running on `203.0.113.2` and review firewall rules for UDP port 53.

## Full Report
* [View Full Incident Report (PDF)](./Cybersecurity_Incident_Report_Network_Traffic_Analysis.pdf)
