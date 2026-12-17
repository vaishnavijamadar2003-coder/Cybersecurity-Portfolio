# Security Incident Report (OS Hardening & Brute Force Analysis)

## Overview
This project documents a security incident investigation for **yummyrecipesforme.com**, a recipe and cookbook website. It covers how a brute force attack led to unauthorized admin access and malware distribution, how the attack was analyzed using `tcpdump` in a sandbox environment, and the OS hardening controls recommended to prevent future compromises.

## Incident Summary
* **Attack Type:** Brute Force Attack (Default Credentials) & Malicious JavaScript Injection
* **Network Protocols Involved:** HTTP (Port 80) and DNS
* **Root Cause:** The website's admin account was still using a default password, and no brute force protections were in place.
* **Impact:** Visitors were prompted to download a malicious executable disguised as a recipe/browser update, which redirected them to a spoofed website (`greatrecipesforme.com`) and slowed down their systems. The website owner was also locked out of the admin panel.

## Investigation & Findings
* **Safe Analysis:** Investigated the compromised site inside an isolated sandbox environment using `tcpdump` to capture network traffic without exposing the corporate network.
* **Traffic Analysis:** Confirmed that the browser sent a **DNS** request for `yummyrecipesforme.com` (`203.0.113.22`) and connected over **HTTP**. After executing the downloaded file, traffic rerouted via a new **DNS** lookup and **HTTP** connection to the malicious domain `greatrecipesforme.com` (`192.0.2.172`).
* **Source Code Review:** Identified malicious JavaScript injected into the site's source code by a former employee who gained admin access using default credentials.

## Recommended Remediation
* **Two-Factor Authentication (2FA):** Require a one-time passcode (OTP) in addition to a password for all admin logins so compromised passwords alone cannot grant access.
* **Password & Access Hardening:** Remove all default passwords, prevent password reuse, and enforce regular password updates.

## Skills Demonstrated
* Security Incident Documentation & Reporting
* Network Traffic Analysis (`tcpdump`, HTTP, DNS)
* Sandbox Investigation Techniques
* Brute Force Mitigation & OS Hardening (2FA, Password Policies)

## Files Included
* `Security_Incident_Report_os_hardening.pdf` — Full three-section security incident report covering protocol identification, incident documentation, and brute force remediation.
