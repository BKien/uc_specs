---
artifact_type: business-rule-specification
status: Frozen
uc_id: UC-13
uc_name: "Save Payment Method"
---

# UC-13: Save Payment Method

## Business Rules

The following rules are authoritative for Prompt E. OCL is preserved where applicable; security, transaction, and non-OCL constraints remain authoritative natural-language requirements.

### OCL Utility Definitions

- `trim(value : String) : String` — Returns `value` with leading and trailing whitespace removed.
- `isFutureCardExpiry(expireDate : Date) : Boolean` — Evaluates whether `expireDate` (`YYYY-MM-01`) has not passed the end of its calendar month in UTC.
- `storedCipherEnvelopeIsIsolated(saved : SavedPaymentMethod, source : PaymentInfo) : Boolean` — Returns whether `saved` stores an authenticated-encrypted reusable reference using a freshly generated nonce/IV distinct from raw `source.paymentTokenEncrypted` bytes and non-plaintext.
- `savedResponseExcludesSecrets(dto : SavedPaymentMethodDto) : Boolean` — Returns whether `dto` contains only contracted masked card display attributes without `nameOnCard`, plaintext tokens, PANs, CVVs, or ciphertext blobs.
- `priorDefaultForUser(userId : UUID) : Set(SavedPaymentMethod)` — Returns the pre-invocation set of `SavedPaymentMethod` entities belonging to `userId` marked `isDefault = true`.
- `isExactCompletedSaveReplay(userId : UUID, key : String, bookingId : UUID) : Boolean` — Returns whether the account already has a saved method recorded under the trimmed key and sourced from this booking.

### Rule Definitions

~~~text
BR-SAVEPAY-001 - Authenticated session requirement
context SavedPaymentMethodService::savePaymentMethod(
  dto : SavePaymentMethodDto,
  currentUserId : UUID,
  idempotencyKey : String
) : SavePaymentMethodResponseDto
pre BR_SAVEPAY_001_AuthenticatedUser:
  not currentUserId.oclIsUndefined() and
  User.allInstances()->one(user | user.id = currentUserId)
Technical constraints:
`API-PAYMENT-METHOD-SAVE` requires a valid authenticated `tripma_session` cookie resolving to an existing `User`. Missing, malformed, or expired sessions return `HTTP 401` before inspecting bookings or idempotency keys.


BR-SAVEPAY-002 - Strict request and idempotency header validation
context SavedPaymentMethodService::savePaymentMethod(
  dto : SavePaymentMethodDto,
  currentUserId : UUID,
  idempotencyKey : String
) : SavePaymentMethodResponseDto
pre BR_SAVEPAY_002_ValidRequest:
  not dto.oclIsUndefined() and
  not dto.bookingId.oclIsUndefined() and
  not dto.makeDefault.oclIsUndefined() and
  not idempotencyKey.oclIsUndefined() and
  trim(idempotencyKey) <> '' and
  trim(idempotencyKey).size() <= 128
Technical constraints:
Invalid UUIDs, field types, or idempotency keys return `HTTP 400` (`issues[]`) before booking lookup.


BR-SAVEPAY-003 - Account-owned booking exclusivity
context SavedPaymentMethodService::savePaymentMethod(
  dto : SavePaymentMethodDto,
  currentUserId : UUID,
  idempotencyKey : String
) : SavePaymentMethodResponseDto
pre BR_SAVEPAY_003_AccountOwnedBooking:
  Booking.allInstances()->one(booking |
    booking.id = dto.bookingId and
    not booking.userId.oclIsUndefined() and
    booking.userId = currentUserId)
Technical constraints:
Map any failed ownership lookup to the same `HTTP 404` response, without revealing whether a foreign booking exists.


BR-SAVEPAY-004 - Active confirmed booking eligibility guard
context SavedPaymentMethodService::savePaymentMethod(
  dto : SavePaymentMethodDto,
  currentUserId : UUID,
  idempotencyKey : String
) : SavePaymentMethodResponseDto
pre BR_SAVEPAY_004_BookingConfirmed:
  isExactCompletedSaveReplay(currentUserId, idempotencyKey, dto.bookingId) or
    Booking.allInstances()->one(booking |
      booking.id = dto.bookingId and
      booking.status = BookingStatus::CONFIRMED)
Technical constraints:
Map new-save ineligibility to `HTTP 409`; an authenticated exact completed replay returns the existing method even if the booking was cancelled later.


BR-SAVEPAY-005 - Completed credit-card payment source
context SavedPaymentMethodService::savePaymentMethod(
  dto : SavePaymentMethodDto,
  currentUserId : UUID,
  idempotencyKey : String
) : SavePaymentMethodResponseDto
pre BR_SAVEPAY_005_CompletedCardSource:
  PaymentInfo.allInstances()->one(payment |
    payment.bookingId = dto.bookingId and
    payment.paymentMethod = PaymentMethod::CREDIT_CARD and
    payment.status = PaymentStatus::COMPLETED)
Technical constraints:
Map an ineligible payment source to `HTTP 409`, even if card display fields or encrypted tokens are populated.


BR-SAVEPAY-006 - Reusable card metadata and inclusive UTC expiry-month boundary
context SavedPaymentMethodService::savePaymentMethod(
  dto : SavePaymentMethodDto,
  currentUserId : UUID,
  idempotencyKey : String
) : SavePaymentMethodResponseDto
pre BR_SAVEPAY_006_ReusableMetadata:
  isExactCompletedSaveReplay(currentUserId, idempotencyKey, dto.bookingId) or
    (let payment : PaymentInfo = PaymentInfo.allInstances()->any(item |
       item.bookingId = dto.bookingId and
       item.status = PaymentStatus::COMPLETED)
     in
       not payment.paymentTokenEncrypted.oclIsUndefined() and
       not payment.nameOnCard.oclIsUndefined() and
       trim(payment.nameOnCard) <> '' and
       not payment.cardLastFour.oclIsUndefined() and
       payment.cardLastFour.size() = 4 and
       not payment.expireDate.oclIsUndefined() and
       isFutureCardExpiry(payment.expireDate))
Technical constraints:
For a new save, `PaymentInfo.cardLastFour` must contain four ASCII digits. Map expired or incomplete source metadata to `HTTP 409`; an authenticated exact replay still returns the saved method after the source card expires.


BR-SAVEPAY-007 - Authoritative server-side payment metadata projection
context SavedPaymentMethodService::savePaymentMethod(
  dto : SavePaymentMethodDto,
  currentUserId : UUID,
  idempotencyKey : String
) : SavePaymentMethodResponseDto
post BR_SAVEPAY_007_AuthoritativeProjection:
  result.success implies
    let source : PaymentInfo = PaymentInfo.allInstances()->any(payment |
          payment.bookingId = dto.bookingId and
          payment.paymentMethod = PaymentMethod::CREDIT_CARD and
          payment.status = PaymentStatus::COMPLETED),
        saved : SavedPaymentMethod = SavedPaymentMethod.allInstances()->any(method |
          method.id = result.data.id)
    in
      saved.userId = currentUserId and
      saved.sourcePaymentInfoId = source.id and
      saved.paymentMethod = source.paymentMethod and
      saved.nameOnCard = source.nameOnCard and
      saved.cardLastFour = source.cardLastFour and
      saved.expireDate = source.expireDate
BR-SAVEPAY-008 - Strict 1-to-1 source-payment uniqueness
context SavedPaymentMethod
inv BR_SAVEPAY_008_SourceUnique:
  SavedPaymentMethod.allInstances()->isUnique(method |
    method.sourcePaymentInfoId)
Technical constraints:
Saving the same payment under a different idempotency key returns `HTTP 409`.


BR-SAVEPAY-009 - Idempotent replay including first-card auto-promotion
context SavedPaymentMethod
inv BR_SAVEPAY_009_IdempotencyKeyUnique:
  SavedPaymentMethod.allInstances()->isUnique(method |
    Tuple { userId = method.userId, key = method.idempotencyKey })
Technical constraints:
The key is trimmed and case-sensitive. After authorization and booking ownership checks, an exact replay returns the existing method's current masked summary (`HTTP 201`) without changing saved state, even if the source booking has since been cancelled. The replay does not change the default choice.


BR-SAVEPAY-010 - Idempotency payload-mismatch conflict rejection
context SavedPaymentMethodService::savePaymentMethod(
  dto : SavePaymentMethodDto,
  currentUserId : UUID,
  idempotencyKey : String
) : SavePaymentMethodResponseDto
post BR_SAVEPAY_010_IdempotencyConflict:
  SavedPaymentMethod.allInstances()->exists(method |
    method.userId = currentUserId and
    method.idempotencyKey = trim(idempotencyKey) and
    PaymentInfo.allInstances()->any(payment |
      payment.id = method.sourcePaymentInfoId).bookingId <> dto.bookingId)
  implies
    not result.success and
    SavedPaymentMethod.allInstances() = SavedPaymentMethod.allInstances@pre
Technical constraints:
Map the conflict to `HTTP 409` without mutating existing saved-method attributes.


BR-SAVEPAY-011 - First-card auto-default promotion and existing-default preservation
context SavedPaymentMethodService::savePaymentMethod(
  dto : SavePaymentMethodDto,
  currentUserId : UUID,
  idempotencyKey : String
) : SavePaymentMethodResponseDto
post BR_SAVEPAY_011_DefaultPromotionAndPreservation:
  (result.success and not isExactCompletedSaveReplay(currentUserId, idempotencyKey, dto.bookingId)@pre) implies
    let saved : SavedPaymentMethod = SavedPaymentMethod.allInstances()->any(method |
      method.id = result.data.id)
    in
      ((SavedPaymentMethod.allInstances()->select(m | m.userId = currentUserId)->size() = 1
        or dto.makeDefault)
       implies saved.isDefault) and
      ((not dto.makeDefault and
        not priorDefaultForUser(currentUserId)->isEmpty() and
        not SavedPaymentMethod.allInstances@pre->exists(m |
          m.userId = currentUserId and m.idempotencyKey = trim(idempotencyKey)))
       implies
         priorDefaultForUser(currentUserId)->forAll(prior |
           SavedPaymentMethod.allInstances()->any(m | m.id = prior.id).isDefault) and
         not saved.isDefault)
BR-SAVEPAY-012 - Concurrency-safe exclusive default switching
context User
inv BR_SAVEPAY_012_SingleDefault:
  SavedPaymentMethod.allInstances()->select(method |
    method.userId = self.id and method.isDefault)->size() <= 1

context SavedPaymentMethodService::savePaymentMethod(
  dto : SavePaymentMethodDto,
  currentUserId : UUID,
  idempotencyKey : String
) : SavePaymentMethodResponseDto
post BR_SAVEPAY_012_ExclusiveSwitch:
  result.success and dto.makeDefault and
    not isExactCompletedSaveReplay(currentUserId, idempotencyKey, dto.bookingId)@pre implies
    SavedPaymentMethod.allInstances()->select(method |
      method.userId = currentUserId and method.isDefault)
      ->one(method | method.id = result.data.id)
Technical constraints:
Switching the default is atomic under concurrent saves.


BR-SAVEPAY-013 - Contracted masked response and secret redaction
context SavedPaymentMethodService::savePaymentMethod(
  dto : SavePaymentMethodDto,
  currentUserId : UUID,
  idempotencyKey : String
) : SavePaymentMethodResponseDto
post BR_SAVEPAY_013_MaskedResponse:
  result.success implies
    result.data.cardLastFour.size() = 4 and
    result.data.displayName = 'Card ending in ' + result.data.cardLastFour and
    savedResponseExcludesSecrets(result.data)
Technical constraints:
`API-PAYMENT-METHOD-SAVE` returns only `{ id, paymentMethod, displayName, cardLastFour, expireDate, isDefault, createdAt }` (`createdAt` in UTC ISO-8601 `Z`). Keep card secrets and ciphertext out of logs, traces, and URLs.


BR-SAVEPAY-014 - Independent authenticated re-encryption at rest
context SavedPaymentMethodService::savePaymentMethod(
  dto : SavePaymentMethodDto,
  currentUserId : UUID,
  idempotencyKey : String
) : SavePaymentMethodResponseDto
post BR_SAVEPAY_014_CipherIsolation:
  result.success implies
    let source : PaymentInfo = PaymentInfo.allInstances()->any(p |
          p.bookingId = dto.bookingId),
        saved : SavedPaymentMethod = SavedPaymentMethod.allInstances()->any(m |
          m.id = result.data.id)
    in
      storedCipherEnvelopeIsIsolated(saved, source)
Technical constraints:
Use a unique nonce/IV for each saved-method encryption envelope; do not reuse one across records.


BR-SAVEPAY-015 - Checkout save-intent stability and post-booking failure isolation
Technical constraints:
For an authenticated credit-card checkout, honor the selected `'Save card and create account for later'` choice after booking creation. Retrying the save uses the same idempotency key. A save failure leaves the confirmed booking visible and does not block confirmation navigation.


BR-SAVEPAY-016 - Transactional rollback, source-booking immutability, and safe error envelope
context SavedPaymentMethodService::savePaymentMethod(
  dto : SavePaymentMethodDto,
  currentUserId : UUID,
  idempotencyKey : String
) : SavePaymentMethodResponseDto
post BR_SAVEPAY_016_RollbackAndImmutability:
  Booking.allInstances() = Booking.allInstances@pre and
  PaymentInfo.allInstances() = PaymentInfo.allInstances@pre and
  (not result.success implies
    result.data.oclIsUndefined() and
    SavedPaymentMethod.allInstances() = SavedPaymentMethod.allInstances@pre and
    priorDefaultForUser(currentUserId)->forAll(prior |
      SavedPaymentMethod.allInstances()->any(m | m.id = prior.id).isDefault))
Technical constraints:
On failure (`400`, `401`, `404`, `409`, `500`), roll back updates to existing saved-method attributes and to the source `Booking` and `PaymentInfo` attributes, not only changes in entity membership. Unexpected failures return `HTTP 500` (`{ message, retryable: false }`) without exposing encryption keys, SQL queries, or card credentials.
~~~
