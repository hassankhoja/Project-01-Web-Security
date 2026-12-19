# FTP Exposure Reconnaissance Notes

## Target
http://127.0.0.1:3000/ftp/

## Confirmed Observations

### 1. Public Directory Listing
- HTTP GET /ftp/ returned HTTP 200.
- HTML directory listing was visible.
- 11 file and directory entries were extracted.
- Saved evidence: ftp-directory-listing.html

### 2. Accessible Confidential Business Document
- File: acquisitions.md
- HTTP status: 200 OK
- Content-Length: 909 bytes
- Content: Confidential-labelled acquisition document.
- Evidence: ../evidence/acquisitions-content.txt

### 3. Accessible KeePass Database
- File: incident-support.kdbx
- HTTP status: 200 OK
- Content-Length: 3246 bytes
- Database contents were not inspected.
- Evidence: kdbx-headers.txt

### 4. Accessible Encrypted Announcement
- File: announcement_encrypted.md
- HTTP status: 200 OK
- Content-Length: 369237 bytes
- Actual encryption and sensitivity not verified.
- Evidence: encrypted-announcement-headers.txt

### 5. Restricted Files
- package.json.bak: HTTP 403
- suspicious_errors.yml: HTTP 403

## Assessment Notes
The observations demonstrate publicly accessible resources
and a directory listing in the local training application.

Avoid counting each exposed file as a separate vulnerability
unless an independent security weakness is established.

## Scope
Local OWASP Juice Shop only:
127.0.0.1:3000
