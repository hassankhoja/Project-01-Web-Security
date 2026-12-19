# CORS Configuration Assessment

## Target
Local OWASP Juice Shop
http://127.0.0.1:3000

## Test Origin
https://example-attacker.test

## Endpoint 1: Homepage
GET /

- HTTP status: 200 OK
- Access-Control-Allow-Origin: *
- Evidence: security-headers.txt

## Endpoint 2: Product Search API
GET /rest/products/search?q=apple

- HTTP status: 200 OK
- Content-Type: application/json
- Content-Length: 1617
- Access-Control-Allow-Origin: *
- Evidence: api-cors-test.txt

## Observations
Wildcard Access-Control-Allow-Origin was observed on both
the homepage and tested product-search API endpoint.

Access-Control-Allow-Credentials was not observed.

## Assessment
This confirms permissive cross-origin access for the tested
responses. It does not independently establish a security
vulnerability because the tested product-search endpoint
returns public product information.

Authenticated and sensitive endpoints were not assessed.

## Classification
Informational observation. No confirmed CORS vulnerability.

## Scope
Local OWASP Juice Shop only.
