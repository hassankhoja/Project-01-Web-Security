# OWASP Juice Shop: Web Application Security Assessment

**A hands-on, evidence-based web application security assessment conducted against a locally hosted OWASP Juice Shop training environment.**

![Security Assessment](https://img.shields.io/badge/Assessment-Web%20Application%20Security-blue)
![Scope](https://img.shields.io/badge/Scope-Local%20Lab-green)
![Status](https://img.shields.io/badge/Status-In%20Progress-orange)

## Overview

This project documents a structured security assessment of OWASP Juice Shop, focusing on web application security, authentication, authorization, API exposure, information disclosure, and security misconfigurations.

The assessment follows an evidence-driven methodology. Findings include affected endpoints, observed behavior, potential impact, limitations, and recommended remediation.

## Scope

| Property | Details |
|---|---|
| Application | OWASP Juice Shop |
| Environment | Local Docker container |
| Target | `http://127.0.0.1:3000` |
| Assessment type | Web application security testing |
| Testing approach | Manual HTTP requests and browser-based inspection |

All testing was conducted against the locally hosted training application.

## Confirmed Findings

### FINDING-01: Exposure of Confidential Business Document

**Provisional Severity: Medium**

A confidential-labelled Markdown document was publicly accessible through the application's FTP-related web directory.

- Endpoint: `GET /ftp/acquisitions.md`
- Observed response: HTTP 200 OK
- Content type: `text/markdown`
- Potential impact: Disclosure of sensitive business information.

[Read Full Finding](reports/FINDING-01.md)

### FINDING-02: Public FTP Directory Listing

**Provisional Severity: Medium**

The `/ftp/` endpoint returned an accessible HTML directory listing containing 11 entries.

The listing revealed filenames and resources, including backup files and a database-named file.

- Endpoint: `GET /ftp/`
- Observed response: HTTP 200 OK
- Potential impact: Information disclosure and discovery of sensitive resources.

[Read Full Finding](reports/FINDING-02.md)

### FINDING-03: Publicly Accessible Database-Named File

**Provisional Severity: Medium**

A file named `incident-support.kdbx` was accessible without authentication.

- Endpoint: `GET /ftp/incident-support.kdbx`
- Observed response: HTTP 200 OK
- Content length: 3,246 bytes

The file contents, authenticity, and protection strength were not inspected or verified.

[Read Full Finding](reports/FINDING-03.md)

### FINDING-04: Broken Object-Level Authorization and Excessive User Data Exposure

**Provisional Severity: High**

An authenticated customer account could retrieve records belonging to other users, including an administrator record.

Tested endpoints:

- `GET /api/Users`
- `GET /api/Users/:id`
- `GET /rest/user/authentication-details/`

The customer account could access its own record and another user's record using the same authentication token.

The observed responses also exposed account metadata and token-related fields.

No account takeover, privilege escalation, or use of exposed tokens was demonstrated.

[Read Full Finding](reports/FINDING-04.md)

## Additional Security Observations

### CORS Configuration

Wildcard `Access-Control-Allow-Origin: *` was observed on the homepage and public product-search endpoint.

No `Access-Control-Allow-Credentials` header was observed.

**Classification:** Informational. No confirmed CORS vulnerability.

[Read CORS Assessment](reconnaissance/CORS-ASSESSMENT.md)

### FTP Exposure Reconnaissance

Additional observations included publicly accessible resources, restricted backup files, and a large encrypted-announcement-named file.

Actual encryption and sensitivity of the announcement were not verified.

[Read Reconnaissance Notes](reconnaissance/FTP-EXPOSURE-NOTES.md)

## Methodology

The assessment included:

1. Local environment setup and application verification.
2. HTTP baseline and endpoint reconnaissance.
3. Directory listing and resource exposure checks.
4. HTTP security-header inspection.
5. Authentication behavior testing.
6. JWT-based authenticated API testing.
7. Object-level authorization testing.
8. CORS configuration assessment.
9. Evidence collection and sensitive-data sanitization.
10. Finding documentation and remediation recommendations.

## Tools and Technologies

- Kali Linux
- Docker
- OWASP Juice Shop
- cURL
- Python
- Browser Developer Tools
- Git

## Repository Structure

```text
Project-01-Web-Security/
├── evidence/
│   └── 01-exposed-confidential-document.png
├── reconnaissance/
│   ├── CORS-ASSESSMENT.md
│   ├── FTP-EXPOSURE-NOTES.md
│   ├── baseline.txt
│   └── sanitized evidence files
├── reports/
│   ├── FINDING-01.md
│   ├── FINDING-02.md
│   ├── FINDING-03.md
│   └── FINDING-04.md
├── .gitignore
└── README.md
```

## Security and Evidence Handling

Sensitive test responses, authentication tokens, and raw account-related data are excluded from public repository tracking.

Public evidence is sanitized before publication.

The assessment avoids claiming unverified compromise, credential disclosure, or privilege escalation.

## Disclaimer

This project was conducted exclusively against a locally hosted OWASP Juice Shop training application.

It is intended for educational purposes and cybersecurity portfolio demonstration.

No unauthorized third-party systems were targeted.

---

**Project Status:** Assessment and documentation in progress.
