---
artifact_type: use-case-specification
status: Frozen
uc_id: UC-13
uc_name: "Save Payment Method"
---

# UC-13: Save Payment Method

## Functional Use-Case Specification

### Use Case ID

UC-13

### Use Case Name

Save Payment Method

### Description

As an authenticated user, I want to save the card used for a successful booking so that it can be available for a later Tripma checkout.

### Actor(s)

Authenticated User

### Priority

Medium

### Trigger

UC-05 completes a booking for which the authenticated user recorded a save-card intent.

### Pre-Condition(s)

PRE-1: An authenticated Tripma session is available.
PRE-2: UC-05 — Make Payment has completed a booking with a payment source.

### Post-Condition(s)

POST-1: On success, a saved payment method is associated with the authenticated account.
POST-2: Tripma presents the save outcome to UC-05.

### Basic Flow

Flow ID: BF-1

BF-1.1: UC-05 — Make Payment provides the completed booking reference and recorded save-card preference.
BF-1.2: Tripma submits the save request through API-PAYMENT-METHOD-SAVE.
BF-1.3: The saved-payment-method service evaluates the request.
BF-1.4: The service handles the save request.
BF-1.5: The service creates the saved payment method for the authenticated account.
BF-1.6: API-PAYMENT-METHOD-SAVE returns the masked saved-payment-method summary.
BF-1.7: Tripma confirms that the payment method was saved and returns the outcome to UC-05.

### Alternative Flow

AF-1: Retry the save request

3a : The client resubmits a save request after an interrupted response.
3b : Tripma presents the returned save outcome.

### Exception Flow

EF-1: Authentication is unavailable

2a : If an authenticated session is unavailable, API-PAYMENT-METHOD-SAVE returns an authentication outcome.

EF-2: Booking payment is unavailable

4a : If the referenced booking payment is unavailable, Tripma returns the corresponding outcome.

EF-3: Payment source cannot be saved

4a : If the payment source cannot be saved, Tripma returns the corresponding outcome.

EF-4: Save operation fails

5a : If the operation cannot be completed because of a technical failure, Tripma returns an error outcome.

### Related UI

- Save-card checkout option (`939:0` Empty checkout, `939:1620` Filled checkout `'Save card and create account for later'`).

### Related API IDs

API-PAYMENT-METHOD-SAVE.
API-BOOKING-CREATE through UC-05.

### Notes

Scope clarification: UC-13 covers the save-card action shown on checkout frames `939:0` and `939:1620`. Other checkout actions belong to UC-05.

## UML Model

~~~plantuml
@startuml
hide empty members

enum PaymentMethod {
  CREDIT_CARD
  GOOGLE_PAY
  APPLE_PAY
  PAYPAL
  CRYPTO
}

enum PaymentStatus {
  PENDING
  AUTHORIZED
  DECLINED
  COMPLETED
  FAILED
}

class User <<Entity>> {
  id: UUID [1]
}

class Booking <<Entity>> {
  id: UUID [1]
  userId: UUID [0..1]
}

class PaymentInfo <<Entity>> {
  id: UUID [1]
  bookingId: UUID [1]
  paymentMethod: PaymentMethod [1]
  status: PaymentStatus [1]
  paymentTokenEncrypted: Binary [0..1]
  nameOnCard: String [0..1]
  cardLastFour: String [0..1]
  expireDate: Date [0..1]
}

class SavedPaymentMethod <<Entity>> {
  id: UUID [1]
  userId: UUID [1]
  sourcePaymentInfoId: UUID [1]
  paymentMethod: PaymentMethod [1]
  nameOnCard: String [1]
  cardLastFour: String [1]
  expireDate: Date [1]
  isDefault: Boolean [1]
  idempotencyKey: String [1]
}

class SavePaymentMethodDto <<DTO>> {
  bookingId: UUID [1]
  makeDefault: Boolean [1]
}

class SavedPaymentMethodDto <<DTO>> {
  id: UUID [1]
  paymentMethod: PaymentMethod [1]
  displayName: String [1]
  cardLastFour: String [1]
  expireDate: Date [1]
  isDefault: Boolean [1]
  createdAt: DateTime [1]
}

class SavePaymentMethodResponseDto <<DTO>> {
  success: Boolean [1]
  data: SavedPaymentMethodDto [0..1]
}

class SavedPaymentMethodService <<Service>> {
  savePaymentMethod(
    dto: SavePaymentMethodDto,
    currentUserId: UUID,
    idempotencyKey: String
  ): SavePaymentMethodResponseDto
}

SavePaymentMethodResponseDto "1" *-- "0..1" SavedPaymentMethodDto : data
SavedPaymentMethodService ..> SavePaymentMethodDto
SavedPaymentMethodService ..> SavePaymentMethodResponseDto
SavedPaymentMethodService ..> User
SavedPaymentMethodService ..> Booking
SavedPaymentMethodService ..> PaymentInfo
SavedPaymentMethodService ..> SavedPaymentMethod
PaymentInfo --> "1" PaymentMethod : paymentMethod
PaymentInfo --> "1" PaymentStatus : status
SavedPaymentMethod --> "1" PaymentMethod : paymentMethod
SavedPaymentMethodDto --> "1" PaymentMethod : paymentMethod

@enduml
~~~
