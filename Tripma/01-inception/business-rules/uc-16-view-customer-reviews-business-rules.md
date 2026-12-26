---
artifact_type: business-rule-specification
status: Frozen
uc_id: UC-16
uc_name: "View Customer Reviews"
---

# UC-16: View Customer Reviews

## Business Rules

The following rules are authoritative for Prompt E. OCL is preserved where applicable; pagination and non-OCL constraints remain authoritative natural-language requirements.

### OCL Utility Definitions

- `trim(value : String) : String` — Returns `value` with leading and trailing whitespace removed.
- `hasDisallowedControlChars(value : String) : Boolean` — Returns whether `value` contains NUL or disallowed non-whitespace ASCII control characters.
- `isValidUtcIsoTimestamp(timestamp : DateTime) : Boolean` — Returns whether the timestamp is a UTC (`Z`) ISO-8601 representation without loss of precision.
- `effectiveLimit(limit : Integer) : Integer` — Returns `3`, matching the homepage review cards, when `limit` is undefined; otherwise returns the supplied positive integer.
- `cursorId(cursor : String) : UUID` — Resolves the anchor review identifier represented by a valid opaque pagination cursor, without requiring any public token encoding.
- `isStrictlyAfterCursor(review : CustomerReview, cursor : String) : Boolean` — Returns whether `review` sorts strictly after the resolved `(reviewedAt, id)` boundary of `cursor` under descending `(reviewedAt DESC, id DESC)` ordering.
- `hasMorePublishedAfter(lastReviewId : UUID) : Boolean` — Returns whether at least one additional published `CustomerReview` sorts strictly after the review identified by `lastReviewId` in the current read snapshot.

### Rule Definitions

~~~text
BR-REVIEW-001 - Public review retrieval
API-CUSTOMER-REVIEWS-LIST is available without an authenticated Tripma session.


BR-REVIEW-002 - Positive page size and blank-cursor rejection
context CustomerReviewService::listReviews(
  cursor : String,
  limit : Integer
) : CustomerReviewListResponseDto
post BR_REVIEW_002_StrictLimitAndCursor:
  ((not limit.oclIsUndefined() and limit < 1) or
   (not cursor.oclIsUndefined() and trim(cursor) = ''))
  implies
    not result.success


BR-REVIEW-003 - Published-review scope
context CustomerReviewService::listReviews(
  cursor : String,
  limit : Integer
) : CustomerReviewListResponseDto
post BR_REVIEW_003_Published:
  result.success implies
    result.data.items->forAll(item |
      CustomerReview.allInstances()->exists(review |
        review.id = item.reviewId and review.published))


BR-REVIEW-004 - Same-author multi-review preservation
context CustomerReview
inv BR_REVIEW_004_Author:
  User.allInstances()->one(user | user.id = self.userId)

context CustomerReviewService::listReviews(
  cursor : String,
  limit : Integer
) : CustomerReviewListResponseDto
post BR_REVIEW_004_SameAuthorPreserved:
  result.success implies
    result.data.items->forAll(item |
      let review : CustomerReview = CustomerReview.allInstances()->any(r |
            r.id = item.reviewId)
      in
        User.allInstances()->one(user | user.id = review.userId))
Technical constraints:
Distinct published reviews remain separate even when they share an author.


BR-REVIEW-005 - Rating range
context CustomerReview
inv BR_REVIEW_005_Rating:
  self.rating >= 1 and self.rating <= 5


BR-REVIEW-006 - Non-truncated plain-text content and control-character guard
context CustomerReview
inv BR_REVIEW_006_Content:
  not self.content.oclIsUndefined() and
  trim(self.content) <> '' and
  self.content.size() <= 2000 and
  not hasDisallowedControlChars(self.content)

context CustomerReviewService::listReviews(
  cursor : String,
  limit : Integer
) : CustomerReviewListResponseDto
post BR_REVIEW_006_UntruncatedPlainTextProjection:
  result.success implies
    result.data.items->forAll(item |
      let source : CustomerReview = CustomerReview.allInstances()->any(r |
        r.id = item.reviewId)
      in
        not source.oclIsUndefined() and
        item.content = source.content and
        item.content.size() = source.content.size())
Technical constraints:
Render review text as plain text.


BR-REVIEW-007 - Review projection and cursor stability
context CustomerReviewService::listReviews(
  cursor : String,
  limit : Integer
) : CustomerReviewListResponseDto
post BR_REVIEW_007_ProjectionAndAnchorResilience:
  result.success implies
    result.data.items->forAll(item |
      let review : CustomerReview = CustomerReview.allInstances()->any(source |
            source.id = item.reviewId),
          author : User = User.allInstances()->any(u | u.id = review.userId)
      in
        review.published and
        not author.oclIsUndefined() and
        review.rating >= 1 and review.rating <= 5 and
        item.rating = review.rating and
        item.content = review.content and
        item.reviewedAt = review.reviewedAt and
        isValidUtcIsoTimestamp(item.reviewedAt))
Technical constraints:
A valid cursor remains usable after its anchor review is no longer eligible.


BR-REVIEW-008 - Reviewer display name
context CustomerReviewService::listReviews(
  cursor : String,
  limit : Integer
) : CustomerReviewListResponseDto
post BR_REVIEW_008_DisplayName:
  result.success implies
    result.data.items->forAll(item |
      let review : CustomerReview = CustomerReview.allInstances()->any(source |
        source.id = item.reviewId),
          user : User = User.allInstances()->any(author |
        author.id = review.userId)
      in
        item.reviewerDisplayName =
          if user.displayName.oclIsUndefined() or
             trim(user.displayName) = ''
          then user.username
          else user.displayName
          endif)


BR-REVIEW-009 - Reviewer image fallback
context CustomerReviewService::listReviews(
  cursor : String,
  limit : Integer
) : CustomerReviewListResponseDto
post BR_REVIEW_009_Image:
  result.success implies
    result.data.items->forAll(item |
      let review : CustomerReview = CustomerReview.allInstances()->any(source |
        source.id = item.reviewId),
          user : User = User.allInstances()->any(author |
        author.id = review.userId)
      in
        item.reviewerImagePath =
          if user.profileImagePath.oclIsUndefined() or
             trim(user.profileImagePath) = ''
          then '/commenter.svg'
          else user.profileImagePath
          endif)


BR-REVIEW-010 - Review ordering
context CustomerReviewService::listReviews(
  cursor : String,
  limit : Integer
) : CustomerReviewListResponseDto
post BR_REVIEW_010_Order:
  result.success implies
    result.data.items =
      result.data.items->sortedBy(item | item.reviewedAt)->reverse()

BR-REVIEW-011 - Unique page boundaries and continuation
context CustomerReviewService::listReviews(
  cursor : String,
  limit : Integer
) : CustomerReviewListResponseDto
post BR_REVIEW_011_ExclusiveKeysetAndUniqueness:
  result.success implies
    result.data.items->isUnique(item | item.reviewId) and
    result.data.items->size() <= effectiveLimit(limit) and
    (not cursor.oclIsUndefined() implies
      result.data.items->forAll(item |
        item.reviewId <> cursorId(cursor) and
        isStrictlyAfterCursor(
          CustomerReview.allInstances()->any(r | r.id = item.reviewId),
          cursor))) and
    (if result.data.items->isEmpty()
     then result.data.nextCursor.oclIsUndefined()
     else
       (not result.data.nextCursor.oclIsUndefined()) =
         hasMorePublishedAfter(result.data.items->last().reviewId)
     endif)


BR-REVIEW-012 - Cursor continuity
context CustomerReviewService::listReviews(
  cursor : String,
  limit : Integer
) : CustomerReviewListResponseDto
post BR_REVIEW_012_CursorMatchesLastItem:
  result.success and not result.data.nextCursor.oclIsUndefined() implies
    not result.data.items->isEmpty() and
    cursorId(result.data.nextCursor) = result.data.items->last().reviewId
BR-REVIEW-013 - Empty-collection and past-tail fail-empty isolation
context CustomerReviewService::listReviews(
  cursor : String,
  limit : Integer
) : CustomerReviewListResponseDto
post BR_REVIEW_013_EmptyAndPastTail:
  (CustomerReview.allInstances()->select(review | review.published)->isEmpty() or
   (not cursor.oclIsUndefined() and
    CustomerReview.allInstances()->select(review |
      review.published and isStrictlyAfterCursor(review, cursor))->isEmpty()))
  implies
    result.success and
    result.data.items->isEmpty() and
    result.data.nextCursor.oclIsUndefined()
BR-REVIEW-014 - Public response boundary
Only public review fields are returned; private user or transaction data and unpublished review content are excluded.


BR-REVIEW-015 - Read-only retrieval without review or user mutation
context CustomerReviewService::listReviews(
  cursor : String,
  limit : Integer
) : CustomerReviewListResponseDto
post BR_REVIEW_015_ReadOnly:
  CustomerReview.allInstances() = CustomerReview.allInstances@pre and
  User.allInstances() = User.allInstances@pre


BR-REVIEW-016 - Strict tuple ordering and page continuity
context CustomerReviewService::listReviews(
  cursor : String,
  limit : Integer
) : CustomerReviewListResponseDto
post BR_REVIEW_016_TupleOrder:
  result.success implies
    result.data.items->size() <= 1 or
    Sequence{1..result.data.items->size() - 1}->forAll(index |
      let a : CustomerReviewDto = result.data.items->at(index) in
      let b : CustomerReviewDto = result.data.items->at(index + 1) in
        a.reviewedAt > b.reviewedAt or
        (a.reviewedAt = b.reviewedAt and a.reviewId > b.reviewId))
Technical constraints:
Pagination preserves every eligible review across pages.
BR-REVIEW-017 - Last-page termination
context CustomerReviewService::listReviews(
  cursor : String,
  limit : Integer
) : CustomerReviewListResponseDto
post BR_REVIEW_017_LastPageCursorNull:
  result.success and
  result.data.items->size() <
    (if limit.oclIsUndefined() then 3 else limit endif)
  implies
    result.data.nextCursor.oclIsUndefined()
BR-REVIEW-018 - Strict cursor validity and integer limit parsing
context CustomerReviewService::listReviews(
  cursor : String,
  limit : Integer
) : CustomerReviewListResponseDto
pre BR_REVIEW_018_ValidParameters:
  limit.oclIsUndefined() or limit >= 1
Technical constraints:
Invalid cursors and limits that are not positive base-10 integers return `HTTP 400`.


BR-REVIEW-019 - Published-only and non-blank reviewer projection invariant
context CustomerReviewService::listReviews(
  cursor : String,
  limit : Integer
) : CustomerReviewListResponseDto
post BR_REVIEW_019_PublishedAndReviewerProjection:
  result.success implies
    result.data.items->forAll(item |
      CustomerReview.allInstances()->one(review |
        review.id = item.reviewId and review.published) and
      not item.reviewerDisplayName.oclIsUndefined() and
      trim(item.reviewerDisplayName) <> '' and
      not item.reviewerImagePath.oclIsUndefined() and
      trim(item.reviewerImagePath) <> '')


BR-REVIEW-020 - Safe public error envelope on technical failure
Unexpected failures return HTTP 500 with the standard public error envelope (`retryable: false`) and no private or internal details.
~~~
