# Incident Report Analysis (NIST Cybersecurity Framework)

## Overview
This project documents a security incident analysis using the **NIST Cybersecurity Framework (CSF)**. It covers a simulated **2-hour Denial of Service (DoS) attack** against a small multimedia company's internal network, breaking down how the incident was identified, contained, resolved, and prevented from happening again.

## Incident Summary
* **Attack Type:** Denial of Service (DoS) — ICMP (Ping) Flood
* **Root Cause:** An unconfigured firewall allowed unrestricted incoming ICMP traffic into the internal network.
* **Impact:** Internal network services became unresponsive to legitimate traffic for two hours.
* **Resolution:** The security team blocked incoming ICMP traffic, took non-essential services offline to restore critical ones, and deployed stronger network defenses.

## NIST CSF Breakdown
* **Identify:** Determined the attack type (ICMP flood), the root vulnerability (unconfigured firewall), and the affected internal network services.
* **Protect:** Added an ICMP rate-limiting firewall rule, deployed an IDS/IPS system to filter suspicious ping traffic, and scheduled regular firewall configuration checks.
* **Detect:** Enabled source IP address verification to catch spoofed IPs and implemented network monitoring software to alert on unusual traffic spikes.
* **Respond:** Established a clear response plan to isolate affected network segments, block attack traffic, pause non-essential services, review logs, and notify management.
* **Recover:** Defined recovery steps to verify the threat is blocked, restore critical services first, and gradually bring remaining services back online while monitoring network traffic.

## Skills Demonstrated
* Incident Analysis & Documentation
* NIST Cybersecurity Framework (Identify, Protect, Detect, Respond, Recover)
* Network Security & Firewall Hardening
* DoS / ICMP Flood Mitigation
* IDS/IPS & Network Traffic Monitoring

## Files Included
* `Incident_Report_Analysis_NIST_Framwork.pdf` — Complete incident report structured around the five core functions of the NIST CSF.
