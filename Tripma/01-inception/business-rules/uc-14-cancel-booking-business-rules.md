---
artifact_type: business-rule-specification
status: Frozen
uc_id: UC-14
uc_name: "Cancel Booking"
---

# UC-14: Cancel Booking

## Business Rules

The following rules are authoritative for Prompt E. OCL is preserved where applicable; provider, transaction, and non-OCL constraints remain authoritative natural-language requirements.

### OCL Utility Definitions

- `trim(value : String) : String` — Returns `value` with leading and trailing whitespace removed.
- `lower(value : String) : String` — Converts ASCII letters in `value` to lowercase.
- `upper(value : String) : String` — Converts ASCII letters in `value` to uppercase.
- `now() : DateTime` — Returns one authoritative server UTC timestamp captured for the request and stable throughout its OCL evaluation.
- `cancellationIdempotencyKey(cancellation : BookingCancellation) : String` — Returns the persisted idempotency key associated with `cancellation`.
- `roundCurrencyMinorUnit(amount : Decimal, currency : String) : Decimal` — Rounds `amount` half-up to the ISO-4217 minor-unit decimal scale when that scale is representable by the configured `DECIMAL(12,2)` storage; finer-scale currencies require a separate schema baseline.
- `bookingFlights(booking : Booking) : Set(Flight)` — Returns the `Flight` entities associated with `booking`, covering its departing flight and, when present, its returning flight.
- `bookingSeats(booking : Booking) : Set(Seat)` — Returns the seats held by `booking` at the start of the cancellation request, across all flight legs and passengers.
- `isExactCompletedCancellationReplay(bookingId : UUID, key : String) : Boolean` — Returns whether the requested booking already has a completed cancellation recorded under the same trimmed key before this request begins.
- `isSeatAvailable(seat : Seat) : Boolean` — Returns whether `seat` is currently marked available for selection.
- `hasActiveHoldForOtherBooking(seat : Seat, booking : Booking) : Boolean` — Returns whether `seat` belongs to an active seat assignment for another booking distinct from `booking`.
- `paymentPreservedIntact(payment : PaymentInfo) : Boolean` — Returns whether `payment` retains its pre-cancellation status, amount, currency, and provider transaction reference unchanged.
- `bookingReleasedSeatAssignments(booking : Booking) : Boolean` — Returns whether every seat assignment associated with `booking` at the start of this request has been deleted cleanly without leaving orphaned holds on its flights.
- `otherBookingsSeatsIntact(booking : Booking) : Boolean` — Returns whether every `Seat` and seat assignment belonging solely to bookings distinct from `booking` preserves its pre-cancellation availability and assignment state unchanged.

### Rule Definitions

~~~text
BR-CANCEL-001 - Strict request identity and full-booking scope validation
context BookingCancellationService::cancelBooking(
  dto : CancelBookingDto,
  currentUserId : UUID,
  idempotencyKey : String
) : CancelBookingResponseDto
pre BR_CANCEL_001_ValidIdentity:
  not dto.oclIsUndefined() and
  not dto.bookingId.oclIsUndefined() and
  not idempotencyKey.oclIsUndefined() and
  trim(idempotencyKey) <> '' and
  trim(idempotencyKey).size() <= 128
Technical constraints:
Invalid UUIDs, idempotency keys, or partial-cancellation requests return `HTTP 400` (`issues[]`) before booking lookup.


BR-CANCEL-002 - Booking lookup and booking-bound caller authorization
context BookingCancellationService::cancelBooking(
  dto : CancelBookingDto,
  currentUserId : UUID,
  idempotencyKey : String
) : CancelBookingResponseDto
pre BR_CANCEL_002_AuthorizedAccess:
  Booking.allInstances()->one(booking |
    booking.id = dto.bookingId and
    ((not currentUserId.oclIsUndefined() and
      booking.userId = currentUserId) or
     (not dto.confirmationCode.oclIsUndefined() and
      lower(trim(booking.confirmationCode)) =
        lower(trim(dto.confirmationCode)))))
Technical constraints:
Return `HTTP 404` for a missing booking and `HTTP 403` for failed access. Resolve `currentUserId` from `tripma_session` and `confirmationCode` from `X-Confirmation-Code`, never from request-body fields.


BR-CANCEL-003 - Authorization enforced strictly before idempotent replay
context BookingCancellationService::cancelBooking(
  dto : CancelBookingDto,
  currentUserId : UUID,
  idempotencyKey : String
) : CancelBookingResponseDto
post BR_CANCEL_003_AuthBeforeReplay:
  not Booking.allInstances()->one(booking |
    booking.id = dto.bookingId and
    ((not booking.userId.oclIsUndefined() and
      booking.userId = currentUserId) or
     (not dto.confirmationCode.oclIsUndefined() and
      lower(trim(booking.confirmationCode)) =
        lower(trim(dto.confirmationCode)))))
  implies
    not result.success and
    result.data.oclIsUndefined()
Technical constraints:
Check authorization before replay lookup; an unauthorized caller with a recorded key receives `HTTP 403`, never `HTTP 201`.


BR-CANCEL-004 - Idempotent cancellation replay
context BookingCancellation
inv BR_CANCEL_004_UniqueIdempotencyKey:
  BookingCancellation.allInstances()->isUnique(cancellation |
    cancellation.idempotencyKey)
Technical constraints:
Trim leading and trailing whitespace from `idempotencyKey` and compare case-sensitively. After authorization succeeds, repeating a completed cancellation with the same trimmed `idempotencyKey` and `bookingId` returns `HTTP 201` with the stored cancellation summary without creating a duplicate cancellation, issuing another refund, or re-mutating seats.


BR-CANCEL-005 - Cross-booking idempotency-key conflict rejection
context BookingCancellationService::cancelBooking(
  dto : CancelBookingDto,
  currentUserId : UUID,
  idempotencyKey : String
) : CancelBookingResponseDto
post BR_CANCEL_005_IdempotencyConflict:
  BookingCancellation.allInstances()->exists(existing |
    existing.bookingId <> dto.bookingId and
    cancellationIdempotencyKey(existing) = trim(idempotencyKey))
  implies
    not result.success and
    BookingCancellation.allInstances()->size() =
      BookingCancellation.allInstances()@pre->size()
Technical constraints:
Map this key conflict to `HTTP 409` without altering booking, cancellation, payment, or seat attributes.


BR-CANCEL-006 - Cancellable booking state, completed payment, and terms presence gate
context BookingCancellationService::cancelBooking(
  dto : CancelBookingDto,
  currentUserId : UUID,
  idempotencyKey : String
) : CancelBookingResponseDto
pre BR_CANCEL_006_EligibilityGate:
  isExactCompletedCancellationReplay(dto.bookingId, idempotencyKey) or
    (Booking.allInstances()->one(booking |
       booking.id = dto.bookingId and
       booking.status = BookingStatus::CONFIRMED) and
     PaymentInfo.allInstances()->one(payment |
       payment.bookingId = dto.bookingId and
       payment.status = PaymentStatus::COMPLETED) and
     BookingCancellationTerm.allInstances()->one(term |
       term.bookingId = dto.bookingId) and
     not BookingCancellation.allInstances()->exists(existing |
       existing.bookingId = dto.bookingId))
Technical constraints:
Resolve an authorized exact replay before checking new-cancellation eligibility. Map new-request ineligibility to `HTTP 409` without mutating state.


BR-CANCEL-007 - Recorded cancellation deadline enforcement
context BookingCancellationService::cancelBooking(
  dto : CancelBookingDto,
  currentUserId : UUID,
  idempotencyKey : String
) : CancelBookingResponseDto
pre BR_CANCEL_007_Deadline:
  isExactCompletedCancellationReplay(dto.bookingId, idempotencyKey) or
    (let term : BookingCancellationTerm = BookingCancellationTerm.allInstances()->any(item |
       item.bookingId = dto.bookingId)
     in now() <= term.cancellationDeadlineAt)
Technical constraints:
Map a new request past the deadline to `HTTP 409`; an authorized exact replay still returns its stored outcome.


BR-CANCEL-008 - Un-departed full-itinerary flight guard
context BookingCancellationService::cancelBooking(
  dto : CancelBookingDto,
  currentUserId : UUID,
  idempotencyKey : String
) : CancelBookingResponseDto
pre BR_CANCEL_008_NotDeparted:
  isExactCompletedCancellationReplay(dto.bookingId, idempotencyKey) or
    (let booking : Booking = Booking.allInstances()->any(b | b.id = dto.bookingId)
     in bookingFlights(booking)->forAll(flight | now() < flight.departureAt))
Technical constraints:
Map a new request after any associated flight departs to `HTTP 409` without mutating booking, payment, or seats; an authorized exact replay remains available.


BR-CANCEL-009 - Persisted cancellation-term integrity validation
context BookingCancellationService::cancelBooking(
  dto : CancelBookingDto,
  currentUserId : UUID,
  idempotencyKey : String
) : CancelBookingResponseDto
post BR_CANCEL_009_TermIntegrity:
  (result.success and not isExactCompletedCancellationReplay(dto.bookingId, idempotencyKey)@pre) implies
    let booking : Booking = Booking.allInstances()->any(b |
          b.id = dto.bookingId),
        payment : PaymentInfo = PaymentInfo.allInstances()->any(item |
          item.bookingId = dto.bookingId),
        term : BookingCancellationTerm =
          BookingCancellationTerm.allInstances()->any(item |
            item.bookingId = dto.bookingId)
    in
      not term.oclIsUndefined() and
      not term.policyCode.oclIsUndefined() and
      trim(term.policyCode) <> '' and
      not term.currency.oclIsUndefined() and
      trim(term.currency).size() = 3 and
      trim(term.currency) = upper(trim(term.currency)) and
      upper(trim(payment.currency)) = upper(trim(booking.currency)) and
      upper(trim(term.currency)) = upper(trim(payment.currency)) and
      term.refundRate >= 0 and
      term.refundRate <= 1 and
      term.cancellationFee >= 0 and
      bookingFlights(booking)->forAll(flight |
        term.cancellationDeadlineAt <= flight.departureAt)
Technical constraints:
Validate the persisted term before gateway access or mutation; abort atomically if its integrity check fails. Its currency must be a real ISO-4217 code without surrounding whitespace.


BR-CANCEL-010 - Policy-agnostic refund calculation and zero-flooring
context BookingCancellationService::cancelBooking(
  dto : CancelBookingDto,
  currentUserId : UUID,
  idempotencyKey : String
) : CancelBookingResponseDto
post BR_CANCEL_010_RefundFormula:
  (result.success and not isExactCompletedCancellationReplay(dto.bookingId, idempotencyKey)@pre) implies
    let payment : PaymentInfo = PaymentInfo.allInstances()->any(item |
          item.bookingId = dto.bookingId),
        term : BookingCancellationTerm =
          BookingCancellationTerm.allInstances()->any(item |
            item.bookingId = dto.bookingId),
        cancellation : BookingCancellation =
          BookingCancellation.allInstances()->any(item |
            item.bookingId = dto.bookingId)
    in
      cancellation.cancellationFee =
        roundCurrencyMinorUnit(term.cancellationFee, cancellation.currency) and
      cancellation.refundAmount =
        roundCurrencyMinorUnit(
          if payment.amount * term.refundRate > term.cancellationFee
          then payment.amount * term.refundRate - term.cancellationFee
          else 0
          endif,
          cancellation.currency)
BR-CANCEL-011 - Monetary minor-unit precision and over-refund conservation
context BookingCancellationService::cancelBooking(
  dto : CancelBookingDto,
  currentUserId : UUID,
  idempotencyKey : String
) : CancelBookingResponseDto
post BR_CANCEL_011_MonetaryConservation:
  result.success implies
    let payment : PaymentInfo = PaymentInfo.allInstances()->any(item |
          item.bookingId = dto.bookingId),
        cancellation : BookingCancellation =
          BookingCancellation.allInstances()->any(item |
            item.bookingId = dto.bookingId)
    in
      upper(trim(cancellation.currency)) = upper(trim(payment.currency)) and
      cancellation.cancellationFee >= 0 and
      cancellation.refundAmount >= 0 and
      cancellation.refundAmount <= payment.amount and
      cancellation.refundAmount =
        roundCurrencyMinorUnit(cancellation.refundAmount, cancellation.currency) and
      cancellation.cancellationFee =
        roundCurrencyMinorUnit(cancellation.cancellationFee, cancellation.currency)
Technical constraints:
Use exact decimal arithmetic without floating-point drift. Reject currencies or amounts whose required minor unit cannot be represented by the configured `DECIMAL(12,2)` storage.


BR-CANCEL-012 - Original-payment-path refund execution and zero-refund bypass
context BookingCancellationService::cancelBooking(
  dto : CancelBookingDto,
  currentUserId : UUID,
  idempotencyKey : String
) : CancelBookingResponseDto
post BR_CANCEL_012_RefundOutcome:
  result.success implies
    let cancellation : BookingCancellation =
      BookingCancellation.allInstances()->any(item |
        item.bookingId = dto.bookingId)
    in
      (cancellation.refundAmount > 0 implies
        cancellation.refundStatus = RefundStatus::COMPLETED and
        not cancellation.providerRefundId.oclIsUndefined() and
        trim(cancellation.providerRefundId) <> '') and
      (cancellation.refundAmount = 0 implies
        cancellation.refundStatus = RefundStatus::NOT_REQUIRED and
        cancellation.providerRefundId.oclIsUndefined())
Technical constraints:
For a positive refund, use the configured gateway and the original completed `PaymentInfo.providerTransactionId` with a deterministic provider idempotency reference; never request replacement payment credentials. Record gateway acceptance only after confirmation. For a zero refund, do not call the gateway.


BR-CANCEL-013 - Refund gateway rejection atomicity
Technical constraints:
If the refund gateway rejects or cannot confirm an applicable positive refund, return `HTTP 422` without transitioning `Booking.status` to `CANCELLED`, without releasing `SeatAssignment` or `Seat` rows, and without persisting an orphaned `BookingCancellation` record.


BR-CANCEL-014 - Concurrency-safe single cancellation and atomic state transition
context BookingCancellation
inv BR_CANCEL_014_OneCancellationPerBooking:
  BookingCancellation.allInstances()->isUnique(cancellation |
    cancellation.bookingId)

context BookingCancellationService::cancelBooking(
  dto : CancelBookingDto,
  currentUserId : UUID,
  idempotencyKey : String
) : CancelBookingResponseDto
post BR_CANCEL_014_AtomicTransition:
  result.success implies
    let booking : Booking = Booking.allInstances()->any(b | b.id = dto.bookingId)
    in
      booking.status = BookingStatus::CANCELLED and
      result.data.bookingStatus = BookingStatus::CANCELLED and
      BookingCancellation.allInstances()->one(c | c.bookingId = dto.bookingId)
Technical constraints:
Cancellation is atomic under concurrent requests; a booking is refunded at most once.


BR-CANCEL-015 - Complete-booking multi-leg seat release
context BookingCancellationService::cancelBooking(
  dto : CancelBookingDto,
  currentUserId : UUID,
  idempotencyKey : String
) : CancelBookingResponseDto
post BR_CANCEL_015_CompleteSeatRelease:
  let booking : Booking = Booking.allInstances()->any(b | b.id = dto.bookingId)
  in
    result.success implies
      bookingReleasedSeatAssignments(booking) and
      bookingSeats(booking)->forAll(seat |
        hasActiveHoldForOtherBooking(seat, booking) or isSeatAvailable(seat))
Technical constraints:
Seat release across all booking legs is atomic with cancellation.


BR-CANCEL-016 - Peer-booking seat-inventory isolation
context BookingCancellationService::cancelBooking(
  dto : CancelBookingDto,
  currentUserId : UUID,
  idempotencyKey : String
) : CancelBookingResponseDto
post BR_CANCEL_016_PeerSeatIsolation:
  let booking : Booking = Booking.allInstances()->any(b | b.id = dto.bookingId)
  in
    result.success implies otherBookingsSeatsIntact(booking)
BR-CANCEL-017 - Immutable financial audit retention and failure rollback invariance
context BookingCancellationService::cancelBooking(
  dto : CancelBookingDto,
  currentUserId : UUID,
  idempotencyKey : String
) : CancelBookingResponseDto
post BR_CANCEL_017_AuditAndRollback:
  (result.success implies
    Booking.allInstances()->exists(b | b.id = dto.bookingId and b.status = BookingStatus::CANCELLED) and
    PaymentInfo.allInstances()->exists(p |
      p.bookingId = dto.bookingId and
      p.status = PaymentStatus::COMPLETED and
      paymentPreservedIntact(p)) and
    BookingCancellationTerm.allInstances()->exists(t |
      t.bookingId = dto.bookingId)) and
  (not result.success implies
    Booking.allInstances() = Booking.allInstances@pre and
    PaymentInfo.allInstances() = PaymentInfo.allInstances@pre and
    BookingCancellationTerm.allInstances() = BookingCancellationTerm.allInstances@pre and
    BookingCancellation.allInstances() = BookingCancellation.allInstances@pre and
    Seat.allInstances() = Seat.allInstances@pre)
Technical constraints:
On failure (`400`, `403`, `404`, `409`, `422`, `500`), roll back changed attributes and seat assignments as well as entity membership. Unexpected failures return `HTTP 500` (`{ message, retryable: false }`) without exposing gateway credentials, SQL queries, stack traces, or confirmation codes.


BR-CANCEL-018 - Contracted response, read-only preview, and post-cancel UI state
Technical constraints:
`CancelBookingResultDto` exposes only contracted public fields; confirmation codes, payment credentials, and passenger details remain private.

`API-BOOKING-CANCELLATION-PREVIEW` applies the same booking-bound authorization and new-cancellation eligibility as the cancellation request. It shows the current terms, fee, and expected refund without issuing a refund or changing booking, payment, cancellation, or seat state. Missing, forbidden, or ineligible bookings disclose no financial details.

Use the shared booking confirmation experience; Figma provides no dedicated cancellation dialog. Show the preview before confirmation. Keeping the booking leaves it unchanged. Confirmation re-evaluates current eligibility and amounts; the preview reserves no refund. After success, show the cancelled state and make cancellation unavailable.
~~~
