---
artifact_type: business-rule-specification
status: Frozen
uc_id: UC-02
uc_name: "Select Flight"
---

# UC-02: Select Flight

## Business Rules

The following rules are authoritative for Prompt E. OCL is preserved where applicable; technical or non-OCL constraints remain authoritative natural-language requirements.

### OCL Utility Definitions

None.

### Rule Definitions

~~~text
BR-SELECT-001 - Selected option belongs to the requested leg
context FlightSelectionService::select(
  state : FlightBookingState,
  leg : FlightLeg,
  flight : FlightDto
) : FlightBookingState
pre BR_SELECT_001_OptionBelongsToLeg:
  if leg = FlightLeg::DEPARTING then
    state.departingOptions->includes(flight)
  else
    state.returningOptions->includes(flight)
  endif


BR-SELECT-002 - Leg matches the trip type
context FlightSelectionService::select(
  state : FlightBookingState,
  leg : FlightLeg,
  flight : FlightDto
) : FlightBookingState
pre BR_SELECT_002_TripTypeMatches:
  flight.type = state.searchParams.type
pre BR_SELECT_002_ReturningLegSupported:
  leg = FlightLeg::RETURNING implies state.searchParams.type = true


BR-SELECT-003 - Single selection for each leg
context FlightSelectionService::select(
  state : FlightBookingState,
  leg : FlightLeg,
  flight : FlightDto
) : FlightBookingState
post BR_SELECT_003_DepartingSelection:
  leg = FlightLeg::DEPARTING implies
    result.selectedDepartingFlight = flight and
    result.selectedReturningFlight.oclIsUndefined()
post BR_SELECT_003_ReturningSelection:
  leg = FlightLeg::RETURNING implies
    result.selectedReturningFlight = flight and
    result.selectedDepartingFlight = state.selectedDepartingFlight
post BR_SELECT_003_ContextPreserved:
  result.searchContextKey = state.searchContextKey and
  result.searchParams = state.searchParams and
  result.currency = state.currency and
  result.departingOptions = state.departingOptions and
  result.returningOptions = state.returningOptions


BR-SELECT-004 - Presentation after selection
context FlightSelectionService::select(
  state : FlightBookingState,
  leg : FlightLeg,
  flight : FlightDto
) : FlightBookingState
post BR_SELECT_004_Presentation:
  result.viewState.summaryOpen = true and
  result.viewState.activeLeg =
    if leg = FlightLeg::DEPARTING and state.searchParams.type = true then
      FlightLeg::RETURNING
    else
      leg
    endif


BR-SELECT-005 - Returning-flight chronological compatibility
context FlightSelectionService::select(
  state : FlightBookingState,
  leg : FlightLeg,
  flight : FlightDto
) : FlightBookingState
pre BR_SELECT_005_DepartingSelectedFirst:
  leg = FlightLeg::RETURNING implies
    not state.selectedDepartingFlight.oclIsUndefined()
pre BR_SELECT_005_ReturnAfterOutboundArrival:
  leg = FlightLeg::RETURNING implies
    flight.date >= state.selectedDepartingFlight.arrivalAt


BR-SELECT-006 - Selected flights remain chronologically compatible
context FlightBookingState
inv BR_SELECT_006_ConsistentSelectionState:
  not selectedReturningFlight.oclIsUndefined() implies
    not selectedDepartingFlight.oclIsUndefined() and
    searchParams.type = true and
    selectedReturningFlight.date >= selectedDepartingFlight.arrivalAt
Technical constraints:
Compatibility compares normalized timezone-aware instants rather than display strings or isolated local-time components.


BR-SELECT-007 - Completion readiness
context FlightSelectionService::canContinue(
  state : FlightBookingState
) : Boolean
post BR_SELECT_007_Result:
  result =
    if state.searchParams.type = true then
      not state.selectedDepartingFlight.oclIsUndefined() and
      not state.selectedReturningFlight.oclIsUndefined() and
      state.selectedReturningFlight.date >=
        state.selectedDepartingFlight.arrivalAt
    else
      not state.selectedDepartingFlight.oclIsUndefined() and
      state.selectedReturningFlight.oclIsUndefined()
    endif


BR-SELECT-008 - Completed selection context
context FlightSelectionService::createContext(
  state : FlightBookingState
) : SelectedFlightContextDto
pre BR_SELECT_008_ReadyToCreate:
  self.canContinue(state)
post BR_SELECT_008_ContextMatchesSelection:
  not result.selectionContextKey.oclIsUndefined() and
  trim(result.selectionContextKey).size() > 0 and
  result.searchContextKey = state.searchContextKey and
  result.type = state.searchParams.type and
  result.currency = state.currency and
  result.departingFlight = state.selectedDepartingFlight and
  result.returningFlight = state.selectedReturningFlight
Technical constraints:
The completed context is written atomically before navigation; failure preserves the previous completed context and prevents navigation.


BR-SELECT-009 - Selection does not reserve inventory
Selecting a flight shall not create a booking or modify flight or seat inventory. The booking workflow rechecks the selected flights and capacity before committing a reservation.


BR-SELECT-010 - Selection summary amounts
context FlightSelectionService::summarize(
  state : FlightBookingState
) : FlightSelectionSummaryDto
post BR_SELECT_010_Subtotal:
  result.subtotalAmount =
    (if state.selectedDepartingFlight.oclIsUndefined() then 0
     else state.selectedDepartingFlight.subtotalPrice endif) +
    (if state.selectedReturningFlight.oclIsUndefined() then 0
     else state.selectedReturningFlight.subtotalPrice endif)
post BR_SELECT_010_TaxesAndFees:
  result.taxesAndFeesAmount =
    (if state.selectedDepartingFlight.oclIsUndefined() then 0
     else state.selectedDepartingFlight.taxesAndFees endif) +
    (if state.selectedReturningFlight.oclIsUndefined() then 0
     else state.selectedReturningFlight.taxesAndFees endif)
post BR_SELECT_010_Total:
  result.totalAmount = result.subtotalAmount + result.taxesAndFeesAmount


BR-SELECT-011 - Selection-summary currency
context FlightSelectionService::summarize(
  state : FlightBookingState
) : FlightSelectionSummaryDto
post BR_SELECT_011_Currency:
  result.currency = state.currency
Technical constraints:
Displayed amounts use the UC-01 response currency and its approved monetary rounding and formatting policy.


BR-SELECT-012 - Save the current selection
context FlightSelectionService::saveSelection(
  state : FlightBookingState
) : SavedFlightSelectionDto
pre BR_SELECT_012_HasSelectionToSave:
  not state.selectedDepartingFlight.oclIsUndefined() or
  not state.selectedReturningFlight.oclIsUndefined()
post BR_SELECT_012_SavedIdentity:
  result.searchContextKey = state.searchContextKey and
  result.type = state.searchParams.type and
  not result.savedAt.oclIsUndefined()
post BR_SELECT_012_SavedFlightIdentifiers:
  result.departingFlightId =
    if state.selectedDepartingFlight.oclIsUndefined() then null
    else state.selectedDepartingFlight.flightId endif and
  result.returningFlightId =
    if state.selectedReturningFlight.oclIsUndefined() then null
    else state.selectedReturningFlight.flightId endif


BR-SELECT-013 - Saved selection matches the current search
context FlightSelectionService::restoreSelection(
  state : FlightBookingState,
  saved : SavedFlightSelectionDto
) : FlightBookingState
pre BR_SELECT_013_SameSearchContext:
  saved.searchContextKey = state.searchContextKey and
  saved.type = state.searchParams.type and
  (saved.type = true or saved.returningFlightId.oclIsUndefined())


BR-SELECT-014 - Saved flights are still available
context FlightSelectionService::restoreSelection(
  state : FlightBookingState,
  saved : SavedFlightSelectionDto
) : FlightBookingState
pre BR_SELECT_014_SavedOptionsStillExist:
  (saved.departingFlightId.oclIsUndefined() or
    state.departingOptions->exists(flight |
      flight.flightId = saved.departingFlightId)) and
  (saved.returningFlightId.oclIsUndefined() or
    state.returningOptions->exists(flight |
      flight.flightId = saved.returningFlightId))


BR-SELECT-015 - Saved flight sequence remains compatible
context FlightSelectionService::restoreSelection(
  state : FlightBookingState,
  saved : SavedFlightSelectionDto
) : FlightBookingState
pre BR_SELECT_015_SavedSequenceStillValid:
  saved.returningFlightId.oclIsUndefined() or
  (not saved.departingFlightId.oclIsUndefined() and
    saved.type = true and
    state.returningOptions->any(returningFlight |
      returningFlight.flightId = saved.returningFlightId).date >=
    state.departingOptions->any(departingFlight |
      departingFlight.flightId = saved.departingFlightId).arrivalAt)
Technical constraints:
An invalid saved selection is ignored without replacing valid current state; a storage failure leaves the summary open and is retryable.


BR-SELECT-016 - Restore an eligible saved selection
context FlightSelectionService::restoreSelection(
  state : FlightBookingState,
  saved : SavedFlightSelectionDto
) : FlightBookingState
post BR_SELECT_016_RestoredSelection:
  result.selectedDepartingFlight =
    if saved.departingFlightId.oclIsUndefined() then null
    else state.departingOptions->any(flight |
      flight.flightId = saved.departingFlightId) endif and
  result.selectedReturningFlight =
    if saved.returningFlightId.oclIsUndefined() then null
    else state.returningOptions->any(flight |
      flight.flightId = saved.returningFlightId) endif and
  result.searchContextKey = state.searchContextKey and
  result.searchParams = state.searchParams and
  result.currency = state.currency


BR-SELECT-017 - Expand the current flight result presentation
context FlightSelectionService::expandResults(
  state : FlightBookingState,
  leg : FlightLeg
) : FlightBookingState
post BR_SELECT_017_RequestedLegExpanded:
  if leg = FlightLeg::DEPARTING then
    result.viewState.departingExpanded = true
  else
    result.viewState.returningExpanded = true
  endif
post BR_SELECT_017_SelectionPreserved:
  result.selectedDepartingFlight = state.selectedDepartingFlight and
  result.selectedReturningFlight = state.selectedReturningFlight
post BR_SELECT_017_OptionsPreserved:
  result.departingOptions = state.departingOptions and
  result.returningOptions = state.returningOptions
Technical constraints:
Expanding locally available results must not trigger a redundant request for options already held by the client.


BR-SELECT-018 - Selected-card and active-leg presentation
context FlightBookingState
inv BR_SELECT_018_UniqueOptionIdentifiers:
  departingOptions->isUnique(flight | flight.flightId) and
  returningOptions->isUnique(flight | flight.flightId)
inv BR_SELECT_018_SelectedOptionsRemainCanonical:
  (selectedDepartingFlight.oclIsUndefined() or
    departingOptions->includes(selectedDepartingFlight)) and
  (selectedReturningFlight.oclIsUndefined() or
    returningOptions->includes(selectedReturningFlight))
Technical constraints:
Selected-card rendering is keyed by flight identifier so replacement cannot leave more than one card marked for the same leg.
~~~
