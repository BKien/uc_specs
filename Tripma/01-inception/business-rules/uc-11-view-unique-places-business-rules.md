---
artifact_type: business-rule-specification
status: Frozen
uc_id: UC-11
uc_name: "View Unique Places"
---

# UC-11: View Unique Places

## Business Rules

The following rules are authoritative for Prompt E. Use OCL for constraints expressible over the existing UC model. Technical constraints cover transport, query execution, browser behavior, or cross-request effects that the model cannot express; they do not restate an OCL condition.

### OCL Utility Definitions

- `trim(value : String) : String` — Returns `value` with leading and trailing whitespace removed.
- `upper(value : String) : String` — Converts ASCII letters in `value` to uppercase.
- `roundCurrencyMinorUnit(amount : Decimal, currency : String) : Decimal` — Rounds `amount` half-up to the ISO-4217 minor-unit decimal scale when that scale is representable by the configured `DECIMAL(12,2)` storage; finer-scale currencies require a separate schema baseline.
- `isFiniteDecimal(value : Decimal) : Boolean` — Returns whether `value` is a finite decimal number rather than NaN or Infinity.
- `isSafeMediaUri(uri : String) : Boolean` — Returns whether `uri` begins with `/` (relative path) or `http://` / `https://` and excludes executable schemes or control characters.
- `hasControlOrBrokenUnicode(value : String) : Boolean` — Returns whether `value` contains NUL, disallowed ASCII control characters, or corrupted replacement characters.
- `cityOfPlace(place : UniquePlace) : City` — Returns the `City` entity matching `place.destinationCityId`.

### Rule Definitions

~~~text
BR-PLACE-001 - Active stay and active destination-city eligibility
context UniquePlaceService::listPlaces() : UniquePlacesResponseDto
post BR_PLACE_001_EligibleActiveStays:
  result.success implies
    result.data->forAll(item |
      UniquePlace.allInstances()->one(place |
        place.id = item.id and
        place.active = true and
        City.allInstances()->one(city |
          city.id = place.destinationCityId and
          city.active = true and
          not city.name.oclIsUndefined() and
          trim(city.name) <> '')))
BR-PLACE-002 - Bijective collection completeness via single-query 1-to-1 join
context UniquePlaceService::listPlaces() : UniquePlacesResponseDto
post BR_PLACE_002_CompleteUniqueCollection:
  result.success implies
    result.data->isUnique(item | item.id) and
    result.data->size() = UniquePlace.allInstances()->select(place |
      place.active = true and
      City.allInstances()->exists(city |
        city.id = place.destinationCityId and city.active = true and
        not city.name.oclIsUndefined() and trim(city.name) <> ''))->size() and
    UniquePlace.allInstances()->select(place |
      place.active = true and
      City.allInstances()->exists(city |
        city.id = place.destinationCityId and city.active = true and
        not city.name.oclIsUndefined() and trim(city.name) <> ''))->forAll(place |
      let city : City = cityOfPlace(place) in
        not city.oclIsUndefined() and
        result.data->one(item |
          item.id = place.id and
          item.city = city.name and
          item.motivation = place.motivation))
Technical constraints:
Use one parameterized join query under consistent snapshot read semantics; avoid N+1 city lookups and attributes mixed across concurrent updates.


BR-PLACE-003 - Distinct stay narrative projection
context UniquePlaceService::listPlaces() : UniquePlacesResponseDto
post BR_PLACE_003_DistinctStayProjection:
  result.success implies
    result.data->forAll(item |
      let place : UniquePlace = UniquePlace.allInstances()->any(candidate |
            candidate.id = item.id),
          city : City = cityOfPlace(place)
      in
        item.placeName = place.placeName and
        item.city = city.name and
        item.imagePath = place.imagePath and
        item.price = place.price and
        item.currency = upper(trim(place.currency)) and
        item.description = place.description and
        item.motivation = place.motivation and
        not item.placeName.oclIsUndefined() and trim(item.placeName) <> '' and
        not item.city.oclIsUndefined() and trim(item.city) <> '' and
        not item.imagePath.oclIsUndefined() and trim(item.imagePath) <> '' and
        not item.description.oclIsUndefined() and trim(item.description) <> '' and
        not item.motivation.oclIsUndefined() and trim(item.motivation) <> '')
BR-PLACE-004 - Strict public field whitelist
Technical constraints:
`UniquePlaceDto` exposes only the contracted public fields (`id`, `placeName`, `city`, `imagePath`, `price`, `currency`, `description`, `motivation`), omitting internal persistence attributes (`destinationCityId`, `active`, `displayOrder`, `createdAt`, `updatedAt`).


BR-PLACE-005 - Currency-aware minor-unit numeric price serialization
context UniquePlaceService::listPlaces() : UniquePlacesResponseDto
post BR_PLACE_005_CurrencyAwarePrice:
  result.success implies
    result.data->forAll(item |
      isFiniteDecimal(item.price) and
      item.price >= 0 and
      not item.currency.oclIsUndefined() and
      trim(item.currency).size() = 3 and
      item.currency = upper(trim(item.currency)) and
      item.price = roundCurrencyMinorUnit(item.price, item.currency))
Technical constraints:
Serialize stay `price` as a JSON number rather than a database-driver string, using exact decimal arithmetic.


BR-PLACE-006 - Deterministic ordering and relative ranking invariance
context UniquePlaceService::listPlaces() : UniquePlacesResponseDto
post BR_PLACE_006_DeterministicOrder:
  result.success implies
    result.data->size() <= 1 or
    Sequence{1..result.data->size() - 1}->forAll(index |
      let current : UniquePlace = UniquePlace.allInstances()->any(place |
            place.id = result.data->at(index).id),
          following : UniquePlace = UniquePlace.allInstances()->any(place |
            place.id = result.data->at(index + 1).id)
      in
        current.displayOrder < following.displayOrder or
        (current.displayOrder = following.displayOrder and
         current.id < following.id))


BR-PLACE-007 - Empty collection handling without hardcoded fallback stays
context UniquePlaceService::listPlaces() : UniquePlacesResponseDto
post BR_PLACE_007_EmptyCollection:
  UniquePlace.allInstances()->select(place |
    place.active = true and
    City.allInstances()->exists(city |
      city.id = place.destinationCityId and city.active = true and
      not city.name.oclIsUndefined() and trim(city.name) <> ''))->isEmpty()
  implies
    result.success and result.data->isEmpty()
Technical constraints:
Use `HTTP 200` rather than `HTTP 404` for this successful empty result. The frontend must render an empty state without hardcoded placeholder cards.


BR-PLACE-008 - Synchronized dual client-local expansion controls
context UniquePlacesResponseDto
def: previewPlaces : Sequence(UniquePlaceDto) =
  if self.data->size() <= 3 then self.data
  else self.data->subSequence(1, 3) endif
Technical constraints:
On frame `741:18830`, render the three-card preview row with `motivation`, highlighted `city`, and `description`. Both `'All'` and `'Explore more stays'` toggle between `previewPlaces` and the same response's full `data` without another list request. Keep both controls keyboard-operable with the same announced expanded state; focus remains on an operable control after either action.


BR-PLACE-009 - Graceful layout and control behavior for small collections
context UniquePlacesResponseDto
def: hasMorePlaces : Boolean = self.data->size() > 3
Technical constraints:
When `hasMorePlaces` is false, hide the expansion controls and render the available cards without empty grid placeholders.


BR-PLACE-010 - Live catalog freshness across activation and content updates
Technical constraints:
`API-UNIQUE-PLACES-LIST` must reflect database changes to `UniquePlace.active`, `City.active`, `motivation`, `description`, `displayOrder`, or `price` on subsequent requests without serving stale statically cached stay collections.


BR-PLACE-011 - Multilingual Unicode preservation and safe media URI
context UniquePlaceService::listPlaces() : UniquePlacesResponseDto
post BR_PLACE_011_UnicodeAndSafeMedia:
  result.success implies
    result.data->forAll(item |
      isSafeMediaUri(item.imagePath) and
      not hasControlOrBrokenUnicode(item.placeName) and
      not hasControlOrBrokenUnicode(item.city) and
      not hasControlOrBrokenUnicode(item.motivation) and
      not hasControlOrBrokenUnicode(item.description))
Technical constraints:
Render `placeName`, `city`, `motivation`, and `description` as plain text without corrupting Unicode, internal whitespace, or diacritics, displaying HTML entities instead of characters, or truncating inside a word.


BR-PLACE-012 - Public stateless and read-only retrieval
context UniquePlaceService::listPlaces() : UniquePlacesResponseDto
post BR_PLACE_012_EntityIdentityUnchanged:
  UniquePlace.allInstances()->collect(place | place.id)->asSet() =
    UniquePlace.allInstances@pre->collect(place | place.id)->asSet() and
  City.allInstances()->collect(city | city.id)->asSet() =
    City.allInstances@pre->collect(city | city.id)->asSet()
Technical constraints:
`API-UNIQUE-PLACES-LIST` requires no `tripma_session`, changes no `City` or `UniquePlace` attributes, sets no session cookies, and ignores unsolicited query parameters.


BR-PLACE-013 - Failure atomicity, zero partial-array emission, and isolated homepage error state
context UniquePlaceService::listPlaces() : UniquePlacesResponseDto
post BR_PLACE_013_EmptyOnFailure:
  not result.success implies
    result.data->isEmpty()
Technical constraints:
On any query, join, or projection failure, fail the request rather than skipping an eligible row. For unexpected failure (`HTTP 500`), return `{ message, retryable: false }` without exposing SQL statements, stack traces, or internal table names. Show an error state within the unique-places section without disturbing surrounding sections. A visitor retry makes a fresh request; on success, replace the error with the new server-ordered collection without stale or duplicated cards.


BR-PLACE-014 - Currency-accurate stay price presentation
context UniquePlaceService::listPlaces() : UniquePlacesResponseDto
post BR_PLACE_014_PriceCurrencyPairing:
  result.success implies
    result.data->forAll(item |
      UniquePlace.allInstances()->one(place |
        place.id = item.id and
        item.price = place.price and
        item.currency = upper(trim(place.currency))))
Technical constraints:
Format each visible card's amount to its currency's supported minor-unit scale without binary floating-point rounding. The USD display may use the `$` symbol shown in frame `741:18830`; a non-USD price must not silently inherit that symbol. Preview, expanded, and recovered-after-retry views must present the same monetary value for the same returned stay.


BR-PLACE-015 - Per-card media failure isolation and accessible identity
Technical constraints:
If one returned stay's `imagePath` is safe but its image cannot be loaded by the browser, keep that stay in its server-ordered position and keep its `placeName`, `city`, `motivation`, `description`, and price readable in the existing card layout. Show a non-interactive fallback in the image area without substituting another stay's photograph or turning a single image failure into a section-level error. For loaded images, provide alternative text identifying the represented stay using its own place and city; the fallback must not leave a misleading or broken image announcement for assistive technology.
~~~
