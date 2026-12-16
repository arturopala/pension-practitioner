# Pension Practitioner – External Dependencies

All outbound HTTP calls go through the platform `HttpClientV2` (bootstrap `HttpClientV2Module`, http-verbs 15.8.0). Base URLs come from `ServicesConfig.baseUrl(<service>)`, which reads `microservice.services.<service>.{protocol,host,port}`. Each connector appends a path template from the `serviceUrls.*` config block. `%s` placeholders are filled with `String.format`, and the result goes into a single `url"..."` interpolation (see the ⚠️ note on encoding in [identifiers.md](identifiers.md)). All URLs are resolved in `config.AppConfig`.

There are two families of back-office headers, both built by `connectors.HeaderUtils`:

| Header set | Used for | Headers |
|---|---|---|
| `desHeaderWithoutCorrelationId` | DES registration calls | `Environment` = `microservice.services.des-hod.env`, `Authorization` = `Bearer ` + `microservice.services.des-hod.authorizationToken`, `Content-Type: application/json` |
| `integrationFrameworkHeader()` | All IF calls | `Environment` = `microservice.services.if-hod.env`, `Authorization` = `Bearer ` + `microservice.services.if-hod.authorizationToken`, `Content-Type: application/json`, `CorrelationId` = random UUID (36 chars, with dashes), new per call |

Both env and token keys fall back to `"local"` when they're absent. `desHeader()`, which adds a 32-character correlation ID, is defined but never used.

## Overview

| # | Dependency | Type | Config key | Accessed via |
|---|---|---|---|---|
| 1 | Auth | Platform service (HTTP) | `microservice.services.auth` | `NoEnrolmentAuthAction`, `PspAuthAction`, `PsaAuthAction` (`PsaPspAuthAction` is not wired to any route) |
| 2 | DES – Registration (ETMP) | Back office (HTTP, via DES) | `microservice.services.des-hod` + `serviceUrls.register-*` | `RegistrationConnector` |
| 3 | IF – PODS pensions API (ETMP) | Back office (HTTP, via Integration Framework) | `microservice.services.if-hod` + `serviceUrls.psp-*`, `get-subscription-details`, `minimal-details` | `SubscriptionConnector`, `AssociationConnector`, `MinimalConnectorImpl` |
| 4 | pensions-scheme | MDTP microservice (HTTP) | `microservice.services.pensions-scheme` + `serviceUrls.listOfSchemes`, `checkAssociation` | `SchemeConnector` (used by `PsaSchemeAuthAction`, `PspSchemeAuthAction`, `SubscriptionController.canDeregisterSelf`) |
| 5 | MongoDB | Datastore | `mongodb.uri`, `mongodb.psp-cache.*`, `mongodb.minimal-detail.*`, `mongodb.encryption.key` | `DataCacheRepository`, `MinimalDetailsCacheRepository`, `DataEncryptor` |
| 6 | Audit (datastream) | Platform service | bootstrap `auditing.*` | `AuditServiceImpl` → `AuditConnector` |
| 7 | Email service | Inbound callback | — (the URL is registered by the frontend) | `EmailResponseController` |

## 1. Auth

- Base URL: `microservice.services.auth` (local default `localhost:8500`). Calls are made through bootstrap `AuthConnector` (`AuthModule`).
- See [Auth section](#auth) below for the guards.

## 2. DES – Registration

- Base URL: `microservice.services.des-hod`. The local default is `localhost:8202` (pensions-scheme-stubs). Env and token come from `des-hod.env` and `des-hod.authorizationToken`.
- Headers: `desHeaderWithoutCorrelationId`. The `HeaderCarrier` is a **class-level implicit** created once at construction. It carries only these static headers, with no request ID or session propagated from the inbound request.
- The no-ID calls put a 32-character hex `acknowledgementReference` (a UUID without dashes) in the **body**, generated per call.

| Operation | Method & path | Code | Notes / validation |
|---|---|---|---|
| Register individual with NINO | `POST /registration/individual/nino/{nino}` | `RegistrationConnector.registerWithIdIndividual` | Body `{regime: "PODP", requiresNameMatch: false, isAnAgent: false}`. NINO comes from the inbound `nino` header and isn't validated |
| Register organisation with UTR | `POST /registration/organisation/utr/{utr}` | `RegistrationConnector.registerWithIdOrganisation` | Body `{regime, requiresNameMatch: true, isAnAgent: false, organisation: {organisationName, organisationType}}`. UTR comes from the inbound `utr` header and isn't validated |
| Register individual without ID | `POST /registration/02.00.00/individual` | `RegistrationConnector.registrationNoIdIndividual` | Body built by `RegisterWithoutIdIndividualRequest.writesRegistrationNoIdIndividualRequest`: `regime`, `acknowledgementReference`, `isAnAgent`/`isAGroup` false, `individual{firstName,lastName}`, `address{addressLine1..4, postalCode, countryCode}`, `contactDetails {}` |
| Register organisation without ID | `POST /registration/02.00.00/organisation` | `RegistrationConnector.registrationNoIdOrganisation` | Body built by `OrganisationRegistrant.writesOrganisationRegistrantRequest`: as above, with `organisation{organisationName}` and `contactDetails` set to all nulls |

Usage notes:
- A 200 response body is parsed into `RegisterWithIdResponse` or `RegisterWithoutIdResponse`. If parsing fails, a `JsResultException` is thrown and the caller gets 500.
- Any non-200 response goes through `HttpResponseHelper.handleErrorResponse`:
  - 400, 403 and 404 become `BadRequestException`, `ForbiddenException` or `NotFoundException`. The controller returns these with the upstream body.
  - Other 4xx statuses are thrown as `UpstreamErrorResponse` with the same status.
  - 5xx statuses are thrown as `UpstreamErrorResponse` and reported as 502.
  - Anything else becomes `UnrecognisedHttpResponseException`, which returns 500.
- Audit: `RegistrationAuditService` sends `PensionSchemePractitionerRegistration` (with ID) or `PensionSchemePractitionerRegWithoutId` (without ID). The detail holds `externalId`, `pensionSchemeAdministratorType` (Individual, or the organisation type, or Organisation), `found`, `isUk`, `status`, the pretty-printed request and the response.
  - ⚠️ **Observation:** the NINO or UTR is only in the URL, so it doesn't appear in the audit detail.
  - ⚠️ **Observation:** the audit field is named `pensionSchemeAdministratorType`, even though this service registers practitioners.

## 3. IF – PODS pensions API

- Base URL: `microservice.services.if-hod`. The local default is `localhost:8202`, the same stubs host as DES. Env and token come from `if-hod.env` and `if-hod.authorizationToken`.
- Headers: `integrationFrameworkHeader()` is built freshly for each call, with a new `CorrelationId`.

| Operation | Method & path | Code | Notes / validation |
|---|---|---|---|
| PSP subscription (creation or variation) | `POST /pension-online/subscriptions/psp` | `SubscriptionConnector.pspSubscription` | Body is the output of `PSPSubscriptionTransformer.transformPsp`. 200 or (403 containing `ACTIVE_PSPID`) → `Right`. Audited with `PensionSchemePractitionerSubscription` (extended event) |
| Get subscription details | `GET /pension-online/subscriptions/psp/{pspId}` | `SubscriptionConnector.getSubscriptionDetails` | `pspId` comes from the enrolment. The 200 body is transformed by `PspDetailsTransformer.transformToUserAnswers`, and a transform failure returns 500. Non-200 responses are passed back unchanged |
| PSP deregistration | `POST /pension-online/de-registration/podp/pspid/{pspId}` | `SubscriptionConnector.pspDeregistration` | `pspId` comes from the enrolment. The body is forwarded without checks. Mapped the same way as subscription. Not audited |
| Authorise PSP on scheme | `POST /pension-online/association/pods/{pstr}` | `AssociationConnector.authorisePsp` | `pstr` comes from the inbound header. The body is forwarded as received. 200 → `Right`, otherwise `handleErrorResponse` |
| Cease PSP on scheme | `POST /pension-online/cease-scheme/pods/{pstr}` | `AssociationConnector.deAuthorisePsp` | Used by both the PSA-initiated and the PSP-self removal. Same mapping as above |
| PSP minimal details | `GET /pension-online/psa-min-details/podp/pspid/{pspId}` | `MinimalConnectorImpl.getMinimalDetails` | 200 → `MinimalDetails.reads`. If that fails, the response is checked against `/resources/schemas/minimalDetails.json` to log the failures, then `MinDetailsInvalidResponseException` is thrown (500). Non-200 responses are passed back unchanged. Audited with `GetMinDetails` |

Usage notes:
- `SubscriptionConnector.logFailures` was meant to validate the **outgoing** payload against `pspCreateAmend.json` or `deregister1469.json` when IF returns `400 INVALID_PAYLOAD`. It only matches `Success(Right(400))`, though, and `responseToEither` always turns a 400 into `Left`. ⚠️ **Observation:** this logging never runs, so both schema files are effectively unused.
- ⚠️ **Observation:** `SubscriptionConnector.responseToEither` (the `ACTIVE_PSPID` special case) is also applied to deregistration responses.
- No IF call forwards the inbound `HeaderCarrier`. Each call builds its own, so there's no `X-Request-ID` or session propagation.

## 4. pensions-scheme

- Base URL: `microservice.services.pensions-scheme` (local default `localhost:8203`).
- Auth: the inbound `HeaderCarrier` (from the request), so the user's `Authorization` bearer token is forwarded to this internal service.

| Operation | Method & path | Code | Notes / validation |
|---|---|---|---|
| Is the PSA or PSP associated with the scheme? | `GET /pensions-scheme/is-psa-associated` | `SchemeConnector.checkForAssociation` | Headers `psaId` or `pspId` (from the enrolment), `schemeReferenceNumber` (from the path) and `Content-Type`. A 200 body must be a JSON boolean, otherwise `InternalServerException`. Non-200 responses go through `handleErrorResponse` |
| List the caller's schemes | `GET /pensions-scheme/list-of-schemes-self` | `SchemeConnector.listOfSchemes` | Header `idType: pspid`. No ID is sent, so `pensions-scheme` identifies the caller from the forwarded session. A 200 body is returned as JSON and parsed as `ListOfSchemes` by the controller. Non-200 responses are passed back unchanged |

Usage notes:
- The association check is used by `PsaSchemeActionImpl` and `PspSchemeActionImpl`, which handle a `Left` with `ErrorHandler.recoverFromError`:
  - 400 and 404 are passed back as 400 and 404.
  - ⚠️ **Observation:** a 403 or a non-boolean body becomes a plain `Exception`, which returns **500**.
  - Other 4xx statuses are passed through, and 5xx statuses become 502, because they're thrown inside the `map`.
- The guard returns 403 `"PSA is not associated with pension scheme"` when the answer is `false`. The PSP guard returns the same message.
- ⚠️ **Observation:** `handleErrorResponse` hard-codes `"POST"` in the 403 message, even for this `GET`.

## 5. Datastore (MongoDB)

`hmrc-mongo` `PlayMongoRepository[JsValue]`. Database: `mongodb.uri` (local `mongodb://localhost:27017/pension-practitioner`).

| Collection | Repository | Key | Expiry | Purpose |
|---|---|---|---|---|
| `psp-journey` (`mongodb.psp-cache.name`) | `DataCacheRepository` | `id` = auth `externalId` (unique index) | TTL index on `expireAt` (expireAfter 0s). `expireAt` = start of today (UTC) + `timeToLiveInDays` (7) + 1 days, reset on every save | Opaque frontend journey answers |
| `minimal-detail` (`mongodb.minimal-detail.name`) | `MinimalDetailsCacheRepository` | `id` = PSP ID (unique index) | TTL index on `lastUpdated`, `timeToLiveInSeconds` = 3600 | Cached `MinimalDetails` (written with `defaultWrites`) |

Encryption (`crypto.DataEncryptor`):
- When `mongodb.encryption.key` is set, the `data` field is stored as an AES-GCM `EncryptedValue`. The record's `id` (externalId or PSP ID) is used as associated data.
- When the key is missing, data is stored in plain text and a warning is logged on every write. The block is empty in `application.conf`, so data is **not encrypted locally**.
- On read, a stored value that doesn't look like an `EncryptedValue` is returned as is. This lets old plain-text and encrypted records coexist. An encrypted value found when no key is configured throws a `RuntimeException`.
- `remove` exists on both repositories, but only the journey cache exposes it, through `DELETE /journey-cache`.
- ⚠️ **Observation:** `mongodb.psp-cache.maxSize` (512000) is configured but never read, so there's no size limit on cached journey data beyond Play's body-parser limit.

## Auth

All guards use bootstrap `AuthorisedFunctions` with `HeaderCarrierConverter.fromRequest`.

| Guard | Requires | Retrieves | Failure |
|---|---|---|---|
| `NoEnrolmentAuthAction` | Any active session (`authorised()`) | `externalId` | No session or other `AuthorisationException` → 401 text. No externalId → `CredIdNotFoundFromAuth` (`UnauthorizedException`) → 401 JSON. Other errors are rethrown (500) |
| `PspAuthAction` | Enrolment `HMRC-PODSPP-ORG` | `authorisedEnrolments`, `externalId`. PSP ID = identifier `PspID` wrapped in `uk.gov.hmrc.domain.PspId` | `InsufficientEnrolments` → 403 "Current user doesn't have a valid enrolment.". Missing `PspID` identifier → 403 "Enrolments not present". No externalId → 500. A `PspID` that isn't 8 digits → `IllegalArgumentException` → 500 |
| `PsaAuthAction` | Enrolment `HMRC-PODS-ORG` | Same, with identifier `PsaID` wrapped in `PsaId` | As above |
| `PsaSchemeAuthAction(srn)` | Runs after `PsaAuthAction`. The PSA must be associated with `srn` (pensions-scheme) | — | `false` → 403. Upstream errors as described in section 4 |
| `PspSchemeAuthAction(srn)` | Runs after `PspAuthAction`. The PSP must be associated with `srn` | — | As above |
| `PsaPspAuthAction` | `HMRC-PODS-ORG` **or** `HMRC-PODSPP-ORG` | Both IDs as `Option[String]` | ⚠️ **Observation:** not used by any controller (dead code, tests only) |

## Inbound callers and callbacks

- **pension-practitioner-frontend** calls every `/pension-practitioner/*` endpoint, forwarding the user's bearer token.
- **Email service callback**: `POST /pension-practitioner/email-status-response/:journeyType/:requestId/:email/:pspId`.
  - The frontend builds this URL when it sends an email, with `email` and `pspId` encrypted using `queryParameter.encryption` (AES via `JsonCryptoService`; the key is set by config key `queryParameter.encryption.key`).
  - ⚠️ **Observation:** the endpoint is unauthenticated, which is normal for email-service callbacks. Its only protection is the encrypted path segments. An `AuthConnector` is injected into `EmailResponseController` but never used.
  - Audit events: `PensionSchemePractitioner{Subscription|Amendment|Deregistration}EmailEvent`, from `EmailAuditEvent` with `emailInitiationRequestID`, `pensionSchemePractitionerId`, `emailAddress` and `event`. `PSPDeregistrationEmailAuditEvent` (the branch with no journey type) can't be reached from the routes.

## Audit events (summary)

| Audit type | Trigger | Class |
|---|---|---|
| `PensionSchemePractitionerRegistration` | Register with ID (any outcome except non-HTTP failures) | `PSPRegistration` |
| `PensionSchemePractitionerRegWithoutId` | Register without ID | `PSPRegistration` |
| `PensionSchemePractitionerSubscription` (extended) | Subscription or variation | `PSPSubscription`. Request and response are rewritten so `PSPID` becomes `PensionSchemePractitionerId` |
| `GetMinDetails` | Minimal-details fetch from IF (cache misses only) | `MinimalDetailsEvent` (includes the full response, including email) |
| `PensionSchemePractitioner*EmailEvent` | Email callback, per non-Opened event | `EmailAuditEvent` |
| Bootstrap implicit events | Every request, plus `ServerInternalError`/`ServerValidationError`/... from `JsonErrorHandler` | bootstrap |

## Libraries

| Library | Version | Backs |
|---|---|---|
| `bootstrap-backend-play-30` | 10.8.0 | HttpClientV2, auth, auditing, `JsonErrorHandler`, health routes |
| `http-verbs-play-30` (transitive) | 15.8.0 | `url` interpolator, `HttpResponse`, exceptions |
| `hmrc-mongo-play-30` | 2.14.0 | Repositories, TTL indexes |
| `crypto` (transitive, `uk.gov.hmrc.crypto`) | via bootstrap | `SymmetricCryptoFactory` (AES for callback IDs, AES-GCM for Mongo) |
| `domain-play-30` | 13.0.0 | `PsaId`, `PspId` (format `require` in constructor) |
| `json-schema-validator` (networknt) | 3.0.8 | `InvalidPayloadHandler` (draft-4 schema failure logging) |
| `jackson-module-scala` | 2.22.4 | JSON tree conversion for schema validation |
| `cats-effect` | 3.7.1 | `ValidatedNec` in email-callback validation (cats-core) |
| `caffeine` (Play) | Play-managed | Declared, but not referenced in `app/` |

Build: Scala 3.7.1, Play sbt plugin 3.0.10, sbt 1.10.11.

## Local development

- Port 8209 (`PlayKeys.devSettings`). Service-manager profile `PODS_ALL`, service `PENSION_PRACTITIONER`.
- `des-hod` and `if-hod` both point to `localhost:8202`, the **pensions-scheme-stubs** service, with env `ist0` and the token placeholder `local`.
- `pensions-scheme` → `localhost:8203`. `auth` → `localhost:8500` (sign in with auth-login-stub using the enrolments `HMRC-PODSPP-ORG/PspID` or `HMRC-PODS-ORG/PsaID`).
- MongoDB → `localhost:27017`, with no encryption key set.
- ⚠️ **Observation:** the repository root contains a tracked 10 MB file named `config.FrontendAppConfig`, which is actually an ImageMagick PostScript screenshot from 2020 (commit `c9821fd`). It looks accidental and could be removed.
