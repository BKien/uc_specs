---
artifact_type: use-case-specification
status: Frozen
uc_id: UC-11
uc_name: "View Unique Places"
---

# UC-11: View Unique Places

## Functional Use-Case Specification

### Use Case ID

UC-11

### Use Case Name

View Unique Places

### Description

As a visitor, I want to view unique places so that I can discover travel destinations.

### Actor(s)

Visitor

### Priority

Low

### Trigger

The visitor opens a Tripma experience that provides unique places.

### Pre-Condition(s)

PRE-1: The Tripma unique-places experience is available.
PRE-2: Tripma can attempt to retrieve the unique-place collection.

### Post-Condition(s)

POST-1: When retrieval succeeds, Tripma presents the returned unique-place collection.
POST-2: When retrieval cannot be completed, Tripma reports the outcome.

### Basic Flow

Flow ID: BF-1

BF-1.1: The visitor opens a Tripma experience containing unique places.
BF-1.2: Tripma requests the unique-place collection through API-UNIQUE-PLACES-LIST.
BF-1.3: The unique-place service evaluates the request.
BF-1.4: API-UNIQUE-PLACES-LIST returns the unique-place collection.
BF-1.5: Tripma presents the returned unique-place summaries.
BF-1.6: The visitor reviews the available unique places.

### Alternative Flow

AF-1: Explore more places

6a : The visitor selects the `'Explore more stays'` action.
6b : Tripma updates the displayed place collection.

AF-2: No unique places are available

4a : API-UNIQUE-PLACES-LIST returns an empty collection.
4b : Tripma presents the empty unique-places experience.

AF-3: View all unique places

6a : The visitor selects the `'All'` action in the unique-places section.
6b : Tripma updates the displayed place collection.

### Exception Flow

EF-1: Request cannot be completed

2a : If Tripma cannot complete the request because of a technical failure, it presents an error state.

### Related UI

- Unique places section on homepage (`741:18830` `'Explore unique places to stay'` cards, `'All'` action, and `'Explore more stays'` action).

### Related API IDs

API-UNIQUE-PLACES-LIST.

### Notes

Scope clarification: UC-11 covers the unique-places section and its `'All'` and `'Explore more stays'` actions on homepage frame `741:18830`. Flight search, flight deals, and customer reviews belong to their respective use cases.

## UML Model

~~~plantuml
@startuml
hide empty members

class City <<Entity>> {
  id: UUID [1]
  name: String [1]
  active: Boolean [1]
}

class UniquePlace <<Entity>> {
  id: UUID [1]
  destinationCityId: UUID [1]
  placeName: String [1]
  imagePath: String [1]
  price: Decimal [1]
  currency: String [1]
  description: String [1]
  motivation: String [1]
  active: Boolean [1]
  displayOrder: Integer [1]
}

class UniquePlaceDto <<DTO>> {
  id: UUID [1]
  placeName: String [1]
  city: String [1]
  imagePath: String [1]
  price: Decimal [1]
  currency: String [1]
  description: String [1]
  motivation: String [1]
}

class UniquePlacesResponseDto <<DTO>> {
  success: Boolean [1]
  data: UniquePlaceDto [0..*]
}

class UniquePlaceService <<Service>> {
  listPlaces(): UniquePlacesResponseDto
}

UniquePlacesResponseDto "1" *-- "0..*" UniquePlaceDto : data
UniquePlaceDto ..> UniquePlace : maps from
UniquePlaceService ..> UniquePlacesResponseDto
UniquePlaceService ..> UniquePlace
UniquePlaceService ..> City

@enduml
~~~
