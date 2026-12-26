---
artifact_type: business-rule-specification
status: Frozen
uc_id: UC-15
uc_name: "Manage Cookie Consent"
---

# UC-15: Manage Cookie Consent

## Business Rules

The following rules are authoritative for Prompt E. OCL is preserved where applicable; browser-storage and non-OCL constraints remain authoritative natural-language requirements.

### OCL Utility Definitions

- `trim(value : String) : String` — Returns `value` with leading and trailing whitespace removed.
- `now() : DateTime` — Returns one authoritative server UTC timestamp captured for the request and stable throughout its OCL evaluation.
- `consentRetention() : Duration` — Returns the one positive, whole-second, server-owned cookie retention duration configured for the running application instance; the value stays fixed for that instance.
- `currentConsentPolicyVersion() : String` — Returns the non-blank, server-owned consent-policy version configured for the running application instance.
- `readConsent() : CookieConsent` — Reads the current persisted first-party consent value object from `BrowserCookieStore`, or undefined when absent or invalid.
- `storedConsentRecordExists() : Boolean` — Returns whether a first-party Tripma consent cookie payload is present on the current browser request.
- `storedConsentDecidedAt() : DateTime` — Returns the parsed decision timestamp from the stored consent cookie, or undefined when missing or invalid.
- `storedConsentExpiresAt() : DateTime` — Returns the parsed expiration timestamp from the stored consent cookie, or undefined when missing or invalid.
- `storedConsentPolicyVersion() : String` — Returns the parsed consent-policy version string from the stored consent cookie, or undefined when missing or invalid.
- `persistedCookieCount() : Integer` — Returns the count of persisted first-party Tripma consent cookies stored in the browser cookie jar for the application origin.
- `persistedCookieEquals(dto : CookieConsentDto) : Boolean` — Returns whether the persisted first-party consent cookie reflects the exact snapshot values and expiration window of `dto`.
- `emitsConsentSetCookieHeader() : Boolean` — Returns whether the current operation emits any `Set-Cookie` header mutating the origin consent cookie.

### Rule Definitions

~~~text
BR-COOKIE-001 - Necessary category
context CookieConsent
inv BR_COOKIE_001_Necessary:
  self.necessary = true


BR-COOKIE-002 - Undecided state
context CookieConsentService::getConsent() : CookieConsentResponseDto
post BR_COOKIE_002_Undecided:
  readConsent().oclIsUndefined()
  implies
    result.success and
    result.data.necessary and
    not result.data.analytics and
    not result.data.personalization and
    not result.data.marketing and
    result.data.status = CookieConsentStatus::UNDECIDED and
    result.data.decidedAt.oclIsUndefined() and
    result.data.expiresAt.oclIsUndefined()


BR-COOKIE-003 - Temporal bounds and fail-closed consent recovery
context CookieConsentService::getConsent() : CookieConsentResponseDto
post BR_COOKIE_003_TemporalBounds:
  let hasStored : Boolean = storedConsentRecordExists(),
      decided : DateTime = storedConsentDecidedAt(),
      expires : DateTime = storedConsentExpiresAt()
  in
    ((not hasStored or
      decided.oclIsUndefined() or
      expires.oclIsUndefined() or
      decided > now() or
      expires <= decided or
      expires <= now())
     implies
       result.success and
       result.data.necessary and
       not result.data.analytics and
       not result.data.personalization and
       not result.data.marketing and
       result.data.status = CookieConsentStatus::UNDECIDED and
       result.data.decidedAt.oclIsUndefined() and
       result.data.expiresAt.oclIsUndefined()) and
    ((result.data.status = CookieConsentStatus::ACCEPTED_ALL)
     implies
       result.data.analytics and
       result.data.personalization and
       result.data.marketing)
BR-COOKIE-004 - Rejected-optional status
context CookieConsent
inv BR_COOKIE_004_RejectedOptional:
  self.status = CookieConsentStatus::REJECTED_OPTIONAL
  implies
    not self.analytics and
    not self.personalization and
    not self.marketing


BR-COOKIE-005 - Custom status
context CookieConsent
inv BR_COOKIE_005_Custom:
  self.status = CookieConsentStatus::CUSTOM
  implies
    Sequence { self.analytics, self.personalization, self.marketing }
      ->select(value | value)->size() > 0 and
    Sequence { self.analytics, self.personalization, self.marketing }
      ->select(value | value)->size() < 3


BR-COOKIE-006 - Status derivation
context CookieConsentService::updateConsent(
  dto : UpdateCookieConsentDto
) : CookieConsentResponseDto
post BR_COOKIE_006_Status:
  result.success implies
    result.data.status =
      if dto.analytics and dto.personalization and dto.marketing
      then CookieConsentStatus::ACCEPTED_ALL
      else
        if not dto.analytics and
           not dto.personalization and
           not dto.marketing
        then CookieConsentStatus::REJECTED_OPTIONAL
        else CookieConsentStatus::CUSTOM
        endif
      endif


BR-COOKIE-007 - Atomic update and failure-safe prior-consent preservation
context CookieConsentService::updateConsent(
  dto : UpdateCookieConsentDto
) : CookieConsentResponseDto
post BR_COOKIE_007_AtomicUpdate:
  (result.success implies
    result.data.necessary and
    result.data.analytics = dto.analytics and
    result.data.personalization = dto.personalization and
    result.data.marketing = dto.marketing) and
  ((not result.success) implies
    readConsent() = readConsent()@pre and
    storedConsentDecidedAt() = storedConsentDecidedAt()@pre and
    storedConsentExpiresAt() = storedConsentExpiresAt()@pre)
Technical constraints:
Failed updates emit no consent `Set-Cookie` header.


BR-COOKIE-008 - Decision timestamps
context CookieConsentService::updateConsent(
  dto : UpdateCookieConsentDto
) : CookieConsentResponseDto
post BR_COOKIE_008_Timestamps:
  result.success implies
    result.data.decidedAt = now() and
    result.data.expiresAt = result.data.decidedAt + consentRetention()


BR-COOKIE-009 - Authoritative policy version and stale-policy reset
context CookieConsentService::updateConsent(
  dto : UpdateCookieConsentDto
) : CookieConsentResponseDto
post BR_COOKIE_009_UpdatePolicyVersion:
  result.success implies
    not result.data.policyVersion.oclIsUndefined() and
    result.data.policyVersion = currentConsentPolicyVersion()

context CookieConsentService::getConsent() : CookieConsentResponseDto
post BR_COOKIE_009_ReadPolicyVersionReset:
  result.success implies
    result.data.policyVersion = currentConsentPolicyVersion() and
    ((storedConsentRecordExists() and
      (storedConsentPolicyVersion().oclIsUndefined() or
       storedConsentPolicyVersion() <> currentConsentPolicyVersion()))
     implies
       result.data.status = CookieConsentStatus::UNDECIDED and
       not result.data.analytics and
       not result.data.personalization and
       not result.data.marketing and
       result.data.decidedAt.oclIsUndefined() and
       result.data.expiresAt.oclIsUndefined())
BR-COOKIE-010 - Consent renewal
When the effective read result is `UNDECIDED`, ask the visitor for a new
decision before enabling optional categories.
BR-COOKIE-011 - Non-merging consent replacement and single-cookie scope
context CookieConsentService::updateConsent(
  dto : UpdateCookieConsentDto
) : CookieConsentResponseDto
post BR_COOKIE_011_CompleteReplacement:
  result.success implies
    persistedCookieCount() = 1 and
    persistedCookieEquals(result.data) and
    not result.data.decidedAt.oclIsUndefined() and
    not result.data.expiresAt.oclIsUndefined() and
    result.data.expiresAt > result.data.decidedAt
BR-COOKIE-012 - Idempotent submission and immediate category revocation
context CookieConsentService::updateConsent(
  dto : UpdateCookieConsentDto
) : CookieConsentResponseDto
post BR_COOKIE_012_IdempotentAndImmediateRevocation:
  result.success implies
    persistedCookieCount() = 1 and
    ((not dto.analytics) implies not result.data.analytics) and
    ((not dto.personalization) implies not result.data.personalization) and
    ((not dto.marketing) implies not result.data.marketing) and
    ((not readConsent()@pre.oclIsUndefined() and
      readConsent()@pre.status <> CookieConsentStatus::UNDECIDED and
      readConsent()@pre.analytics = dto.analytics and
      readConsent()@pre.personalization = dto.personalization and
      readConsent()@pre.marketing = dto.marketing)
     implies
       result.data.analytics = readConsent()@pre.analytics and
       result.data.personalization = readConsent()@pre.personalization and
       result.data.marketing = readConsent()@pre.marketing)


BR-COOKIE-013 - Dismissal is not consent
Closing the consent experience without an explicit accept, reject, or settings
save action shall not store a consent decision. Optional categories shall remain
disabled for that undecided browser.


BR-COOKIE-014 - Optional-category gating
Tripma shall enable analytics, personalization, or marketing cookie behavior
only when the corresponding effective consent value is true. Necessary behavior
does not depend on optional consent.


BR-COOKIE-015 - Origin-scoped anonymous persistence and account isolation
context CookieConsentService::updateConsent(
  dto : UpdateCookieConsentDto
) : CookieConsentResponseDto
post BR_COOKIE_015_AccountAndOriginIsolation:
  User.allInstances() = User.allInstances@pre and
  (result.success implies persistedCookieCount() = 1)
Technical constraints:
Consent is scoped to the application origin and browser, independently of session or account state.


BR-COOKIE-016 - Side-effect-free consent retrieval
context CookieConsentService::getConsent() : CookieConsentResponseDto
post BR_COOKIE_016_ReadOnlyRetrieval:
  readConsent() = readConsent()@pre and
  storedConsentDecidedAt() = storedConsentDecidedAt()@pre and
  storedConsentExpiresAt() = storedConsentExpiresAt()@pre and
  storedConsentPolicyVersion() = storedConsentPolicyVersion()@pre and
  persistedCookieCount() = persistedCookieCount()@pre and
  User.allInstances() = User.allInstances@pre and
  not emitsConsentSetCookieHeader()


BR-COOKIE-017 - Local first-party persistence
Consent is persisted for the browser without a database record or external consent service.
Technical constraints:
Use the first-party `tripma_consent` cookie with `Path=/`, `SameSite=Lax`, and `Max-Age` matching `consentRetention()` and the decision's expiry. Set `Secure` only for HTTPS origins.


BR-COOKIE-018 - Strict boolean request validation and server-authoritative fields
context CookieConsentService::updateConsent(
  dto : UpdateCookieConsentDto
) : CookieConsentResponseDto
post BR_COOKIE_018_ServerAuthoritativeFields:
  result.success implies
    result.data.necessary = true and
    not result.data.policyVersion.oclIsUndefined() and
    trim(result.data.policyVersion) <> '' and
    result.data.decidedAt <= result.data.expiresAt
Technical constraints:
The three optional-category fields must be JSON booleans; malformed or incomplete requests return HTTP 400.


BR-COOKIE-019 - Defensive cookie parsing without server error
context CookieConsentService::getConsent() : CookieConsentResponseDto
post BR_COOKIE_019_FallbackOnUnreadable:
  BrowserCookieStore::readConsent().oclIsUndefined() implies
    result.success and
    result.data.status = CookieConsentStatus::UNDECIDED and
    not result.data.analytics and
    not result.data.personalization and
    not result.data.marketing


BR-COOKIE-020 - Read-time status and flag consistency invariant
context CookieConsentService::getConsent() : CookieConsentResponseDto
post BR_COOKIE_020_ReadConsistency:
  result.success implies
    (result.data.status = CookieConsentStatus::UNDECIDED implies
      not result.data.analytics and
      not result.data.personalization and
      not result.data.marketing and
      result.data.decidedAt.oclIsUndefined() and
      result.data.expiresAt.oclIsUndefined()) and
    (result.data.status <> CookieConsentStatus::UNDECIDED implies
      not result.data.decidedAt.oclIsUndefined() and
      not result.data.expiresAt.oclIsUndefined() and
      result.data.decidedAt <= result.data.expiresAt)
Technical constraints:
A stored consent with contradictory status and optional flags is invalid.
~~~
