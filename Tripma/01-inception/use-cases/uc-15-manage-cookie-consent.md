---
artifact_type: use-case-specification
status: Frozen
uc_id: UC-15
uc_name: "Manage Cookie Consent"
---

# UC-15: Manage Cookie Consent

## Functional Use-Case Specification

### Use Case ID

UC-15

### Use Case Name

Manage Cookie Consent

### Description

As a visitor, I want to choose which optional cookie categories Tripma may use so that my preference is remembered on the local application.

### Actor(s)

Visitor

### Priority

Low

### Trigger

Tripma cannot find a current cookie-consent decision, or the visitor opens cookie settings.

### Pre-Condition(s)

PRE-1: The Tripma application is available in a browser.

### Post-Condition(s)

POST-1: On success, Tripma presents the saved consent outcome.
POST-2: On failure, Tripma presents the corresponding error outcome.

### Basic Flow

Flow ID: BF-1

BF-1.1: The visitor opens Tripma.
BF-1.2: Tripma requests the current consent state through API-COOKIE-CONSENT-GET.
BF-1.3: Tripma finds no current decision and presents the cookie-consent experience.
BF-1.4: The visitor opens cookie settings.
BF-1.5: Tripma presents the available cookie categories and their current selections.
BF-1.6: The visitor selects the optional categories to permit.
BF-1.7: The visitor saves the selection.
BF-1.8: Tripma submits the selection through API-COOKIE-CONSENT-UPDATE.
BF-1.9: The consent service evaluates the request.
BF-1.10: The service processes the consent selection.
BF-1.11: API-COOKIE-CONSENT-UPDATE returns the effective consent state.
BF-1.12: Tripma closes the consent experience.

### Alternative Flow

AF-1: Accept all cookies

3a : The visitor chooses to accept all cookies.
3b : Tripma submits the selection through API-COOKIE-CONSENT-UPDATE.
3c : The Basic Flow resumes at step 9.

AF-2: Reject optional cookies

5a : The visitor disables every optional category and saves the selection.
5b : Tripma submits the selection through API-COOKIE-CONSENT-UPDATE.
5c : The Basic Flow resumes at step 9.

AF-3: Use a current saved decision

3a : API-COOKIE-CONSENT-GET returns a consent decision.
3b : Tripma continues with the returned consent state.
3c : The use case ends.

AF-4: Change a previous decision

3a : The visitor opens cookie settings again.
3b : Tripma presents the saved selections.
3c : The visitor changes and saves the selections.
3d : The Basic Flow resumes at step 8.

AF-5: Dismiss without deciding

3a : The visitor closes the consent experience without accepting, rejecting, or saving settings.
3b : Tripma closes the consent experience.

### Exception Flow

EF-1: Stored consent cannot be read

2a : If consent retrieval does not return a current decision, Tripma presents the consent experience.
2b : The Basic Flow resumes at step 3.

EF-2: Consent update is invalid

9a : If the submitted consent structure cannot be accepted, API-COOKIE-CONSENT-UPDATE returns an invalid-request outcome.
9b : Tripma keeps the settings available for correction.

EF-3: Consent cannot be stored

10a : If the browser or local API cannot store the decision, Tripma presents an error state.

### Related UI

- Cookie consent banner (`1163:53` `'By using our site, you agree to eat our cookies.'`, `'Accept cookies'`, `'Go to settings'`, close icon).

### Related API IDs

API-COOKIE-CONSENT-GET.
API-COOKIE-CONSENT-UPDATE.

### Notes

Scope clarification: UC-15 covers the cookie banner and settings entry shown on frame `1163:53`. Background homepage content belongs to other use cases.

## UML Model

~~~plantuml
@startuml
hide empty members

enum CookieConsentStatus {
  UNDECIDED
  ACCEPTED_ALL
  REJECTED_OPTIONAL
  CUSTOM
}

class CookieConsent <<ValueObject>> {
  necessary: Boolean [1]
  analytics: Boolean [1]
  personalization: Boolean [1]
  marketing: Boolean [1]
  status: CookieConsentStatus [1]
}

class UpdateCookieConsentDto <<DTO>> {
  analytics: Boolean [1]
  personalization: Boolean [1]
  marketing: Boolean [1]
}

class CookieConsentDto <<DTO>> {
  necessary: Boolean [1]
  analytics: Boolean [1]
  personalization: Boolean [1]
  marketing: Boolean [1]
  status: CookieConsentStatus [1]
  policyVersion: String [1]
  decidedAt: DateTime [0..1]
  expiresAt: DateTime [0..1]
}

class CookieConsentResponseDto <<DTO>> {
  success: Boolean [1]
  data: CookieConsentDto [1]
}

class BrowserCookieStore <<Gateway>> {
  readConsent(): CookieConsent [0..1]
}

class CookieConsentService <<Service>> {
  getConsent(): CookieConsentResponseDto
  updateConsent(dto: UpdateCookieConsentDto): CookieConsentResponseDto
}

class User <<Entity>> {
  id: UUID [1]
}

CookieConsentResponseDto "1" *-- "1" CookieConsentDto : data
CookieConsentService ..> UpdateCookieConsentDto
CookieConsentService ..> CookieConsentResponseDto
CookieConsentService ..> CookieConsent
CookieConsentService ..> BrowserCookieStore
CookieConsent --> "1" CookieConsentStatus : status
CookieConsentDto --> "1" CookieConsentStatus : status

@enduml
~~~
