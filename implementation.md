# Implementation

## Recon & Scanning
Re-ran Nmap against the DVWA host to confirm open ports and web service version.

## Exploitation (controlled)
Re-validated findings from Task 3:
- SQL Injection
- Stored & Reflected XSS
- CSRF
- File Inclusion (LFI/RFI)

## Findings documented with evidence
Screenshots, Burp Suite request/response pairs, and payloads for each vulnerability.

## Mitigation strategies proposed
- Prepared statements for SQLi
- Input validation + CSP for XSS
- Anti-CSRF tokens
- Path whitelisting for file inclusion
- Security headers (CSP, X-Frame-Options, X-Content-Type-Options, HSTS)
