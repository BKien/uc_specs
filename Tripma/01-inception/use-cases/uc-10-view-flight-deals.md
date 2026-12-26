---
artifact_type: use-case-specification
status: Frozen
uc_id: UC-10
uc_name: "View Flight Deals"
---

# UC-10: View Flight Deals

## Functional Use-Case Specification

### Use Case ID

UC-10

### Use Case Name

View Flight Deals

### Description

As a visitor, I want to view Tripma flight deals so that I can discover featured destinations.

### Actor(s)

Visitor

### Priority

Low

### Trigger

The visitor opens a Tripma experience that provides flight deals.

### Pre-Condition(s)

PRE-1: The Tripma flight-deal experience is available.
PRE-2: Tripma can attempt to retrieve the deal collection.

### Post-Condition(s)

POST-1: When retrieval succeeds, Tripma presents the returned flight-deal collection.
POST-2: When retrieval cannot be completed, Tripma reports the outcome.

### Basic Flow

Flow ID: BF-1

BF-1.1: The visitor opens a Tripma experience containing flight deals.
BF-1.2: Tripma requests the deal collection through API-FLIGHT-DEALS-LIST.
BF-1.3: The flight-deal service evaluates the request.
BF-1.4: API-FLIGHT-DEALS-LIST returns the deal collection.
BF-1.5: Tripma presents the returned flight-deal summaries.
BF-1.6: The visitor reviews the available flight deals.

### Alternative Flow

AF-1: Explore more deals

6a : The visitor selects the `'All'` action from the deal section.
6b : Tripma updates the displayed deal collection.

AF-2: No flight deals are available

4a : API-FLIGHT-DEALS-LIST returns an empty collection.
4b : Tripma presents the empty flight-deal experience.

### Exception Flow

EF-1: Request cannot be completed

2a : If Tripma cannot complete the request because of a technical failure, it presents an error state.

### Related UI

- Flight deals section on homepage (`741:18830` `'Find your next adventure with these flight deals'` cards and `'All'` action).

### Related API IDs

API-FLIGHT-DEALS-LIST.

### Notes

Scope clarification: UC-10 covers the flight-deals section and its `'All'` action on homepage frame `741:18830`. Search, unique places, and customer reviews belong to their respective use cases.

## UML Model

~~~plantuml
@startuml
hide empty members

class City <<Entity>> {
  id: UUID [1]
  name: String [1]
}

class FlightDeal <<Entity>> {
  id: UUID [1]
  destinationCityId: UUID [1]
  placeName: String [1]
  imagePath: String [1]
  price: Decimal [1]
  currency: String [1]
  description: String [1]
  active: Boolean [1]
  displayOrder: Integer [1]
}

class FlightDealDto <<DTO>> {
  id: UUID [1]
  placeName: String [1]
  city: String [1]
  imagePath: String [1]
  price: Decimal [1]
  currency: String [1]
  description: String [1]
}

class FlightDealsResponseDto <<DTO>> {
  success: Boolean [1]
  data: FlightDealDto [0..*]
}

class FlightDealService <<Service>> {
  listDeals(): FlightDealsResponseDto
}

FlightDealsResponseDto "1" *-- "0..*" FlightDealDto : data
FlightDealDto ..> FlightDeal : maps from
FlightDealService ..> FlightDealsResponseDto
FlightDealService ..> FlightDeal
FlightDealService ..> City

@enduml
~~~
