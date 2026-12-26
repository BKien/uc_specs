---
artifact_type: business-rule-specification
status: Frozen
uc_id: UC-09
uc_name: "Share Itinerary"
---

# UC-09: Share Itinerary

## Business Rules

The following rules are authoritative for Prompt E. OCL is preserved where applicable; technical or non-OCL constraints remain authoritative natural-language requirements.

### OCL Utility Definitions

- `trim(value : String) : String` — Returns `value` with leading and trailing whitespace removed.
- `lower(value : String) : String` — Converts ASCII letters in `value` to lowercase.
- `normalizeEmail(value : String) : String` — Trims leading and trailing whitespace and converts ASCII letters in `value` to lowercase (`lower(trim(value))`).
- `isEmail(value : String) : Boolean` — Evaluates whether `value` conforms to a valid email address format (including RFC length bounds: local-part `<= 64`, total `<= 320` characters), excluding internal whitespace and angle-bracket display-name syntax.
- `containsLineBreakOrControl(value : String) : Boolean` — Returns whether `value` contains CR (`\r`), LF (`\n`), NUL, or header-delimiter control characters.
- `ShareItineraryDto::readyToSubmit : Boolean` — Derived form-readiness property defined in BR-SHARE-006 from recipient presence, address validity, control-character safety, and canonical uniqueness.
- `itineraryEmailBodyExcludesCode(record : ShareItinerary, access : ShareItineraryAccessDto) : Boolean` — Returns whether the outbound email body, transport headers, and persisted share transport metadata exclude sensitive credentials and, when `access.confirmationCode` is present, that guest code.
- `outboundHeaderContains(record : ShareItinerary, fieldValue : String) : Boolean` — Returns whether outbound SMTP headers (`To`, `Cc`, `Bcc`, `Subject`, `Reply-To`) derived for `record` contain `fieldValue`.

### Rule Definitions

~~~text
BR-SHARE-001 - Pre-query structural validation
context ShareItineraryService::share(
  dto : ShareItineraryDto
) : ShareItineraryResponseDto
pre BR_SHARE_001_ValidStructure:
  not dto.oclIsUndefined() and
  not dto.access.oclIsUndefined() and
  not dto.access.bookingId.oclIsUndefined() and
  dto.recipientEmails->size() >= 1
Technical constraints:
Validate `bookingId` UUID syntax and reject non-array or non-string recipient values with `HTTP 400` (`issues[]`) before querying `Booking`, so malformed inputs do not disclose booking existence.


BR-SHARE-002 - Confirmed booking access and booking-bound confirmation code
context ShareItineraryService::share(
  dto : ShareItineraryDto
) : ShareItineraryResponseDto
pre BR_SHARE_002_Access:
  Booking.allInstances()->one(booking |
    booking.id = dto.access.bookingId and
    booking.status = BookingStatus::CONFIRMED and
    ((not booking.userId.oclIsUndefined() and
      booking.userId = dto.access.currentUserId) or
     (not dto.access.confirmationCode.oclIsUndefined() and
      lower(trim(booking.confirmationCode)) =
        lower(trim(dto.access.confirmationCode)))))
Technical constraints:
Map missing or non-`CONFIRMED` bookings to `HTTP 404` and failed access to `HTTP 403`. Resolve `currentUserId` from `tripma_session` and `confirmationCode` from `X-Confirmation-Code`; do not accept either value from the request body.


BR-SHARE-003 - Non-empty recipient request and UI row alignment
context ShareItineraryService::share(
  dto : ShareItineraryDto
) : ShareItineraryResponseDto
pre BR_SHARE_003_Count:
  dto.recipientEmails->size() >= 1
Technical constraints:
On the booking-confirmation sharing section (`939:1972`), `'Add another'` may create additional input rows without a use-case-specific maximum. The client omits trailing blank rows before submission; an empty request receives `HTTP 400`.


BR-SHARE-004 - Email format, RFC length bounds, and unsafe-character rejection
context ShareItineraryService::share(
  dto : ShareItineraryDto
) : ShareItineraryResponseDto
pre BR_SHARE_004_ValidEmailFormat:
  dto.recipientEmails->forAll(email |
    not email.oclIsUndefined() and
    trim(normalizeEmail(email)) <> '' and
    normalizeEmail(email).size() <= 320 and
    isEmail(normalizeEmail(email)) and
    not containsLineBreakOrControl(email))
Technical constraints:
Map validation failures to `HTTP 400` before persistence; never truncate input to fit `share_itineraries.recipient_email` or surface a database error as `HTTP 500`.


BR-SHARE-005 - Strict canonical duplicate recipient rejection
context ShareItineraryService::share(
  dto : ShareItineraryDto
) : ShareItineraryResponseDto
pre BR_SHARE_005_DistinctCanonicalRecipients:
  dto.recipientEmails->isUnique(email | normalizeEmail(email))
Technical constraints:
Report a duplicate as `HTTP 400`.


BR-SHARE-006 - Form submission readiness and cancel boundary
context ShareItineraryDto
def: readyToSubmit : Boolean =
    self.recipientEmails->size() >= 1 and
    self.recipientEmails->forAll(email |
      not email.oclIsUndefined() and
      normalizeEmail(email).size() <= 320 and
      isEmail(normalizeEmail(email)) and
      not containsLineBreakOrControl(email)) and
    self.recipientEmails->isUnique(email | normalizeEmail(email))
Technical constraints:
Client-side validation follows `readyToSubmit`, highlighting invalid or duplicate recipient fields inline and preventing API submission until corrected. Leaving the sharing experience before submitting creates no sharing records.


BR-SHARE-007 - Zero persistence and zero dispatch on pre-validation or access failure
context ShareItineraryService::share(
  dto : ShareItineraryDto
) : ShareItineraryResponseDto
post BR_SHARE_007_ZeroPersistenceOnPreFailure:
  not result.success and result.data.oclIsUndefined() implies
    ShareItinerary.allInstances() = ShareItinerary.allInstances()@pre
Technical constraints:
On validation or access failure, attempt no outbound deliveries.


BR-SHARE-008 - Order-preserving normalized recipient projection
context ShareItineraryService::share(
  dto : ShareItineraryDto
) : ShareItineraryResponseDto
post BR_SHARE_008_NormalizedOrder:
  not result.data.oclIsUndefined() implies
    result.data.bookingId = dto.access.bookingId and
    result.data.deliveries->size() = dto.recipientEmails->size() and
    Sequence{1..dto.recipientEmails->size()}->forAll(index |
      result.data.deliveries->at(index).recipientEmail =
        normalizeEmail(dto.recipientEmails->at(index))) and
    result.data.deliveries->forAll(delivery |
      ShareItinerary.allInstances()->one(record |
        record.id = delivery.shareId and
        record.bookingId = dto.access.bookingId and
        record.recipientEmail = delivery.recipientEmail and
        record.deliveryStatus = delivery.deliveryStatus))


BR-SHARE-009 - Transport-verified delivery status and timestamp mutual exclusion
context ShareItineraryService::share(
  dto : ShareItineraryDto
) : ShareItineraryResponseDto
post BR_SHARE_009_DeliveryStateMachine:
  (result.success implies
    result.data.deliveries->forAll(delivery |
      delivery.deliveryStatus = ItineraryDeliveryStatus::SENT and
      not delivery.sentAt.oclIsUndefined())) and
  (not result.data.oclIsUndefined() implies
    result.data.deliveries->forAll(delivery |
      (delivery.deliveryStatus = ItineraryDeliveryStatus::SENT) =
        (not delivery.sentAt.oclIsUndefined())))
Technical constraints:
Set `SENT` only after the configured email transport accepts the message. Persist a unique non-null `providerMessageId` and null `failedAt` for acceptance; on dispatch failure, persist non-null `failedAt` and null `providerMessageId`.


BR-SHARE-010 - Independent per-recipient dispatch and HTTP 502 partial-failure audit
context ShareItineraryService::share(
  dto : ShareItineraryDto
) : ShareItineraryResponseDto
post BR_SHARE_010_PartialFailurePartition:
  not result.data.oclIsUndefined() implies
    (result.success = result.data.deliveries->forAll(delivery |
      delivery.deliveryStatus = ItineraryDeliveryStatus::SENT)) and
    (not result.success implies
      result.data.deliveries->exists(delivery |
        delivery.deliveryStatus = ItineraryDeliveryStatus::FAILED and
        delivery.sentAt.oclIsUndefined()))
Technical constraints:
Dispatch each recipient independently with a bounded transport timeout; one failure must not stop other attempts or roll back accepted deliveries. If any attempt fails, return `HTTP 502` with `{ message, data: { bookingId, deliveries } }`.


BR-SHARE-011 - Partial-failure UI feedback and retry state preservation
Technical constraints:
When `API-BOOKING-ITINERARY-SHARE` returns `HTTP 502` with mixed `SENT` and `FAILED` deliveries, the sharing UI must identify each outcome and retain the unsuccessful addresses for correction or retry. A retry initiated from that partial-failure state submits the failed addresses still present and any addresses newly added by the visitor; previously successful recipients must not be dispatched again unless the visitor explicitly adds them as a new sharing request. A second partial failure must preserve the same distinction instead of clearing the form or presenting an unqualified success banner.


BR-SHARE-012 - Append-only share audit history
context ShareItineraryService::share(
  dto : ShareItineraryDto
) : ShareItineraryResponseDto
post BR_SHARE_012_AppendOnlyHistory:
  not result.data.oclIsUndefined() implies
    result.data.deliveries->isUnique(delivery | delivery.shareId) and
    ShareItinerary.allInstances()->isUnique(record | record.id) and
    ShareItinerary.allInstances()@pre->forAll(prior |
      ShareItinerary.allInstances()->one(current |
        current.id = prior.id and
        current.bookingId = prior.bookingId@pre and
        current.recipientEmail = prior.recipientEmail@pre and
        current.deliveryStatus = prior.deliveryStatus@pre))
Technical constraints:
Database audit timestamps and transport identifiers on earlier rows must also remain unchanged.


BR-SHARE-013 - Individualized recipient privacy isolation
context ShareItineraryService::share(
  dto : ShareItineraryDto
) : ShareItineraryResponseDto
post BR_SHARE_013_RecipientPrivacyIsolation:
  not result.data.oclIsUndefined() implies
    result.data.deliveries->forAll(delivery |
      let record : ShareItinerary = ShareItinerary.allInstances()->any(s |
        s.id = delivery.shareId)
      in
        not record.oclIsUndefined() and
        result.data.deliveries->forAll(other |
          other.shareId = delivery.shareId or
          not outboundHeaderContains(record, other.recipientEmail)))
Technical constraints:
Dispatch one message per recipient; message bodies must not expose sibling recipient addresses.


BR-SHARE-014 - Outbound email header-injection defense
context ShareItineraryService::share(
  dto : ShareItineraryDto
) : ShareItineraryResponseDto
post BR_SHARE_014_HeaderInjectionDefense:
  not result.data.oclIsUndefined() implies
    result.data.deliveries->forAll(delivery |
      let record : ShareItinerary = ShareItinerary.allInstances()->any(s |
        s.id = delivery.shareId)
      in
        not record.oclIsUndefined() and
        not containsLineBreakOrControl(delivery.recipientEmail) and
        not outboundHeaderContains(record, '\r') and
        not outboundHeaderContains(record, '\n'))
Technical constraints:
Before constructing outbound SMTP headers (`To`, `Cc`, `Bcc`, `Subject`, `Reply-To`), reject or sanitize control characters in dynamically interpolated itinerary fields such as passenger, airline, and city names.


BR-SHARE-015 - Server-rendered authoritative itinerary composition
Technical constraints:
Generate outbound itinerary content exclusively from persisted booking, flight, passenger, and seat-assignment records after access is established; reject or ignore any client-supplied itinerary summary or HTML content in the request.


BR-SHARE-016 - Sensitive credential and guest-header exclusion
context ShareItineraryService::share(
  dto : ShareItineraryDto
) : ShareItineraryResponseDto
post BR_SHARE_016_SecretExclusion:
  not result.data.oclIsUndefined() implies
    result.data.deliveries->forAll(delivery |
      let record : ShareItinerary = ShareItinerary.allInstances()->any(s |
        s.id = delivery.shareId)
      in
        not record.oclIsUndefined() and
        itineraryEmailBodyExcludesCode(record, dto.access))
Technical constraints:
API responses must never contain raw card numbers, security codes, payment tokens, passwords, password hashes, or session tokens. Neither guest confirmation codes nor recipient email addresses may be written to URLs, analytics, traces, or application logs; `ShareItinerary.recipientEmail` remains the required delivery audit field.


BR-SHARE-017 - Booking-graph immutability, concurrent cancellation guard, and safe error envelope
context ShareItineraryService::share(
  dto : ShareItineraryDto
) : ShareItineraryResponseDto
post BR_SHARE_017_BookingUnchanged:
  Booking.allInstances() = Booking.allInstances()@pre
Technical constraints:
Do not update `Booking` attributes or mutate `Flight`, `PassengerInfo`, `SeatAssignment`, `PassengerBaggage`, or `PaymentInfo` records. If concurrent cancellation sets `Booking.status` to `CANCELLED` before dispatch, abort with `HTTP 404`. Unexpected failures return `HTTP 500` (`{ message, retryable: false }`) without exposing SMTP credentials, SQL queries, stack traces, or confirmation codes; the client renders a retryable error state.
~~~
