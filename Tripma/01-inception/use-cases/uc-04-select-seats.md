---
artifact_type: use-case-specification
status: Frozen
uc_id: UC-04
uc_name: "Select Seats"
---

# UC-04: Select Seats

## Functional Use-Case Specification

### Use Case ID

UC-04

### Use Case Name

Select Seats

### Description

As a visitor, I want to choose seats for my Tripma itinerary so that I can continue preparing my booking.

### Actor(s)

Visitor

### Priority

High

### Trigger

The visitor enters the Tripma seat-selection experience from the passenger-information step.

### Pre-Condition(s)

PRE-1: A prepared passenger-information context is available.
PRE-2: The related flight-selection context can be accessed.

### Post-Condition(s)

POST-1: When the selection is accepted, Tripma makes a completed seat-selection context available to the payment experience.
POST-2: Tripma preserves the preceding booking-workflow contexts.
POST-3: When the selection cannot be accepted, Tripma keeps the visitor in the seat-selection experience and reports the outcome.

### Basic Flow

Flow ID: BF-1

BF-1.1: Tripma opens the seat-selection experience for the current booking workflow.
BF-1.2: Tripma requests seat information through API-SEATS-LIST.
BF-1.3: The seat service evaluates the request.
BF-1.4: The seat service returns the corresponding seat information.
BF-1.5: Tripma presents the seat-selection controls.
BF-1.6: The visitor chooses a seat.
BF-1.7: Tripma updates the current selection.
BF-1.8: Tripma presents any remaining seat-selection activity.
BF-1.9: The visitor completes the remaining activity, when applicable.
BF-1.10: Tripma evaluates the current seat-selection state.
BF-1.11: The visitor chooses to continue.
BF-1.12: Tripma completes the required continuation processing.
BF-1.13: Tripma creates the completed seat-selection context.
BF-1.14: Tripma opens the payment experience.

### Alternative Flow

AF-1: Change a seat choice

6a : The visitor chooses a different seat for the current selection position.
6b : Tripma updates the selection.
6c : The Basic Flow resumes at step 8.

AF-2: Confirm a prompted seat change

7a : Tripma presents a confirmation before continuing.
7b : The visitor confirms the change.
7c : Tripma applies the pending selection.
7d : The Basic Flow resumes at step 8.

AF-3: Cancel a prompted seat change

7e : The visitor cancels the pending change.
7f : Tripma preserves the preceding selection.
7g : The Basic Flow resumes at step 8.

AF-4: Continue to another selection position

8a : The visitor moves to another position offered by the seat-selection experience.
8b : Tripma presents its current seat information.
8c : The Basic Flow resumes at step 6.

AF-5: Save and close the in-progress selection

10a : The visitor chooses Save and Close.
10b : Tripma processes the current state.
10c : The use case ends without entering the payment experience.

AF-6: Resume an in-progress selection

1a : Tripma finds a previously saved seat selection.
1b : Tripma evaluates and restores it.
1c : The Basic Flow resumes at step 2.

### Exception Flow

EF-1: No seat options returned

4a : If the service returns no seat options, Tripma presents an informational empty state.
4b : The visitor remains in the seat-selection experience.

EF-2: Current selection cannot be accepted

12a : If continuation processing rejects part of the current selection, Tripma identifies the affected position.
12b : Tripma keeps the visitor in the seat-selection experience and returns to step 5.

EF-3: Seat request cannot be completed

2a : If Tripma cannot complete an API-SEATS-LIST request, it presents a recoverable error state.
2b : Tripma does not open the payment experience.

EF-4: Selection is not ready to continue

10d : If the current state cannot be accepted, Tripma identifies the incomplete selection activity.
10e : The continuation action remains unavailable.

EF-5: In-progress selection cannot be saved or restored

10f : If Tripma cannot process the in-progress selection, it preserves the current usable state and presents a recoverable outcome.

### Related UI

- Seat selection step (`929:1174` Economy map, `933:7` Economy seat selected, `933:868` Next flight / return leg, `933:872` Business class confirmation modal, `933:2644` Business class selected / `'Payment method'` action).

### Related API IDs

API-SEATS-LIST.

### Notes

Scope clarification: This use case loads available seats once per flight through `API-SEATS-LIST` (`GET /api/seats/{flightId}`) and manages interactive seat selection, class-change confirmation (`933:872` `'Upgrade seat'`), passenger/leg switching (`'Next flight'` / `'Next Flight'`), and `'Payment method'` continuation (`SeatSelectionContextDto`) client-locally with no seat-hold API. Input context `SeatSelectionInputContextDto` is derived from UC-03's stored `tripma.preparedPassengerContext` (`{ selectedFlights, passengerContext }` in `sessionStorage`), and completed `SeatSelectionContextDto` is stored in `sessionStorage` (`tripma.seatSelectionContext`) before navigating to `/payment`. When continuing (`BF-1.12`), the client re-queries `API-SEATS-LIST` for each trip flight leg to confirm chosen seats are still available before creating `SeatSelectionContextDto`. Saving and restoring in-progress selections (`AF-5`, `AF-6` `'Save and close'`) persists `SavedSeatSelectionDto` in browser `localStorage` (`tripma.savedSeatSelection`) with a 24-hour retention limit and discards it if the flight/passenger context changes. If no Business class confirmation is active and the upgrade modal text appears, display the computed `pendingUpgrade.upgradeAmount` dynamically (e.g. `$199`). Header/footer links remain design-only within `UC-04`.

## UML Model

~~~plantuml
@startuml
hide empty members

enum SeatClass {
  ECONOMY
  BUSINESS
}

enum FlightLeg {
  DEPARTING
  RETURNING
}

class Flight <<Entity>> {
  id: UUID [1]
}

class Seat <<Entity>> {
  id: UUID [1]
  available: Boolean [1]
}

class PassengerInfo <<Entity>> {
  id: UUID [1]
}

class SeatAssignment <<Entity>> {
  id: UUID [1]
}

class SeatDto <<DTO>> {
  id: UUID [1]
  flightId: UUID [1]
  seatNumber: String [1]
  seatClass: SeatClass [1]
  available: Boolean [1]
  price: Decimal [1]
  currency: String [1]
}

class SeatListDataDto <<DTO>> {
  flightId: UUID [1]
  currency: String [1]
  businessSeats: SeatDto [0..*]
  economySeats: SeatDto [0..*]
}

class SeatListResponseDto <<DTO>> {
  success: Boolean [1]
  data: SeatListDataDto [0..1]
}

class SeatSelectionInputContextDto <<DTO>> {
  passengerContextKey: String [1]
  selectionContextKey: String [1]
  type: Boolean [1]
  passengerRefs: String [1..*]
  departingFlightId: UUID [1]
  returningFlightId: UUID [0..1]
  currency: String [1]
}

class SeatChoiceDto <<DTO>> {
  passengerRef: String [1]
  flightId: UUID [1]
  flightLeg: FlightLeg [1]
  seat: SeatDto [1]
  upgradeAmount: Decimal [1]
}

class PendingSeatUpgradeDto <<DTO>> {
  passengerRef: String [1]
  flightId: UUID [1]
  previousSeat: SeatDto [0..1]
  requestedSeat: SeatDto [1]
  upgradeAmount: Decimal [1]
  currency: String [1]
}

class SeatSelectionState <<State>> {
  inputContext: SeatSelectionInputContextDto [1]
  availableSeats: SeatListDataDto [1..*]
  choices: SeatChoiceDto [0..*]
  pendingUpgrade: PendingSeatUpgradeDto [0..1]
}

class SeatSelectionContextDto <<DTO>> {
  seatSelectionContextKey: String [1]
  passengerContextKey: String [1]
  selectionContextKey: String [1]
  choices: SeatChoiceDto [1..*]
  totalUpgradeAmount: Decimal [1]
  currency: String [1]
  preparedAt: DateTime [1]
}

class SavedSeatSelectionDto <<DTO>> {
  passengerContextKey: String [1]
  choices: SeatChoiceDto [0..*]
  savedAt: DateTime [1]
}

class SeatService <<Service>> {
  listAvailableSeats(flightId: UUID): SeatListResponseDto
  isSeatNumberAscending(seats: SeatDto [0..*]): Boolean {query}
}

class SeatSelectionService <<Service>> {
  selectSeat(state: SeatSelectionState, passengerRef: String, flightLeg: FlightLeg, seat: SeatDto): SeatSelectionState
  confirmUpgrade(state: SeatSelectionState): SeatSelectionState
  cancelUpgrade(state: SeatSelectionState): SeatSelectionState
  canContinue(state: SeatSelectionState): Boolean
  createContext(state: SeatSelectionState): SeatSelectionContextDto
  saveSelection(state: SeatSelectionState): SavedSeatSelectionDto
  restoreSelection(state: SeatSelectionState, saved: SavedSeatSelectionDto): SeatSelectionState
  hasCompleteSeatCoverage(state: SeatSelectionState): Boolean {query}
}

class Booking <<Entity>> {
  id: UUID [1]
}

SeatListDataDto "1" *-- "0..*" SeatDto : business seats
SeatListDataDto "1" *-- "0..*" SeatDto : economy seats
SeatListResponseDto "1" *-- "0..1" SeatListDataDto : data
SeatChoiceDto "1" *-- "1" SeatDto : selected seat
PendingSeatUpgradeDto "1" *-- "0..1" SeatDto : previous seat
PendingSeatUpgradeDto "1" *-- "1" SeatDto : requested seat
SeatSelectionState "1" *-- "1" SeatSelectionInputContextDto : uses
SeatSelectionState "1" *-- "1..*" SeatListDataDto : presents
SeatSelectionState "1" *-- "0..*" SeatChoiceDto : contains
SeatSelectionState "1" *-- "0..1" PendingSeatUpgradeDto : proposes
SeatSelectionContextDto "1" *-- "1..*" SeatChoiceDto : contains
SavedSeatSelectionDto "1" *-- "0..*" SeatChoiceDto : contains
SeatDto ..> Seat : maps from
SeatAssignment ..> SeatChoiceDto : later maps from
SeatService ..> SeatListResponseDto
SeatSelectionService ..> SeatSelectionState
SeatSelectionService ..> SeatSelectionContextDto
SeatSelectionService ..> SavedSeatSelectionDto
SeatDto --> "1" SeatClass : seatClass
SeatChoiceDto --> "1" FlightLeg : flightLeg

@enduml
~~~
