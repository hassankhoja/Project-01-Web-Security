# Finding 03: Publicly Accessible KeePass Database

## Target
Local OWASP Juice Shop

## Affected Endpoint
GET /ftp/incident-support.kdbx

## Finding Type
Sensitive File Exposure

## Status
Public accessibility confirmed in local training environment.

## Description
A KeePass database file named incident-support.kdbx is accessible
through the application's publicly served FTP directory.

An HTTP HEAD request returned 200 OK without requiring authentication.

## Evidence
- HTTP status: 200 OK
- Content-Type: application/octet-stream
- Content-Length: 3246 bytes
- Cache-Control: public, max-age=0
- Evidence: reconnaissance/kdbx-headers.txt
- SHA-256 of header evidence:
  c5917732ff48f904c1b531fcb7fdf8b2745364e093615b5df7aecf0392efbd77

## Security Impact
If the file contains a genuine operational credential database,
unauthorized exposure could create a risk to credential confidentiality.

The database contents, protection strength, and authenticity
have not been assessed.

## Severity
Provisional: Medium

Final severity depends on the actual contents, sensitivity,
and deployment context.

## Recommended Remediation
1. Remove credential databases from publicly served directories.
2. Store secrets in an appropriately protected secret-management system.
3. Enforce authentication and authorization for sensitive resources.
4. Audit deployment directories for exposed credential files.
5. Review access logs for unauthorized access where applicable.

## Scope Disclaimer
Testing was performed against the locally hosted OWASP Juice Shop
training application at 127.0.0.1:3000.
