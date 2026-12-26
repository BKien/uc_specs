---
artifact_type: use-case-specification
status: Frozen
uc_id: UC-16
uc_name: "View Customer Reviews"
---

# UC-16: View Customer Reviews

## Functional Use-Case Specification

### Use Case ID

UC-16

### Use Case Name

View Customer Reviews

### Description

As a visitor, I want to view Tripma customer reviews so that I can understand other travelers' experiences.

### Actor(s)

Visitor

### Priority

Low

### Trigger

The visitor opens an experience containing the Tripma customer-reviews section.

### Pre-Condition(s)

PRE-1: The Tripma experience is available.
PRE-2: Tripma can attempt to retrieve customer reviews.

### Post-Condition(s)

POST-1: On success, Tripma presents the available reviews.
POST-2: On failure, Tripma reports that reviews could not be loaded.

### Basic Flow

Flow ID: BF-1

BF-1.1: The visitor opens the Tripma experience.
BF-1.2: Tripma requests the initial customer-review collection through API-CUSTOMER-REVIEWS-LIST.
BF-1.3: The review service evaluates the request.
BF-1.4: API-CUSTOMER-REVIEWS-LIST returns review summaries.
BF-1.5: Tripma presents each reviewer's display identity, review date, rating, and review preview.
BF-1.6: The visitor reviews the displayed customer experiences.

### Alternative Flow

AF-1: Read the complete review

5a : The visitor chooses to read more from a displayed review.
5b : Tripma presents the complete review content.

AF-2: No reviews are available

4a : API-CUSTOMER-REVIEWS-LIST returns an empty collection.
4b : Tripma presents the empty customer-reviews experience.

### Exception Flow

EF-1: Review request is invalid

3a : If the supplied list parameters cannot be accepted, API-CUSTOMER-REVIEWS-LIST returns an invalid-request outcome.

EF-2: Reviews cannot be loaded

2a : If Tripma cannot complete the request because of a technical failure, it presents an error state.

### Related UI

- Customer reviews section on homepage (`741:18830` `'What Tripma users are saying'` review cards and `'read more...'` control).

### Related API IDs

API-CUSTOMER-REVIEWS-LIST.

### Notes

Scope clarification: UC-16 covers the customer-reviews section and `'read more...'` control on homepage frame `741:18830`. Search, flight deals, and unique places belong to their respective use cases.

## UML Model

~~~plantuml
@startuml
hide empty members

class User <<Entity>> {
  id: UUID [1]
  username: String [1]
  displayName: String [0..1]
  profileImagePath: String [0..1]
}

class CustomerReview <<Entity>> {
  id: UUID [1]
  userId: UUID [1]
  rating: Integer [1]
  content: String [1]
  reviewedAt: DateTime [1]
  published: Boolean [1]
}

class CustomerReviewDto <<DTO>> {
  reviewId: UUID [1]
  reviewerDisplayName: String [1]
  reviewerImagePath: String [1]
  rating: Integer [1]
  content: String [1]
  reviewedAt: DateTime [1]
}

class CustomerReviewPageDto <<DTO>> {
  items: CustomerReviewDto [0..*]
  nextCursor: String [0..1]
}

class CustomerReviewListResponseDto <<DTO>> {
  success: Boolean [1]
  data: CustomerReviewPageDto [0..1]
}

class CustomerReviewService <<Service>> {
  listReviews(
    cursor: String,
    limit: Integer
  ): CustomerReviewListResponseDto
}

CustomerReviewPageDto "1" *-- "0..*" CustomerReviewDto : items
CustomerReviewListResponseDto "1" *-- "0..1" CustomerReviewPageDto : data
CustomerReviewService ..> CustomerReviewListResponseDto
CustomerReviewService ..> CustomerReview
CustomerReviewService ..> User

@enduml
~~~
