---
artifact_type: business-rule-specification
status: Frozen
uc_id: UC-05
uc_name: "Make Payment"
---

# UC-05: Make Payment

## Business Rules

The following rules are authoritative for Prompt E. OCL is preserved where applicable; technical or non-OCL constraints remain authoritative natural-language requirements.

### OCL Utility Definitions

None.

### Rule Definitions

~~~text
BR-PAY-001 - Current checkout context
context MakePaymentService::makePayment(
  dto : MakePaymentDto,
  currentUserId : UUID,
  idempotencyKey : String
) : MakePaymentResponseDto
pre BR_PAY_001_ContextAvailable:
  not dto.seatSelectionContextKey.oclIsUndefined() and
  trim(dto.seatSelectionContextKey) <> '' and
  not checkoutContextFor(dto.seatSelectionContextKey).oclIsUndefined()
pre BR_PAY_001_ContextLineage:
  hasConsistentCheckoutLineage(
    checkoutContextFor(dto.seatSelectionContextKey)
  )
Technical constraints:
`checkoutContextFor` resolves from the complete checkout payload submitted in `API-BOOKING-CREATE` (`selectionContextKey`, `passengerContextKey`, `seatSelectionContextKey`, `type`, `departingFlightId`, `returningFlightId`, `primaryPassengerRef`, `passengers`, `baggage`, `emergencyContact`, `seatAssignments`).
`hasConsistentCheckoutLineage` verifies that keys are non-empty, `type` matches presence of `returningFlightId`, `passengers` (`1..9`) has at least one `ADULT`, `primaryPassengerRef` identifies an `ADULT`, `baggage` has one entry per passenger with `0 <= checkedBags <= 2` per applicable leg, `emergencyContact` has valid non-empty contact fields, and `seatAssignments` covers every `(passengerRef, flightId)` leg with distinct seats.


BR-PAY-002 - Guest or authenticated checkout
context MakePaymentService::makePayment(
  dto : MakePaymentDto,
  currentUserId : UUID,
  idempotencyKey : String
) : MakePaymentResponseDto
pre BR_PAY_002_CurrentUser:
  currentUserId.oclIsUndefined() or
  User.allInstances()->exists(user | user.id = currentUserId)
Technical constraints:
If the `tripma_session` cookie is omitted, `currentUserId` is `null` (guest checkout). If `tripma_session` is supplied and invalid, expired, or references a non-existent user, reject with HTTP 401.


BR-PAY-003 - Supported payment method
context MakePaymentService::makePayment(
  dto : MakePaymentDto,
  currentUserId : UUID,
  idempotencyKey : String
) : MakePaymentResponseDto
pre BR_PAY_003_Method:
  PaymentMethod::allInstances()->includes(dto.payment.paymentMethod)


BR-PAY-004 - Credit-card information
context MakePaymentService::makePayment(
  dto : MakePaymentDto,
  currentUserId : UUID,
  idempotencyKey : String
) : MakePaymentResponseDto
pre BR_PAY_004_CardFields:
  dto.payment.paymentMethod = PaymentMethod::CREDIT_CARD implies
    not dto.payment.nameOnCard.oclIsUndefined() and
    trim(dto.payment.nameOnCard) <> '' and
    not dto.payment.cardNumber.oclIsUndefined() and
    not dto.payment.securityCode.oclIsUndefined() and
    not dto.payment.expireDate.oclIsUndefined()


BR-PAY-005 - Credit-card number
context MakePaymentService::makePayment(
  dto : MakePaymentDto,
  currentUserId : UUID,
  idempotencyKey : String
) : MakePaymentResponseDto
pre BR_PAY_005_CardNumber:
  dto.payment.paymentMethod = PaymentMethod::CREDIT_CARD implies
    isPaymentCardNumber(dto.payment.cardNumber)
Technical constraints:
`isPaymentCardNumber` strips ASCII whitespace and hyphens, requires 13–19 digits, and verifies a valid Luhn check digit.


BR-PAY-006 - Credit-card security code
context MakePaymentService::makePayment(
  dto : MakePaymentDto,
  currentUserId : UUID,
  idempotencyKey : String
) : MakePaymentResponseDto
pre BR_PAY_006_SecurityCode:
  dto.payment.paymentMethod = PaymentMethod::CREDIT_CARD implies
    isCardSecurityCode(dto.payment.securityCode)
Technical constraints:
`isCardSecurityCode` trims whitespace and requires 3 or 4 ASCII digits (`/^\d{3,4}$/`).


BR-PAY-007 - Credit-card expiration
context MakePaymentService::makePayment(
  dto : MakePaymentDto,
  currentUserId : UUID,
  idempotencyKey : String
) : MakePaymentResponseDto
pre BR_PAY_007_Expiration:
  dto.payment.paymentMethod = PaymentMethod::CREDIT_CARD implies
    isFutureCardExpiry(dto.payment.expireDate)
Technical constraints:
Wire format is ISO calendar date `YYYY-MM-DD` (UI `MM/YY` maps to `YYYY-MM-01`); `isFutureCardExpiry` accepts dates whose year-month is equal to or later than the current UTC year-month.


BR-PAY-008 - Provider payment information
context MakePaymentService::makePayment(
  dto : MakePaymentDto,
  currentUserId : UUID,
  idempotencyKey : String
) : MakePaymentResponseDto
pre BR_PAY_008_ProviderToken:
  dto.payment.paymentMethod <> PaymentMethod::CREDIT_CARD implies
    not dto.payment.providerToken.oclIsUndefined() and
    trim(dto.payment.providerToken) <> ''


BR-PAY-009 - Billing address
context MakePaymentService::makePayment(
  dto : MakePaymentDto,
  currentUserId : UUID,
  idempotencyKey : String
) : MakePaymentResponseDto
pre BR_PAY_009_Address:
  isBillingAddressValid(
    dto.billingAddress,
    checkoutContextFor(dto.seatSelectionContextKey)
  )
Technical constraints:
When `billingAddress.sameAsPrimaryPassenger = true`, billing address passes when the primary passenger exists in `passengers` (no street address fields are required since UC-03 does not collect street addresses; optional fields if sent must be valid strings). When `sameAsPrimaryPassenger = false`, non-empty `addressLine1`, `city`, `postalCode`, and `country` are required.


BR-PAY-010 - Checkout readiness
context MakePaymentService::canSubmit(
  dto : MakePaymentDto,
  currentUserId : UUID
) : Boolean
post BR_PAY_010_Result:
  result =
    not dto.seatSelectionContextKey.oclIsUndefined() and
    trim(dto.seatSelectionContextKey) <> '' and
    not checkoutContextFor(dto.seatSelectionContextKey).oclIsUndefined() and
    hasConsistentCheckoutLineage(
      checkoutContextFor(dto.seatSelectionContextKey)) and
    (currentUserId.oclIsUndefined() or
      User.allInstances()->exists(user | user.id = currentUserId)) and
    PaymentMethod::allInstances()->includes(dto.payment.paymentMethod) and
    (if dto.payment.paymentMethod = PaymentMethod::CREDIT_CARD then
       not dto.payment.nameOnCard.oclIsUndefined() and
       trim(dto.payment.nameOnCard) <> '' and
       isPaymentCardNumber(dto.payment.cardNumber) and
       isCardSecurityCode(dto.payment.securityCode) and
       isFutureCardExpiry(dto.payment.expireDate)
     else
       not dto.payment.providerToken.oclIsUndefined() and
       trim(dto.payment.providerToken) <> ''
     endif) and
    isBillingAddressValid(
      dto.billingAddress,
      checkoutContextFor(dto.seatSelectionContextKey))


BR-PAY-011 - Payment authorization
context MakePaymentService::makePayment(
  dto : MakePaymentDto,
  currentUserId : UUID,
  idempotencyKey : String
) : MakePaymentResponseDto
post BR_PAY_011_AuthorizedBeforeConfirmation:
  result.success implies
    result.data.paymentStatus = PaymentStatus::COMPLETED and
    PaymentInfo.allInstances()->one(payment |
      payment.bookingId = result.data.bookingId and
      payment.status = PaymentStatus::COMPLETED and
      payment.amount = result.data.total and
      payment.currency = result.data.currency and
      not payment.providerTransactionId.oclIsUndefined() and
      trim(payment.providerTransactionId) <> '')
Technical constraints:
In the local Docker runtime without an external payment gateway, the local payment processor authorizes valid payments (`status = COMPLETED`, unique `providerTransactionId = 'tx_' + uuid`, and generates a reusable card token `'tok_card_' + uuid` encrypted into `payment_infos.payment_token_encrypted` for `CREDIT_CARD` so `UC-13` can save it, or encrypts `providerToken` for non-card methods). To support deterministic runtime testing of `EF-3` and `EF-5`, card numbers ending in `0002` or provider tokens starting with `declined_` return HTTP 402 (`DECLINED`, transaction rolled back), and card numbers ending in `0009` or tokens starting with `error_` return HTTP 500 (`retryable: true`, transaction rolled back).


BR-PAY-012 - Current flight and seat inventory
context MakePaymentService::makePayment(
  dto : MakePaymentDto,
  currentUserId : UUID,
  idempotencyKey : String
) : MakePaymentResponseDto
pre BR_PAY_012_Inventory:
  isCheckoutInventoryAvailable(
    checkoutContextFor(dto.seatSelectionContextKey)
  )
Technical constraints:
Within the database transaction (`SELECT ... FOR UPDATE`), verify `departingFlight` (and `returningFlight` if `type = true`, with `returningFlight.departureAt >= departingFlight.arrivalAt` and `departingFlightId <> returningFlightId`) exists with active cities, passenger DOB/ages are valid against `departingFlight.departureAt` (`< departureDate`, `ADULT >= 18`, `MINOR < 18`), and every requested seat in `seatAssignments` exists for its `flightId` and has `available = true`. Reject unavailable flights or already-taken seats with HTTP 409 without partial writes.


BR-PAY-013 - Baggage fee total
context MakePaymentService::makePayment(
  dto : MakePaymentDto,
  currentUserId : UUID,
  idempotencyKey : String
) : MakePaymentResponseDto
post BR_PAY_013_BaggageFees:
  result.success implies
    result.data.baggageFees = baggageFeeTotal(
      checkoutContextFor(dto.seatSelectionContextKey)
    )
Technical constraints:
Booking currency is `USD` (matching `UC-01`); amounts from flights/seats in non-`USD` currencies convert via fixed rates (`USD: 1`, `EUR: 1.10`, `GBP: 1.27`, `JPY: 0.0067`) and `HALF_UP` 2-decimal rounding (`DECIMAL(12,2)`). Each `PassengerBaggage.fee` equals `roundHalfUp2(checkedBags * legFlight.baggageFeePerBag)` with `0 <= checkedBags <= 2`, and `baggageFees` is their sum across all passengers and trip legs.


BR-PAY-014 - Upgrade fee total
context MakePaymentService::makePayment(
  dto : MakePaymentDto,
  currentUserId : UUID,
  idempotencyKey : String
) : MakePaymentResponseDto
post BR_PAY_014_UpgradeFees:
  result.success implies
    result.data.upgradeFees =
      checkoutContextFor(dto.seatSelectionContextKey).totalUpgradeAmount
Technical constraints:
Each `SeatAssignment.upgradeAmount` equals the seat upgrade surcharge `max(0, roundHalfUp2(seat.price - baseEconomyPrice))` where `baseEconomyPrice` is the flight's minimum Economy seat price (or `0` when standard Economy seats have `price = 0` or no Economy seats exist), and `upgradeFees` is their sum across all assigned seats.


BR-PAY-015 - Booking total
context MakePaymentService::makePayment(
  dto : MakePaymentDto,
  currentUserId : UUID,
  idempotencyKey : String
) : MakePaymentResponseDto
post BR_PAY_015_Total:
  result.success implies
    result.data.total = result.data.flightSubtotal +
      result.data.taxesAndFees +
      result.data.baggageFees +
      result.data.upgradeFees
Technical constraints:
With `passengerCount = dto.passengers.length`:
- `flightSubtotal = roundHalfUp2((departingFlight.subtotalPrice + (returningFlight ? returningFlight.subtotalPrice : 0)) * passengerCount)`
- `taxesAndFees = roundHalfUp2((departingFlight.taxesAndFees + (returningFlight ? returningFlight.taxesAndFees : 0)) * passengerCount)`
- `total = roundHalfUp2(flightSubtotal + taxesAndFees + baggageFees + upgradeFees)`.


BR-PAY-016 - Atomic and idempotent booking creation
context MakePaymentService::makePayment(
  dto : MakePaymentDto,
  currentUserId : UUID,
  idempotencyKey : String
) : MakePaymentResponseDto
pre BR_PAY_016_IdempotencyKey:
  not idempotencyKey.oclIsUndefined() and trim(idempotencyKey) <> ''
post BR_PAY_016_BookingGraph:
  result.success implies
    isCompleteBookingGraph(
      result.data.bookingId,
      checkoutContextFor(dto.seatSelectionContextKey)
    )
Technical constraints:
Booking, BookingCancellationTerm, passenger, emergency-contact, baggage, seat-assignment and payment writes, together with updating chosen `seats.available = false`, must commit in one database transaction.
Repeating a request with the same `idempotencyKey` as an existing `Booking` returns HTTP 201 with the original confirmation outcome and must not create another charge or booking.


BR-PAY-017 - Booking confirmation
context MakePaymentService::makePayment(
  dto : MakePaymentDto,
  currentUserId : UUID,
  idempotencyKey : String
) : MakePaymentResponseDto
post BR_PAY_017_Confirmation:
  result.success implies
    result.data.status = BookingStatus::CONFIRMED and
    result.data.confirmationCode.size() = 12 and
    Booking.allInstances()->one(booking |
      booking.id = result.data.bookingId and
      lower(trim(booking.confirmationCode)) =
        lower(trim(result.data.confirmationCode))) and
    not result.data.createdAt.oclIsUndefined()
Technical constraints:
`confirmationCode` is a 12-character uppercase alphanumeric string without a `#` prefix (the UI may display a `#` prefix); `paymentAccountDisplay` is `'Card ending in ' + cardLastFour` for `CREDIT_CARD` or the `paymentMethod` label for non-card methods.


BR-PAY-018 - Sensitive payment-data handling
Raw card numbers and security codes shall not be stored in Booking or
PaymentInfo records and shall not be returned by
API-BOOKING-CREATE.
Technical constraints:
Raw card data and security codes must not be written to application logs, analytics, URLs or query strings.
Provider/reusable instrument tokens are encrypted at rest with AES-256-GCM (`[12-byte IV || 16-byte AuthTag || ciphertext]` using key `SHA-256(process.env.PAYMENT_ENCRYPTION_KEY || process.env.JWT_SECRET)`) and excluded from default ORM selection and API responses.
A security code is used only for the immediate authorization attempt and is discarded afterward.


BR-PAY-019 - Cancellation-term snapshot
Every successfully created booking shall own one BookingCancellationTerm that
captures the applicable policy code, cancellation deadline, refund rate,
cancellation fee, and currency when the booking is purchased. Later policy
changes shall not modify that recorded term.
Technical constraints:
All bookings snapshot the `'FLEXIBLE_30_DAY'` policy at creation:
- `policyCode`: `'FLEXIBLE_30_DAY'`
- `cancellationDeadlineAt`: `departingFlight.departureAt - 30 days` (UTC `DATETIME(3)`)
- `refundRate`: `1.0000`
- `cancellationFee`: `0.00`
- `currency`: `booking.currency` (`'USD'`).
~~~
