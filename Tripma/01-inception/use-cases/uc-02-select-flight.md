---
artifact_type: use-case-specification
status: Frozen
uc_id: UC-02
uc_name: "Select Flight"
---

# UC-02: Select Flight

## Functional Use-Case Specification

### Use Case ID

UC-02

### Use Case Name

Select Flight

### Description

As a visitor, I want to choose flight options from Tripma search results so that I can continue preparing my trip.

### Actor(s)

Visitor

### Priority

High

### Trigger

The visitor chooses a flight option from the Tripma results experience.

### Pre-Condition(s)

PRE-1: A Tripma flight-results experience is available.
PRE-2: The current search context and its flight options can be accessed.

### Post-Condition(s)

POST-1: When the selection is accepted, Tripma makes the completed flight-selection context available to the passenger-information experience.
POST-2: Tripma reflects the visitor's current choices in the flight-results experience.
POST-3: When continuation cannot be completed, Tripma keeps the visitor in the flight-results experience and reports the outcome.

### Basic Flow

Flow ID: BF-1

BF-1.1: Tripma presents flight options for the current search context.
BF-1.2: The visitor chooses an option for the flight leg currently presented.
BF-1.3: Tripma marks the chosen flight card as selected and updates the selection summary.
BF-1.4: Tripma presents any remaining selection activity.
BF-1.5: The visitor completes the remaining selection activity, when applicable.
BF-1.6: Tripma evaluates the current flight-selection state.
BF-1.7: Tripma presents the current selection summary and continuation action.
BF-1.8: The visitor chooses to continue to passenger information.
BF-1.9: Tripma creates the completed flight-selection context.
BF-1.10: Tripma opens the passenger-information experience.

### Alternative Flow

AF-1: Change the current flight choice

3a : The visitor chooses a different option for the currently presented flight leg.
3b : Tripma updates the flight-selection state and any dependent selection state.
3c : The Basic Flow resumes at step 4.

AF-2: Change a subsequent flight choice

7a : The visitor chooses a different option from the subsequent flight-leg results.
7b : Tripma updates the flight-selection state and summary.
7c : The Basic Flow resumes at step 6.

AF-3: Save and close the in-progress selection

7d : The visitor chooses Save and Close.
7e : Tripma processes the in-progress selection.
7f : The use case ends without entering the passenger-information experience.

AF-4: Resume an in-progress selection

1a : Tripma finds a previous in-progress selection.
1b : Tripma evaluates and restores it.
1c : The Basic Flow resumes at step 3.

AF-5: View more flight options

2a : The visitor requests the remaining options for the currently presented flight leg.
2b : Tripma updates the current result presentation.
2c : The Basic Flow resumes at step 2.

### Exception Flow

EF-1: Selection is not ready to continue

6a : If the current selection cannot be accepted, Tripma keeps the visitor in the flight-results experience and makes the continuation action unavailable.

EF-2: Flight-selection context cannot be completed

9a : If Tripma cannot create the completed flight-selection context because of a technical failure, it presents a recoverable error state.
9b : Tripma does not open the passenger-information experience.

EF-3: In-progress selection cannot be saved or restored

7g : If Tripma cannot process the in-progress selection, it presents a recoverable outcome.

### Related UI

- Flight results & selection states (`905:3913` Initial results, `913:27209` Selected flight summary, `939:3703` Returning selection / summary).

### Related API IDs

None.

### Notes

Scope clarification: This use case covers choosing flight options, saving/restoring in-progress selection drafts, expanding displayed results (`'Show all flights'`), and handing the selected context to the passenger-information experience. It consumes search results from `UC-01`, executes completely client-locally (`Related API IDs: None.`, storing in-progress `SavedFlightSelectionDto` drafts in client browser storage), and defines no server API. Filter chips belong to `UC-01`; seat assignment (`UC-04`), booking creation (`UC-05`), header links (`Hotels`, `Packages`, `Sign in`, `Sign up`), `'Price alert'` controls, and footer links are outside `UC-02` or design-only.

## UML Model

~~~plantuml
@startuml
hide empty members

class SearchDto <<DTO>> {
  type: Boolean [1]
}

class FlightDto <<DTO>> {
  flightId: UUID [1]
  type: Boolean [1]
  subtotalPrice: Decimal [1]
  taxesAndFees: Decimal [1]
  date: DateTime [1]
  arrivalAt: DateTime [1]
}

enum FlightLeg {
  DEPARTING
  RETURNING
}

class FlightResultViewState <<State>> {
  activeLeg: FlightLeg [1]
  summaryOpen: Boolean [1]
  departingExpanded: Boolean [1]
  returningExpanded: Boolean [1]
}

class FlightBookingState <<State>> {
  searchContextKey: String [1]
  searchParams: SearchDto [1]
  currency: String [1]
  viewState: FlightResultViewState [1]
  departingOptions: FlightDto [0..*]
  returningOptions: FlightDto [0..*]
  selectedDepartingFlight: FlightDto [0..1]
  selectedReturningFlight: FlightDto [0..1]
}

class SelectedFlightContextDto <<DTO>> {
  selectionContextKey: String [1]
  searchContextKey: String [1]
  type: Boolean [1]
  currency: String [1]
  departingFlight: FlightDto [1]
  returningFlight: FlightDto [0..1]
}

class SavedFlightSelectionDto <<DTO>> {
  searchContextKey: String [1]
  type: Boolean [1]
  departingFlightId: UUID [0..1]
  returningFlightId: UUID [0..1]
  savedAt: DateTime [1]
}

class FlightSelectionSummaryDto <<DTO>> {
  subtotalAmount: Decimal [1]
  taxesAndFeesAmount: Decimal [1]
  totalAmount: Decimal [1]
  currency: String [1]
}

class FlightSelectionService <<Service>> {
  select(state: FlightBookingState, leg: FlightLeg, flight: FlightDto): FlightBookingState
  canContinue(state: FlightBookingState): Boolean
  summarize(state: FlightBookingState): FlightSelectionSummaryDto
  saveSelection(state: FlightBookingState): SavedFlightSelectionDto
  restoreSelection(state: FlightBookingState, saved: SavedFlightSelectionDto): FlightBookingState
  expandResults(state: FlightBookingState, leg: FlightLeg): FlightBookingState
  createContext(state: FlightBookingState): SelectedFlightContextDto
}

FlightBookingState "1" *-- "1" SearchDto : uses
FlightBookingState "1" *-- "1" FlightResultViewState : presents through
FlightBookingState "1" *-- "0..*" FlightDto : departing options
FlightBookingState "1" *-- "0..*" FlightDto : returning options
FlightBookingState "1" --> "0..1" FlightDto : selected departing
FlightBookingState "1" --> "0..1" FlightDto : selected returning
SelectedFlightContextDto "1" *-- "1" FlightDto : departing
SelectedFlightContextDto "1" *-- "0..1" FlightDto : returning
FlightSelectionService ..> FlightBookingState
FlightSelectionService ..> FlightLeg
FlightSelectionService ..> FlightSelectionSummaryDto
FlightSelectionService ..> SavedFlightSelectionDto
FlightSelectionService ..> SelectedFlightContextDto
FlightResultViewState --> "1" FlightLeg : activeLeg

note right of SearchDto
  type = false represents one-way.
  type = true represents round-trip.
end note

note bottom of FlightBookingState
  departingOptions and returningOptions are supplied by
  API-FLIGHTS-SEARCH for the current SearchDto.

  This state is an application/client selection context,
  not a database entity and not a seat reservation.
end note

note right of FlightDto
  FlightDto is shared with UC-01 and
  API-FLIGHTS-SEARCH. It is not a new
  persistence entity introduced by UC-02.
end note

note right of SavedFlightSelectionDto
  This DTO may be stored in client-side selection storage.
  It is not a database entity and is distinct from the
  completed SelectedFlightContextDto.
end note

@enduml
~~~
