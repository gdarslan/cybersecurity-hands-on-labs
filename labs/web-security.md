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

## Findings from the vulnerable application

| Weakness investigated | Recorded observation | Secure-development implication |
| --- | --- | --- |
| SQL injection | Unexpected database results disclosed test account information; timing behavior was also observed | Bind query parameters and avoid exposing database errors |
| Path traversal / file inclusion | Unintended file access demonstrated in the training application | Constrain file selection to known safe resources |
| Command injection | Shell input handling allowed unintended execution in vulnerable code | Avoid shell invocation where feasible and validate inputs |
| Reflected XSS | Browser executed injected content; a simplistic filter did not reliably prevent it | Encode output for the rendering context |
| Stored XSS | Persistent script behavior explored in the practice module | Apply output encoding consistently to stored data |
| CSRF | A logged-in test session accepted an unintended state-changing request | Require CSRF protection and appropriate request semantics |
| Authentication guessing | A deliberately weak DVWA test login accepted a guessed test password | Apply rate limits, strong authentication and effective monitoring |

The deliberately vulnerable application was used to understand failure modes, not as a representative secure application.

## Coding workshop: command injection remediation

In the Docker-based DVWA workshop I deployed a small PHP test page, inspected the vulnerable command-injection module and then modified input handling. The documented remediation combined strict IP-address validation and shell argument escaping. I repeated the original functional and negative tests afterward.

| Validation | Observed result |
| --- | --- |
| Valid IP address input | Intended ping function remained available |
| Input containing extra shell syntax | Rejected with an invalid-IP-format message |

This was a local fix demonstrated against the tested inputs. It was not a comprehensive code review or a claim that every injection path had been eliminated. Avoiding shell execution entirely where practical would further reduce risk.

## WAF findings in context

The ModSecurity comparison demonstrates that blocking one suspicious request does not establish protection against all vulnerability classes. The file-upload observation particularly highlights the responsibility of application-side controls: restrict permitted file types, prevent uploaded content from executing, manage storage location and enforce access controls. Ruleset tuning and regression tests should complement these controls rather than replace them.

## WAF comparison

```mermaid
flowchart LR
    R["Controlled test request"] --> A["ModSecurity / OWASP CRS"]
    A --> B["Observed blocked request"]
    A --> D["Remaining application-side weakness"]
    D --> M["Server-side validation and secure handling"]
```

*Conceptual comparison of the reported WAF outcomes, not a claim that all attacks were prevented.*
