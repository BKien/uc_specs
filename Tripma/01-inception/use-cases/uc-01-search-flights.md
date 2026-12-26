---
artifact_type: use-case-specification
status: Frozen
uc_id: UC-01
uc_name: "Search Flights"
---

# UC-01: Search Flights

## Functional Use-Case Specification

### Use Case ID

UC-01

### Use Case Name

Search Flights

### Description

As a visitor, I want to provide my Tripma travel criteria so that I can review relevant flight options and supporting fare information.

### Actor(s)

Visitor

### Priority

High

### Trigger

The visitor starts a flight search from a Tripma search entry point.

### Pre-Condition(s)

PRE-1: A Tripma flight-search entry point is accessible.
PRE-2: The data required to render the search controls can be retrieved.

### Post-Condition(s)

POST-1: When the search is accepted, Tripma presents the corresponding flight-search experience.
POST-2: When search data is returned, Tripma makes the result set and supporting fare information available to the results interface.
POST-3: When the search cannot be accepted, Tripma informs the visitor and does not start that search.
POST-4: When the results interface has no search context, Tripma presents an informational empty state.

### Basic Flow

Flow ID: BF-1

BF-1.1: The visitor opens a Tripma flight-search entry point.
BF-1.2: Tripma displays the search controls and their supporting travel data.
BF-1.3: The visitor provides route information.
BF-1.4: The visitor provides trip timing information.
BF-1.5: The visitor provides traveller information.
BF-1.6: The visitor submits the search.
BF-1.7: Tripma checks the submitted search.
BF-1.8: Tripma establishes the search context and opens the flight-results experience.
BF-1.9: Tripma requests flight-search data through API-FLIGHTS-SEARCH.
BF-1.10: The search service evaluates the request.
BF-1.11: The search service obtains the relevant Tripma flight and fare data.
BF-1.12: The search service returns the API-FLIGHTS-SEARCH response.
BF-1.13: Tripma presents the flight options, fare information, and route context to the visitor.

### Alternative Flow

AF-1: Refine displayed flights

13a : The visitor chooses one or more refinements offered by the results interface.
13b : Tripma refreshes the displayed flight options using the selected refinements.

AF-2: Clear flight filters

13c : The visitor clears the active refinements.
13d : Tripma restores the result presentation for the current search context.

AF-3: Change search criteria

13e : The visitor edits the current travel criteria.
13f : The visitor submits the revised search.
13g : The Basic Flow resumes at step 7.

### Exception Flow

EF-1: No flights available

11a : If the search service has no flight options to return, it returns a successful response with empty flight collections.
11b : Tripma presents a contextual no-results state and any supporting fare information supplied by the response.

EF-2: Client-side validation failure

7a : If the submitted search cannot be accepted, Tripma identifies the affected input and does not send the flight-search request.

EF-3: Invalid backend request

10a : If the request is rejected by the search service, the service returns the API-FLIGHTS-SEARCH client-error response.
10b : Tripma informs the visitor that the search needs attention.

EF-4: Network/Server error

9a : If Tripma cannot complete the request because of a technical failure, it presents a recoverable error state.

### Related UI

- Landing & search entry (`741:18830` Homepage, `937:186` Hero, `904:24766` Origin picker, `905:1335` Destination picker, `905:1636` Depart - Return date picker, `946:15` Return - Return date state, `905:3055` Traveller selector).
- Flight results & client filters (`905:3913` Results view, `913:27209` Results state).

### Related API IDs

API-FLIGHTS-SEARCH.

### Notes

Scope clarification: This use case covers discovering flight options and desktop-only viewport scope (mobile UI is excluded). Filtering and clearing refinements (`AF-1`, `AF-2`) execute client-locally over the flight arrays already returned by `API-FLIGHTS-SEARCH` via `FlightFilterService.apply`; `API-FLIGHTS-SEARCH` accepts only the route, date, trip type, and passenger search parameters and defines no filter query parameters.

Figma control mapping: Preserve the captured results filter bar labels (`Max price`, `Shops`, `Times`, `Airlines`, `Seat class`, `More`). `Max price` maps to `maxTotalPrice`, `Shops` maps visually to `stopCounts`, `Times` maps to `departureTimeBand`, `Airlines` maps to `airlines`, and `Seat class` maps to `seatClasses`. The `More` filter chip, `'Show all flights'` toggle/flight selection (`UC-02`), navbar links (`Hotels`, `Packages`, `Sign in`, `Sign up`), homepage marketing sections, promo banner, and footer links remain outside `UC-01` or design-only.

## UML Model

~~~plantuml
@startuml
hide empty members

class City <<Entity>> {
  id: UUID [1]
  name: String [1]
}

class Flight <<Entity>> {
  id: UUID [1]
}

enum SeatClass {
  ECONOMY
  BUSINESS
}

class RoutePriceHistory <<Entity>> {
  originCityId: UUID [1]
  destinationCityId: UUID [1]
  recordedAt: DateTime [1]
  price: Decimal [1]
  currency: String [1]
}

class SearchDto <<DTO>> {
  fromCity: String [1]
  toCity: String [1]
  startDate: Date [1]
  endDate: Date [0..1]
  adults: Integer [1]
  minors: Integer [1]
  type: Boolean [1]
}

class FlightDto <<DTO>> {
  fromCity: String [1]
  toCity: String [1]
  type: Boolean [1]
  imagePath: String [0..1]
  subtotalPrice: Decimal [1]
  taxesAndFees: Decimal [1]
  airlineName: String [1]
  date: DateTime [1]
  availableSeats: Integer [1]
  availableSeatClasses: SeatClass [1..*]
  stopsNumber: Integer [1]
  stopsInfo: String [0..1]
}

class PriceGridDto <<DTO>> {
  departingDate: Date [1]
  returningDate: Date [0..1]
  minPrice: Decimal [1]
}

class PriceHistoryDto <<DTO>> {
  recordedDate: Date [1]
  averagePrice: Decimal [1]
}

enum PriceRecommendation {
  BUY_SOON
  WAIT
}

class PriceRatingDto <<DTO>> {
  averagePrice: Decimal [1]
  projectedPrice: Decimal [1]
  projectedChangePercent: Decimal [1]
  recommendation: PriceRecommendation [1]
}

enum DepartureTimeBand {
  MORNING
  AFTERNOON
  EVENING
}

class FlightFilterDto <<DTO>> {
  maxTotalPrice: Decimal [0..1]
  departureTimeBand: DepartureTimeBand [0..1]
  airlines: String [0..*]
  stopCounts: Integer [0..*]
  seatClasses: SeatClass [0..*]
}

class SearchResponseDto <<DTO>> {
  currency: String [1]
  departingFlights: FlightDto [0..*]
  arrivingFlights: FlightDto [0..*]
  priceGrid: PriceGridDto [0..*]
  priceHistory: PriceHistoryDto [0..*]
  priceRating: PriceRatingDto [0..1]
}

class FlightService <<Service>> {
  search(dto: SearchDto): SearchResponseDto
  priceGridMinimum(search: SearchDto, gridItem: PriceGridDto): Decimal {query}
  priceRatingFor(flights: FlightDto [0..*], priceHistory: PriceHistoryDto [0..*]): PriceRatingDto [0..1] {query}
}

class FlightFilterService <<Service>> {
  apply(flights: FlightDto [0..*], filter: FlightFilterDto): FlightDto [0..*]
}

FlightService ..> SearchDto
FlightService ..> SearchResponseDto
FlightFilterService ..> FlightFilterDto
FlightFilterService ..> FlightDto
SearchResponseDto "1" -- "0..*" FlightDto : contains
SearchResponseDto "1" -- "0..*" PriceGridDto : contains
SearchResponseDto "1" -- "0..*" PriceHistoryDto : contains
SearchResponseDto "1" -- "0..1" PriceRatingDto : contains
FlightDto ..> Flight : maps from
PriceHistoryDto ..> RoutePriceHistory : aggregates from
FlightDto --> "1..*" SeatClass : availableSeatClasses
FlightFilterDto --> "0..1" DepartureTimeBand : departureTimeBand
FlightFilterDto --> "0..*" SeatClass : seatClasses

note right of FlightDto
  availableSeats is a calculated field 
  derived from the count of related Seat 
  entities where available = true.

  availableSeatClasses is calculated from
  the classes of those available seats.

  type is projected from SearchDto.type;
  it is not persisted on Flight.
end note

note right of SearchDto
  type = false represents one-way.
  type = true represents round-trip.
end note

note right of FlightFilterDto
  maxTotalPrice is expressed in the
  SearchResponseDto.currency of the
  currently displayed search result.
end note

@enduml
~~~
