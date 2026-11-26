# Web application security and WAF evaluation

## Environment
Damn Vulnerable Web Application (DVWA), an intentionally vulnerable training application, and ModSecurity with the OWASP Core Rule Set.

## Exercises
The source portfolio includes SQL injection, path traversal/file inclusion, command injection, XSS and CSRF demonstrations in the educational environment.

## Comparative WAF test
- Before WAF deployment, the vulnerable application's database and input handling weaknesses were observable.
- After deploying ModSecurity in front of DVWA, a tested request returned HTTP 403.
- The report also records a file-upload test that was not prevented by the configured WAF.

## Lessons and mitigation
A WAF is defense in depth, not a substitute for parameterized queries, safe output encoding, authorization, CSRF protection and secure file upload handling. The recorded WAF outcome applies to the tested setup, not all CRS rules or versions. Review logging and rules against the application and validate server-side protections. Payloads and bypass instructions are intentionally omitted.
