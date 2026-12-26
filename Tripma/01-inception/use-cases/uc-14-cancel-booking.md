---
artifact_type: use-case-specification
status: Frozen
uc_id: UC-14
uc_name: "Cancel Booking"
---

# UC-14: Cancel Booking

## Functional Use-Case Specification

### Use Case ID

UC-14

### Use Case Name

Cancel Booking

### Description

As a booking holder, I want to cancel my booking and see the outcome.

### Actor(s)

Visitor; Authenticated User

### Priority

Medium

### Trigger

The booking holder chooses to cancel an accessible booking.

### Pre-Condition(s)

PRE-1: A booking reference is available to the current experience.
PRE-2: Tripma can request a cancellation preview.

### Post-Condition(s)

POST-1: On success, Tripma presents the cancellation outcome.
POST-2: On failure, Tripma presents the corresponding error outcome.

### Basic Flow

Flow ID: BF-1

BF-1.1: The booking holder opens an accessible booking from a Tripma booking experience.
BF-1.2: The user chooses to cancel the booking.
BF-1.3: Tripma presents a cancellation preview through API-BOOKING-CANCELLATION-PREVIEW.
BF-1.4: The user confirms the cancellation.
BF-1.5: Tripma submits the cancellation through API-BOOKING-CANCEL.
BF-1.6: The cancellation service evaluates the request.
BF-1.7: The service processes the cancellation request.
BF-1.8: The service records the cancellation outcome.
BF-1.9: The service completes the request.
BF-1.10: API-BOOKING-CANCEL returns the cancellation summary.
BF-1.11: Tripma presents the cancellation confirmation.

### Alternative Flow

AF-1: Keep the booking

4a : The user does not confirm the cancellation.
4b : Tripma closes the cancellation confirmation without submitting API-BOOKING-CANCEL.

AF-2: Retry the cancellation request

6a : The client resubmits a cancellation request after an interrupted response.
6b : Tripma presents the returned cancellation outcome.

### Exception Flow

EF-1: Booking access is unavailable

5a : If booking access is unavailable, API-BOOKING-CANCEL returns the corresponding access outcome.

EF-2: Booking is unavailable

6a : If the booking reference cannot be resolved, Tripma returns a not-found outcome.

EF-3: Cancellation is unavailable

6a : If the cancellation request cannot be accepted, Tripma presents the corresponding outcome.

EF-4: Cancellation processing cannot be completed

8a : If processing cannot be completed, Tripma presents the corresponding outcome.

EF-5: Cancellation operation fails

9a : If the cancellation operation fails, Tripma presents an error outcome.

### Related UI

- Shared booking confirmation layout & `'Cancellation policy'` tokens (`939:1972`, `926:2`; see dataset `design_limitations`).

### Related API IDs

API-BOOKING-CANCEL.
API-BOOKING-CANCELLATION-PREVIEW.
API-MY-TRIPS-LIST through UC-12.
API-BOOKING-CONFIRMATION-GET through UC-06.

### Notes

Scope clarification: UC-14 covers cancellation from the booking experience. Use the booking confirmation layout `939:1972` and shared warning style `926:2`; Figma provides no dedicated cancellation dialog. Trip listing and confirmation display belong to UC-12 and UC-06.

## UML Model

~~~plantuml
@startuml
hide empty members

enum BookingStatus {
  CONFIRMED
  CANCELLED
}

enum PaymentStatus {
  PENDING
  AUTHORIZED
  DECLINED
  COMPLETED
  FAILED
}

enum RefundStatus {
  COMPLETED
  NOT_REQUIRED
}

class User <<Entity>> {
  id: UUID [1]
}

class Booking <<Entity>> {
  id: UUID [1]
  userId: UUID [0..1]
  departingFlightId: UUID [1]
  status: BookingStatus [1]
  confirmationCode: String [1]
  currency: String [1]
}

class Flight <<Entity>> {
  id: UUID [1]
  departureAt: DateTime [1]
}

class Seat <<Entity>> {
  id: UUID [1]
}

class PaymentInfo <<Entity>> {
  bookingId: UUID [1]
  status: PaymentStatus [1]
  amount: Decimal [1]
  currency: String [1]
}

class BookingCancellationTerm <<Entity>> {
  bookingId: UUID [1]
  policyCode: String [1]
  cancellationDeadlineAt: DateTime [1]
  refundRate: Decimal [1]
  cancellationFee: Decimal [1]
  currency: String [1]
}

class BookingCancellation <<Entity>> {
  bookingId: UUID [1]
  refundStatus: RefundStatus [1]
  cancellationFee: Decimal [1]
  refundAmount: Decimal [1]
  currency: String [1]
}

class CancelBookingDto <<DTO>> {
  bookingId: UUID [1]
  confirmationCode: String [0..1]
}

class CancelBookingResultDto <<DTO>> {
  cancellationId: UUID [1]
  bookingId: UUID [1]
  bookingStatus: BookingStatus [1]
  cancellationFee: Decimal [1]
  refundAmount: Decimal [1]
  currency: String [1]
  refundStatus: RefundStatus [1]
  cancelledAt: DateTime [1]
}

class CancelBookingResponseDto <<DTO>> {
  success: Boolean [1]
  data: CancelBookingResultDto [0..1]
}

class CancellationPreviewDto <<DTO>> {
  bookingId: UUID [1]
  policyCode: String [1]
  cancellationDeadlineAt: DateTime [1]
  cancellationFee: Decimal [1]
  refundAmount: Decimal [1]
  currency: String [1]
}

class CancellationPreviewResponseDto <<DTO>> {
  success: Boolean [1]
  data: CancellationPreviewDto [0..1]
}

class BookingCancellationService <<Service>> {
  previewCancellation(
    bookingId: UUID,
    confirmationCode: String,
    currentUserId: UUID
  ): CancellationPreviewResponseDto
  cancelBooking(
    dto: CancelBookingDto,
    currentUserId: UUID,
    idempotencyKey: String
  ): CancelBookingResponseDto
}

CancelBookingResponseDto "1" *-- "0..1" CancelBookingResultDto : data
CancellationPreviewResponseDto "1" *-- "0..1" CancellationPreviewDto : data
BookingCancellationService ..> CancellationPreviewResponseDto
BookingCancellationService ..> CancelBookingDto
BookingCancellationService ..> CancelBookingResponseDto
BookingCancellationService ..> User
BookingCancellationService ..> Booking
BookingCancellationService ..> PaymentInfo
BookingCancellationService ..> BookingCancellationTerm
BookingCancellationService ..> BookingCancellation
BookingCancellationService ..> Seat
Booking --> "1" BookingStatus : status
PaymentInfo --> "1" PaymentStatus : status
BookingCancellation --> "1" RefundStatus : refundStatus

@enduml
~~~
