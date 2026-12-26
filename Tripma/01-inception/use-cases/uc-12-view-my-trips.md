---
artifact_type: use-case-specification
status: Frozen
uc_id: UC-12
uc_name: "View My Trips"
---

# UC-12: View My Trips

## Functional Use-Case Specification

### Use Case ID

UC-12

### Use Case Name

View My Trips

### Description

As an authenticated user, I want to view my Tripma trips so that I can find bookings associated with my account.

### Actor(s)

Authenticated User

### Priority

Medium

### Trigger

The authenticated user opens the Tripma Your Trips experience.

### Pre-Condition(s)

PRE-1: An authenticated Tripma session is available.
PRE-2: Tripma can attempt to retrieve bookings for the current account.

### Post-Condition(s)

POST-1: When retrieval succeeds, Tripma presents the current account's trip collection.
POST-2: When retrieval cannot be completed, Tripma reports the outcome.

### Basic Flow

Flow ID: BF-1

BF-1.1: The authenticated user opens the Your Trips experience.
BF-1.2: Tripma requests the current account's trips through API-MY-TRIPS-LIST.
BF-1.3: The trip service evaluates the request.
BF-1.4: API-MY-TRIPS-LIST returns the trip collection.
BF-1.5: Tripma presents the returned trip summaries.
BF-1.6: The authenticated user reviews the available trips.

### Alternative Flow

AF-1: Open a trip

6a : The authenticated user selects a trip.
6b : Tripma opens the available trip experience.

AF-2: Review a trip summary

6a : The authenticated user reviews a trip summary in the collection.
6b : Tripma presents the returned summary fields.

AF-3: No trips are available

4a : API-MY-TRIPS-LIST returns an empty trip collection.
4b : Tripma presents the empty Your Trips experience.

### Exception Flow

EF-1: Authentication is unavailable

2a : If an authenticated session is unavailable, Tripma presents the sign-in entry point through UC-08.

EF-2: Request cannot be completed

2a : If Tripma cannot complete the request because of a technical failure, it presents an error state.

### Related UI

- Shared homepage header/footer shell & `'My trips'` navbar entry (`741:18830`; see dataset `design_limitations`).

### Related API IDs

API-MY-TRIPS-LIST.
API-BOOKING-CONFIRMATION-GET through UC-06.

### Notes

Scope clarification: UC-12 covers the `'My trips'` navigation entry and trip list. Figma provides no dedicated Your Trips frame; the page uses the shared desktop shell from `741:18830`. Confirmation display, cancellation, and itinerary sharing belong to UC-06, UC-14, and UC-09.

## UML Model

~~~plantuml
@startuml
hide empty members

enum BookingStatus {
  CONFIRMED
  CANCELLED
}

enum TripTimingStatus {
  UPCOMING
  COMPLETED
  CANCELLED
}

class User <<Entity>> {
  id: UUID [1]
}

class Booking <<Entity>> {
  id: UUID [1]
  userId: UUID [0..1]
  departingFlightId: UUID [1]
  returningFlightId: UUID [0..1]
  status: BookingStatus [1]
  total: Decimal [1]
  currency: String [1]
  createdAt: DateTime [1]
}

class Flight <<Entity>> {
  id: UUID [1]
}

class PassengerInfo <<Entity>> {
  bookingId: UUID [1]
}

class MyTripFlightDto <<DTO>> {
  flightId: UUID [1]
  fromCity: String [1]
  toCity: String [1]
  airlineName: String [1]
  duration: String [1]
  stopsNumber: Integer [1]
  fromToTime: String [1]
  date: DateTime [1]
  arrivalAt: DateTime [1]
}

class MyTripSummaryDto <<DTO>> {
  bookingId: UUID [1]
  bookingStatus: BookingStatus [1]
  timingStatus: TripTimingStatus [1]
  departingFlight: MyTripFlightDto [1]
  returningFlight: MyTripFlightDto [0..1]
  journeyEndAt: DateTime [1]
  passengerCount: Integer [1]
  total: Decimal [1]
  currency: String [1]
  bookedAt: DateTime [1]
}

class MyTripsDataDto <<DTO>> {
  upcomingTrips: MyTripSummaryDto [0..*]
  completedTrips: MyTripSummaryDto [0..*]
  cancelledTrips: MyTripSummaryDto [0..*]
}

class MyTripsResponseDto <<DTO>> {
  success: Boolean [1]
  data: MyTripsDataDto [0..1]
}

class MyTripsService <<Service>> {
  listMyTrips(currentUserId: UUID): MyTripsResponseDto
}

class PassengerBaggage <<Entity>> {
  id: UUID [1]
}

class PaymentInfo <<Entity>> {
  id: UUID [1]
}

class SeatAssignment <<Entity>> {
  id: UUID [1]
}

MyTripSummaryDto "1" *-- "1" MyTripFlightDto : departing flight
MyTripSummaryDto "1" *-- "0..1" MyTripFlightDto : returning flight
MyTripsDataDto "1" *-- "0..*" MyTripSummaryDto : upcoming trips
MyTripsDataDto "1" *-- "0..*" MyTripSummaryDto : completed trips
MyTripsDataDto "1" *-- "0..*" MyTripSummaryDto : cancelled trips
MyTripsResponseDto "1" *-- "0..1" MyTripsDataDto : data
MyTripsService ..> MyTripsResponseDto
MyTripsService ..> User
MyTripsService ..> Booking
MyTripsService ..> Flight
MyTripsService ..> PassengerInfo
Booking --> "1" BookingStatus : status
MyTripSummaryDto --> "1" BookingStatus : bookingStatus
MyTripSummaryDto --> "1" TripTimingStatus : timingStatus

@enduml
~~~
