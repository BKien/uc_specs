---
artifact_type: business-rule-specification
status: Frozen
uc_id: UC-04
uc_name: "Select Seats"
---

# UC-04: Select Seats

## Business Rules

The following rules are authoritative for Prompt E. OCL is preserved where applicable; technical or non-OCL constraints remain authoritative natural-language requirements.

### OCL Utility Definitions

None.

### Rule Definitions

~~~text
BR-SEAT-001 - Listed seats belong to the requested flight
context SeatService::listAvailableSeats(
  flightId : UUID
) : SeatListResponseDto
post BR_SEAT_001_RequestedFlight:
  result.success implies
    result.data.flightId = flightId and
    result.data.businessSeats->forAll(seat | seat.flightId = flightId) and
    result.data.economySeats->forAll(seat | seat.flightId = flightId)


BR-SEAT-002 - Only available seats are listed
context SeatService::listAvailableSeats(
  flightId : UUID
) : SeatListResponseDto
post BR_SEAT_002_AvailableSeats:
  result.success implies
    result.data.businessSeats->forAll(seat | seat.available = true) and
    result.data.economySeats->forAll(seat | seat.available = true)


BR-SEAT-003 - Seats are grouped by class
context SeatService::listAvailableSeats(
  flightId : UUID
) : SeatListResponseDto
post BR_SEAT_003_SeatClasses:
  result.success implies
    result.data.businessSeats->forAll(seat |
      seat.seatClass = SeatClass::BUSINESS) and
    result.data.economySeats->forAll(seat |
      seat.seatClass = SeatClass::ECONOMY)


BR-SEAT-004 - Seats are ordered by seat number
context SeatService::listAvailableSeats(
  flightId : UUID
) : SeatListResponseDto
post BR_SEAT_004_AscendingOrder:
  result.success implies
    isSeatNumberAscending(result.data.businessSeats) and
    isSeatNumberAscending(result.data.economySeats)
Technical constraints:
`isSeatNumberAscending` orders seats naturally by leading integer row number ascending (`1, 2, ..., 10`), then trailing seat letter(s) ascending (`A, B, ..., F`), falling back to lexicographical ascending comparison for non-numeric labels.


BR-SEAT-005 - One choice per passenger and flight
context SeatSelectionService::selectSeat(
  state : SeatSelectionState,
  passengerRef : String,
  flightLeg : FlightLeg,
  seat : SeatDto
) : SeatSelectionState
post BR_SEAT_005_SingleChoice:
  not (
    seat.seatClass = SeatClass::BUSINESS and
    state.choices->exists(choice |
      choice.passengerRef = passengerRef and
      choice.flightId = seat.flightId and
      choice.seat.seatClass = SeatClass::ECONOMY and
      choice.seat.id <> seat.id)
  ) implies
    result.choices->one(choice |
      choice.passengerRef = passengerRef and
      choice.flightId = seat.flightId)


BR-SEAT-006 - A seat cannot be shared on the same flight
context SeatSelectionState
inv BR_SEAT_006_UniqueSeatPerFlight:
  choices->isUnique(choice |
    Tuple {
      flightId : UUID = choice.flightId,
      seatId : UUID = choice.seat.id
    }
  )


BR-SEAT-007 - Business upgrade requires confirmation
context SeatSelectionService::selectSeat(
  state : SeatSelectionState,
  passengerRef : String,
  flightLeg : FlightLeg,
  seat : SeatDto
) : SeatSelectionState
post BR_SEAT_007_UpgradePending:
  (seat.seatClass = SeatClass::BUSINESS and
   state.choices->exists(choice |
     choice.passengerRef = passengerRef and
     choice.flightId = seat.flightId and
     choice.seat.seatClass = SeatClass::ECONOMY and
     choice.seat.id <> seat.id)) implies
    not result.pendingUpgrade.oclIsUndefined() and
    result.pendingUpgrade.passengerRef = passengerRef and
    result.pendingUpgrade.flightId = seat.flightId and
    result.pendingUpgrade.requestedSeat = seat and
    result.choices = state.choices


BR-SEAT-008 - Other seat changes apply immediately
context SeatSelectionService::selectSeat(
  state : SeatSelectionState,
  passengerRef : String,
  flightLeg : FlightLeg,
  seat : SeatDto
) : SeatSelectionState
post BR_SEAT_008_ImmediateSelection:
  not (
    seat.seatClass = SeatClass::BUSINESS and
    state.choices->exists(choice |
      choice.passengerRef = passengerRef and
      choice.flightId = seat.flightId and
      choice.seat.seatClass = SeatClass::ECONOMY and
      choice.seat.id <> seat.id)
  ) implies
    let choice : SeatChoiceDto = result.choices->any(item |
      item.passengerRef = passengerRef and
      item.flightId = seat.flightId)
    in
      choice.flightLeg = flightLeg and
      choice.seat = seat
Technical constraints:
For an immediately applied selection, `choice.upgradeAmount` equals `max(0, roundHalfUp2(seat.price - baseEconomyPrice))` where `baseEconomyPrice` is the minimum available `economySeats` price on that flight (or `0` when Economy seats have `price = 0` or no Economy seats exist, so standard Economy yields `0` and selecting a Business seat directly yields its upgrade surcharge equal to confirming an upgrade).


BR-SEAT-009 - Upgrade amount
context SeatSelectionService::selectSeat(
  state : SeatSelectionState,
  passengerRef : String,
  flightLeg : FlightLeg,
  seat : SeatDto
) : SeatSelectionState
post BR_SEAT_009_UpgradeAmount:
  (seat.seatClass = SeatClass::BUSINESS and
   state.choices->exists(choice |
     choice.passengerRef = passengerRef and
     choice.flightId = seat.flightId and
     choice.seat.seatClass = SeatClass::ECONOMY and
     choice.seat.id <> seat.id)) implies
    let currentChoice : SeatChoiceDto = state.choices->any(choice |
      choice.passengerRef = passengerRef and
      choice.flightId = seat.flightId)
    in
      result.pendingUpgrade.upgradeAmount =
        if seat.price > currentChoice.seat.price then
          seat.price - currentChoice.seat.price
        else 0 endif and
      result.pendingUpgrade.currency = seat.currency


BR-SEAT-010 - Confirm a pending upgrade
context SeatSelectionService::confirmUpgrade(
  state : SeatSelectionState
) : SeatSelectionState
pre BR_SEAT_010_UpgradeExists:
  not state.pendingUpgrade.oclIsUndefined()
post BR_SEAT_010_UpgradeApplied:
  let upgradedChoice : SeatChoiceDto = result.choices->any(choice |
    choice.passengerRef = state.pendingUpgrade.passengerRef and
    choice.flightId = state.pendingUpgrade.flightId)
  in
    upgradedChoice.seat = state.pendingUpgrade.requestedSeat and
    upgradedChoice.upgradeAmount = state.pendingUpgrade.upgradeAmount and
    result.pendingUpgrade.oclIsUndefined()
Technical constraints:
When standard Economy seats are `0.00` (base fare), `pendingUpgrade.upgradeAmount` equals `requestedSeat.price`, matching direct Business selection. If Economy seats carry a nonzero `baseEconomyPrice`, `upgradedChoice.upgradeAmount` reflects the seat surcharge relative to `baseEconomyPrice` (rounded half-up to 2 decimal places).


BR-SEAT-011 - Cancel a pending upgrade
context SeatSelectionService::cancelUpgrade(
  state : SeatSelectionState
) : SeatSelectionState
pre BR_SEAT_011_UpgradeExists:
  not state.pendingUpgrade.oclIsUndefined()
post BR_SEAT_011_SelectionPreserved:
  result.choices = state.choices and
  result.pendingUpgrade.oclIsUndefined()


BR-SEAT-012 - Required seat coverage
context SeatSelectionService::canContinue(
  state : SeatSelectionState
) : Boolean
post BR_SEAT_012_Result:
  result = hasCompleteSeatCoverage(state)


BR-SEAT-013 - Selected seats remain available
context SeatSelectionService::createContext(
  state : SeatSelectionState
) : SeatSelectionContextDto
pre BR_SEAT_013_CurrentAvailability:
  state.choices->forAll(choice |
    state.availableSeats->exists(seatList |
      seatList.flightId = choice.flightId and
      (seatList.businessSeats->union(seatList.economySeats))->exists(seat |
        seat.id = choice.seat.id and seat.available = true))
  )
Technical constraints:
Seat information must be refreshed before this precondition is evaluated; an earlier list response is not treated as a reservation.


BR-SEAT-014 - Completed seat-selection context
context SeatSelectionService::createContext(
  state : SeatSelectionState
) : SeatSelectionContextDto
pre BR_SEAT_014_ReadyToCreate:
  self.canContinue(state)
post BR_SEAT_014_Context:
  not result.seatSelectionContextKey.oclIsUndefined() and
  trim(result.seatSelectionContextKey).size() > 0 and
  result.passengerContextKey = state.inputContext.passengerContextKey and
  result.selectionContextKey = state.inputContext.selectionContextKey and
  result.choices = state.choices and
  result.totalUpgradeAmount =
    state.choices->collect(choice | choice.upgradeAmount)->sum() and
  result.currency = state.inputContext.currency and
  not result.preparedAt.oclIsUndefined()


BR-SEAT-015 - Save the current seat selection
context SeatSelectionService::saveSelection(
  state : SeatSelectionState
) : SavedSeatSelectionDto
post BR_SEAT_015_SavedSelection:
  result.passengerContextKey = state.inputContext.passengerContextKey and
  result.choices = state.choices and
  not result.savedAt.oclIsUndefined()


BR-SEAT-016 - Restore a saved seat selection
context SeatSelectionService::restoreSelection(
  state : SeatSelectionState,
  saved : SavedSeatSelectionDto
) : SeatSelectionState
pre BR_SEAT_016_CurrentPassengerContext:
  saved.passengerContextKey = state.inputContext.passengerContextKey
post BR_SEAT_016_RestoredChoices:
  result.choices = saved.choices->select(choice |
    state.availableSeats->exists(seatList |
      seatList.flightId = choice.flightId and
      (seatList.businessSeats->union(seatList.economySeats))->exists(seat |
        seat.id = choice.seat.id and seat.available = true))
  ) and
  result.pendingUpgrade.oclIsUndefined()
Technical constraints:
Saved choices must use protected, time-limited browser storage (`localStorage` key `tripma.savedSeatSelection`, valid for 24 hours from `savedAt`) and must be discarded when expired or when their passenger or flight-selection context changes (`passengerContextKey` or `selectionContextKey` mismatch).


BR-SEAT-017 - Seat selection has no reservation side effects
Selecting or preparing seats shall not create, update, or delete Booking,
PassengerInfo, SeatAssignment, Flight, or Seat records.


BR-SEAT-018 - Seat-list currency consistency
context SeatService::listAvailableSeats(
  flightId : UUID
) : SeatListResponseDto
post BR_SEAT_018_Currency:
  result.success implies
    not result.data.currency.oclIsUndefined() and
    result.data.businessSeats->forAll(seat |
      seat.currency = result.data.currency) and
    result.data.economySeats->forAll(seat |
      seat.currency = result.data.currency)
Technical constraints:
Currency uses an uppercase 3-letter ISO 4217 code matching the flight's currency (single currency within a seat list, typically `USD`), and monetary calculations (`upgradeAmount`, `totalUpgradeAmount`) use `HALF_UP` rounding to 2 decimal places (`DECIMAL(12,2)`).


BR-SEAT-019 - Eligible seat choice
context SeatSelectionService::selectSeat(
  state : SeatSelectionState,
  passengerRef : String,
  flightLeg : FlightLeg,
  seat : SeatDto
) : SeatSelectionState
pre BR_SEAT_019_EligibleChoice:
  state.inputContext.passengerRefs->includes(passengerRef) and
  (if flightLeg = FlightLeg::DEPARTING then
     seat.flightId = state.inputContext.departingFlightId
   else
     not state.inputContext.returningFlightId.oclIsUndefined() and
     seat.flightId = state.inputContext.returningFlightId
   endif) and
  state.availableSeats->exists(seatList |
    seatList.flightId = seat.flightId and
    (seatList.businessSeats->union(seatList.economySeats))->exists(candidate |
      candidate.id = seat.id and candidate.available = true))
~~~
