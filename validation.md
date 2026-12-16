# Pension Practitioner – Data Validation

Validation in this service is **structural and identity-focused, not semantic**. The service checks that the expected headers and bodies are present, binds two path parameters to strict formats (scheme reference number and journey type), and parses a few typed bodies with Play JSON `Reads`. It also checks that identifiers in the body match the authenticated enrolment for the de-authorisation endpoints. Field formats (NINO, UTR, PSTR, names, postcodes, dates) are **not** checked locally and are left to ETMP/IF. The bundled JSON Schemas are used only to *log* failures, and for subscription and deregistration that logging can never run. Many failures that are really caused by bad input (transformation errors, malformed identifiers) reach the caller as **500** instead of 400.

## Validation layers at a glance

| # | Layer | Mechanism | Where | On failure |
|---|---|---|---|---|
| 1 | Routing | Play `PathBindable` | `SchemeReferenceNumber.srnPathBindable`, `EnumPathBinder` (`JourneyType`) | 400 ErrorResponse (`"bad request, cause: REDACTED"`) |
| 2 | Body parser | `parse.json[T]` (no-ID registration), `tolerantJson` (email callback), default `AnyContent` | `RegistrationController`, `EmailResponseController`, all others | 400 (bad JSON / validation), 415 (wrong Content-Type, `parse.json[T]` only), 413 (above Play's default 100 KB memory buffer) |
| 3 | Authentication / enrolment | Auth actions | `NoEnrolmentAuthAction`, `PspAuthAction`, `PsaAuthAction` | 401 / 403. 500 if the enrolment ID fails the `PsaId`/`PspId` format |
| 4 | Scheme association | `pensions-scheme` lookup | `PsaSchemeAuthAction`, `PspSchemeAuthAction` | 403 (not associated). 400/404/500/502 (upstream problems) |
| 5 | Presence checks | `headers.get`, `body.asJson` pattern matches | Controllers | 400 ErrorResponse via `Future.failed(BadRequestException)`. Journey cache: bare 400 |
| 6 | Identity-in-body checks | `conditionalErrorResponse` | `AssociationController` | 400 / 403 text. 500 on a malformed ID |
| 7 | Typed body reads / transforms | `Organisation.reads`, `PSPSubscriptionTransformer`, `EmailEvents` format | Controllers | Organisation/subscription: **500**. Email events: 400 text |
| 8 | Normalisation | Regex strip, enum mapping, defaulting | `Organisation.reads`, transformers, `Address.reads` | — |
| 9 | Callback identifiers | AES decrypt + `PspId` + email regex (cats `ValidatedNec`) | `AuditEmailStatus` | 403 text. **500** if the email can't be decrypted |
| 10 | Outbound payload schema | `InvalidPayloadHandler` (log only) | `SubscriptionConnector.logFailures` | Never runs (see below) |
| 11 | Upstream responses | `Reads` / JSON transforms | Connectors, `SubscriptionController.canDeregisterSelf` | 500 |

## Route and path parameters

| Parameter | Rule | Code |
|---|---|---|
| `srn` (`authorise-psp`, `de-authorise-psp`, `de-authorise-psp-self`) | `^S[0-9]{10}$` | `SchemeReferenceNumber.srnPathBindable` |
| `journeyType` (`subscribePsp`, `email-status-response`) | One of `PSPSubscription`, `PSPAmendment`, `PSPDeregistration` (exact match) | `JourneyType.journeyTypePathBinder` → `EnumPathBinder` |
| `requestId` (email callback) | Any string, not validated | `EmailResponseController.retrieveStatus` |
| `email`, `pspId` (email callback) | Any string at routing time. Decrypted and validated in the action (see Inbound callbacks) | `AuditEmailStatus` |

`subscribePsp` binds `journeyType` (so an unknown value returns 400) but never uses it (`@unused`).

## Request headers

| Endpoint | Headers | Validation |
|---|---|---|
| `POST /register-with-id/individual` | `nino` | Presence only. Missing → 400 `"Bad Request with missing nino ..."`. Format not checked |
| `POST /register-with-id/organisation` | `utr` | Presence only (together with a JSON body). Format not checked |
| `POST /authorise-psp/:srn`, `/de-authorise-psp/:srn`, `/de-authorise-psp-self/:srn` | `pstr` | Presence only (together with a JSON body). Format not checked, and **not cross-checked against `srn`** |
| All authenticated endpoints | `Authorization` | Validated by the auth service |

## Request bodies

### Registration without ID (`parse.json[...]`)

| Endpoint | Reader | Required | Optional |
|---|---|---|---|
| `/register-with-no-id/individual` | `RegisterWithoutIdIndividualRequest.formats` (macro) | `firstName`, `lastName`, `address.addressLine1`, `address.addressLine2`, `address.country` | `address.addressLine3`, `addressLine4`, `postcode` |
| `/register-with-no-id/organisation` | `OrganisationRegistrant.format` (macro) | `organisation.organisationName`, `address.addressLine1`, `addressLine2`, `country` | `addressLine3`, `addressLine4`, `postcode` |

The body is parsed **before** authentication, because the action is built with a body parser. A malformed body therefore gets 400 even without a session. The error message is the bootstrap `"Json validation error ..."` text, or `"Invalid Json: ..."` with the token redacted.

**Not checked:** string lengths, character sets, postcode format (even for GB), country-code validity, or blank strings.

### Registration with ID – organisation

The body is read with `jsBody.convertTo[Organisation]` (`ValidationUtils`), which **throws** `JsResultException` inside the action. That exception isn't an `HttpException`, so `JsonErrorHandler` returns **500**.

- Required: `organisationName` (string) and `organisationType`, which must be one of `Corporate Body`, `Not Specified`, `LLP`, `Partnership` or `Unincorporated Body` (`EnumUtils.enumReads`).
- Not checked: name length, or that the name is still non-empty after sanitising.

### Registration with ID – individual

There's no body. Any body that is sent is ignored.

### Subscription (`POST /subscribePsp/:journeyType`)

- Any JSON body is accepted by `AnyContent`. A missing or non-JSON body → 400 `"Bad Request with no request body returned for PSP subscription"`.
- The body goes through `PSPSubscriptionTransformer.transformPsp`. A `JsError` is rethrown as `JsResultException` → **500**.
- Fields that are required implicitly (because the transform fails without them):

| Mode | Required paths |
|---|---|
| Both | `registrationInfo.legalStatus`, `registrationInfo.customerType`, `contactAddress.addressLine1`, `addressLine2`, `country`, `email`, `phone` |
| Creation | `existingPSP.isExistingPSP` (boolean), and `individualDetails.firstName`/`lastName` (legalStatus `Individual`) or `name` (otherwise) |
| Variation (`subscriptionType == "Variation"`) | `pspId`, and a name as above |

- **Not checked:** formats of every field, including `existingPSPId`, `pspId`, `idNumber`, `sapNumber`, email, phone and postcode. In Variation mode, `pspId` is **not checked against the caller**, because this endpoint only requires a session (see [identifiers.md](identifiers.md)).

### Deregistration (`POST /deregisterPsp-self`)

Any JSON body is forwarded unchanged. Only its presence is checked. The contract (`deregister1469.json`) expects `deregistrationDate` (`yyyy-MM-dd`, with leap-year logic), `reason` = `"1"` and an optional `reasonDescription` (≤ 35 characters, restricted character set). None of this is checked locally.

### Scheme association

| Endpoint | Checks | Result |
|---|---|---|
| `authorise-psp/:srn` | Body is JSON, `pstr` header present | Body forwarded unchanged. **No content checks** |
| `de-authorise-psp/:srn` | `initiatedIDNumber` present → else 400 `"initiatedIDNumber is not available in json body"`. It must be a string → else 400 `"... is not a string"`. `PsaId(value) == caller PsaID` → else 403 `"initiatedIDNumber authentication condition failed"` | A value that doesn't match `^[a-zA-Z]\d{7}$` makes `PsaId(...)` throw → **500** |
| `de-authorise-psp-self/:srn` | `ceaseNumber` first, then `initiatedIDNumber`, with the same presence, string and equality checks against the caller's PspID | A value that isn't 8 digits → **500** |

### Journey cache

`POST /journey-cache` accepts any JSON (`asJson`). A missing or non-JSON body → bare 400 with an empty body. There's no size limit beyond Play's parser buffer, and the `mongodb.psp-cache.maxSize` config is unused.

### Normalisation and derivation

| Input | Rule | Code |
|---|---|---|
| `organisationName` (register with ID) | Every run of characters outside `[a-zA-Z0-9- '&/]` is removed | `Organisation.reads` |
| `existingPSP.isExistingPSP` (boolean) | → `existingPSPID` `"Yes"` / `"No"` | `JsonTransformer.transformBooleanToYesNo` |
| `contactAddress.country` | `"GB"` → `nonUKAddress: "false"`, otherwise `"true"` | `PSPSubscriptionTransformer.nonUKAddress` |
| `nameChange`, `addressChange` (variation) | Default to `false` when absent | `PSPSubscriptionTransformer` |
| `subscriptionType` | `"Variation"` → variation mapping. Anything else, or absent → creation | `PSPSubscriptionTransformer.transformPsp` |
| Constant fields | `regime: "PODP"`, `declaration.pspDeclarationBox1: true` | `PSPSubscriptionTransformer` |
| No-ID registration | `acknowledgementReference` generated (32 hex characters); `isAnAgent`/`isAGroup` false; `postcode` → `postalCode`, `country` → `countryCode` | `RegisterWithoutIdIndividualRequest`, `OrganisationRegistrant` |
| Register-with-ID response address | `countryCode` or `country` accepted. A `"territory: XX"` value → `XX`. `GB` → UK address (postalCode required), otherwise international | `models.registerWithId.Address.reads` |
| Minimal details (upstream) | `psaSuspensionFlag` absent → `isPsaSuspended = false` | `MinimalDetails.reads` |

## External validation services

| Service | Request | Decision | Fail mode |
|---|---|---|---|
| `pensions-scheme` `is-psa-associated` | Headers `psaId`/`pspId` (from the enrolment) + `schemeReferenceNumber` | `true` → continue. `false` → 403 | **Fail-closed**: a non-boolean body or upstream 403 → 500. 400/404 passed through. Other 4xx as is. 5xx → 502 |
| `pensions-scheme` `list-of-schemes-self` | Header `idType: pspid` and the forwarded session | `canDeregister = no schemes or none with schemeStatus == "Open"` | Non-200 → status passed back. Unparseable 200 → 500 |

## Outbound payload validation

- **Never done before sending.** Every outbound payload is sent as built.
- `InvalidPayloadHandler.logFailures(schema)` validates a JSON value against a draft-4 schema loaded from `conf/resources/schemas` and logs each failure. The logged values are **depersonalised**: letters → `x`, digits → `9`, for keywords `enum`/`format`/`max*`/`min*`/`pattern`/`type`.
- Subscription (`pspCreateAmend.json`) and deregistration (`deregister1469.json`) call it from `SubscriptionConnector.logFailures`, but only for `Success(Right(resp))` with status 400 and `INVALID_PAYLOAD`. Because `responseToEither` turns every 400 into `Left`, **this branch is unreachable**. The only trace of an `INVALID_PAYLOAD` is a warning from `HttpResponseHelper.handleErrorResponse`.
- `minimalDetails.json` is used, but against the **inbound** IF response (see below).

| Schema file | Used? |
|---|---|
| `pspCreateAmend.json` | Referenced, never runs |
| `deregister1469.json` | Referenced, never runs |
| `minimalDetails.json` | Yes: logs failures when an IF minimal-details response fails `MinimalDetails.reads` |

## Upstream response validation

| Response | Validation | Failure result |
|---|---|---|
| DES register with ID (200) | `RegisterWithIdResponse` format (safeId, sapNumber, isAnIndividual, address, contactDetails required) | `JsResultException` → 500 |
| DES register without ID (200) | `RegisterWithoutIdResponse` (safeId, sapNumber) | 500 |
| IF subscription / deregistration / association (200) | None (body passed through) | — |
| IF get subscription details (200) | `PspDetailsTransformer.transformToUserAnswers` (requires applicationDate, subscriptionType, pspid, legalStatus, customerType, name, address lines 1–2 and country, email, telephone) | 500 |
| IF minimal details (200) | `MinimalDetails.reads` (email, rlsFlag, deceasedFlag required) + schema failure logging | `MinDetailsInvalidResponseException` → 500 |
| Cached minimal details | `MinimalDetails.defaultReads` | Treated as a cache miss: re-fetched and overwritten |
| pensions-scheme association (200) | JSON boolean | 500 |
| pensions-scheme list of schemes (200) | `ListOfSchemes` (processingDate, totalSchemesRegistered; per scheme name, referenceNumber, schemeStatus) | 500 |
| Non-200 from any upstream | `handleErrorResponse` or pass-through (see Error mapping) | — |

## Inbound callbacks

`POST /email-status-response/:journeyType/:requestId/:email/:pspId` (unauthenticated):

1. `journeyType` must bind (400 otherwise). The body is parsed with `tolerantJson` (invalid JSON → 400).
2. `pspId` is decrypted with `queryParameter.encryption` AES and wrapped in `PspId` (`^\d{8}$`), inside a `Try`. Any failure → `Malformed PSPID`.
3. `email` is decrypted **outside a `Try`**: a value that can't be decrypted throws → **500**. The decrypted value must match an RFC 5322-style regex, otherwise `Malformed Email Address`.
4. If either check fails → 403 with the messages joined by `" & "` (the errors are accumulated with `ValidatedNec`).
5. The body must be `EmailEvents`: `events[]` of `{event ∈ Sent|Delivered|PermanentBounce|Opened|Complained, detected: ISO instant}`, otherwise 400 `"Bad request received for email call back event"`. ⚠️ **Observation:** `Instant.parse` runs inside a `map` in the `Reads`, so a malformed `detected` throws `DateTimeParseException` out of `validate` instead of producing a `JsError`. Play JSON does not catch exceptions thrown inside `map`, so the caller gets **500**.
6. Events other than `Opened` are audited. `requestId` isn't validated.

## Cache / opaque stores

- **Journey cache**: any JSON value, keyed by the authenticated `externalId`, so callers can't reach another user's data.
- **Minimal-detail cache**: written only from validated IF data, keyed by the PSP ID from the enrolment.

## Error mapping summary

| Source | Exception / value | HTTP to caller |
|---|---|---|
| Path binder | `Left(...)` | 400 ErrorResponse (`"bad request, cause: REDACTED"`) |
| `parse.json[T]` | Invalid JSON / JsError / wrong content type | 400 / 400 / 415 |
| Controller presence check | `Future.failed(BadRequestException)` | 400 ErrorResponse with the message |
| Journey-cache save without JSON | `BadRequest` | 400, empty body |
| Auth: no session or other `AuthorisationException` | recovered | 401 text `"Failed to authorise user: ..."` |
| Auth: `InsufficientEnrolments` / missing identifier | recovered | 403 text |
| Auth: no externalId | `CredIdNotFoundFromAuth` (no-enrolment guard) / `RuntimeException` (PSA/PSP guards) | 401 / 500 |
| `PsaId(...)` / `PspId(...)` on a bad value | `IllegalArgumentException` | 500 |
| Typed reads / transforms that throw | `JsResultException`, `MinDetailsInvalidResponseException`, `InternalServerException` (association) | 500 |
| Association check `false` | `Forbidden` | 403 text |
| Upstream 400 / 403 / 404 (`handleErrorResponse`) | `BadRequest`/`Forbidden`/`NotFoundException` → `ErrorHandler.result` | Same status, upstream body (application/json if the message regex matched) |
| Upstream other 4xx | `UpstreamErrorResponse(reportAs = status)` | Same status, ErrorResponse |
| Upstream 5xx | `UpstreamErrorResponse(reportAs = 502)` | 502 ErrorResponse |
| Upstream 1xx/2xx/3xx other than 200 | `UnrecognisedHttpResponseException` | 500 |
| IF subscription 403 with `ACTIVE_PSPID` | treated as `Right` | 403 with upstream body |
| IF get details / minimal details, pensions-scheme list (non-200) | `Left(HttpResponse)` → `HttpResponseHelper.result` | Same status and body, **including 5xx** (not 502) |
| Association check 403 / non-boolean | `recoverFromError` → plain `Exception` | 500 |

## Recommendations

1. Map `JsResultException` from `convertTo[Organisation]` and from the subscription transform to **400** (for example, use `validate` and return `BadRequest`), so input errors don't show up as 500s.
2. Validate `initiatedIDNumber`/`ceaseNumber` with `PsaId.isValid`/`PspId.isValid` before constructing the objects, to return 400 instead of 500.
3. Validate the `nino`, `utr` and `pstr` headers (formats are in the bundled schemas: NINO pattern, `^[0-9]{10}$`), and encode them as single path segments.
4. Fix `SubscriptionConnector.logFailures` to match `Success(Left(BadRequestException))` containing `INVALID_PAYLOAD`, so the schema diagnostics actually run. Alternatively, validate before sending.
5. Wrap the email decrypt in `Try` (403 rather than 500), and parse `detected` with a `Reads[Instant]` that returns `JsError`.
6. In `de-authorise-psp`, check `pstr` against the SRN, or derive it from `pensions-scheme`, instead of trusting the header.
7. Map an association-check 403 and other `HttpException`s in `recoverFromError` to their own status instead of a generic `Exception`.
8. Return pass-through bodies with the upstream `Content-Type`; currently the default is `text/plain`.
