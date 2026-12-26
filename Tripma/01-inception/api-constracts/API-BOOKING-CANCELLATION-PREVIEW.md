---
artifact_type: api-contract
status: Frozen
api_id: API-BOOKING-CANCELLATION-PREVIEW
related_uc_id: UC-14
---

# API-BOOKING-CANCELLATION-PREVIEW: Preview Booking Cancellation

## General Information

### API ID

API-BOOKING-CANCELLATION-PREVIEW

### API Name

Preview Booking Cancellation

### Related Use Case IDs

- UC-14

### Method

GET

### Path

/api/bookings/{bookingId}/cancellations/preview

### Description

Returns cancellation-preview data.

### Authentication

Optional session

### Authorization

Governed by UC-14.

## Request Header(s)

### headers.X-Confirmation-Code

Type: string; Format: Opaque HTTP header value; Required: No; Nullable: No
Trigger: When the client supplies this header.
Description: Confirmation-code header.
Example: "TRP7K2M9Q4X8"

### headers.Cookie

Type: string; Format: HTTP Cookie; Required: No; Nullable: No
Trigger: When the client supplies this header.
Description: Session cookie.
Example: "tripma_session=opaque-session-token"

## Path Parameter(s)

### path.bookingId

Type: string; Format: UUID; Required: Yes; Nullable: No
Trigger: Included in the request path.
Description: Booking identifier.
Example: "6ca91d4e-4bc3-515b-86f9-8930c7b1a1e3"

## Query Parameter(s)

None.

## Request Body

None.

## Success Response — HTTP 200

### success

Type: boolean; Required: Yes; Nullable: No
Trigger: Included in the HTTP 200 success response.
Description: Indicates whether the HTTP operation completed successfully.
Example: true

### message

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 200 success response.
Description: Human-readable operation outcome summary.
Example: "Request completed successfully."

### data

Type: object; Required: Yes; Nullable: No
Trigger: Included in the HTTP 200 success response.
Description: Endpoint-specific response payload.

### data.bookingId

Type: string; Format: UUID; Required: Yes; Nullable: No
Trigger: Included in the HTTP 200 success response when the containing data object is present.
Description: Booking identifier.
Example: "6ca91d4e-4bc3-515b-86f9-8930c7b1a1e3"

### data.policyCode

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 200 success response when the containing data object is present.
Description: Policy code.
Example: "POLICY_A"

### data.cancellationDeadlineAt

Type: string; Format: ISO 8601 UTC; Required: Yes; Nullable: No
Trigger: Included in the HTTP 200 success response when the containing data object is present.
Description: Cancellation deadline.
Example: "2026-11-01T09:00:00Z"

### data.cancellationFee

Type: number; Required: Yes; Nullable: No
Trigger: Included in the HTTP 200 success response when the containing data object is present.
Description: Cancellation fee.
Example: 12.5

### data.refundAmount

Type: number; Required: Yes; Nullable: No
Trigger: Included in the HTTP 200 success response when the containing data object is present.
Description: Refund amount.
Example: 150

### data.currency

Type: string; Format: ISO 4217 currency code; Required: Yes; Nullable: No
Trigger: Included in the HTTP 200 success response when the containing data object is present.
Description: Currency code.
Example: "USD"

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
Note: Field of the JSON error response.

### issues[].field

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 400 error response when the containing issues[] item is present.
Description: Request field path associated with this issue.
Example: "path.bookingId"
Note: Field of the JSON error response.

### issues[].code

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 400 error response when the containing issues[] item is present.
Description: Public machine-readable issue code.
Example: "INVALID_FORMAT"
Note: Field of the JSON error response.

## Error Response — HTTP 403

### message

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 403 error response.
Description: Public error outcome summary.
Example: "Access to this operation was not accepted."
Note: Field of the JSON error response.

## Error Response — HTTP 404

### message

Type: string; Required: Yes; Nullable: No
Trigger: Included in the HTTP 404 error response.
Description: Public error outcome summary.
Example: "The requested resource was not found."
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

This contract returns cancellation-preview data for UC-14.
