# FINDING-04: Broken Object-Level Authorization and Excessive User Data Exposure

## Summary

An authenticated customer account can retrieve user records belonging to other accounts, including an administrator account, through the Juice Shop user API.

The application requires authentication for the tested endpoints, but the tested customer account was not restricted to accessing its own user record.

## Scope

- Application: Local OWASP Juice Shop
- Base URL: http://127.0.0.1:3000
- Test account: [REDACTED-TEST-EMAIL]
- Test account role: customer
- Test account ID: 26
- Authorization: Local application testing only

## Affected Endpoints

1. `GET /api/Users`
2. `GET /api/Users/:id`
3. `GET /rest/user/authentication-details/`

## Evidence and Observations

### 1. Authentication enforcement

Unauthenticated requests returned:

- `GET /api/Users` → HTTP 401
- `GET /rest/user/authentication-details/` → HTTP 401

This confirms that authentication is enforced on these tested routes.

### 2. Excessive user data through the collection endpoint

Using a normal customer JWT:

- `GET /api/Users` → HTTP 200
- Response contained 26 user records.
- Records included multiple roles, email addresses, account metadata and deluxeToken fields.

### 3. Cross-user record access

Using the same customer JWT:

- `GET /api/Users/26` → HTTP 200
- Returned the authenticated customer's own record.
- `GET /api/Users/1` → HTTP 200
- Returned the administrator record.

The administrator record included the email address, role, account status, profile image and timestamps.

This demonstrates that the customer account could read another user's record, including an administrator's record.

### 4. Authentication details endpoint

Using the same customer JWT:

- `GET /rest/user/authentication-details/` → HTTP 200
- Returned 26 user records.
- Password and TOTP-related fields were masked in the observed response.

No attempt was made to use another user's credentials or modify another account.

## Security Impact

A regular authenticated customer may be able to access information belonging to other users, including administrator account metadata.

The collection endpoint also exposed fields such as email addresses, roles, account status and deluxeToken values.

Potential consequences include:
- Unauthorized disclosure of user information.
- Exposure of account-related metadata.
- Increased risk if exposed fields are trusted by other application components.

No administrator takeover, privilege escalation or use of exposed tokens has been demonstrated.

## Severity

**Provisional: High**

Final severity should be determined using the application's intended access-control policy, the sensitivity of exposed fields and the practical impact.

## Recommended Remediation

1. Enforce object-level authorization on `GET /api/Users/:id`.
2. Restrict ordinary customers to their own user records unless an explicit business requirement permits broader access.
3. Apply role-based authorization to user collection and authentication-details endpoints.
4. Return only the minimum user fields required by each feature.
5. Never expose sensitive account-related tokens in general user API responses.
6. Add automated authorization tests for unauthenticated, customer and administrator roles.

## Evidence Files

- `reconnaissance/api-users-no-token.txt`
- `reconnaissance/api-users-authenticated-test.txt`
- `reconnaissance/api-user-id-1-test.txt`
- `reconnaissance/api-user-id-26-test.txt`
- `reconnaissance/authentication-details-test.txt`
- `reconnaissance/authentication-details-no-token.txt`
- `reconnaissance/authentication-details-invalid-token.txt`

## Assessment Limitations

- Testing was performed against a local OWASP Juice Shop training instance.
- Only the described read operations were tested.
- No other user's credentials were used.
- No account modifications or privilege-escalation attempts were performed.
- Sensitive values should be redacted before evidence is published.
