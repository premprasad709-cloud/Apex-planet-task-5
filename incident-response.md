# Incident Response Simulation

## Detection
Simulated an attacker exploiting the DVWA SQL Injection vulnerability.
Identified malicious requests in Apache access logs — unusual query strings
containing SQL keywords like `UNION`, `SELECT`, `OR 1=1`.

## Containment & Eradication
- Took the vulnerable endpoint offline temporarily.
- Applied the prepared-statement fix.
- Verified the exploit no longer worked.

## Post-Incident Report
Documented: detection time, containment actions taken, root cause (unsanitized
SQL query), and the fix applied.
