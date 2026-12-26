---
artifact_type: api-contract
status: Frozen
api_id: API-BOOKING-CREATE
related_uc_ids: ["UC-05", "UC-13"]
---

# API-BOOKING-CREATE: Create Booking

## General Information

### API ID

API-BOOKING-CREATE

### API Name

Create Booking

### Related Use Case IDs

- UC-05
- UC-13

### Method

POST

### Path

/api/booking

### Description

Processes a submitted Tripma checkout and returns its booking outcome.

### Authentication

Optional session

### Authorization

The current session is used when the checkout is associated with an authenticated Tripma user.

## Request Header(s)

### headers.Content-Type

Type: string; Format: MIME type; Required: Yes; Nullable: No
Trigger: Every POST request to this endpoint.
Description: Media type of the request body.
Example: "application/json"
Note: Identifies the media type of the submitted request body.
Default: application/json
Allowed values: application/json

### headers.Accept

Type: string; Format: MIME type; Required: No; Nullable: No
Trigger: When the client supplies the Accept header.
Description: Requested response media type.
Example: "application/json"
Note: Identifies the requested response media type.
Default: application/json
Allowed values: application/json

### headers.Idempotency-Key

Type: string; Format: Opaque HTTP header value; Required: Yes; Nullable: No
Trigger: Every POST request to this endpoint.
Description: Opaque command reference carried by the HTTP header.
Example: "command-example-01"
Note: Transmit the command reference as a single header value.

### headers.Cookie

Type: string; Format: HTTP Cookie; Required: No; Nullable: No
Trigger: Included when the request is associated with an authenticated Tripma session.
Description: Authenticated Tripma session cookie issued by API-AUTH-SIGNIN.
Example: "tripma_session=opaque-session-token"
Note: Carries the HttpOnly session token without exposing JWT claims in the request body or URL.

## Path Parameter(s)

None.

## Query Parameter(s)

None.

## Request Body

### selectionContextKey

Type: string; Required: Yes; Nullable: No
Trigger: Every request body sent to this endpoint.
Description: Opaque reference to the flight-selection context prepared by UC-02.
Example: "selection-example-01"

### passengerContextKey

Type: string; Required: Yes; Nullable: No
Trigger: Every request body sent to this endpoint.
Description: Opaque reference to the passenger-information context prepared by UC-03.
Example: "passenger-context-example-01"

### seatSelectionContextKey

Type: string; Required: Yes; Nullable: No
Trigger: Every request body sent to this endpoint.
Description: Opaque reference to the submitted seat-selection context prepared by UC-04.
Example: "seat-selection-example-01"

### type

Type: boolean; Required: Yes; Nullable: No
Trigger: Every request body sent to this endpoint.
Description: Trip type flag (`true` for round-trip, `false` for one-way).
Example: false

### departingFlightId

Type: string; Format: UUID; Required: Yes; Nullable: No
Trigger: Every request body sent to this endpoint.
Description: Outbound flight identifier.
Example: "955efaff-2d21-5d86-a015-541efa3d7bb5"

### returningFlightId

Type: string; Format: UUID; Required: No; Nullable: Yes
Trigger: Included when `type` is `true` for a round-trip booking.
Description: Return flight identifier.
Example: "9862aa86-635a-5236-88c8-ac4e5b22147e"

### primaryPassengerRef

Type: string; Required: Yes; Nullable: No
Trigger: Every request body sent to this endpoint.
Description: Reference of the primary adult passenger in `passengers`.
Example: "passenger_01"

### passengers

Type: array; Required: Yes; Nullable: No
Trigger: Every request body sent to this endpoint.
Description: Prepared passenger records from UC-03 (`1..9` items).
Example: [{"passengerRef": "passenger_01", "passengerType": "ADULT", "firstName": "Alex", "lastName": "Morgan", "dateOfBirth": "1990-05-14", "email": "alex@example.com", "phone": "+14155550101"}]

### passengers[].passengerRef

Type: string; Required: Yes; Nullable: No
Trigger: Every item in `passengers`.
Description: Client passenger reference.
Example: "passenger_01"

### passengers[].passengerType

Type: string; Format: enum; Required: Yes; Nullable: No
Trigger: Every item in `passengers`.
Description: Passenger age category.
Example: "ADULT"
Allowed values: ADULT, MINOR

### passengers[].firstName

Type: string; Required: Yes; Nullable: No
Trigger: Every item in `passengers`.
Description: Given name.
Example: "Alex"

### passengers[].middleName

Type: string; Required: No; Nullable: Yes
Trigger: Optional middle name.
Description: Middle name.
Example: "Lee"

### passengers[].lastName

Type: string; Required: Yes; Nullable: No
Trigger: Every item in `passengers`.
Description: Family name.
Example: "Morgan"

### passengers[].suffix

Type: string; Required: No; Nullable: Yes
Trigger: Optional name suffix.
Description: Name suffix.
Example: "Jr"

### passengers[].dateOfBirth

Type: string; Format: date; Required: Yes; Nullable: No
Trigger: Every item in `passengers`.
Description: Date of birth in `YYYY-MM-DD`.
Example: "1990-05-14"

### passengers[].email

Type: string; Format: email; Required: No; Nullable: Yes
Trigger: Required for `primaryPassengerRef`; optional for other passengers.
Description: Passenger email address.
Example: "alex@example.com"

### passengers[].phone

Type: string; Required: No; Nullable: Yes
Trigger: Required for `primaryPassengerRef`; optional for other passengers.
Description: Passenger phone number.
Example: "+14155550101"

### passengers[].redressNumber

Type: string; Required: No; Nullable: Yes
Trigger: Optional redress number.
Description: Redress number.
Example: "1234567"

### passengers[].knownTravelerNumber

Type: string; Required: No; Nullable: Yes
Trigger: Optional known traveler number.
Description: Known traveler number.
Example: "987654321"

### baggage

Type: array; Required: Yes; Nullable: No
Trigger: Every request body sent to this endpoint.
Description: Checked baggage selection per passenger (`0..2` checked bags per applicable leg).
Example: [{"passengerRef": "passenger_01", "departingCheckedBags": 1}]

### baggage[].passengerRef

Type: string; Required: Yes; Nullable: No
Trigger: Every item in `baggage`.
Description: Client passenger reference matching `passengers[].passengerRef`.
Example: "passenger_01"

### baggage[].departingCheckedBags

Type: integer; Required: Yes; Nullable: No
Trigger: Every item in `baggage`.
Description: Departing leg checked bag count (`0..2`).
Example: 1

### baggage[].returningCheckedBags

Type: integer; Required: No; Nullable: Yes
Trigger: Required when `type` is `true`; omitted or null when `type` is `false`.
Description: Returning leg checked bag count (`0..2`).
Example: 1

### emergencyContact

Type: object; Required: Yes; Nullable: No
Trigger: Every request body sent to this endpoint.
Description: Resolved emergency contact for the booking.
Example: {"usePrimaryPassenger": true, "firstName": "Alex", "lastName": "Morgan", "email": "alex@example.com", "phone": "+14155550101"}

### emergencyContact.usePrimaryPassenger

Type: boolean; Required: Yes; Nullable: No
Trigger: Every `emergencyContact` object.
Description: Whether emergency contact mirrors the primary passenger.
Example: true

### emergencyContact.firstName

Type: string; Required: Yes; Nullable: No
Trigger: Every `emergencyContact` object.
Description: Contact given name.
Example: "Alex"

### emergencyContact.lastName

Type: string; Required: Yes; Nullable: No
Trigger: Every `emergencyContact` object.
Description: Contact family name.
Example: "Morgan"

### emergencyContact.email

Type: string; Format: email; Required: Yes; Nullable: No
Trigger: Every `emergencyContact` object.
Description: Contact email address.
Example: "alex@example.com"

### emergencyContact.phone

Type: string; Required: Yes; Nullable: No
Trigger: Every `emergencyContact` object.
Description: Contact phone number.
Example: "+14155550101"

### seatAssignments

Type: array; Required: Yes; Nullable: No
Trigger: Every request body sent to this endpoint.
Description: Selected seats from UC-04 covering every `(passengerRef, flightId)` leg of the trip.
Example: [{"passengerRef": "passenger_01", "flightId": "955efaff-2d21-5d86-a015-541efa3d7bb5", "seatId": "d3b42501-3620-5a0e-9e20-1ce5b58fdca1"}]

### seatAssignments[].passengerRef

Type: string; Required: Yes; Nullable: No
Trigger: Every item in `seatAssignments`.
Description: Client passenger reference matching `passengers[].passengerRef`.
Example: "passenger_01"

### seatAssignments[].flightId

Type: string; Format: UUID; Required: Yes; Nullable: No
Trigger: Every item in `seatAssignments`.
Description: Departing or returning flight identifier.
Example: "955efaff-2d21-5d86-a015-541efa3d7bb5"

### seatAssignments[].seatId

Type: string; Format: UUID; Required: Yes; Nullable: No
Trigger: Every item in `seatAssignments`.
Description: Seat identifier from `API-SEATS-LIST` for that flight.
Example: "d3b42501-3620-5a0e-9e20-1ce5b58fdca1"

### payment

Type: object; Required: Yes; Nullable: No
Trigger: Every request body sent to this endpoint.
Description: Payment representation.
Example: {"paymentMethod": "CREDIT_CARD", "nameOnCard": "Alex Morgan", "cardNumber": "4242424242424242", "securityCode": "123", "expireDate": "2030-12-01"}

### payment.paymentMethod

Type: string; Format: enum; Required: Yes; Nullable: No
Trigger: When the containing payment object or array item is supplied in the request body.
Description: Public payment method value.
Example: "CREDIT_CARD"
Allowed values: CREDIT_CARD, GOOGLE_PAY, APPLE_PAY, PAYPAL, CRYPTO

### payment.nameOnCard

Type: string; Required: No; Nullable: Yes
Trigger: When the client includes this optional property in the containing payment object or array item.
Description: Cardholder display name.
Example: "Alex Morgan"

### payment.cardNumber

Type: string; Required: No; Nullable: Yes
Trigger: When the client includes this optional property in the containing payment object or array item.
Description: Card number submitted through this declared payment field.
Example: "4242424242424242"

### payment.securityCode

Type: string; Required: No; Nullable: Yes
Trigger: When the client includes this optional property in the containing payment object or array item.
Description: Card security code submitted through this declared payment field.
Example: "123"

### payment.expireDate

Type: string; Format: date; Required: No; Nullable: Yes
Trigger: When the client includes this optional property in the containing payment object or array item.
Description: Payment-card expiry date in the declared wire format.
Example: "2030-12-01"

### payment.providerToken

Type: string; Format: opaque token; Required: No; Nullable: Yes
Trigger: When the client includes this optional property in the containing payment object or array item.
Description: Opaque payment-provider token.
Example: "provider-token-example-01"

### billingAddress

Type: object; Required: Yes; Nullable: No
Trigger: Every request body sent to this endpoint.
Description: Submitted billing address.
Example: {"sameAsPrimaryPassenger": true}

### billingAddress.sameAsPrimaryPassenger

Type: boolean; Required: Yes; Nullable: No
Trigger: When the containing billingAddress object or array item is supplied in the request body.
Description: Client flag selecting the primary passenger address.
Example: true

### billingAddress.addressLine1

Type: string; Required: No; Nullable: Yes
Trigger: When the client includes this optional property in the containing billingAddress object or array item.
Description: First street address line.
Example: "123 Example Street"

### billingAddress.addressLine2

Type: string; Required: No; Nullable: Yes
Trigger: When the client includes this optional property in the containing billingAddress object or array item.
Description: Additional street address line.
Example: "Apartment 4"

### billingAddress.city

Type: string; Required: No; Nullable: Yes
Trigger: When the client includes this optional property in the containing billingAddress object or array item.
Description: City display label.
Example: "San Francisco"

### billingAddress.region

Type: string; Required: No; Nullable: Yes
Trigger: When the client includes this optional property in the containing billingAddress object or array item.
Description: Region or state label.
Example: "California"

### billingAddress.postalCode

Type: string; Required: No; Nullable: Yes
Trigger: When the client includes this optional property in the containing billingAddress object or array item.
Description: Postal code.
Example: "94103"

### billingAddress.country

Type: string; Required: No; Nullable: Yes
Trigger: When the client includes this optional property in the containing billingAddress object or array item.
Description: Country label.
Example: "United States"

## Success Response — HTTP 201

### success

Type: boolean; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response.
Description: Indicates whether the HTTP operation completed successfully.
Example: true

### message

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response.
Description: Human-readable operation outcome summary.
Example: "Request completed successfully."

### data

Type: object; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response.
Description: Endpoint-specific response payload.
Example: {"bookingId": "6ca91d4e-4bc3-515b-86f9-8930c7b1a1e3", "confirmationCode": "TRP7K2M9Q4X8", "status": "CONFIRMED", "paymentMethod": "CREDIT_CARD", "paymentStatus": "COMPLETED", "paymentAccountDisplay": "Card ending in 4242", "departingFlight": {"flightId": "955efaff-2d21-5d86-a015-541efa3d7bb5", "fromCity": "San Francisco", "toCity": "Tokyo", "airlineName": "Example Air", "date": "2026-10-10T09:00:00Z", "arrivalAt": "2026-10-10T20:30:00Z"}, "passengers": [{"passengerRef": "passenger_01", "firstName": "Alex", "lastName": "Morgan"}], "seatAssignments": [{"passengerRef": "passenger_01", "flightId": "955efaff-2d21-5d86-a015-541efa3d7bb5", "seatNumber": "12A", "seatClass": "ECONOMY"}], "flightSubtotal": 250, "taxesAndFees": 25, "baggageFees": 15, "upgradeFees": 10, "total": 300, "currency": "USD", "createdAt": "2026-10-07T09:00:00Z"}

### data.bookingId

Type: string; Format: UUID; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data object or array item is present and non-null.
Description: Booking identifier.
Example: "6ca91d4e-4bc3-515b-86f9-8930c7b1a1e3"

### data.confirmationCode

Type: string; Format: 12-character alphanumeric string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data object or array item is present and non-null.
Description: 12-character booking confirmation access code.
Example: "TRP7K2M9Q4X8"

### data.status

Type: string; Format: enum; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data object or array item is present and non-null.
Description: Public booking state.
Example: "CONFIRMED"
Allowed values: CONFIRMED

### data.userId

Type: string; Format: UUID; Required: No; Nullable: Yes
Trigger: Included in the HTTP 201 success response when the containing data object or array item is present and non-null and this optional property is returned.
Description: User identifier.
Example: "50b4d91a-7924-59fe-8d7a-8d6f2f4ca0d4"

### data.paymentMethod

Type: string; Format: enum; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data object or array item is present and non-null.
Description: Public payment method value.
Example: "CREDIT_CARD"
Allowed values: CREDIT_CARD, GOOGLE_PAY, APPLE_PAY, PAYPAL, CRYPTO

### data.paymentStatus

Type: string; Format: enum; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data object or array item is present and non-null.
Description: Public payment state.
Example: "COMPLETED"
Allowed values: PENDING, AUTHORIZED, DECLINED, COMPLETED, FAILED

### data.paymentAccountDisplay

Type: string; Required: No; Nullable: Yes
Trigger: Included in the HTTP 201 success response when the containing data object or array item is present and non-null and this optional property is returned.
Description: Payment account display summary.
Example: "Card ending in 4242"

### data.departingFlight

Type: object; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data object or array item is present and non-null.
Description: Outbound flight representation.
Example: {"flightId": "955efaff-2d21-5d86-a015-541efa3d7bb5", "fromCity": "San Francisco", "toCity": "Tokyo", "airlineName": "Example Air", "date": "2026-10-10T09:00:00Z", "arrivalAt": "2026-10-10T20:30:00Z"}

### data.departingFlight.flightId

Type: string; Format: UUID; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data.departingFlight object or array item is present and non-null.
Description: Flight identifier.
Example: "955efaff-2d21-5d86-a015-541efa3d7bb5"

### data.departingFlight.fromCity

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data.departingFlight object or array item is present and non-null.
Description: Departure city label.
Example: "San Francisco"

### data.departingFlight.toCity

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data.departingFlight object or array item is present and non-null.
Description: Arrival city label.
Example: "Tokyo"

### data.departingFlight.airlineName

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data.departingFlight object or array item is present and non-null.
Description: Airline display name.
Example: "Example Air"

### data.departingFlight.date

Type: string; Format: ISO 8601; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data.departingFlight object or array item is present and non-null.
Description: Flight departure date-time in the declared ISO 8601 format.
Example: "2026-10-10T09:00:00Z"

### data.departingFlight.arrivalAt

Type: string; Format: ISO 8601; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data.departingFlight object or array item is present and non-null.
Description: Arrival at timestamp in the declared ISO 8601 format.
Example: "2026-10-10T20:30:00Z"

### data.returningFlight

Type: object; Required: No; Nullable: Yes
Trigger: Included in the HTTP 201 success response when the containing data object or array item is present and non-null and this optional property is returned.
Description: Return flight representation.
Example: {"flightId": "9862aa86-635a-5236-88c8-ac4e5b22147e", "fromCity": "Tokyo", "toCity": "San Francisco", "airlineName": "Example Air", "date": "2026-10-17T09:00:00Z", "arrivalAt": "2026-10-17T20:30:00Z"}

### data.returningFlight.flightId

Type: string; Format: UUID; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data.returningFlight object or array item is present and non-null.
Description: Flight identifier.
Example: "9862aa86-635a-5236-88c8-ac4e5b22147e"

### data.returningFlight.fromCity

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data.returningFlight object or array item is present and non-null.
Description: Departure city label.
Example: "Tokyo"

### data.returningFlight.toCity

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data.returningFlight object or array item is present and non-null.
Description: Arrival city label.
Example: "San Francisco"

### data.returningFlight.airlineName

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data.returningFlight object or array item is present and non-null.
Description: Airline display name.
Example: "Example Air"

### data.returningFlight.date

Type: string; Format: ISO 8601; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data.returningFlight object or array item is present and non-null.
Description: Flight departure date-time in the declared ISO 8601 format.
Example: "2026-10-17T09:00:00Z"

### data.returningFlight.arrivalAt

Type: string; Format: ISO 8601; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data.returningFlight object or array item is present and non-null.
Description: Arrival at timestamp in the declared ISO 8601 format.
Example: "2026-10-17T20:30:00Z"

### data.passengers

Type: array; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data object or array item is present and non-null.
Description: Passenger representations.
Example: [{"passengerRef": "passenger_01", "firstName": "Alex", "lastName": "Morgan"}]

### data.passengers[].passengerRef

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data.passengers[] object or array item is present and non-null.
Description: Client passenger reference.
Example: "passenger_01"

### data.passengers[].firstName

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data.passengers[] object or array item is present and non-null.
Description: Given name.
Example: "Alex"

### data.passengers[].lastName

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data.passengers[] object or array item is present and non-null.
Description: Family name.
Example: "Morgan"

### data.seatAssignments

Type: array; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data object or array item is present and non-null.
Description: Passenger seat assignment representations.
Example: [{"passengerRef": "passenger_01", "flightId": "955efaff-2d21-5d86-a015-541efa3d7bb5", "seatNumber": "12A", "seatClass": "ECONOMY"}]

### data.seatAssignments[].passengerRef

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data.seatAssignments[] object or array item is present and non-null.
Description: Client passenger reference.
Example: "passenger_01"

### data.seatAssignments[].flightId

Type: string; Format: UUID; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data.seatAssignments[] object or array item is present and non-null.
Description: Flight identifier.
Example: "955efaff-2d21-5d86-a015-541efa3d7bb5"

### data.seatAssignments[].seatNumber

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data.seatAssignments[] object or array item is present and non-null.
Description: Seat label.
Example: "12A"

### data.seatAssignments[].seatClass

Type: string; Format: enum; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data.seatAssignments[] object or array item is present and non-null.
Description: Public cabin-class value.
Example: "ECONOMY"
Allowed values: ECONOMY, BUSINESS

### data.flightSubtotal

Type: number; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data object or array item is present and non-null.
Description: Reported flight subtotal.
Example: 250

### data.taxesAndFees

Type: number; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data object or array item is present and non-null.
Description: Reported taxes and fees in the response currency.
Example: 25

### data.baggageFees

Type: number; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data object or array item is present and non-null.
Description: Reported baggage fees.
Example: 15

### data.upgradeFees

Type: number; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data object or array item is present and non-null.
Description: Reported cabin or seat upgrade fees.
Example: 10

### data.total

Type: number; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data object or array item is present and non-null.
Description: Reported total amount.
Example: 300

### data.currency

Type: string; Format: ISO 4217 currency code; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data object or array item is present and non-null.
Description: ISO 4217 currency code for monetary values.
Example: "USD"

### data.createdAt

Type: string; Format: ISO 8601; Required: Yes; Nullable: No
Trigger: Included in the HTTP 201 success response when the containing data object or array item is present and non-null.
Description: Created at timestamp in the declared ISO 8601 format.
Example: "2026-10-07T09:00:00Z"

## Error Response — HTTP 400

### message

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 400 error response.
Description: Public error outcome summary.
Example: "The request does not match the declared wire schema."
Note: Field of the JSON error response.

### issues

Type: array; Required: No; Nullable: No
Trigger: Included in the HTTP 400 error response when this optional field is returned.
Description: Optional array of protocol-level field issues.
Example: [{"field": "request", "code": "INVALID_FORMAT"}]
Note: Field of the JSON error response.

### issues[].field

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 400 error response when the containing issues[] object or array item is present and non-null.
Description: Request field path associated with this issue.
Example: "request"
Note: Field of the JSON error response; nested requiredness applies when its containing object or array item is present.

### issues[].code

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 400 error response when the containing issues[] object or array item is present and non-null.
Description: Public machine-readable outcome or issue code.
Example: "INVALID_FORMAT"
Note: Field of the JSON error response; nested requiredness applies when its containing object or array item is present.

## Error Response — HTTP 401

### message

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 401 error response when a supplied session cookie is invalid or expired.
Description: Public error outcome summary.
Example: "Authentication was not accepted."
Note: Field of the JSON error response.

## Error Response — HTTP 402

### message

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 402 error response when payment authorization is declined.
Description: Public error outcome summary.
Example: "Your credit card payment was rejected by your bank. Please try again and contact your bank for assistance."
Note: Field of the JSON error response.

## Error Response — HTTP 409

### message

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 409 error response.
Description: Public error outcome summary.
Example: "The request conflicts with the current operation."
Note: Field of the JSON error response.

## Error Response — HTTP 500

### message

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 500 error response.
Description: Public error outcome summary.
Example: "An unexpected server error occurred."
Note: Field of the JSON error response.

### retryable

Type: boolean; Required: Yes; Nullable: No
Trigger: Included in the HTTP 500 error response.
Description: Indicates whether the public response suggests retrying the request.
Example: false
Note: Field of the JSON error response.

## Notes

This contract consumes the flight, passenger and seat-selection context prepared by UC-02, UC-03 and UC-04. Account registration and saving a reusable payment method remain separate operations.
