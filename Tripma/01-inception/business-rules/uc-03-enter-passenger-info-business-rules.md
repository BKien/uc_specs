---
artifact_type: business-rule-specification
status: Frozen
uc_id: UC-03
uc_name: "Enter Passenger Information"
---

# UC-03: Enter Passenger Information

## Business Rules

The following rules are authoritative for Prompt E. OCL is preserved where applicable; technical or non-OCL constraints remain authoritative natural-language requirements.

### OCL Utility Definitions

None.

### Rule Definitions

~~~text
BR-PASS-001 - Current trip context
context PassengerInformationService::prepare(
  tripContext : PassengerTripContextDto,
  form : PassengerFormDto
) : PreparedPassengerContextDto
pre BR_PASS_001_CurrentSelection:
  form.selectionContextKey =
    tripContext.selectedFlights.selectionContextKey

pre BR_PASS_001_TripTypeConsistent:
  tripContext.searchParams.type = tripContext.selectedFlights.type


BR-PASS-002 - Passenger coverage
context PassengerInformationService::prepare(
  tripContext : PassengerTripContextDto,
  form : PassengerFormDto
) : PreparedPassengerContextDto
pre BR_PASS_002_PassengerCount:
  form.passengers->size() =
    tripContext.searchParams.adults + tripContext.searchParams.minors

pre BR_PASS_002_PassengerTypesMatchSearch:
  form.passengers->select(p |
    p.passengerType = PassengerType::ADULT)->size() =
      tripContext.searchParams.adults and
  form.passengers->select(p |
    p.passengerType = PassengerType::MINOR)->size() =
      tripContext.searchParams.minors


BR-PASS-003 - Unique passenger references
context PassengerInformationService::prepare(
  tripContext : PassengerTripContextDto,
  form : PassengerFormDto
) : PreparedPassengerContextDto
pre BR_PASS_003_UniqueReferences:
  form.passengers->isUnique(p | p.passengerRef)


BR-PASS-004 - Primary passenger
context PassengerInformationService::prepare(
  tripContext : PassengerTripContextDto,
  form : PassengerFormDto
) : PreparedPassengerContextDto
pre BR_PASS_004_PrimaryPassenger:
  form.passengers->one(passenger |
    passenger.passengerRef = form.primaryPassengerRef and
    passenger.passengerType = PassengerType::ADULT)


BR-PASS-005 - Required passenger information
context PassengerInformationService::prepare(
  tripContext : PassengerTripContextDto,
  form : PassengerFormDto
) : PreparedPassengerContextDto
pre BR_PASS_005_RequiredValues:
  form.passengers->forAll(passenger |
    not passenger.passengerRef.oclIsUndefined() and
    trim(passenger.passengerRef).size() > 0 and
    not passenger.firstName.oclIsUndefined() and
    trim(passenger.firstName).size() > 0 and
    not passenger.lastName.oclIsUndefined() and
    trim(passenger.lastName).size() > 0 and
    not passenger.dateOfBirth.oclIsUndefined()
  )


BR-PASS-006 - Date of birth precedes departure
context PassengerInformationService::prepare(
  tripContext : PassengerTripContextDto,
  form : PassengerFormDto
) : PreparedPassengerContextDto
pre BR_PASS_006_BirthDatesPrecedeDeparture:
  let departureDate : Date = localDate(
        tripContext.selectedFlights.departingFlight.date,
        timeZoneForCity(
          tripContext.selectedFlights.departingFlight.fromCity
        )
      )
  in
    form.passengers->forAll(passenger |
      passenger.dateOfBirth < departureDate)


BR-PASS-007 - Passenger type matches age at departure
context PassengerInformationService::prepare(
  tripContext : PassengerTripContextDto,
  form : PassengerFormDto
) : PreparedPassengerContextDto
pre BR_PASS_007_PassengerTypesMatchAgeOnDeparture:
  let departureDate : Date = localDate(
        tripContext.selectedFlights.departingFlight.date,
        timeZoneForCity(
          tripContext.selectedFlights.departingFlight.fromCity
        )
      )
  in
    form.passengers->forAll(passenger |
      let age : Integer = ageOn(passenger.dateOfBirth, departureDate)
      in
      (passenger.passengerType = PassengerType::ADULT implies age >= 18) and
      (passenger.passengerType = PassengerType::MINOR implies age < 18)
    )


BR-PASS-008 - Optional passenger contact information
context PassengerInformationService::prepare(
  tripContext : PassengerTripContextDto,
  form : PassengerFormDto
) : PreparedPassengerContextDto
pre BR_PASS_008_PassengerChannelsWhenPresent:
  form.passengers->forAll(passenger |
    (passenger.email.oclIsUndefined() or
      isEmail(lower(trim(passenger.email)))) and
    (passenger.phone.oclIsUndefined() or
      isPhone(trim(passenger.phone)))
  )


BR-PASS-009 - Emergency contact
context PassengerInformationService::prepare(
  tripContext : PassengerTripContextDto,
  form : PassengerFormDto
) : PreparedPassengerContextDto
pre BR_PASS_009_ContactSource:
  if form.emergencyContact.usePrimaryPassenger then
    let primary : PassengerInputDto = form.passengers->any(passenger |
      passenger.passengerRef = form.primaryPassengerRef)
    in
      not primary.email.oclIsUndefined() and
      isEmail(lower(trim(primary.email))) and
      not primary.phone.oclIsUndefined() and
      isPhone(trim(primary.phone))
  else
    not form.emergencyContact.firstName.oclIsUndefined() and
    trim(form.emergencyContact.firstName) <> '' and
    not form.emergencyContact.lastName.oclIsUndefined() and
    trim(form.emergencyContact.lastName) <> '' and
    not form.emergencyContact.email.oclIsUndefined() and
    isEmail(lower(trim(form.emergencyContact.email))) and
    not form.emergencyContact.phone.oclIsUndefined() and
    isPhone(trim(form.emergencyContact.phone))
  endif


BR-PASS-010 - One baggage entry per passenger
context PassengerInformationService::prepare(
  tripContext : PassengerTripContextDto,
  form : PassengerFormDto
) : PreparedPassengerContextDto
pre BR_PASS_010_OneEntryPerPassenger:
  form.baggage->size() = form.passengers->size() and
  form.baggage->isUnique(item | item.passengerRef) and
  form.baggage->forAll(item |
    form.passengers->exists(passenger |
      passenger.passengerRef = item.passengerRef))


BR-PASS-011 - Departing checked-baggage limit
context PassengerInformationService::prepare(
  tripContext : PassengerTripContextDto,
  form : PassengerFormDto
) : PreparedPassengerContextDto
pre BR_PASS_011_DepartingRange:
  form.baggage->forAll(item |
    item.departingCheckedBags >= 0 and
    item.departingCheckedBags <=
      tripContext.departingMaxCheckedBagsPerPassenger)


BR-PASS-012 - Returning checked-baggage limit
context PassengerInformationService::prepare(
  tripContext : PassengerTripContextDto,
  form : PassengerFormDto
) : PreparedPassengerContextDto
pre BR_PASS_012_ReturningRange:
  if tripContext.selectedFlights.type = true then
    not tripContext.selectedFlights.returningFlight.oclIsUndefined() and
    not tripContext.returningMaxCheckedBagsPerPassenger.oclIsUndefined() and
    form.baggage->forAll(item |
      not item.returningCheckedBags.oclIsUndefined() and
      item.returningCheckedBags >= 0 and
      item.returningCheckedBags <=
        tripContext.returningMaxCheckedBagsPerPassenger)
  else
    tripContext.selectedFlights.returningFlight.oclIsUndefined() and
    tripContext.returningMaxCheckedBagsPerPassenger.oclIsUndefined() and
    form.baggage->forAll(item |
      item.returningCheckedBags.oclIsUndefined())
  endif
Technical constraints:
The service obtains baggage limits from the authoritative selected-flight data addressed by the request; it does not accept a client-supplied baggage limit as authoritative.


BR-PASS-013 - Prepared passenger context
context PassengerInformationService::prepare(
  tripContext : PassengerTripContextDto,
  form : PassengerFormDto
) : PreparedPassengerContextDto
post BR_PASS_013_ContextIdentity:
  not result.passengerContextKey.oclIsUndefined() and
  trim(result.passengerContextKey).size() > 0 and
  result.selectionContextKey = tripContext.selectedFlights.selectionContextKey and
  result.primaryPassengerRef = form.primaryPassengerRef and
  not result.preparedAt.oclIsUndefined()

post BR_PASS_013_ContextData:
  result.passengers = normalizePassengers(form.passengers) and
  result.baggage = form.baggage and
  result.emergencyContact = emergencyContactOf(form)


BR-PASS-014 - Completion readiness
context PassengerInformationService::canContinue(
  tripContext : PassengerTripContextDto,
  form : PassengerFormDto
) : Boolean
post BR_PASS_014_Result:
  result =
    let departureDate : Date = localDate(
      tripContext.selectedFlights.departingFlight.date,
      timeZoneForCity(
        tripContext.selectedFlights.departingFlight.fromCity))
    in
    form.selectionContextKey =
      tripContext.selectedFlights.selectionContextKey and
    tripContext.searchParams.type = tripContext.selectedFlights.type and
    form.passengers->size() =
      tripContext.searchParams.adults + tripContext.searchParams.minors and
    form.passengers->select(passenger |
      passenger.passengerType = PassengerType::ADULT)->size() =
        tripContext.searchParams.adults and
    form.passengers->select(passenger |
      passenger.passengerType = PassengerType::MINOR)->size() =
        tripContext.searchParams.minors and
    form.passengers->isUnique(passenger | passenger.passengerRef) and
    form.passengers->one(passenger |
      passenger.passengerRef = form.primaryPassengerRef and
      passenger.passengerType = PassengerType::ADULT) and
    form.passengers->forAll(passenger |
      not passenger.passengerRef.oclIsUndefined() and
      trim(passenger.passengerRef) <> '' and
      not passenger.firstName.oclIsUndefined() and
      trim(passenger.firstName) <> '' and
      not passenger.lastName.oclIsUndefined() and
      trim(passenger.lastName) <> '' and
      not passenger.dateOfBirth.oclIsUndefined() and
      passenger.dateOfBirth < departureDate and
      (passenger.passengerType = PassengerType::ADULT implies
        ageOn(passenger.dateOfBirth, departureDate) >= 18) and
      (passenger.passengerType = PassengerType::MINOR implies
        ageOn(passenger.dateOfBirth, departureDate) < 18) and
      (passenger.email.oclIsUndefined() or
        isEmail(lower(trim(passenger.email)))) and
      (passenger.phone.oclIsUndefined() or
        isPhone(trim(passenger.phone)))) and
    (if form.emergencyContact.usePrimaryPassenger then
       let primary : PassengerInputDto = form.passengers->any(passenger |
         passenger.passengerRef = form.primaryPassengerRef)
       in
         not primary.email.oclIsUndefined() and
         isEmail(lower(trim(primary.email))) and
         not primary.phone.oclIsUndefined() and
         isPhone(trim(primary.phone))
     else
       not form.emergencyContact.firstName.oclIsUndefined() and
       trim(form.emergencyContact.firstName) <> '' and
       not form.emergencyContact.lastName.oclIsUndefined() and
       trim(form.emergencyContact.lastName) <> '' and
       not form.emergencyContact.email.oclIsUndefined() and
       isEmail(lower(trim(form.emergencyContact.email))) and
       not form.emergencyContact.phone.oclIsUndefined() and
       isPhone(trim(form.emergencyContact.phone))
     endif) and
    form.baggage->size() = form.passengers->size() and
    form.baggage->isUnique(item | item.passengerRef) and
    form.baggage->forAll(item |
      form.passengers->exists(passenger |
        passenger.passengerRef = item.passengerRef) and
      item.departingCheckedBags >= 0 and
      item.departingCheckedBags <=
        tripContext.departingMaxCheckedBagsPerPassenger) and
    (if tripContext.selectedFlights.type = true then
       not tripContext.selectedFlights.returningFlight.oclIsUndefined() and
       not tripContext.returningMaxCheckedBagsPerPassenger.oclIsUndefined() and
       form.baggage->forAll(item |
         not item.returningCheckedBags.oclIsUndefined() and
         item.returningCheckedBags >= 0 and
         item.returningCheckedBags <=
           tripContext.returningMaxCheckedBagsPerPassenger)
     else
       tripContext.selectedFlights.returningFlight.oclIsUndefined() and
       tripContext.returningMaxCheckedBagsPerPassenger.oclIsUndefined() and
       form.baggage->forAll(item |
         item.returningCheckedBags.oclIsUndefined())
     endif)


BR-PASS-015 - Save the current passenger form
context PassengerInformationService::saveForm(
  tripContext : PassengerTripContextDto,
  form : PassengerFormDto
) : SavedPassengerFormDto
pre BR_PASS_015_CurrentContextToSave:
  form.selectionContextKey = tripContext.selectedFlights.selectionContextKey
post BR_PASS_015_SavedForm:
  result.selectionContextKey = tripContext.selectedFlights.selectionContextKey and
  result.form = form and
  not result.savedAt.oclIsUndefined()


BR-PASS-016 - Restore a saved passenger form
context PassengerInformationService::restoreForm(
  tripContext : PassengerTripContextDto,
  saved : SavedPassengerFormDto
) : PassengerFormDto
pre BR_PASS_016_SameSelectionContext:
  saved.selectionContextKey = tripContext.selectedFlights.selectionContextKey and
  saved.form.selectionContextKey = tripContext.selectedFlights.selectionContextKey
post BR_PASS_016_RestoredForm:
  result = saved.form
Technical constraints:
Saved passenger data must use protected, time-limited storage. It must be removed when the flight selection changes, the booking finishes, the visitor discards the form, or the retention period expires.
A saved form that cannot be read safely or no longer belongs to the current selection is ignored without replacing the current usable form.


BR-PASS-017 - Preparation has no persistence side effects
API-PASSENGER-INFO-PREPARE shall not create, update, or delete Booking,
PassengerInfo, EmergencyContact, PassengerBaggage, Flight, or Seat records.
Technical constraints:
Passenger information is sent only in an HTTPS request body. Query strings, URLs, analytics payloads, and application logs must not contain raw passenger or emergency-contact values.
~~~
