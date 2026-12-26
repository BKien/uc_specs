---
artifact_type: use-case-specification
status: Frozen
uc_id: UC-08
uc_name: "Sign In"
---

# UC-08: Sign In

## Functional Use-Case Specification

### Use Case ID

UC-08

### Use Case Name

Sign In

### Description

As a visitor, I want to sign in to my Tripma account so that Tripma can recognize my authenticated session.

### Actor(s)

Visitor

### Priority

High

### Trigger

The visitor initiates sign-in from the Tripma navbar.

### Pre-Condition(s)

PRE-1: The Tripma authentication experience is available.
PRE-2: Tripma can accept an authentication request.

### Post-Condition(s)

POST-1: When sign-in succeeds, an authenticated Tripma session is available to subsequent experiences.
POST-2: When sign-in cannot be completed, no authenticated session is created and Tripma reports the outcome.

### Basic Flow

Flow ID: BF-1

BF-1.1: The visitor initiates sign-in from the Tripma navbar.
BF-1.2: Tripma presents the sign-in experience.
BF-1.3: The visitor supplies the requested account information.
BF-1.4: Tripma evaluates the supplied information.
BF-1.5: The visitor submits the sign-in request.
BF-1.6: Tripma sends the request through API-AUTH-SIGNIN.
BF-1.7: The authentication service evaluates the request.
BF-1.8: The authentication service establishes an authenticated session.
BF-1.9: API-AUTH-SIGNIN returns the sign-in outcome.
BF-1.10: Tripma closes the sign-in experience and continues from the initiating context.

### Alternative Flow

AF-1: Close sign-in

3a : The visitor closes the sign-in experience before submitting.
3b : Tripma returns to the initiating context without creating a session.

### Exception Flow

EF-1: Sign-in information requires attention

4a : If the supplied information cannot be accepted, Tripma identifies the affected input and does not submit the request.

EF-2: Credentials are not accepted

7a : If the submitted credentials cannot authenticate an account, API-AUTH-SIGNIN returns the corresponding outcome.
7b : Tripma preserves the usable sign-in state and permits another attempt.

EF-3: Request cannot be completed

6a : If Tripma cannot complete the request because of a technical failure, it presents a retryable error state.

### Related UI

- Shared authentication modal & navbar chrome (`1163:422` `'Sign up for Tripma'` modal tokens & `'Sign in'` navbar entry; see dataset `design_limitations`).

### Related API IDs

API-AUTH-SIGNIN.

### Notes

Scope clarification: This use case authenticates an existing Tripma account through `API-AUTH-SIGNIN`. Frontend stores non-sensitive display metadata (`{ user, expiresAt }` in `sessionStorage` / `localStorage`) so authenticated UI views (`Navbar` signed-in state, `UC-05`, `UC-12`) persist cleanly across reloads without requiring a separate `/api/auth/me` endpoint, and clears that UI state on HTTP 401 or client-side sign out. No separate Sign In modal frame exists in the Figma file, so build the sign-in modal using the shared modal container, typography, input, and button tokens from `1163:422` paired with the `email` and `password` fields of `API-AUTH-SIGNIN` (`callbackUrl` and `csrfToken` are optional client fields). Social login buttons (`Continue with Google/Apple/Facebook`), registration (`UC-07`), and background homepage content remain outside `UC-08` or design-only.

## UML Model

~~~plantuml
@startuml
hide empty members

class User <<Entity>> {
  id: UUID [1]
  email: String [1]
  passwordHash: String [1]
  username: String [1]
}

class SignInDto <<DTO>> {
  email: String [1]
  password: String [1]
}

class AuthenticatedUserDto <<DTO>> {
  id: UUID [1]
  email: String [1]
  username: String [1]
}

class JwtClaimsDto <<DTO>> {
  userId: UUID [1]
  email: String [1]
  username: String [1]
  issuedAt: DateTime [1]
  expiresAt: DateTime [1]
}

class SessionDto <<DTO>> {
  expiresAt: DateTime [1]
}

class SignInDataDto <<DTO>> {
  user: AuthenticatedUserDto [1]
  session: SessionDto [1]
}

class SignInResponseDto <<DTO>> {
  success: Boolean [1]
  data: SignInDataDto [0..1]
}

class SignInService <<Service>> {
  signIn(dto: SignInDto): SignInResponseDto
  createJwt(user: User): JwtClaimsDto
  createSession(token: JwtClaimsDto): SessionDto
}

class PasswordHasher <<Service>> {
  matches(password: String, hash: String): Boolean
}

SignInDataDto "1" *-- "1" AuthenticatedUserDto : user
SignInDataDto "1" *-- "1" SessionDto : session
SignInResponseDto "1" *-- "0..1" SignInDataDto : data
SignInService ..> SignInDto
SignInService ..> SignInResponseDto
SignInService ..> JwtClaimsDto
SignInService ..> SessionDto
SignInService ..> User
SignInService ..> PasswordHasher

@enduml
~~~
