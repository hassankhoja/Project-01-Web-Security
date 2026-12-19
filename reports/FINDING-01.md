# Finding 01: Exposure of Confidential Business Document

## Target
Local OWASP Juice Shop

## Affected Endpoint
GET /ftp/acquisitions.md

## Finding Type
Sensitive Information Disclosure

## Status
Confirmed in local training environment

## Description
The application exposes a Markdown document named acquisitions.md
through its FTP-related web directory.

The document explicitly identifies itself as confidential and
describes planned company acquisitions and potential stock-market impact.

## Evidence
- HTTP response: 200 OK
- Content-Type: text/markdown; charset=UTF-8
- Content-Length: 909 bytes
- Browser access: http://127.0.0.1:3000/ftp/acquisitions.md
- Screenshot: evidence/01-exposed-confidential-document.png
- Response capture: evidence/acquisitions-content.txt

## Security Impact
In a real production environment, exposure of genuine confidential
acquisition information could reveal business strategy and potentially
create financial, competitive, or legal consequences.

The actual impact depends on the authenticity and sensitivity of
the exposed information.

## Severity
Provisional: Medium

Severity requires further assessment of the information's authenticity,
business sensitivity, and exposure context.

## Recommended Remediation
1. Disable public directory listing.
2. Remove confidential documents and backups from publicly served directories.
3. Enforce authentication and authorization for sensitive resources.
4. Review web server static-file exposure rules.
5. Audit the directory for other sensitive or backup files.

## Scope Disclaimer
This assessment was performed against a locally hosted OWASP Juice Shop
training application at 127.0.0.1:3000.
