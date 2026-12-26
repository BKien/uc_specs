---
artifact_type: use-case-specification
status: Frozen
uc_id: UC-05
uc_name: "Make Payment"
---

# UC-05: Make Payment

## Functional Use-Case Specification

### Use Case ID

UC-05

### Use Case Name

Make Payment

### Description

As a visitor, I want to provide payment information and confirm my Tripma checkout so that my booking can be completed.

### Actor(s)

Visitor; Authenticated User

### Priority

High

### Trigger

The visitor continues from the Tripma seat-selection experience to payment.

### Pre-Condition(s)

PRE-1: The current Tripma checkout context is available.
PRE-2: The payment experience can access the context prepared by the preceding booking steps.

### Post-Condition(s)

POST-1: When checkout succeeds, Tripma makes a booking-confirmation context available to the success experience.
POST-2: Tripma associates the completed checkout with the applicable visitor context.
POST-3: When checkout cannot be completed, Tripma keeps the visitor in the payment experience and reports the outcome.

### Basic Flow

Flow ID: BF-1

BF-1.1: Tripma opens the payment experience for the current checkout.
BF-1.2: Tripma presents the available payment and supporting checkout controls.
BF-1.3: The visitor chooses a payment path and supplies the requested information.
BF-1.4: The visitor completes the billing-address option offered by the experience.
BF-1.5: Tripma evaluates the current checkout form.
BF-1.6: The visitor chooses Confirm and pay.
BF-1.7: Tripma presents the processing state.
BF-1.8: Tripma submits the checkout request through API-BOOKING-CREATE.
BF-1.9: The checkout service evaluates the request and current booking contexts.
BF-1.10: The checkout service processes the selected payment path.
BF-1.11: The booking service completes the booking operation.
BF-1.12: API-BOOKING-CREATE returns the booking-confirmation response.
BF-1.13: Tripma makes the confirmation context available to the current workflow.
BF-1.14: If an authenticated save-card intent was recorded, Tripma invokes UC-13 — Save Payment Method with the completed booking reference.
BF-1.15: Tripma opens the booking-success experience.

### Alternative Flow

AF-1: Return to seat selection

6a : The visitor chooses Back to seat select.
6b : Tripma returns to the existing seat-selection context.

AF-2: Create an account during checkout

3a : The visitor chooses the account-creation option exposed by the payment experience.
3b : Tripma invokes UC-07 — Sign Up.
3c : When UC-07 succeeds, Tripma invokes UC-08 — Sign In for the new account.
3d : When UC-08 succeeds, the authenticated checkout context is restored.
3e : The Basic Flow resumes at step 3.

AF-3: Save the payment method

3f : The authenticated visitor chooses the save-card option exposed by the payment experience.
3g : Tripma records the save-card intent without creating a saved payment method yet.
3h : The Basic Flow resumes at step 3; UC-13 is invoked only after step 12 has returned a completed booking reference.

AF-4: Use another payment path

3a : The visitor chooses another payment path offered by Tripma.
3b : Tripma presents the corresponding controls.
3c : The Basic Flow resumes at step 3.

AF-5: Use the primary-passenger billing address

4i : The visitor chooses the corresponding billing-address option.
4j : Tripma updates the checkout form.
4k : The Basic Flow resumes at step 5.

### Exception Flow

EF-1: Checkout information requires attention

5a : If the checkout form cannot be accepted, Tripma identifies the affected input and does not submit the booking request.

EF-2: Supporting use case cannot be completed

3a : If an invoked supporting use case does not succeed, Tripma returns to the payment experience with its usable checkout state.

EF-3: Payment is not accepted

10a : If payment processing does not succeed, API-BOOKING-CREATE returns the corresponding payment outcome.
10b : Tripma preserves the usable checkout state and does not open the success experience.

EF-4: Booking context changed

9a : If the current booking contexts can no longer be accepted, API-BOOKING-CREATE returns a conflict outcome.
9b : Tripma directs the visitor to the affected booking step.

EF-5: Booking operation fails

11a : If the booking operation cannot be completed, Tripma presents a recoverable outcome.
11b : No success experience is opened.

EF-6: Request cannot be completed

8a : If Tripma cannot complete the request because of a technical failure, it preserves the checkout form and presents a retryable error state.

EF-7: Payment method cannot be saved

14a : If UC-13 cannot save the reusable payment method after booking completion, Tripma reports that outcome without reversing the completed booking or payment.
14b : The Basic Flow resumes at step 15.

### Related UI

- Payment checkout step (`939:0` Empty payment form, `939:1620` Filled payment form, `926:2` Payment rejected Danger callout).

### Related API IDs

API-BOOKING-CREATE.
API-AUTH-SIGNUP through UC-07.
API-AUTH-SIGNIN through UC-08.
API-PAYMENT-METHOD-SAVE through UC-13.

### Notes

Scope clarification: This use case consumes `tripma.selectedFlightContext`, `tripma.preparedPassengerContext` (from `UC-03`), and `tripma.seatSelectionContext` (from `UC-04`) stored in browser storage, submits the full checkout payload + payment + billing address to `API-BOOKING-CREATE` (`POST /api/booking`), and persists the booking graph atomically. In the local Docker runtime without an external payment gateway, `API-BOOKING-CREATE` processes checkout payments locally using deterministic symmetric encryption (never storing raw card numbers or security codes) and populates `payment_infos.payment_token_encrypted` on `CREDIT_CARD` completion. Upon `HTTP 201` completion (`BF-1.13`), the client stores `{ bookingId, confirmationCode }` (`tripma.lastBookingConfirmation`), clears transient selection/form drafts, invokes `UC-13` (`API-PAYMENT-METHOD-SAVE`) with `{ bookingId, makeDefault: true }` only when an authenticated `CREDIT_CARD` checkout checked `'Save card and create account for later'` (`BF-1.14`, `AF-3`), and opens `/successbooking` (`UC-06`). Preserve captured Figma copy and controls (`'Credit card'`, `'Google Pay'`, `'Apple pay'`, `'Paypal'`, `'Crypto'`, `'Name on card'`, `'Card number'`, `'Expiration date'` `MM/YY` mapped to `YYYY-MM-01`, `'CCV'`, `'Email address or phone number'`, `'Billing address is same as Passenger 1'`, `'Save card and create account for later'`, `'Cancellation policy'`, `'Back to seat select'`, `'Confirm and pay'`). For `AF-2` inline account creation on `/payment`, submit email + password via `API-AUTH-SIGNUP` (exposing an inline `'I agree to the terms and conditions'` consent checkbox and optional `'Send me the latest deal alerts'` toggle required by `UC-07`) followed by `API-AUTH-SIGNIN` before calling `API-BOOKING-CREATE`. When an authenticated session is already active, allow checking `'Save card and create account for later'` (save card intent) without showing guest sign-up fields. Alternative payment tabs (`Google Pay`, `Apple pay`, `Paypal`, `Crypto`) accept a `providerToken` input mapped to `payment.providerToken`. When `Billing address is same as Passenger 1` is unchecked, present street/city/postal/country inputs for `billingAddress`. Social sign-up buttons (`'Sign up with Google'`, `'Continue with Apple'`, `'Continue with Facebook'`) and header/footer links remain design-only.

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

enum BookingStatus {
  CONFIRMED
  CANCELLED
}

enum PassengerType {
  ADULT
  MINOR
}

enum SeatClass {
  ECONOMY
  BUSINESS
}

class User <<Entity>> {
  id: UUID [1]
}

class Booking <<Entity>> {
  id: UUID [1]
  confirmationCode: String [1]
}

class BookingCancellationTerm <<Entity>> {
  id: UUID [1]
}

class PaymentInfo <<Entity>> {
  bookingId: UUID [1]
  status: PaymentStatus [1]
  providerTransactionId: String [1]
  amount: Decimal [1]
  currency: String [1]
}

class BillingAddressInputDto <<DTO>> {
  sameAsPrimaryPassenger: Boolean [1]
  addressLine1: String [0..1]
  addressLine2: String [0..1]
  city: String [0..1]
  region: String [0..1]
  postalCode: String [0..1]
  country: String [0..1]
}

class PaymentInputDto <<DTO>> {
  paymentMethod: PaymentMethod [1]
  nameOnCard: String [0..1]
  cardNumber: String [0..1]
  securityCode: String [0..1]
  expireDate: Date [0..1]
  providerToken: String [0..1]
}

class CheckoutPassengerInputDto <<DTO>> {
  passengerRef: String [1]
  passengerType: PassengerType [1]
  firstName: String [1]
  middleName: String [0..1]
  lastName: String [1]
  suffix: String [0..1]
  dateOfBirth: Date [1]
  email: String [0..1]
  phone: String [0..1]
  redressNumber: String [0..1]
  knownTravelerNumber: String [0..1]
}

class CheckoutBaggageInputDto <<DTO>> {
  passengerRef: String [1]
  departingCheckedBags: Integer [1]
  returningCheckedBags: Integer [0..1]
}

class CheckoutEmergencyContactInputDto <<DTO>> {
  usePrimaryPassenger: Boolean [1]
  firstName: String [1]
  lastName: String [1]
  email: String [1]
  phone: String [1]
}

class CheckoutSeatAssignmentInputDto <<DTO>> {
  passengerRef: String [1]
  flightId: UUID [1]
  seatId: UUID [1]
}

class MakePaymentDto <<DTO>> {
  selectionContextKey: String [1]
  passengerContextKey: String [1]
  seatSelectionContextKey: String [1]
  type: Boolean [1]
  departingFlightId: UUID [1]
  returningFlightId: UUID [0..1]
  primaryPassengerRef: String [1]
  passengers: CheckoutPassengerInputDto [1..*]
  baggage: CheckoutBaggageInputDto [1..*]
  emergencyContact: CheckoutEmergencyContactInputDto [1]
  seatAssignments: CheckoutSeatAssignmentInputDto [1..*]
  payment: PaymentInputDto [1]
  billingAddress: BillingAddressInputDto [1]
}

class CheckoutContextDto <<DTO>> {
  selectionContextKey: String [1]
  passengerContextKey: String [1]
  seatSelectionContextKey: String [1]
  type: Boolean [1]
  departingFlightId: UUID [1]
  returningFlightId: UUID [0..1]
  passengers: CheckoutPassengerInputDto [1..*]
  baggage: CheckoutBaggageInputDto [1..*]
  emergencyContact: CheckoutEmergencyContactInputDto [1]
  seatAssignments: CheckoutSeatAssignmentInputDto [1..*]
  totalUpgradeAmount: Decimal [1]
}

class BookingFlightSummaryDto <<DTO>> {
  flightId: UUID [1]
  fromCity: String [1]
  toCity: String [1]
  airlineName: String [1]
  date: DateTime [1]
  arrivalAt: DateTime [1]
}

class BookingPassengerSummaryDto <<DTO>> {
  passengerRef: String [1]
  firstName: String [1]
  lastName: String [1]
}

class BookingSeatSummaryDto <<DTO>> {
  passengerRef: String [1]
  flightId: UUID [1]
  seatNumber: String [1]
  seatClass: SeatClass [1]
}

class BookingConfirmationDto <<DTO>> {
  bookingId: UUID [1]
  confirmationCode: String [1]
  status: BookingStatus [1]
  userId: UUID [0..1]
  paymentMethod: PaymentMethod [1]
  paymentStatus: PaymentStatus [1]
  paymentAccountDisplay: String [0..1]
  departingFlight: BookingFlightSummaryDto [1]
  returningFlight: BookingFlightSummaryDto [0..1]
  passengers: BookingPassengerSummaryDto [1..*]
  seatAssignments: BookingSeatSummaryDto [1..*]
  flightSubtotal: Decimal [1]
  taxesAndFees: Decimal [1]
  baggageFees: Decimal [1]
  upgradeFees: Decimal [1]
  total: Decimal [1]
  currency: String [1]
  createdAt: DateTime [1]
}

class MakePaymentResponseDto <<DTO>> {
  success: Boolean [1]
  data: BookingConfirmationDto [0..1]
}

class MakePaymentService <<Service>> {
  canSubmit(dto: MakePaymentDto, currentUserId: UUID [0..1]): Boolean
  makePayment(dto: MakePaymentDto, currentUserId: UUID [0..1], idempotencyKey: String): MakePaymentResponseDto
  checkoutContextFor(seatSelectionContextKey: String): CheckoutContextDto [0..1] {query}
  hasConsistentCheckoutLineage(context: CheckoutContextDto): Boolean {query}
  isPaymentCardNumber(cardNumber: String): Boolean {query}
  isCardSecurityCode(securityCode: String): Boolean {query}
  isFutureCardExpiry(expireDate: Date): Boolean {query}
  isBillingAddressValid(address: BillingAddressInputDto, context: CheckoutContextDto): Boolean {query}
  isCheckoutInventoryAvailable(context: CheckoutContextDto): Boolean {query}
  baggageFeeTotal(context: CheckoutContextDto): Decimal {query}
  isCompleteBookingGraph(bookingId: UUID, context: CheckoutContextDto): Boolean {query}
}

MakePaymentDto "1" *-- "1..*" CheckoutPassengerInputDto : passengers
MakePaymentDto "1" *-- "1..*" CheckoutBaggageInputDto : baggage
MakePaymentDto "1" *-- "1" CheckoutEmergencyContactInputDto : emergency contact
MakePaymentDto "1" *-- "1..*" CheckoutSeatAssignmentInputDto : seat assignments
MakePaymentDto "1" *-- "1" PaymentInputDto : payment
MakePaymentDto "1" *-- "1" BillingAddressInputDto : billing address
MakePaymentDto ..> CheckoutContextDto : resolves
BookingConfirmationDto "1" *-- "1" BookingFlightSummaryDto : departing
BookingConfirmationDto "1" *-- "0..1" BookingFlightSummaryDto : returning
BookingConfirmationDto "1" *-- "1..*" BookingPassengerSummaryDto : passengers
BookingConfirmationDto "1" *-- "1..*" BookingSeatSummaryDto : seat assignments
MakePaymentResponseDto "1" *-- "0..1" BookingConfirmationDto : data
MakePaymentService ..> MakePaymentDto
MakePaymentService ..> MakePaymentResponseDto
MakePaymentService ..> CheckoutContextDto
PaymentInfo --> "1" PaymentStatus : status
PaymentInputDto --> "1" PaymentMethod : paymentMethod
BookingConfirmationDto --> "1" PaymentMethod : paymentMethod
BookingConfirmationDto --> "1" BookingStatus : status
BookingConfirmationDto --> "1" PaymentStatus : paymentStatus

@enduml
~~~
