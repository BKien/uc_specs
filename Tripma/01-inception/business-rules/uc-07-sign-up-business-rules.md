---
artifact_type: business-rule-specification
status: Frozen
uc_id: UC-07
uc_name: "Sign Up"
---

# UC-07: Sign Up

## Business Rules

The following rules are authoritative for Prompt E. OCL is preserved where applicable; technical or non-OCL constraints remain authoritative natural-language requirements.

### OCL Utility Definitions

- `trim(value : String) : String` — Returns `value` with leading and trailing whitespace removed.
- `lower(value : String) : String` — Converts ASCII letters in `value` to lowercase.
- `isEmail(value : String) : Boolean` — Evaluates whether `value` conforms to a valid email address format (non-empty local-part, single `@`, and valid domain with no whitespace).

### Rule Definitions

~~~text
BR-SIGNUP-001 - Required sign-up input
context SignUpService::signUp(
  dto : SignUpDto
) : SignUpResponseDto
pre BR_SIGNUP_001_Required:
  not dto.email.oclIsUndefined() and trim(dto.email) <> '' and
  not dto.password.oclIsUndefined() and trim(dto.password) <> '' and
  not dto.agreeTerms.oclIsUndefined() and
  not dto.receiveDealAlerts.oclIsUndefined()


BR-SIGNUP-002 - Accepted email
context SignUpService::signUp(
  dto : SignUpDto
) : SignUpResponseDto
pre BR_SIGNUP_002_Email:
  isEmail(lower(trim(dto.email)))


BR-SIGNUP-003 - Unique email
context SignUpService::signUp(
  dto : SignUpDto
) : SignUpResponseDto
pre BR_SIGNUP_003_EmailAvailable:
  User.allInstances()->select(user |
    lower(trim(user.email)) = lower(trim(dto.email)))->isEmpty()
Technical constraints:
The normalized email is protected by a database unique constraint so concurrent requests cannot create duplicate accounts.


BR-SIGNUP-004 - Password length
context SignUpService::signUp(
  dto : SignUpDto
) : SignUpResponseDto
pre BR_SIGNUP_004_PasswordLength:
  dto.password.size() >= 8
Technical constraints:
Passwords must be at least 8 characters and at most 128 characters.


BR-SIGNUP-005 - Terms acceptance
context SignUpService::signUp(
  dto : SignUpDto
) : SignUpResponseDto
pre BR_SIGNUP_005_Terms:
  dto.agreeTerms = true


BR-SIGNUP-006 - Form readiness
context SignUpService::canSubmit(
  dto : SignUpDto
) : Boolean
post BR_SIGNUP_006_Result:
  result =
    not dto.email.oclIsUndefined() and trim(dto.email) <> '' and
    isEmail(lower(trim(dto.email))) and
    not dto.password.oclIsUndefined() and dto.password.size() >= 8 and
    dto.agreeTerms = true


BR-SIGNUP-007 - Persisted account
context SignUpService::signUp(
  dto : SignUpDto
) : SignUpResponseDto
post BR_SIGNUP_007_User:
  result.success implies
    User.allInstances()->one(user |
      user.id = result.data.id and
      user.email = lower(trim(dto.email)) and
      not user.termsAcceptedAt.oclIsUndefined())


BR-SIGNUP-008 - Generated username
context SignUpService::signUp(
  dto : SignUpDto
) : SignUpResponseDto
post BR_SIGNUP_008_Username:
  result.success implies
    not result.data.username.oclIsUndefined() and
    trim(result.data.username) <> '' and
    User.allInstances()->isUnique(user | lower(trim(user.username)))
Technical constraints:
Derived deterministically from the sanitized lowercase email local-part (`[a-z0-9_]+`, trimmed to <= 70 chars; fallback `'user'` if empty), appending a unique short random suffix when that username already exists so final length stays <= 80 chars.


BR-SIGNUP-009 - Password storage
context SignUpService::signUp(
  dto : SignUpDto
) : SignUpResponseDto
post BR_SIGNUP_009_Hash:
  result.success implies
    let user : User = User.allInstances()->any(item |
      item.id = result.data.id)
    in
      user.passwordHash <> dto.password and
      matches(dto.password, user.passwordHash) and
      cost(user.passwordHash) >= 10
Technical constraints:
Password hashing uses `bcrypt` with cost factor `10` (configurable `>= 10`).


BR-SIGNUP-010 - Deal-alert preference
context SignUpService::signUp(
  dto : SignUpDto
) : SignUpResponseDto
post BR_SIGNUP_010_Alerts:
  result.success implies
    User.allInstances()->any(user |
      user.id = result.data.id).receiveDealAlerts = dto.receiveDealAlerts


BR-SIGNUP-011 - Registration response
context SignUpService::signUp(
  dto : SignUpDto
) : SignUpResponseDto
post BR_SIGNUP_011_Response:
  result.success implies
    result.data.email = lower(trim(dto.email)) and
    result.data.receiveDealAlerts = dto.receiveDealAlerts and
    not result.data.createdAt.oclIsUndefined()


BR-SIGNUP-012 - Sign-up boundary
UC-07 shall not create a booking, process a payment, or create an authenticated
session. Authentication is handled by UC-08 after the account has been created.


BR-SIGNUP-013 - Sensitive sign-up data
The raw password and password hash shall not be returned by API-AUTH-SIGNUP.
Technical constraints:
The raw password is accepted only in the HTTPS request body and must not appear in URLs, query strings, analytics, traces, or application logs.
The password hash is excluded from default ORM selection and from all API response mappings.


BR-SIGNUP-014 - Password complexity and whitespace hygiene
context SignUpService::signUp(
  dto : SignUpDto
) : SignUpResponseDto
pre BR_SIGNUP_014_PasswordWhitespace:
  dto.password = trim(dto.password)
Technical constraints:
`dto.password` must contain no leading or trailing whitespace and must include at least one uppercase ASCII letter (`A-Z`), one lowercase ASCII letter (`a-z`), and one ASCII digit (`0-9`). Violations return HTTP 400.


BR-SIGNUP-015 - Canonical email uniqueness and concurrency-safe username uniqueness
context User
inv BR_SIGNUP_015_UniqueEmailAndUsername:
  self.email = lower(trim(self.email)) and
  not self.username.oclIsUndefined() and
  trim(self.username) <> '' and
  User.allInstances()->isUnique(user | lower(trim(user.email))) and
  User.allInstances()->isUnique(user | user.username)
Technical constraints:
Reject email addresses containing internal whitespace with HTTP 400. Handle concurrent sign-ups safely: a duplicate normalized `User.email` race must map cleanly to HTTP 409 rather than an unhandled HTTP 500 database error, while colliding generated `User.username` prefixes for distinct emails must resolve cleanly with a unique suffix rather than failing with HTTP 500.


BR-SIGNUP-016 - Registration submission readiness alignment
context SignUpService::canSubmit(
  dto : SignUpDto
) : Boolean
post BR_SIGNUP_016_CanSubmitStrict:
  result implies
    dto.password = trim(dto.password) and
    trim(dto.email) <> ''


BR-SIGNUP-017 - Strict request type validation
context SignUpService::signUp(
  dto : SignUpDto
) : SignUpResponseDto
pre BR_SIGNUP_017_RequiredTypesPresent:
  not dto.oclIsUndefined() and
  not dto.email.oclIsUndefined() and
  not dto.password.oclIsUndefined() and
  not dto.agreeTerms.oclIsUndefined() and
  not dto.receiveDealAlerts.oclIsUndefined()
Technical constraints:
Reject non-string `email` or `password`, non-boolean `agreeTerms` or `receiveDealAlerts` (no implicit string/number coercion), missing required properties, or malformed JSON payloads with HTTP 400 and field-level `issues`.


BR-SIGNUP-018 - Terms acceptance timestamp monotonicity
context SignUpService::signUp(
  dto : SignUpDto
) : SignUpResponseDto
post BR_SIGNUP_018_TermsTimestamp:
  result.success implies
    let created : User = User.allInstances()->any(user |
      user.id = result.data.id)
    in
      not created.termsAcceptedAt.oclIsUndefined() and
      created.termsAcceptedAt <= result.data.createdAt


BR-SIGNUP-019 - Failed sign-up non-mutation invariant
context SignUpService::signUp(
  dto : SignUpDto
) : SignUpResponseDto
post BR_SIGNUP_019_NoSideEffectsOnFailure:
  not result.success implies
    result.data.oclIsUndefined() and
    User.allInstances() = User.allInstances@pre


BR-SIGNUP-020 - Registration error neutrality
Failed validation (`HTTP 400`), duplicate email conflicts (`HTTP 409`), and unexpected server errors (`HTTP 500`) shall never disclose existing user IDs, usernames, timestamps, `passwordHash`, SQL statements, or stack traces.
~~~
