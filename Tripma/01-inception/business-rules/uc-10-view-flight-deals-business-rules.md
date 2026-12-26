---
artifact_type: business-rule-specification
status: Frozen
uc_id: UC-10
uc_name: "View Flight Deals"
---

# UC-10: View Flight Deals

## Business Rules

The following rules are authoritative for Prompt E. OCL is preserved where applicable; technical or non-OCL constraints remain authoritative natural-language requirements.

### OCL Utility Definitions

- `trim(value : String) : String` — Returns `value` with leading and trailing whitespace removed.
- `upper(value : String) : String` — Converts ASCII letters in `value` to uppercase.
- `isFiniteDecimal(value : Decimal) : Boolean` — Returns whether `value` is a finite decimal number rather than NaN or Infinity.
- `isSupportedCurrency(currency : String) : Boolean` — Returns whether `currency` is a current ISO-4217 code whose minor-unit scale is representable by the configured `DECIMAL(12,2)` catalog storage.
- `roundCurrencyMinorUnit(amount : Decimal, currency : String) : Decimal` — Rounds `amount` half-up to the ISO-4217 minor-unit scale when that scale is representable by the configured `DECIMAL(12,2)` storage.
- `isSafeMediaUri(uri : String) : Boolean` — Returns whether `uri` begins with `/` (relative path) or `http://` / `https://` and excludes executable schemes or control characters.
- `containsUnsafeMarkup(value : String) : Boolean` — Returns whether `value` contains disallowed script/HTML control injection payloads or control characters.

### Rule Definitions

~~~text
BR-DEAL-001 - Active deal and active destination-city eligibility
context FlightDealService::listDeals() : FlightDealsResponseDto
post BR_DEAL_001_EligibleActiveDeals:
  result.success implies
    result.data->forAll(item |
      FlightDeal.allInstances()->one(deal |
        deal.id = item.id and
        deal.active = true and
        City.allInstances()->one(city |
          city.id = deal.destinationCityId and
          city.active = true and
          not city.name.oclIsUndefined() and
          trim(city.name) <> '')))
BR-DEAL-002 - Bijective collection completeness via single-query 1-to-1 join
context FlightDealService::listDeals() : FlightDealsResponseDto
post BR_DEAL_002_CompleteUniqueCollection:
  result.success implies
    result.data->isUnique(item | item.id) and
    result.data->size() = FlightDeal.allInstances()->select(deal |
      deal.active = true and
      City.allInstances()->exists(city |
        city.id = deal.destinationCityId and city.active = true and
        not city.name.oclIsUndefined() and trim(city.name) <> ''))->size() and
    FlightDeal.allInstances()->select(deal |
      deal.active = true and
      City.allInstances()->exists(city |
        city.id = deal.destinationCityId and city.active = true and
        not city.name.oclIsUndefined() and trim(city.name) <> ''))->forAll(deal |
      result.data->one(item | item.id = deal.id))
Technical constraints:
Use one parameterized join query under consistent snapshot read semantics; avoid N+1 city lookups and attributes mixed across concurrent updates.


BR-DEAL-003 - Deterministic display ordering across sparse and tied ranks
context FlightDealService::listDeals() : FlightDealsResponseDto
post BR_DEAL_003_DeterministicOrder:
  result.success implies
    result.data->size() <= 1 or
    Sequence{1..result.data->size() - 1}->forAll(index |
      let current : FlightDeal = FlightDeal.allInstances()->any(deal |
            deal.id = result.data->at(index).id),
          following : FlightDeal = FlightDeal.allInstances()->any(deal |
            deal.id = result.data->at(index + 1).id)
      in
        current.displayOrder < following.displayOrder or
        (current.displayOrder = following.displayOrder and
         current.id < following.id))
BR-DEAL-004 - Exact deal projection and strict public field whitelist
context FlightDealService::listDeals() : FlightDealsResponseDto
post BR_DEAL_004_Projection:
  result.success implies
    result.data->forAll(item |
      let deal : FlightDeal = FlightDeal.allInstances()->any(candidate |
            candidate.id = item.id),
          city : City = City.allInstances()->any(candidate |
            candidate.id = deal.destinationCityId)
      in
        item.placeName = deal.placeName and
        item.city = city.name and
        item.imagePath = deal.imagePath and
        item.price = deal.price and
        item.currency = upper(trim(deal.currency)) and
        item.description = deal.description and
        not item.placeName.oclIsUndefined() and trim(item.placeName) <> '' and
        not item.city.oclIsUndefined() and trim(item.city) <> '' and
        not item.imagePath.oclIsUndefined() and trim(item.imagePath) <> '' and
        not item.description.oclIsUndefined() and trim(item.description) <> '')
Technical constraints:
`FlightDealDto` exposes only the contracted public fields (`id`, `placeName`, `city`, `imagePath`, `price`, `currency`, `description`), omitting internal persistence attributes (`destinationCityId`, `active`, `displayOrder`, `createdAt`, `updatedAt`).


BR-DEAL-005 - Numeric monetary serialization and ISO-4217 currency normalization
context FlightDealService::listDeals() : FlightDealsResponseDto
post BR_DEAL_005_PriceAndCurrency:
  result.success implies
    result.data->forAll(item |
      isFiniteDecimal(item.price) and
      item.price >= 0 and
      not item.currency.oclIsUndefined() and
      trim(item.currency).size() = 3 and
      item.currency = upper(trim(item.currency)) and
      isSupportedCurrency(item.currency) and
      item.price = roundCurrencyMinorUnit(item.price, item.currency))
Technical constraints:
Serialize `FlightDeal.price` as a JSON number rather than a database-driver string, using exact decimal arithmetic without floating-point drift.


BR-DEAL-006 - Empty collection handling without hardcoded fallback deals
context FlightDealService::listDeals() : FlightDealsResponseDto
post BR_DEAL_006_EmptyCollection:
  FlightDeal.allInstances()->select(deal |
    deal.active = true and
    City.allInstances()->exists(city |
      city.id = deal.destinationCityId and city.active = true and
      not city.name.oclIsUndefined() and trim(city.name) <> ''))->isEmpty()
  implies
    result.success and result.data->isEmpty()
Technical constraints:
Use `HTTP 200` rather than `HTTP 404` for this successful empty result. The frontend must render an empty flight-deals state without hardcoded placeholder cards.


BR-DEAL-007 - Homepage preview layout and client-local complete-collection toggle
Technical constraints:
Align the homepage flight-deals section with `741:18830` (previewing the leading featured slice—three cards across the first row plus the full-width featured card when available—displaying `placeName`, highlighted `city`, formatted price, and `description`). The featured card is the next item in server order; it must not be selected independently by price, insertion time, or a separate hardcoded identity. Each card's displayed amount and currency must come from that same returned deal; a non-USD deal must not silently inherit the `$` symbol shown for USD in Figma. Activating the `'All'` action toggles display of the complete already-returned collection client-locally in exact server order without issuing an additional `API-FLIGHT-DEALS-LIST` request. Returning to the preview must restore the same leading items and price labels without duplication or reordering.


BR-DEAL-008 - Graceful layout and expansion control behavior for small collections
Technical constraints:
When the returned eligible deal collection is smaller than or equal to the initial homepage preview capacity on `741:18830`, render the available cards cleanly without broken empty grid placeholders and avoid presenting a misleading non-functional `'All'` expansion state.


BR-DEAL-009 - Live catalog freshness across activation changes
context FlightDealService::listDeals() : FlightDealsResponseDto
post BR_DEAL_009_CurrentEligibleCollection:
  result.success implies
    result.data->collect(item | item.id)->asSet() =
      FlightDeal.allInstances()->select(deal |
        deal.active = true and
        City.allInstances()->exists(city |
          city.id = deal.destinationCityId and
          city.active = true and
          not city.name.oclIsUndefined() and
          trim(city.name) <> ''))->collect(deal | deal.id)->asSet()
Technical constraints:
Subsequent requests must reflect edits to `displayOrder` and `price`; do not serve a statically cached catalog.


BR-DEAL-010 - Safe media URI and verbatim Unicode text preservation
context FlightDealService::listDeals() : FlightDealsResponseDto
post BR_DEAL_010_SafeMediaAndUnicode:
  result.success implies
    result.data->forAll(item |
      isSafeMediaUri(item.imagePath) and
      not containsUnsafeMarkup(item.placeName) and
      not containsUnsafeMarkup(item.city) and
      not containsUnsafeMarkup(item.description))
Technical constraints:
Preserve international Unicode characters and diacritics (for example macrons in destination names on `741:18830`) verbatim across `placeName`, `city`, and `description` without ASCII-stripping or HTML-entity escaping corruption while rendering safely as plain text.


BR-DEAL-011 - Public stateless and read-only retrieval
context FlightDealService::listDeals() : FlightDealsResponseDto
post BR_DEAL_011_CatalogIdentityUnchanged:
  FlightDeal.allInstances()->collect(deal | deal.id)->asSet() =
    FlightDeal.allInstances()@pre->collect(deal | deal.id)->asSet() and
  City.allInstances()->collect(city | city.id)->asSet() =
    City.allInstances()@pre->collect(city | city.id)->asSet()
Technical constraints:
Calling `API-FLIGHT-DEALS-LIST` requires no `tripma_session`, makes no updates to `City` or `FlightDeal` attributes, sets no session cookies, and ignores unsolicited query parameters.


BR-DEAL-012 - Failure atomicity and zero partial-array emission
context FlightDealService::listDeals() : FlightDealsResponseDto
post BR_DEAL_012_EmptyOnFailure:
  not result.success implies
    result.data->isEmpty()
Technical constraints:
If querying, joining, or projecting any eligible `FlightDeal` or destination `City` fails, return an error rather than a successful response that silently skips broken rows.


BR-DEAL-013 - Safe public error envelope and isolated homepage error state
On unexpected database or server failure (`HTTP 500`), `FlightDealService::listDeals` returns the standard public error envelope (`{ message, retryable: false }`) without exposing SQL statements, stack traces, or internal table names, and the homepage presents a retryable error state inside the flight-deals section without breaking surrounding sections. A visitor-initiated retry makes a fresh list request; on success, replace the error state with the newly returned collection in server order, without stale or duplicated cards from the failed attempt.
~~~
