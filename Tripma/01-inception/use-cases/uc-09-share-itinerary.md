---
artifact_type: use-case-specification
status: Frozen
uc_id: UC-09
uc_name: "Share Itinerary"
---

# UC-09: Share Itinerary

## Functional Use-Case Specification

### Use Case ID

UC-09

### Use Case Name

Share Itinerary

### Description

As a visitor, I want to share an existing Tripma booking itinerary with selected recipients by email.

### Actor(s)

Visitor; Authenticated User

### Priority

Medium

### Trigger

The visitor initiates itinerary sharing from an available booking-confirmation experience.

### Pre-Condition(s)

PRE-1: A booking-confirmation reference is available to the current experience.
PRE-2: Tripma can attempt to resolve the referenced booking.

### Post-Condition(s)

POST-1: When sharing succeeds, Tripma presents the sharing outcome.
POST-2: When sharing cannot be completed, Tripma reports the outcome.

### Basic Flow

Flow ID: BF-1

BF-1.1: The visitor initiates itinerary sharing for the current booking confirmation.
BF-1.2: Tripma presents the itinerary-sharing experience.
BF-1.3: The visitor supplies the recipient information.
BF-1.4: Tripma evaluates the supplied information.
BF-1.5: The visitor submits the sharing request.
BF-1.6: Tripma sends the request through API-BOOKING-ITINERARY-SHARE.
BF-1.7: The itinerary-sharing service evaluates the request.
BF-1.8: The service prepares and delivers the referenced itinerary.
BF-1.9: The service records the sharing outcome.
BF-1.10: API-BOOKING-ITINERARY-SHARE returns the outcome.
BF-1.11: Tripma presents the successful sharing result.

### Alternative Flow

AF-1: Share with additional recipients

3a : The visitor adds another recipient to the current request.
3b : Tripma retains the previously supplied recipients.
3c : The Basic Flow resumes at step 4.

AF-2: Cancel sharing

3a : The visitor leaves the sharing experience before submitting.
3b : Tripma returns to the booking-confirmation experience.

### Exception Flow

EF-1: Recipient information requires attention

4a : If the recipient information cannot be accepted, Tripma identifies the affected input and does not submit the request.

EF-2: Booking access is unavailable

7a : If the referenced booking cannot be accessed, API-BOOKING-ITINERARY-SHARE returns the corresponding outcome.

EF-3: Itinerary delivery fails

8a : If delivery cannot be completed, Tripma presents the returned outcome.

EF-4: Request cannot be completed

6a : If Tripma cannot complete the request because of a technical failure, it presents an error state.

### Related UI

- Share itinerary section on booking confirmation (`939:1972` `'Share your travel itinerary'` inputs and `'Add another'` / `'Email itinerary'` actions).

### Related API IDs

API-BOOKING-ITINERARY-SHARE.

### Notes

Scope clarification: UC-09 covers the itinerary-sharing controls on booking confirmation frame `939:1972`. Booking confirmation display belongs to UC-06.

## UML Model

~~~plantuml
@startuml
hide empty members

enum BookingStatus {
  CONFIRMED
  CANCELLED
}

enum ItineraryDeliveryStatus {
  SENT
  FAILED
}

class Booking <<Entity>> {
  id: UUID [1]
  userId: UUID [0..1]
  status: BookingStatus [1]
  confirmationCode: String [1]
}

class ShareItinerary <<Entity>> {
  id: UUID [1]
  bookingId: UUID [1]
  recipientEmail: String [1]
  deliveryStatus: ItineraryDeliveryStatus [1]
}

class ShareItineraryAccessDto <<DTO>> {
  bookingId: UUID [1]
  confirmationCode: String [0..1]
  currentUserId: UUID [0..1]
}

class ShareItineraryDto <<DTO>> {
  access: ShareItineraryAccessDto [1]
  recipientEmails: String [*]
}

class ItineraryDeliveryDto <<DTO>> {
  shareId: UUID [1]
  recipientEmail: String [1]
  deliveryStatus: ItineraryDeliveryStatus [1]
  sentAt: DateTime [0..1]
}

class ShareItineraryDataDto <<DTO>> {
  bookingId: UUID [1]
  deliveries: ItineraryDeliveryDto [*]
}

class ShareItineraryResponseDto <<DTO>> {
  success: Boolean [1]
  data: ShareItineraryDataDto [0..1]
}

class ShareItineraryService <<Service>> {
  share(dto: ShareItineraryDto): ShareItineraryResponseDto
}

ShareItineraryDto "1" *-- "1" ShareItineraryAccessDto : access
ShareItineraryDataDto "1" *-- "*" ItineraryDeliveryDto : deliveries
ShareItineraryResponseDto "1" *-- "0..1" ShareItineraryDataDto : data
ShareItineraryService ..> ShareItineraryDto
ShareItineraryService ..> ShareItineraryResponseDto
ShareItineraryService ..> Booking
ShareItineraryService ..> ShareItinerary
Booking --> "1" BookingStatus : status
ShareItinerary --> "1" ItineraryDeliveryStatus : deliveryStatus
ItineraryDeliveryDto --> "1" ItineraryDeliveryStatus : deliveryStatus

@enduml
~~~
