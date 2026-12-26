---
artifact_type: business-rule-specification
status: Frozen
uc_id: UC-06
uc_name: "View Booking Confirmation"
---

# UC-06: View Booking Confirmation

## Business Rules

The following rules are authoritative for Prompt E. OCL is preserved where applicable; technical or non-OCL constraints remain authoritative natural-language requirements.

### OCL Utility Definitions

None.

### Rule Definitions

~~~text
BR-CONFIRM-001 - Confirmation access
context BookingConfirmationService::getConfirmation(
  access : ConfirmationAccessDto
) : BookingConfirmationResponseDto
pre BR_CONFIRM_001_BookingAccess:
  Booking.allInstances()->one(booking |
    booking.id = access.bookingId and
    booking.status = BookingStatus::CONFIRMED and
    ((not booking.userId.oclIsUndefined() and
      booking.userId = access.currentUserId) or
     (not access.confirmationCode.oclIsUndefined() and
      lower(trim(booking.confirmationCode)) =
        lower(trim(access.confirmationCode)))))
Technical constraints:
If no `Booking` exists for `bookingId` or `booking.status <> CONFIRMED`, return HTTP 404. If a confirmed `Booking` exists but neither owner session (`tripma_session` matching `booking.userId`) nor matching `X-Confirmation-Code` header is accepted, return HTTP 403. Malformed `bookingId` UUID returns HTTP 400.


BR-CONFIRM-002 - Confirmation identity
context BookingConfirmationService::getConfirmation(
  access : ConfirmationAccessDto
) : BookingConfirmationResponseDto
post BR_CONFIRM_002_Identity:
  result.success implies
    result.data.bookingId = access.bookingId and
    result.data.status = BookingStatus::CONFIRMED and
    not result.data.confirmationCode.oclIsUndefined() and
    trim(result.data.confirmationCode) <> ''


BR-CONFIRM-003 - Flight-leg projection
context BookingConfirmationService::getConfirmation(
  access : ConfirmationAccessDto
) : BookingConfirmationResponseDto
post BR_CONFIRM_003_Flights:
  result.success implies
    result.data.departingFlight.flightId =
      Booking.allInstances()->any(booking |
        booking.id = access.bookingId).departingFlightId and
    result.data.returningFlight.oclIsUndefined() =
      Booking.allInstances()->any(booking |
        booking.id = access.bookingId).returningFlightId.oclIsUndefined() and
    (not result.data.returningFlight.oclIsUndefined() implies
      result.data.returningFlight.flightId =
        Booking.allInstances()->any(booking |
          booking.id = access.bookingId).returningFlightId)


BR-CONFIRM-004 - Passenger projection
context BookingConfirmationService::getConfirmation(
  access : ConfirmationAccessDto
) : BookingConfirmationResponseDto
post BR_CONFIRM_004_Passengers:
  result.success implies
    result.data.passengers->isUnique(passenger | passenger.passengerId) and
    result.data.passengers->size() =
      PassengerInfo.allInstances()->select(info |
        info.bookingId = access.bookingId)->size() and
    result.data.passengers->forAll(passenger |
      PassengerInfo.allInstances()->exists(info |
        info.id = passenger.passengerId and
        info.bookingId = access.bookingId and
        info.firstName = passenger.firstName and
        info.lastName = passenger.lastName))


BR-CONFIRM-005 - Seat-assignment projection
context BookingConfirmationService::getConfirmation(
  access : ConfirmationAccessDto
) : BookingConfirmationResponseDto
post BR_CONFIRM_005_Seats:
  result.success implies
    result.data.seatAssignments->isUnique(seat |
      Tuple { passengerId : UUID = seat.passengerId,
              flightId : UUID = seat.flightId }) and
    result.data.seatAssignments->size() =
      SeatAssignment.allInstances()->select(assignment |
        PassengerInfo.allInstances()->exists(info |
          info.id = assignment.passengerInfoId and
          info.bookingId = access.bookingId))->size() and
    result.data.seatAssignments->forAll(seat |
      SeatAssignment.allInstances()->exists(assignment |
        assignment.passengerInfoId = seat.passengerId and
        assignment.flightId = seat.flightId and
        Seat.allInstances()->exists(storedSeat |
          storedSeat.id = assignment.seatId and
          storedSeat.seatNumber = seat.seatNumber and
          storedSeat.seatClass = seat.seatClass)))


BR-CONFIRM-006 - Baggage projection
context BookingConfirmationService::getConfirmation(
  access : ConfirmationAccessDto
) : BookingConfirmationResponseDto
post BR_CONFIRM_006_Baggage:
  result.success implies
    result.data.baggage->size() =
      PassengerBaggage.allInstances()->select(baggage |
        PassengerInfo.allInstances()->exists(info |
          info.id = baggage.passengerInfoId and
          info.bookingId = access.bookingId))->size() and
    result.data.baggage->forAll(item |
      PassengerBaggage.allInstances()->exists(baggage |
        baggage.passengerInfoId = item.passengerId and
        baggage.flightId = item.flightId and
        baggage.checkedBags = item.checkedBags))


BR-CONFIRM-007 - Price breakdown
context BookingConfirmationService::getConfirmation(
  access : ConfirmationAccessDto
) : BookingConfirmationResponseDto
post BR_CONFIRM_007_Price:
  result.success implies
    let price : PriceBreakdownDto = result.data.priceBreakdown
    in
    let booking : Booking = Booking.allInstances()->any(item |
      item.id = access.bookingId)
    in
      price.total = price.flightSubtotal + price.taxesAndFees +
        price.baggageFees + price.upgradeFees and
      price.flightSubtotal = booking.flightSubtotal and
      price.taxesAndFees = booking.taxesAndFees and
      price.baggageFees = booking.baggageFees and
      price.upgradeFees = booking.upgradeFees and
      price.total = booking.total and
      price.currency = booking.currency and
      price.flightSubtotal >= 0 and price.taxesAndFees >= 0 and
      price.baggageFees >= 0 and price.upgradeFees >= 0


BR-CONFIRM-008 - Monetary currency
context BookingConfirmationService::getConfirmation(
  access : ConfirmationAccessDto
) : BookingConfirmationResponseDto
post BR_CONFIRM_008_Currency:
  result.success implies
    not result.data.priceBreakdown.currency.oclIsUndefined() and
    trim(result.data.priceBreakdown.currency) <> '' and
    result.data.departingFlight.currency = result.data.priceBreakdown.currency and
    (result.data.returningFlight.oclIsUndefined() or
      result.data.returningFlight.currency = result.data.priceBreakdown.currency)
Technical constraints:
Currency codes use uppercase 3-letter ISO 4217 codes matching the booking's currency (`USD`), and monetary values use `HALF_UP` rounding to 2 decimal places (`DECIMAL(12,2)`).


BR-CONFIRM-009 - Payment summary
context BookingConfirmationService::getConfirmation(
  access : ConfirmationAccessDto
) : BookingConfirmationResponseDto
post BR_CONFIRM_009_Payment:
  result.success implies
    result.data.payment.status = PaymentStatus::COMPLETED and
    PaymentInfo.allInstances()->one(payment |
      payment.bookingId = access.bookingId and
      payment.paymentMethod = result.data.payment.paymentMethod and
      payment.nameOnCard = result.data.payment.nameOnCard and
      payment.cardLastFour = result.data.payment.cardLastFour and
      payment.expireDate = result.data.payment.expireDate)
Technical constraints:
For non-`CREDIT_CARD` payments (`GOOGLE_PAY`, `APPLE_PAY`, `PAYPAL`, `CRYPTO`), `nameOnCard`, `cardLastFour`, and `expireDate` remain `null` (or omitted when null).


BR-CONFIRM-010 - Sensitive confirmation data
The confirmation view and response shall not contain a raw card number,
card security code, payment token, password, or password hash.


BR-CONFIRM-011 - Confirmation retrieval is read-only
Calling API-BOOKING-CONFIRMATION-GET shall not create, update, or delete Booking,
Flight, PassengerInfo, PassengerBaggage, Seat, SeatAssignment, or PaymentInfo records.
Technical constraints:
Client-side recovery stores only the minimum confirmation reference needed to request the view and must not store raw payment credentials.
~~~
