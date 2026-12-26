---
artifact_type: business-rule-specification
status: Frozen
uc_id: UC-12
uc_name: "View My Trips"
---

# UC-12: View My Trips

## Business Rules

The following rules are authoritative for Prompt E. OCL is preserved where applicable; technical or non-OCL constraints remain authoritative natural-language requirements.

### OCL Utility Definitions

- `trim(value : String) : String` — Returns `value` with leading and trailing whitespace removed.
- `upper(value : String) : String` — Converts ASCII letters in `value` to uppercase.
- `now() : DateTime` — Returns one authoritative server UTC timestamp captured for the request and stable throughout its OCL evaluation.
- `isValidUtcIsoTimestamp(timestamp : DateTime) : Boolean` — Returns whether the formatted timestamp preserves UTC (`Z`) ISO-8601 precision matching stored database timestamps.
- `distinctBookingPassengers(bookingId : UUID) : Integer` — Returns the distinct count of persisted `PassengerInfo` records belonging to `bookingId`, independent of multi-leg, seat-assignment, or baggage join multiplicity.
- `dtoExcludesSensitiveBookingDetails(trip : MyTripSummaryDto) : Boolean` — Returns whether `trip` omits confirmation codes, passenger PII, emergency contacts, payment tokens, card suffixes, and owner identifiers.

### Rule Definitions

~~~text
BR-TRIPS-001 - Authenticated session requirement
context MyTripsService::listMyTrips(
  currentUserId : UUID
) : MyTripsResponseDto
pre BR_TRIPS_001_AuthenticatedUser:
  not currentUserId.oclIsUndefined() and
  User.allInstances()->one(user | user.id = currentUserId)
Technical constraints:
`API-MY-TRIPS-LIST` requires a valid authenticated `tripma_session` cookie resolving to an existing `User`. Missing, malformed, or expired sessions return `HTTP 401` without querying booking data, and the client makes `UC-08` Sign In available rather than issuing an unauthenticated trip request.


BR-TRIPS-002 - Strict account ownership scope
context MyTripsService::listMyTrips(
  currentUserId : UUID
) : MyTripsResponseDto
post BR_TRIPS_002_AccountScope:
  result.success implies
    let trips : Sequence(MyTripSummaryDto) =
      result.data.upcomingTrips
        ->union(result.data.completedTrips)
        ->union(result.data.cancelledTrips)
    in
      trips->isUnique(trip | trip.bookingId) and
      trips->size() = Booking.allInstances()->select(booking |
        booking.userId = currentUserId and
        Set { BookingStatus::CONFIRMED, BookingStatus::CANCELLED }
          ->includes(booking.status))->size() and
      trips->forAll(trip |
        Booking.allInstances()->one(booking |
          booking.id = trip.bookingId and
          not booking.userId.oclIsUndefined() and
          booking.userId = currentUserId and
          Set { BookingStatus::CONFIRMED, BookingStatus::CANCELLED }
            ->includes(booking.status)))
BR-TRIPS-003 - One-way and round-trip flight-leg projection
context MyTripsService::listMyTrips(
  currentUserId : UUID
) : MyTripsResponseDto
post BR_TRIPS_003_Flights:
  result.success implies
    result.data.upcomingTrips
      ->union(result.data.completedTrips)
      ->union(result.data.cancelledTrips)->forAll(trip |
      let booking : Booking = Booking.allInstances()->any(item |
        item.id = trip.bookingId)
      in
        trip.departingFlight.flightId = booking.departingFlightId and
        trip.departingFlight.date < trip.departingFlight.arrivalAt and
        trim(trip.departingFlight.fromCity) <> '' and
        trim(trip.departingFlight.toCity) <> '' and
        trim(trip.departingFlight.airlineName) <> '' and
        trim(trip.departingFlight.duration) <> '' and
        trim(trip.departingFlight.fromToTime) <> '' and
        trip.departingFlight.stopsNumber >= 0 and
        trip.returningFlight.oclIsUndefined() =
          booking.returningFlightId.oclIsUndefined() and
        (not trip.returningFlight.oclIsUndefined() implies
          trip.returningFlight.flightId = booking.returningFlightId and
          trip.returningFlight.date < trip.returningFlight.arrivalAt and
          trim(trip.returningFlight.fromCity) <> '' and
          trim(trip.returningFlight.toCity) <> '' and
          trim(trip.returningFlight.airlineName) <> '' and
          trim(trip.returningFlight.duration) <> '' and
          trim(trip.returningFlight.fromToTime) <> '' and
          trip.returningFlight.stopsNumber >= 0))
Technical constraints:
Flight labels represent their referenced cities.
BR-TRIPS-004 - Consistent UTC ISO-8601 timestamp serialization
context MyTripsService::listMyTrips(
  currentUserId : UUID
) : MyTripsResponseDto
post BR_TRIPS_004_UtcTimestamps:
  result.success implies
    result.data.upcomingTrips
      ->union(result.data.completedTrips)
      ->union(result.data.cancelledTrips)->forAll(trip |
      isValidUtcIsoTimestamp(trip.departingFlight.date) and
      isValidUtcIsoTimestamp(trip.departingFlight.arrivalAt) and
      isValidUtcIsoTimestamp(trip.journeyEndAt) and
      isValidUtcIsoTimestamp(trip.bookedAt) and
      (trip.returningFlight.oclIsUndefined() or
        (isValidUtcIsoTimestamp(trip.returningFlight.date) and
         isValidUtcIsoTimestamp(trip.returningFlight.arrivalAt))))
BR-TRIPS-005 - Authoritative UTC journey-end derivation
context MyTripsService::listMyTrips(
  currentUserId : UUID
) : MyTripsResponseDto
post BR_TRIPS_005_JourneyEnd:
  result.success implies
    result.data.upcomingTrips
      ->union(result.data.completedTrips)
      ->union(result.data.cancelledTrips)->forAll(trip |
      trip.journeyEndAt =
        if trip.returningFlight.oclIsUndefined()
        then trip.departingFlight.arrivalAt
        else trip.returningFlight.arrivalAt
        endif)
BR-TRIPS-006 - Disjoint trip-bucket partition and cancelled-trip dominance
context MyTripsService::listMyTrips(
  currentUserId : UUID
) : MyTripsResponseDto
post BR_TRIPS_006_DisjointPartition:
  result.success implies
    result.data.upcomingTrips->excludesAll(result.data.completedTrips) and
    result.data.upcomingTrips->excludesAll(result.data.cancelledTrips) and
    result.data.completedTrips->excludesAll(result.data.cancelledTrips) and
    result.data.cancelledTrips->forAll(trip |
      trip.bookingStatus = BookingStatus::CANCELLED and
      trip.timingStatus = TripTimingStatus::CANCELLED)
BR-TRIPS-007 - Exact UTC boundary and overnight/in-flight trip classification
context MyTripsService::listMyTrips(
  currentUserId : UUID
) : MyTripsResponseDto
post BR_TRIPS_007_UtcTimingBoundary:
  result.success implies
    result.data.upcomingTrips->forAll(trip |
      trip.bookingStatus = BookingStatus::CONFIRMED and
      trip.timingStatus = TripTimingStatus::UPCOMING and
      trip.journeyEndAt >= now()) and
    result.data.completedTrips->forAll(trip |
      trip.bookingStatus = BookingStatus::CONFIRMED and
      trip.timingStatus = TripTimingStatus::COMPLETED and
      trip.journeyEndAt < now())
BR-TRIPS-008 - Deterministic per-bucket chronological sorting
context MyTripsService::listMyTrips(
  currentUserId : UUID
) : MyTripsResponseDto
post BR_TRIPS_008_DeterministicOrder:
  result.success implies
    (result.data.upcomingTrips->size() <= 1 or
      Sequence{1..result.data.upcomingTrips->size() - 1}->forAll(index |
        let a : MyTripSummaryDto = result.data.upcomingTrips->at(index),
            b : MyTripSummaryDto = result.data.upcomingTrips->at(index + 1)
        in
          a.departingFlight.date < b.departingFlight.date or
          (a.departingFlight.date = b.departingFlight.date and a.bookingId < b.bookingId))) and
    (result.data.completedTrips->size() <= 1 or
      Sequence{1..result.data.completedTrips->size() - 1}->forAll(index |
        let a : MyTripSummaryDto = result.data.completedTrips->at(index),
            b : MyTripSummaryDto = result.data.completedTrips->at(index + 1)
        in
          a.journeyEndAt > b.journeyEndAt or
          (a.journeyEndAt = b.journeyEndAt and a.bookingId < b.bookingId))) and
    (result.data.cancelledTrips->size() <= 1 or
      Sequence{1..result.data.cancelledTrips->size() - 1}->forAll(index |
        let a : MyTripSummaryDto = result.data.cancelledTrips->at(index),
            b : MyTripSummaryDto = result.data.cancelledTrips->at(index + 1)
        in
          a.bookedAt > b.bookedAt or
          (a.bookedAt = b.bookedAt and a.bookingId < b.bookingId)))
BR-TRIPS-009 - Distinct passenger count
context MyTripsService::listMyTrips(
  currentUserId : UUID
) : MyTripsResponseDto
post BR_TRIPS_009_DistinctPassengers:
  result.success implies
    result.data.upcomingTrips
      ->union(result.data.completedTrips)
      ->union(result.data.cancelledTrips)->forAll(trip |
      trip.passengerCount = distinctBookingPassengers(trip.bookingId) and
      trip.passengerCount >= 1)
BR-TRIPS-010 - Cancelled-trip inclusion
context MyTripsService::listMyTrips(
  currentUserId : UUID
) : MyTripsResponseDto
post BR_TRIPS_010_CancelledRetention:
  result.success implies
    Booking.allInstances()->select(booking |
      booking.userId = currentUserId and
      booking.status = BookingStatus::CANCELLED)->forAll(booking |
      result.data.cancelledTrips->one(trip |
        trip.bookingId = booking.id and
        trip.passengerCount = distinctBookingPassengers(booking.id)))
BR-TRIPS-011 - Financial summary and normalized monetary serialization
context MyTripsService::listMyTrips(
  currentUserId : UUID
) : MyTripsResponseDto
post BR_TRIPS_011_SummaryAndMoney:
  result.success implies
    result.data.upcomingTrips
      ->union(result.data.completedTrips)
      ->union(result.data.cancelledTrips)->forAll(trip |
      let booking : Booking = Booking.allInstances()->any(item |
        item.id = trip.bookingId)
      in
        trip.bookingStatus = booking.status and
        trip.total = booking.total and
        trip.total >= 0 and
        trip.currency = upper(trim(booking.currency)) and
        trim(trip.currency).size() = 3 and
        trip.bookedAt = booking.createdAt)
Technical constraints:
Serialize `total` as a JSON number rather than a database-driver string, preserving exact `DECIMAL(12,2)` precision.


BR-TRIPS-012 - Empty account trip collection
context MyTripsService::listMyTrips(
  currentUserId : UUID
) : MyTripsResponseDto
post BR_TRIPS_012_EmptyCollection:
  Booking.allInstances()->select(booking |
    booking.userId = currentUserId and
    Set { BookingStatus::CONFIRMED, BookingStatus::CANCELLED }
      ->includes(booking.status))->isEmpty()
  implies
    result.success and
    result.data.upcomingTrips->isEmpty() and
    result.data.completedTrips->isEmpty() and
    result.data.cancelledTrips->isEmpty()
Technical constraints:
Return `HTTP 200` rather than `HTTP 404` for this empty result.


BR-TRIPS-013 - Strict summary field whitelist and sensitive-data exclusion
context MyTripsService::listMyTrips(
  currentUserId : UUID
) : MyTripsResponseDto
post BR_TRIPS_013_SecretExclusion:
  result.success implies
    result.data.upcomingTrips
      ->union(result.data.completedTrips)
      ->union(result.data.cancelledTrips)->forAll(trip |
      dtoExcludesSensitiveBookingDetails(trip))
Technical constraints:
`MyTripSummaryDto` and `MyTripFlightDto` expose only their contracted summary fields.


BR-TRIPS-014 - Real-time booking-state freshness and private cache control
Technical constraints:
`API-MY-TRIPS-LIST` returns user-private, uncached responses (`Cache-Control: no-store`) reflecting current booking state.


BR-TRIPS-015 - Trip confirmation navigation boundary and shared navbar entry
Technical constraints:
Expose the `'My trips'` navigation entry consistently in the shared Tripma desktop header (`741:18830`, `939:1972`) routing authenticated users to `/my-trips` (or opening `UC-08` Sign In when unauthenticated). Selecting a `CONFIRMED` trip navigates to `/successbooking/:bookingId` (`UC-06`), whereas reviewing a `CANCELLED` trip keeps the user on `/my-trips` displaying its cancelled status without invoking `UC-06`.


BR-TRIPS-016 - Read-only retrieval, failure atomicity, and safe error envelope
context MyTripsService::listMyTrips(
  currentUserId : UUID
) : MyTripsResponseDto
post BR_TRIPS_016_ReadOnlyAndFailureAtomicity:
  Booking.allInstances() = Booking.allInstances@pre and
  (not result.success implies result.data.oclIsUndefined())
Technical constraints:
Do not mutate `User`, `Flight`, `PassengerInfo`, `SeatAssignment`, `PassengerBaggage`, or `PaymentInfo` records or any `Booking` attributes. On unexpected retrieval or projection failure (`HTTP 500`), return `{ message, retryable: false }` without exposing SQL statements, stack traces, or foreign booking IDs; the client renders a retryable error state.
~~~
