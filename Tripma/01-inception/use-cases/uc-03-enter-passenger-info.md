---
artifact_type: use-case-specification
status: Frozen
uc_id: UC-03
uc_name: "Enter Passenger Information"
---

# UC-03: Enter Passenger Information

## Functional Use-Case Specification

### Use Case ID

UC-03

### Use Case Name

Enter Passenger Information

### Description

As a visitor, I want to provide passenger and emergency-contact information for my selected Tripma itinerary so that I can continue to seat selection.

### Actor(s)

Visitor

### Priority

High

### Trigger

The visitor enters the Tripma passenger-information experience from a completed flight selection.

### Pre-Condition(s)

PRE-1: A completed Tripma flight-selection context is available.
PRE-2: The passenger-information experience can access that context.

### Post-Condition(s)

POST-1: When the submitted information is accepted, Tripma makes a passenger-information context available to the seat-selection experience.
POST-2: Tripma preserves the current flight-selection context throughout this use case.
POST-3: When the submitted information cannot be accepted, Tripma keeps the visitor in the passenger-information experience and reports the outcome.

### Basic Flow

Flow ID: BF-1

BF-1.1: Tripma opens the passenger-information experience for the current flight selection.
BF-1.2: Tripma presents the passenger, emergency-contact, and baggage controls for the current trip.
BF-1.3: The visitor provides passenger information.
BF-1.4: The visitor provides emergency-contact information.
BF-1.5: The visitor provides baggage information.
BF-1.6: Tripma evaluates the current form.
BF-1.7: Tripma makes the seat-selection action available when the form is ready to continue.
BF-1.8: The visitor chooses to continue to seat selection.
BF-1.9: Tripma submits the current information through API-PASSENGER-INFO-PREPARE.
BF-1.10: The passenger-information service evaluates and normalizes the request.
BF-1.11: The service returns the prepared passenger-information context.
BF-1.12: Tripma stores the returned context for the current booking workflow.
BF-1.13: Tripma opens the seat-selection experience.

### Alternative Flow

AF-1: Use passenger information for the emergency contact

4a : The visitor chooses the corresponding contact option.
4b : Tripma updates the form.
4c : The Basic Flow resumes at step 5.

AF-2: Provide a separate emergency contact

4d : The visitor chooses the separate-contact path.
4e : Tripma presents the corresponding controls.
4f : The visitor provides the requested information.
4g : The Basic Flow resumes at step 5.

AF-3: Use an alternate permitted form state

3a : The visitor uses an alternate input path offered by the form.
3b : Tripma retains the current form state.
3c : The Basic Flow resumes at step 4.

AF-4: Save and close the in-progress form

7a : The visitor chooses Save and Close.
7b : Tripma processes the current form.
7c : The use case ends without entering the seat-selection experience.

AF-5: Resume an in-progress form

1a : Tripma finds a previously saved passenger form.
1b : Tripma evaluates and restores it.
1c : The Basic Flow resumes at step 2.

AF-6: Correct submitted information

10a : The service identifies information that needs attention.
10b : Tripma associates the returned outcome with the affected form control.
10c : The visitor updates the information.
10d : The Basic Flow resumes at step 6.

### Exception Flow

EF-1: Passenger form is not ready to continue

6a : If the current form cannot be accepted, Tripma keeps the visitor in the passenger-information experience and identifies the affected input.
6b : The seat-selection action remains unavailable.

EF-2: Passenger-information request is rejected

10e : If the service rejects the request, it returns the API-PASSENGER-INFO-PREPARE client-error response.
10f : Tripma preserves the visitor's current form and presents a recoverable outcome.

EF-3: Passenger-information service is unavailable

9a : If Tripma cannot complete the request because of a technical failure, it preserves the visitor's current form and presents a retryable error state.
9b : Tripma does not open the seat-selection experience.

EF-4: In-progress form cannot be saved or restored

7d : If Tripma cannot process an in-progress form, it preserves the current usable state and presents a recoverable outcome.

### Related UI

- Passenger information step (`918:1204` Empty form, `929:0` Filled form & baggage / `'Same as Passenger 1'` state).

### Related API IDs

API-PASSENGER-INFO-PREPARE.

### Notes

Scope clarification: This use case prepares the transient passenger-information context (`API-PASSENGER-INFO-PREPARE`) used by seat selection and checkout. Saving and restoring an incomplete draft (`AF-5`, `AF-6` `'Save and close'`) persists `SavedPassengerFormDto` client-locally in browser storage with no separate draft endpoint. Preserve the captured Figma field labels visually (including `'Known traveller number*'`), while runtime field requiredness and nullability follow `API-PASSENGER-INFO-PREPARE`. Header/footer links remain outside `UC-03` or design-only.

## UML Model

~~~plantuml
@startuml
hide empty members

enum PassengerType {
  ADULT
  MINOR
}

class Booking <<Entity>> {
  id: UUID [1]
}

class PassengerInfo <<Entity>> {
  id: UUID [1]
}

class EmergencyContact <<Entity>> {
  id: UUID [1]
}

class PassengerBaggage <<Entity>> {
  id: UUID [1]
}

class SelectedFlightContextDto <<DTO>> {
  selectionContextKey: String [1]
  type: Boolean [1]
  departingFlight: FlightDto [1]
  returningFlight: FlightDto [0..1]
}

class SearchDto <<DTO>> {
  adults: Integer [1]
  minors: Integer [1]
  type: Boolean [1]
}

class FlightDto <<DTO>> {
  fromCity: String [1]
  date: DateTime [1]
}

class PassengerTripContextDto <<DTO>> {
  selectedFlights: SelectedFlightContextDto [1]
  searchParams: SearchDto [1]
  departingMaxCheckedBagsPerPassenger: Integer [1]
  returningMaxCheckedBagsPerPassenger: Integer [0..1]
}

class PassengerInputDto <<DTO>> {
  passengerRef: String [1]
  passengerType: PassengerType [1]
  firstName: String [1]
  lastName: String [1]
  dateOfBirth: Date [1]
  email: String [0..1]
  phone: String [0..1]
}

class PassengerBaggageInputDto <<DTO>> {
  passengerRef: String [1]
  departingCheckedBags: Integer [1]
  returningCheckedBags: Integer [0..1]
}

class EmergencyContactInputDto <<DTO>> {
  usePrimaryPassenger: Boolean [1]
  firstName: String [0..1]
  lastName: String [0..1]
  email: String [0..1]
  phone: String [0..1]
}

class PassengerFormDto <<DTO>> {
  selectionContextKey: String [1]
  primaryPassengerRef: String [1]
  passengers: PassengerInputDto [1..*]
  baggage: PassengerBaggageInputDto [1..*]
  emergencyContact: EmergencyContactInputDto [1]
}

class PreparedPassengerContextDto <<DTO>> {
  passengerContextKey: String [1]
  selectionContextKey: String [1]
  primaryPassengerRef: String [1]
  passengers: PassengerInputDto [1..*]
  baggage: PassengerBaggageInputDto [1..*]
  emergencyContact: EmergencyContactInputDto [1]
  preparedAt: DateTime [1]
}

class SavedPassengerFormDto <<DTO>> {
  selectionContextKey: String [1]
  form: PassengerFormDto [1]
  savedAt: DateTime [1]
}

class PassengerInformationService <<Service>> {
  canContinue(tripContext: PassengerTripContextDto, form: PassengerFormDto): Boolean
  prepare(tripContext: PassengerTripContextDto, form: PassengerFormDto): PreparedPassengerContextDto
  saveForm(tripContext: PassengerTripContextDto, form: PassengerFormDto): SavedPassengerFormDto
  restoreForm(tripContext: PassengerTripContextDto, saved: SavedPassengerFormDto): PassengerFormDto
  normalizePassengers(passengers: PassengerInputDto [1..*]): PassengerInputDto [1..*] {query}
  emergencyContactOf(form: PassengerFormDto): EmergencyContactInputDto {query}
}

class Flight <<Entity>> {
  id: UUID [1]
}

class Seat <<Entity>> {
  id: UUID [1]
}

SelectedFlightContextDto "1" *-- "1" FlightDto : departing
SelectedFlightContextDto "1" *-- "0..1" FlightDto : returning
PassengerTripContextDto "1" *-- "1" SelectedFlightContextDto : selected flights
PassengerTripContextDto "1" *-- "1" SearchDto : search parameters
PassengerFormDto "1" *-- "1..*" PassengerInputDto : passengers
PassengerFormDto "1" *-- "1..*" PassengerBaggageInputDto : baggage
PassengerFormDto "1" *-- "1" EmergencyContactInputDto : emergency contact
PreparedPassengerContextDto "1" *-- "1..*" PassengerInputDto : passengers
PreparedPassengerContextDto "1" *-- "1..*" PassengerBaggageInputDto : baggage
PreparedPassengerContextDto "1" *-- "1" EmergencyContactInputDto : emergency contact
PassengerInformationService ..> PassengerTripContextDto
PassengerInformationService ..> PassengerFormDto
PassengerInformationService ..> PreparedPassengerContextDto
PassengerInformationService ..> SavedPassengerFormDto
PassengerInfo ..> PassengerInputDto : later maps from
EmergencyContact ..> EmergencyContactInputDto : later maps from
PassengerBaggage ..> PassengerBaggageInputDto : later maps from
PassengerInputDto --> "1" PassengerType : passengerType
SavedPassengerFormDto --> "1" PassengerFormDto : form

note right of SelectedFlightContextDto
  type = false represents one-way.
  type = true represents round-trip.

  This DTO and FlightDto are shared with UC-02.
  SearchDto is shared with UC-01 and UC-02.
end note

note right of PassengerFormDto
  passengerRef is a booking-workflow reference,
  not a persisted passenger identifier.
end note

note bottom of PreparedPassengerContextDto
  This is a transient booking-workflow context.
  API-PASSENGER-INFO-PREPARE does not persist it.
end note

note bottom of Booking
  Persistence occurs later in UC-05.
end note

@enduml
~~~
