---
artifact_type: use-case-specification
status: Frozen
uc_id: UC-06
uc_name: "View Booking Confirmation"
---

# UC-06: View Booking Confirmation

## Functional Use-Case Specification

### Use Case ID

UC-06

### Use Case Name

View Booking Confirmation

### Description

As a visitor, I want to view the details of my Tripma booking confirmation after checkout.

### Actor(s)

Visitor; Authenticated User

### Priority

Medium

### Trigger

The visitor opens the Tripma booking-success experience.

### Pre-Condition(s)

PRE-1: A booking-confirmation reference is available to the current experience.
PRE-2: Tripma can attempt to resolve the referenced booking.

### Post-Condition(s)

POST-1: When the request succeeds, Tripma presents the booking-confirmation experience.
POST-2: When the experience cannot be completed, Tripma reports the applicable outcome without changing the booking.

### Basic Flow

Flow ID: BF-1

BF-1.1: The visitor opens the booking-success experience.
BF-1.2: Tripma requests the referenced confirmation through API-BOOKING-CONFIRMATION-GET.
BF-1.3: The confirmation service evaluates the request.
BF-1.4: The API returns the confirmation view.
BF-1.5: Tripma presents the confirmation message and trip summary.
BF-1.6: Tripma presents the associated price and payment summaries.
BF-1.7: The visitor reviews the confirmation experience.

### Alternative Flow

AF-1: Open the experience again

1a : The visitor reopens or refreshes the booking-success experience.
1b : Tripma resolves the available confirmation reference.
1c : The Basic Flow resumes at step 2.

### Exception Flow

EF-1: Confirmation reference requires attention

3a : If the confirmation request cannot be accepted, Tripma presents the corresponding access outcome.
3b : No confirmation details are presented.

EF-2: Confirmation is unavailable

4a : If the referenced confirmation cannot be resolved, Tripma presents an unavailable state.
4b : The visitor may leave the experience or retry with another available reference.

EF-3: Request cannot be completed

2a : If Tripma cannot complete a request because of a technical failure, it presents a recoverable error state.

### Related UI

- Booking confirmation page (`939:1972` `'Bon voyage, Sophia!'` confirmation banner, flight summary, price breakdown, payment method summary, flight route).

### Related API IDs

API-BOOKING-CONFIRMATION-GET.

### Notes

Scope clarification: This use case retrieves and presents a booking confirmation via `API-BOOKING-CONFIRMATION-GET` (`GET /api/bookings/{bookingId}/confirmation`). Opening `/successbooking` resolves `{ bookingId, confirmationCode }` stored client-locally (`tripma.lastBookingConfirmation`), or `/successbooking/:bookingId` supports owner sessions and guest `X-Confirmation-Code` lookup. Display `seatAssignments` (`Seat <seatNumber> (<seatClass lowercase>)`), `baggage` (`checkedBags`), `priceBreakdown`, and `payment` (`paymentMethod` label for non-card methods, or masked card details for `CREDIT_CARD`). Itinerary sharing belongs to `UC-09`, cancellation belongs to `UC-14`, and listing account trips belongs to `UC-12`. Marketing recommendation sections (`'Shop hotels'`, `'Shop all hotels'`, `'Find unique experiences'`, `'View all experiences'`, hotel/experience cards), navbar links outside `'My trips'`, and footer links on `939:1972` remain design-only.

## UML Model

~~~plantuml
@startuml
hide empty members

enum BookingStatus {
  CONFIRMED
  CANCELLED
}

enum PaymentMethod {
  CREDIT_CARD
  GOOGLE_PAY
  APPLE_PAY
  PAYPAL
  CRYPTO
}

enum PaymentStatus {
  PENDING
  AUTHORIZED
  DECLINED
  COMPLETED
  FAILED
}

class Booking <<Entity>> {
  id: UUID [1]
  userId: UUID [0..1]
  departingFlightId: UUID [1]
  returningFlightId: UUID [0..1]
  status: BookingStatus [1]
  confirmationCode: String [1]
  flightSubtotal: Decimal [1]
  taxesAndFees: Decimal [1]
  baggageFees: Decimal [1]
  upgradeFees: Decimal [1]
  total: Decimal [1]
  currency: String [1]
}

class Flight <<Entity>> {
  id: UUID [1]
}

class PassengerInfo <<Entity>> {
  id: UUID [1]
  bookingId: UUID [1]
  firstName: String [1]
  lastName: String [1]
}

class PassengerBaggage <<Entity>> {
  passengerInfoId: UUID [1]
  flightId: UUID [1]
  checkedBags: Integer [1]
}

class Seat <<Entity>> {
  id: UUID [1]
  seatNumber: String [1]
  seatClass: SeatClass [1]
}

class SeatAssignment <<Entity>> {
  passengerInfoId: UUID [1]
  flightId: UUID [1]
  seatId: UUID [1]
}

enum SeatClass {
  ECONOMY
  BUSINESS
}

class PaymentInfo <<Entity>> {
  bookingId: UUID [1]
  paymentMethod: PaymentMethod [1]
  nameOnCard: String [0..1]
  cardLastFour: String [0..1]
  expireDate: Date [0..1]
}

class ConfirmationAccessDto <<DTO>> {
  bookingId: UUID [1]
  confirmationCode: String [0..1]
  currentUserId: UUID [0..1]
}

class FlightConfirmationViewDto <<DTO>> {
  flightId: UUID [1]
  fromCity: String [1]
  toCity: String [1]
  airlineName: String [1]
  duration: String [1]
  stopsNumber: Integer [1]
  fromToTime: String [1]
  date: DateTime [1]
  arrivalAt: DateTime [1]
  subtotalPrice: Decimal [1]
  taxesAndFees: Decimal [1]
  currency: String [1]
}

class PassengerConfirmationViewDto <<DTO>> {
  passengerId: UUID [1]
  firstName: String [1]
  lastName: String [1]
}

class SeatConfirmationViewDto <<DTO>> {
  passengerId: UUID [1]
  flightId: UUID [1]
  seatNumber: String [1]
  seatClass: SeatClass [1]
}

class BaggageConfirmationViewDto <<DTO>> {
  passengerId: UUID [1]
  flightId: UUID [1]
  checkedBags: Integer [1]
}

class PaymentConfirmationViewDto <<DTO>> {
  paymentMethod: PaymentMethod [1]
  status: PaymentStatus [1]
  nameOnCard: String [0..1]
  cardLastFour: String [0..1]
  expireDate: Date [0..1]
}

class PriceBreakdownDto <<DTO>> {
  flightSubtotal: Decimal [1]
  taxesAndFees: Decimal [1]
  baggageFees: Decimal [1]
  upgradeFees: Decimal [1]
  total: Decimal [1]
  currency: String [1]
}

class BookingConfirmationViewDto <<DTO>> {
  bookingId: UUID [1]
  confirmationCode: String [1]
  status: BookingStatus [1]
  createdAt: DateTime [1]
  departingFlight: FlightConfirmationViewDto [1]
  returningFlight: FlightConfirmationViewDto [0..1]
  passengers: PassengerConfirmationViewDto [1..*]
  seatAssignments: SeatConfirmationViewDto [1..*]
  baggage: BaggageConfirmationViewDto [1..*]
  payment: PaymentConfirmationViewDto [1]
  priceBreakdown: PriceBreakdownDto [1]
}

class BookingConfirmationResponseDto <<DTO>> {
  success: Boolean [1]
  data: BookingConfirmationViewDto [0..1]
}

class BookingConfirmationService <<Service>> {
  getConfirmation(access: ConfirmationAccessDto): BookingConfirmationResponseDto
}

BookingConfirmationViewDto "1" *-- "1" FlightConfirmationViewDto : departing
BookingConfirmationViewDto "1" *-- "0..1" FlightConfirmationViewDto : returning
BookingConfirmationViewDto "1" *-- "1..*" PassengerConfirmationViewDto : passengers
BookingConfirmationViewDto "1" *-- "1..*" SeatConfirmationViewDto : seats
BookingConfirmationViewDto "1" *-- "1..*" BaggageConfirmationViewDto : baggage
BookingConfirmationViewDto "1" *-- "1" PaymentConfirmationViewDto : payment
BookingConfirmationViewDto "1" *-- "1" PriceBreakdownDto : price
BookingConfirmationResponseDto "1" *-- "0..1" BookingConfirmationViewDto : data
BookingConfirmationService ..> ConfirmationAccessDto
BookingConfirmationService ..> BookingConfirmationResponseDto
Booking --> "1" BookingStatus : status
Seat --> "1" SeatClass : seatClass
PaymentInfo --> "1" PaymentMethod : paymentMethod
SeatConfirmationViewDto --> "1" SeatClass : seatClass
PaymentConfirmationViewDto --> "1" PaymentMethod : paymentMethod
PaymentConfirmationViewDto --> "1" PaymentStatus : status
BookingConfirmationViewDto --> "1" BookingStatus : status

@enduml
~~~
