# Mediroza General Hospital — Web Application Penetration Testing & Vulnerability Assessment

**Assessment Type:** Black-Box Web Application Penetration Test (Authorized Lab Environment)  
**Target:** `https://medirozahospital.com`  
**Program:** Networkwalks Cybersecurity Internship — Week 4 Project  

> **Disclaimer:** This assessment was conducted strictly within a controlled educational lab environment with explicit authorization as part of a cybersecurity training program. Sensitive lab records, personal identifiers, and raw database dump files have been omitted or sanitized for safe public portfolio presentation.

---

## 1. Executive Summary

A black-box penetration test and vulnerability assessment was performed against `https://medirozahospital.com` across four milestones:

- **SQL Injection Authentication Bypass (Critical):** The patient login endpoint (`/patient/login.php`) did not safely parameterize user input, allowing authentication bypass (`admin' -- `) and unauthorized access to `/patient/portal.php` and protected report downloads.
- **Weak Password Protection on Encrypted Documents (High):** Password-protected PDF reports (`PDF v1.4`, `128-bit` encryption) used weak/dictionary-recoverable passwords (`123456`, `password`, and wordlist recovery via `rockyou.txt` at line `72207` using a Python `pypdf` script after hash extraction).
- **Directory Auto-Indexing & Exposed Backup Artifact (Critical):** Reconnaissance of `robots.txt` (`Disallow: /patient/`, `/staff/`, `/old/`) and directory listing (`_autoindex`) on `/staff/` and `/old/` revealed an exposed SQL backup file (`/old/mediroza_db_backup_2019.sql`, `6,346 bytes`) containing `staff` and `shareholders` tables (`mediroza_hr`).
- **Overall Risk Posture:** **Critical** — Immediate input parameterization, removal of backup files from web roots, disabling directory indexing, and stronger encryption/access controls are required.

---

## 2. Scope & Methodology

- **Target:** `https://medirozahospital.com` (in-scope web application and exposed directories only; no DoS or out-of-scope testing).
- **Approach:**
  1. **Reconnaissance:** Checked `robots.txt`, `sitemap.xml`, public pages, and directory responses.
  2. **Authentication & Input Testing:** Tested `/patient/login.php` for SQL injection behavior and authentication bypass.
  3. **Cryptographic & Metadata Review:** Extracted encrypted PDF hashes, performed offline dictionary/wordlist recovery (including CPU-based `pypdf` + `rockyou.txt` execution where GPU/OpenCL was unavailable in the VM), and inspected PDF metadata fields.
  4. **Exposure & Impact Analysis:** Audited exposed directory listings and backup artifacts to assess confidentiality and business impact.
- **Tools Used:** Web Browser, Windows PowerShell, Kali Linux, Python 3 (`pypdf`), `exiftool`, `rockyou.txt`, and Networkwalks Academy PDF Hash Extractor & Password Cracker lab tools.

---

## 3. Key Findings & Risk Rating

| Finding | Risk Level | CVSS v3.1 (Est.) | Impact Summary |
| :--- | :---: | :---: | :--- |
| SQL Injection Auth Bypass (`/patient/login.php`) | **Critical** | 9.8 | Unauthenticated access to restricted patient portal and protected files. |
| Exposed SQL Backup in Web Directory (`/old/`) | **Critical** | 9.1 | Unauthenticated download of a legacy database dump containing sensitive HR and ownership tables. |
| Weak Passwords on Encrypted PDFs | **High** | 7.5 | Recoverable credentials compromise confidentiality of protected documents. |
| Directory Listing & Sensitive Paths in `robots.txt` | **Medium** | 5.3 | Exposes directory structure and discoverable files via `_autoindex`. |

---

## 4. Remediation Recommendations

1. **Use Parameterized Queries (Prepared Statements):** Replace dynamic SQL string concatenation in authentication endpoints with prepared statements (`PDO` or `mysqli` bound parameters) and suppress verbose database error messages in production.
2. **Remove Backups from Web Root & Disable Directory Listing:** Delete backup archives (`.sql`, `.zip`, `.bak`) from web-accessible folders, store backups securely offline/outside the web root, disable directory indexing (`Options -Indexes`), and enforce proper authentication/authorization checks.
3. **Strengthen Encryption & Access Controls:** Require strong, non-dictionary secrets/keys with `AES-256` where encryption is used, and verify user session authorization on every file download request.
4. **Harden Application & Metadata Hygiene:** Audit CMS backup output paths and strip sensitive/unnecessary metadata fields before file distribution.
