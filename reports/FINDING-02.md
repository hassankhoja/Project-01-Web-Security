# Finding 02: Public FTP Directory Listing

## Target
Local OWASP Juice Shop

## Affected Endpoint
GET /ftp/

## Finding Type
Security Misconfiguration - Directory Listing Enabled

## Status
Confirmed in local training environment

## Description
The application exposes a publicly accessible directory listing
at the /ftp/ endpoint.

An unauthenticated HTTP GET request returns an HTML page listing
files and a subdirectory hosted under the FTP web directory.

## Evidence
- HTTP response: 200 OK (previously observed)
- Directory title: listing directory /ftp/
- Captured HTML size: 11,275 bytes
- Extracted links: 12, including the current-directory link
- Listed entries: 11
- Evidence file: reconnaissance/ftp-directory-listing.html

## Security Impact
Public directory listings reveal filenames, directory structure,
file types, and potentially sensitive resources.

In this lab, the listing includes backup files, a KeePass database,
and business documents. Their presence may expose additional
information if the files themselves are accessible.

## Severity
Provisional: Medium

Final severity depends on the sensitivity and accessibility
of the listed resources and the real-world deployment context.

## Recommended Remediation
1. Disable directory indexing on publicly served directories.
2. Store sensitive files outside the web root.
3. Restrict access to sensitive resources through authorization.
4. Remove unnecessary backups and temporary files from deployment.
5. Review server configuration and deployment packaging.

## Evidence Limitation
The curl capture reported an incomplete response-length warning.
The saved HTML contains the directory title and listed entries,
but response completeness has not been independently verified.

## Scope Disclaimer
Testing was performed against the locally hosted OWASP Juice Shop
training application at 127.0.0.1:3000.
