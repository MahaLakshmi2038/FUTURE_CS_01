# FUTURE_CS_01 - Basic Vulnerability Assessment

## Objective
Perform a basic vulnerability assessment using Nmap and OWASP ZAP on a publicly available website.

---

## Tools Used

- Nmap 7.99
- OWASP ZAP 2.17.0
- Visual Studio Code
- Windows 11

---

## Target

https://owasp.org

---

## Tasks Performed

### 1. Port Scanning (Nmap)

Command used:

```bash
nmap -Pn -F owasp.org -oN evidence/nmap/scan01.txt
```

Result:
- Host was reachable.
- Open ports discovered:
  - 80 (HTTP)
  - 443 (HTTPS)
  - 8080
  - 8443

---

### 2. Passive Vulnerability Assessment (OWASP ZAP)

Performed passive scanning while browsing the website.

Observed alerts included:

- Content Security Policy Issues
- Missing Anti-clickjacking Header
- Cookie Security Flags
- Cross-Domain Misconfiguration
- Off-site Redirect

No active attacks were performed.

---

## Project Structure

```
FUTURE_CS_01/
│
├── evidence/
├── notes/
├── reports/
├── screenshots/
├── README.md
```

---

## Evidence

### Nmap

- evidence/nmap/scan01.txt
- screenshots/nmap/nmap_scan.png

### OWASP ZAP

- reports/zap_report.html
- reports/OWASP Passive Vulnerability Assessment.csv
- screenshots/zap/ZAP_1.png

---

## Disclaimer

This assessment was performed only on publicly accessible resources for educational purposes.