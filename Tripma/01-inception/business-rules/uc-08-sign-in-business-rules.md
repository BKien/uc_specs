---
artifact_type: business-rule-specification
status: Frozen
uc_id: UC-08
uc_name: "Sign In"
---

# UC-08: Sign In

## Business Rules

The following rules are authoritative for Prompt E. OCL is preserved where applicable; technical or non-OCL constraints remain authoritative natural-language requirements.

### OCL Utility Definitions

- `trim(value : String) : String` — Returns `value` with leading and trailing whitespace removed.
- `normalizeEmail(value : String) : String` — Trims leading and trailing whitespace and converts ASCII letters in `value` to lowercase (`lower(trim(value))`).
- `isEmail(value : String) : Boolean` — Evaluates whether `value` conforms to a valid email address format.
- `now() : DateTime` — Returns the current authoritative server UTC timestamp.

### Rule Definitions

~~~text
BR-SIGNIN-001 - Pre-validation and malformed credential exclusion
context SignInService::signIn(
  dto : SignInDto
) : SignInResponseDto
pre BR_SIGNIN_001_Required:
  not dto.oclIsUndefined() and
  not dto.email.oclIsUndefined() and trim(dto.email) <> '' and
  not dto.password.oclIsUndefined() and trim(dto.password) <> ''
Technical constraints:
Reject missing fields, whitespace-only passwords, control characters (`\r`, `\n`, null byte), or non-string payloads as invalid input before querying user records.


BR-SIGNIN-002 - Accepted credential email
context SignInService::signIn(
  dto : SignInDto
) : SignInResponseDto
pre BR_SIGNIN_002_Email:
  isEmail(normalizeEmail(dto.email))


BR-SIGNIN-003 - Verbatim credential password verification without silent trimming
context SignInService::signIn(
  dto : SignInDto
) : SignInResponseDto
pre BR_SIGNIN_003_PasswordLength:
  dto.password.size() >= 8
post BR_SIGNIN_003_ExactPasswordMatched:
  result.success implies
    let matched : User = User.allInstances()->any(user |
      user.id = result.data.user.id)
    in
      PasswordHasher::matches(dto.password, matched.passwordHash)
Technical constraints:
Verify `dto.password` verbatim without trimming leading/trailing spaces, normalizing Unicode, or silently truncating long inputs before bcrypt comparison.


BR-SIGNIN-004 - Credential authentication
context SignInService::signIn(
  dto : SignInDto
) : SignInResponseDto
post BR_SIGNIN_004_Outcome:
  result.success implies
    User.allInstances()->exists(user |
      normalizeEmail(user.email) = normalizeEmail(dto.email) and
      matches(dto.password, user.passwordHash))


BR-SIGNIN-005 - Credential rejection
context SignInService::signIn(
  dto : SignInDto
) : SignInResponseDto
post BR_SIGNIN_005_Rejection:
  not User.allInstances()->exists(user |
    normalizeEmail(user.email) = normalizeEmail(dto.email) and
    matches(dto.password, user.passwordHash))
  implies
    not result.success and result.data.oclIsUndefined()


BR-SIGNIN-006 - Authenticated account identity
context SignInService::signIn(
  dto : SignInDto
) : SignInResponseDto
post BR_SIGNIN_006_User:
  result.success implies
    User.allInstances()->one(user |
      user.id = result.data.user.id and
      normalizeEmail(user.email) = normalizeEmail(dto.email))


BR-SIGNIN-007 - JWT claims
context SignInService::createJwt(
  user : User
) : JwtClaimsDto
post BR_SIGNIN_007_Claims:
  result.userId = user.id and
  result.email = user.email and
  result.username = user.username and
  result.issuedAt <= result.expiresAt
Technical constraints:
JWT is signed with `HS256` using `process.env.JWT_SECRET` with a 24-hour (`86400` seconds) lifetime (`expiresAt = issuedAt + 24 hours`).


BR-SIGNIN-008 - Session expiration alignment and UTC consistency
context SignInService::createSession(
  token : JwtClaimsDto
) : SessionDto
pre BR_SIGNIN_008_ValidClaims:
  not token.oclIsUndefined() and
  token.issuedAt < token.expiresAt
post BR_SIGNIN_008_Session:
  result.expiresAt = token.expiresAt and
  result.expiresAt > now()
Technical constraints:
Serialize `SessionDto.expiresAt` in canonical UTC ISO 8601 (`Z`) matching the signed JWT `exp` claim and session lifetime so server token expiry and client session expiry never drift across timezones.


BR-SIGNIN-009 - Sign-in response
context SignInService::signIn(
  dto : SignInDto
) : SignInResponseDto
post BR_SIGNIN_009_Response:
  result.success implies
    not result.data.oclIsUndefined() and
    not result.data.session.expiresAt.oclIsUndefined() and
    User.allInstances()->one(user |
      user.id = result.data.user.id and
      user.email = result.data.user.email and
      user.username = result.data.user.username)


BR-SIGNIN-010 - Sensitive authentication data
Passwords, password hashes and JWT contents shall not be
returned in the API-AUTH-SIGNIN response.
Technical constraints:
Authentication secrets and tokens must not appear in URLs, analytics, traces or application logs.
The session token is transmitted only through an `HttpOnly` cookie (`tripma_session`, `Path=/`, `SameSite=Lax`, `Max-Age=86400`), setting `Secure` when served over HTTPS (`X-Forwarded-Proto = https` or TLS socket) and omitting `Secure` on plain local HTTP Docker origins (`http://localhost`, `http://127.0.0.1`) so browser and curl verification work identically.


BR-SIGNIN-011 - Constant-time verification and uniform authentication failure
context SignInService::signIn(
  dto : SignInDto
) : SignInResponseDto
post BR_SIGNIN_011_UniformFailure:
  not result.success implies result.data.oclIsUndefined()
Technical constraints:
When no `User` exists for `normalizeEmail(dto.email)`, still execute a dummy `bcrypt` password verification against a fixed valid hash before returning HTTP 401 so response timing and error envelopes (`{ "success": false, "statusCode": 401, "message": ... }`) remain indistinguishable between unknown email and wrong password.


BR-SIGNIN-012 - Open-redirect protection on optional callbackUrl
When optional `callbackUrl` is supplied and non-empty to `SignInService::signIn`, it must be a relative same-origin path starting with `/` (and not `//` or `/\`) or a URL matching the request origin, containing no `javascript:`/`data:` scheme or whitespace/control characters; invalid `callbackUrl` values must be rejected with HTTP 400 without authenticating or issuing `tripma_session`.


BR-SIGNIN-013 - Fresh JWT claims validity and session rotation
context SignInService::createJwt(
  user : User
) : JwtClaimsDto
post BR_SIGNIN_013_JwtFreshness:
  result.userId = user.id and
  result.email = user.email and
  result.username = user.username and
  result.issuedAt < result.expiresAt
Technical constraints:
Submitting `SignInService::signIn` while an existing `tripma_session` cookie is present must ignore the prior cookie, issue a freshly signed JWT (`issuedAt = now()`, `expiresAt > issuedAt` per the configured session TTL), and overwrite `tripma_session` via `Set-Cookie` on success; on failure (`HTTP 400`/`401`), no new session cookie may be issued.


BR-SIGNIN-014 - Canonical email lookup uniqueness and exact match
context SignInService::signIn(
  dto : SignInDto
) : SignInResponseDto
post BR_SIGNIN_014_EmailNormalized:
  result.success implies
    User.allInstances()->select(user |
      normalizeEmail(user.email) = normalizeEmail(dto.email))->size() = 1 and
    result.data.user.email = normalizeEmail(dto.email)
Technical constraints:
Perform credential email lookup strictly by exact normalized email equality (`lower(trim(email))`) without wildcard pattern matching or case-sensitivity bypass.


BR-SIGNIN-015 - Strict request types and content-type parity
context SignInService::signIn(
  dto : SignInDto
) : SignInResponseDto
pre BR_SIGNIN_015_RequiredInputsPresent:
  not dto.oclIsUndefined() and
  not dto.email.oclIsUndefined() and
  trim(dto.email) <> '' and
  not dto.password.oclIsUndefined() and
  dto.password <> ''
Technical constraints:
Accepts both `application/json` and `application/x-www-form-urlencoded`, rejects non-string `email` or `password` (or malformed payloads) with HTTP 400 and field-level `issues`, and applies identical normalization, verification, and `tripma_session` issuance across both content types.


BR-SIGNIN-016 - Authenticated user credential match invariant
context SignInService::signIn(
  dto : SignInDto
) : SignInResponseDto
post BR_SIGNIN_016_CredentialMatch:
  result.success implies
    User.allInstances()->one(user |
      user.id = result.data.user.id and
      PasswordHasher::matches(dto.password, user.passwordHash))


BR-SIGNIN-017 - Strict JWT claim completeness and signing algorithm pinning
context SignInService::createJwt(
  user : User
) : JwtClaimsDto
post BR_SIGNIN_017_SignedClaimsComplete:
  not result.userId.oclIsUndefined() and
  result.userId = user.id and
  result.email = user.email and
  result.username = user.username and
  result.issuedAt < result.expiresAt and
  result.expiresAt > now()
Technical constraints:
Sign session tokens strictly with `HS256` using server `JWT_SECRET` (rejecting `alg: none` or unverified tokens) and enforce claim validity on protected session lookups.


BR-SIGNIN-018 - Canonical user email uniqueness invariant
context User
inv BR_SIGNIN_018_UserEmailUnique:
  User.allInstances()->isUnique(user | normalizeEmail(user.email))


BR-SIGNIN-019 - Read-only user persistence on sign-in
context SignInService::signIn(
  dto : SignInDto
) : SignInResponseDto
post BR_SIGNIN_019_ReadOnlyUsers:
  User.allInstances() = User.allInstances@pre


BR-SIGNIN-020 - Technical failure envelope neutrality
On unexpected database or JWT-signing failures (`HTTP 500`), `SignInService::signIn` returns the standard public error envelope without exposing `JWT_SECRET`, `passwordHash`, SQL errors, or stack traces.
~~~
