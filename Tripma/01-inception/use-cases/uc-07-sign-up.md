---
artifact_type: use-case-specification
status: Frozen
uc_id: UC-07
uc_name: "Sign Up"
---

# UC-07: Sign Up

## Functional Use-Case Specification

### Use Case ID

UC-07

### Use Case Name

Sign Up

### Description

As a visitor, I want to create a Tripma account with email and password so that I can use account-based Tripma experiences.

### Actor(s)

Visitor

### Priority

High

### Trigger

The visitor opens the Tripma sign-up experience from an available entry point.

### Pre-Condition(s)

PRE-1: The Tripma authentication experience is available.
PRE-2: Tripma can accept an account request from the current experience.

### Post-Condition(s)

POST-1: When sign-up succeeds, Tripma makes the new account available to subsequent account experiences.
POST-2: When UC-07 was invoked by another use case, Tripma returns the sign-up outcome to that use case.
POST-3: When sign-up cannot be completed, Tripma preserves the usable form state and reports the outcome.

### Basic Flow

Flow ID: BF-1

BF-1.1: The visitor opens the Tripma authentication modal.
BF-1.2: The visitor chooses the Sign Up experience.
BF-1.3: Tripma presents the email-and-password sign-up form.
BF-1.4: The visitor supplies the requested account information and consent selections.
BF-1.5: Tripma evaluates the form.
BF-1.6: The visitor chooses Create account.
BF-1.7: Tripma submits the request through API-AUTH-SIGNUP.
BF-1.8: The account service evaluates the request.
BF-1.9: The account service creates the Tripma account.
BF-1.10: API-AUTH-SIGNUP returns the sign-up outcome.
BF-1.11: Tripma presents the successful outcome and closes the sign-up form.

### Alternative Flow

AF-1: Open sign-up directly

1a : The visitor chooses Sign up from the Tripma navigation area.
1b : Tripma opens the authentication modal in Sign Up mode.
1c : The Basic Flow resumes at step 3.

AF-2: Sign up during checkout

1a : UC-05 invokes UC-07 from its account-creation entry point.
1b : Tripma opens the Sign Up experience without replacing the usable checkout context.
1c : When UC-07 succeeds, control returns to UC-05.

AF-3: Decline optional deal alerts

4a : The visitor leaves the optional deal-alert selection disabled.
4b : The Basic Flow resumes at step 5.

AF-4: Close the sign-up form

4a : The visitor closes the modal before submitting.
4b : Tripma discards the unsubmitted interaction and returns to the calling experience.

### Exception Flow

EF-1: Sign-up information requires attention

5a : If the form cannot be accepted, Tripma identifies the affected input and does not submit the request.

EF-2: Account identifier is unavailable

8a : If the account identifier cannot be used, API-AUTH-SIGNUP returns the corresponding outcome.
8b : Tripma preserves the usable form state.

EF-3: Account creation conflict

9a : If the account cannot be created because the persisted state changed, API-AUTH-SIGNUP returns a conflict outcome.
9b : Tripma does not create a duplicate account.

EF-4: Request cannot be completed

7a : If Tripma cannot complete the request because of a technical failure, it presents a retryable error state.

### Related UI

- Sign-up modal over homepage (`1163:422` `'Sign up for Tripma'` modal).

### Related API IDs

API-AUTH-SIGNUP.

### Notes

Scope clarification: This use case registers a new email-and-password account through `API-AUTH-SIGNUP` (either from the navbar `'Sign up'` trigger or from `UC-05` checkout). Preserve the captured modal copy visually (`'Email or phone number'`, `'Password'`, `'I agree to the terms and conditions'`, `'Send me the latest deal alerts'`, `'Create account'`); runtime submission accepts an email address matching `API-AUTH-SIGNUP`. Social sign-up buttons (`'Continue with Google'`, `'Continue with Apple'`, `'Continue with Facebook'`) and background homepage content on `1163:422` remain design-only with no OAuth endpoints.

## UML Model

~~~plantuml
@startuml
hide empty members

class User <<Entity>> {
  id: UUID [1]
  email: String [1]
  passwordHash: String [1]
  username: String [1]
  receiveDealAlerts: Boolean [1]
  termsAcceptedAt: DateTime [1]
}

class SignUpDto <<DTO>> {
  email: String [1]
  password: String [1]
  agreeTerms: Boolean [1]
  receiveDealAlerts: Boolean [1]
}

class RegisteredUserDto <<DTO>> {
  id: UUID [1]
  email: String [1]
  username: String [1]
  receiveDealAlerts: Boolean [1]
  createdAt: DateTime [1]
}

class SignUpResponseDto <<DTO>> {
  success: Boolean [1]
  data: RegisteredUserDto [0..1]
}

class SignUpService <<Service>> {
  signUp(dto: SignUpDto): SignUpResponseDto
  canSubmit(dto: SignUpDto): Boolean
}

class PasswordHasher <<Service>> {
  matches(password: String, hash: String): Boolean
  cost(hash: String): Integer
}

SignUpService ..> SignUpDto
SignUpService ..> SignUpResponseDto
SignUpService ..> PasswordHasher
SignUpService ..> User
SignUpResponseDto "1" *-- "0..1" RegisteredUserDto : data
RegisteredUserDto ..> User : maps from

@enduml
~~~
