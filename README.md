# CSE103 - Lab 4: Web Application Security Testing (DVWA)

**Student:** Abhishek Bhidasara
**Program:** BCA Cybersecurity, K. R. Mangalam University
**Course:** CSE103, Lab 4

## Overview
This lab tests a deliberately vulnerable web application (DVWA) running in an isolated Kali Linux VM. It covers finding and exploiting common web vulnerabilities, inspecting traffic and logs, applying fixes, and writing a vulnerability report.

> All testing was done only on DVWA inside my own lab VM. Do not run these payloads against systems you do not own or have permission to test.

## Tasks

| Q | Task | Marks |
|---|------|-------|
| Q1 | Set up DVWA in an isolated lab environment | 5 |
| Q2 | Basic SQL injection test | 5 |
| Q3 | XSS attack simulation and mitigation | 5 |
| Q4 | Inspect requests and responses with OWASP ZAP | 5 |
| Q5 | Log analysis of the simulated attacks | 5 |
| Q6 | Apply remediation and verify the fix | 5 |
| Q7 | Vulnerability report | 10 |

## Key Findings

| ID | Finding | Severity | Fix | Re-test |
|----|---------|----------|-----|---------|
| F1 | SQL Injection | High | Prepared statements | Blocked |
| F2 | Reflected XSS | Medium | `htmlspecialchars()` output encoding | Blocked |
| F3 | Missing security headers | Low | CSP and `X-Content-Type-Options` via Apache | Present |

The full write-up with screenshots, proxy captures and log evidence is in `q7-report/vulnerability_report.pdf`.

## Repository Contents
- `Lab_4_Assignment_1.pdf` to `Lab_4_Assignment_6.pdf`: step-by-step lab work for Q1-Q6
- `q7-report/vulnerability_report.pdf`: final vulnerability report (Q7)

## Environment
- Kali Linux VM (isolated)
- Apache2 bound to `127.0.0.1:80` only (not exposed to the network)
- MariaDB with a dedicated `dvwa` database and user
- PHP 8.4, DVWA deployed in `/var/www/html/DVWA`
- DVWA security level: Low
- OWASP ZAP 2.17.0 (proxy on 127.0.0.1:8080)
- Firefox, curl, grep, tail

## Techniques Used
- SQL injection: `1' OR '1'='1` and a `UNION SELECT` payload
- Reflected XSS: `<script>alert('xss')</script>`
- Intercepting proxy inspection with ZAP
- Apache `access.log` analysis with `grep -Ei`
- Fixes: prepared statements, output encoding, security headers
