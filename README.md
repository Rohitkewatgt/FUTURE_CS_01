# Vulnerability Assessment Report — Task 1

A read-only vulnerability assessment of **scanme.nmap.org**, conducted as part of the **Future Interns Cyber Security Internship (Task 1)**.

## Overview

This assessment reviewed the target's externally observable network services, HTTP response behaviour, and selected browser-side security characteristics. The work used non-intrusive inspection methods and focused on identifying security weaknesses and configuration concerns without attempting exploitation.

- **Assessment period:** 2–3 December 2026
- **Target:** `scanme.nmap.org`
- **Assessment type:** Read-only / non-intrusive

## Tools Used

- **Nmap 7.993** — host discovery, TCP connect scanning, and service-version detection.
- **OWASP ZAP 2.17.1** — passive web application scanning.
- **Chrome Developer Tools** — inspection of requests, response headers, cookies, browser storage, scripts, and forms.

## Key Findings

The assessment consolidated observations from the three inspection methods into six findings:

1. **Apache version disclosure** — the HTTP response exposed the Apache server version.
2. **Missing anti-clickjacking protection** — expected clickjacking protection headers or an equivalent CSP directive were not observed.
3. **Content Security Policy not set** — a CSP response header was not observed.
4. **Subresource Integrity missing** — an inspected external JavaScript resource did not include an SRI integrity attribute.
5. **X-Content-Type-Options missing** — this response hardening header was not observed.
6. **HTTPS connection unavailable during inspection** — an HTTPS connection to the target could not be established during the assessment. This is a time-specific observation, not a claim about permanent availability.

Scanner alert ratings are recorded in the detailed evidence and report; they should not be interpreted as proof that a finding is exploitable. Findings were reviewed and consolidated to avoid counting duplicate observations from multiple tools as separate vulnerabilities.

## Repository Structure

```text
FUTURE_CS_01/
├── 01-Nmap/
│   ├── Images/
│   └── Nmap-Findings.txt
├── 02-OWASP-ZAP/
│   ├── Images/
│   └── OWASP-ZAP-Findings.txt
├── 03-Browser-DevTools/
│   ├── Images/
│   └── Browser-DevTools-Findings.txt
├── 04-Report/
│   └── Task-01-Report.pdf
└── .gitignore
```

Each assessment folder contains its corresponding findings notes and supporting screenshots.

### Final Report

**[Task 01 — Vulnerability Assessment Report (PDF)](04-Report/Task-01-Report.pdf)**

## Scope and Limitations

- The assessment was limited to read-only, non-intrusive checks.
- OWASP ZAP was used for passive scanning; no active attack or exploitation was performed.
- No attempt was made to bypass access controls, modify data, or disrupt services.
- Browser storage and inspected page resources were reviewed for observable security concerns.
- Results represent observations made during the assessment period. Service configuration and availability may change.
- The assessment was not an exhaustive penetration test or a guarantee that the target is free of vulnerabilities.

## Purpose

This repository documents the assessment process, findings, and supporting evidence for the Future Interns Cyber Security Internship Task 1. It is intended for educational and portfolio documentation purposes.

---

**Prepared as part of:** Future Interns — Cyber Security Internship  
**Task:** FUTURE_CS_01 — Vulnerability Assessment Report
