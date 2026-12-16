# Internal Security Controls & Compliance Audit — Botium Toys

## Overview
Conducted an internal security controls and compliance assessment for **Botium Toys** to evaluate existing safeguards, identify security gaps, and align operations with **PCI DSS**, **GDPR**, and **SOC (Type 1 & Type 2)** standards.

## Key Findings

### Controls in Place
* **Network & Endpoint Security:** Active firewall filtering network traffic and IT-monitored antivirus software across systems.
* **Physical Security:** Secured facilities (offices, storefront, warehouse) with locks, CCTV surveillance, and fire detection/prevention systems.
* **Compliance & Data Integrity:** Established privacy policies, a 72-hour E.U. breach notification plan (GDPR), and data integrity validation controls (SOC).

### Critical Gaps Identified
* **Access Control:** Lack of least privilege (all employees can access customer and payment card records) and missing separation of duties (CEO manages both daily operations and payroll).
* **Data Protection:** Unencrypted customer PII/SPII and credit card data at rest and in transit, plus unclassified data assets.
* **Authentication:** Weak password policies and no centralized password management system.
* **Monitoring & Recovery:** No Intrusion Detection System (IDS), no scheduled maintenance for legacy systems, no regular data backups, and no disaster recovery plan.

## Recommendations
1. **Restrict Internal Access:** Enforce least privilege rules and separate duties across payroll and daily operations.
2. **Protect Sensitive Data:** Encrypt customer payment details and PII/SPII in storage and transit, and classify data assets by sensitivity.
3. **Strengthen Account Security:** Implement strong password policies and deploy an enterprise password manager.
4. **Improve Monitoring & Recovery:** Deploy an IDS, schedule routine maintenance for legacy systems, and establish regular backups with a formal disaster recovery plan.

## Full Audit Report
* [Botium Toys Controls and Compliance Checklist (PDF)](./Botium%20Toys%20Controls%20and%20Compliance%20Checklist.pdf)
