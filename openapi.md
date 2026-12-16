# Pension Practitioner – HTTP API

The OpenAPI 3.0.3 specification is in [`openapi.json`](openapi.json). It was generated with the service-docs generator from a hand-built endpoint table. That table was derived from `conf/prod.routes` → `conf/app.routes`, the controllers, auth actions, connectors, models, and bootstrap's `JsonErrorHandler`. The spec covers **17 operations on 15 paths**: the 16 application routes plus bootstrap's `GET /ping/ping` from `health.Routes`. Every application route is mounted under `/pension-practitioner`. The specification was checked against the routes files: every route is documented and every path parameter matches its path template.

## Conventions that apply to every endpoint

| Concern | Behaviour |
|---|---|
| Authentication | MDTP bearer token (`Authorization`), checked with the auth service. Guards: **session only** (`NoEnrolmentAuthAction`: registration, journey cache, `subscribePsp`), **PSP enrolment** `HMRC-PODSPP-ORG/PspID` (`*-self` endpoints), **PSA enrolment** `HMRC-PODS-ORG/PsaID` (`authorise-psp`, `de-authorise-psp`). Unauthenticated: the email callback and `/ping/ping`. No session → 401 `text/plain` `"Failed to authorise user: <reason>"` |
| Request body parsing | Default `AnyContent`, read with `asJson`: a missing or non-JSON body leads to a controller 400. The two no-ID registration endpoints use `parse.json[T]`, which runs **before auth**: 400 for invalid JSON or JsError, 415 for a non-JSON Content-Type. The email callback uses `tolerantJson`, which ignores Content-Type. Play's default 100 KB in-memory limit applies (413) |
| Parameter binding (400 before the controller runs) | `srn` must match `^S[0-9]{10}$`. `journeyType` must be `PSPSubscription`, `PSPAmendment` or `PSPDeregistration`. Failure → 400 ErrorResponse `"bad request, cause: REDACTED"` |
| Required headers | `nino` (register individual with ID), `utr` (register organisation with ID), `pstr` (association endpoints): presence only. Missing → 400 ErrorResponse |
| Response pass-through | Proxy-style endpoints return the upstream **200 body unchanged** with `Content-Type: text/plain`, set by `HttpResponseHelper.result`. Typed endpoints (registration, getPsp-self, minimal details, can-deregister) return `application/json` |
| Error-status mapping | Upstream 400/403/404 → the same status with the upstream body. Other upstream 4xx → the same status as an ErrorResponse. Upstream 5xx → **502**. A non-200 2xx/3xx → 500. Exception: `getPsp-self`, `get-minimal-details-self` and `can-deregister-self` return any non-200 upstream status and body **unchanged** (including 5xx). Unhandled exceptions → 500 `{"statusCode":500,"message":...}` |
| Error body | Bootstrap `JsonErrorHandler`: `{"statusCode": n, "message": "..."}` (4xx and 5xx messages are not suppressed). Responses built in the guards and controllers are `text/plain` |
| Size limits | No service-specific limits. `mongodb.psp-cache.maxSize` is configured but unused |
| Auditing | Bootstrap request auditing on every call, plus the business events `PensionSchemePractitionerRegistration`, `PensionSchemePractitionerRegWithoutId`, `PensionSchemePractitionerSubscription`, `GetMinDetails` and `PensionSchemePractitioner*EmailEvent` |

## Access-controlled endpoints

| Endpoint | Check | Failure |
|---|---|---|
| `*-self` endpoints, `de-authorise-psp-self` | PSP enrolment with a `PspID` identifier | 403 `text/plain` `"Current user doesn't have a valid enrolment."` / `"Enrolments not present"`. A PspID that isn't 8 digits → 500 |
| `authorise-psp`, `de-authorise-psp` | PSA enrolment with a `PsaID` identifier | As above |
| `authorise-psp`, `de-authorise-psp` | PSA associated with `{srn}` (`pensions-scheme` `is-psa-associated`) | 403 `text/plain` `"PSA is not associated with pension scheme"`. Check 400/404 → 400/404. Check 403 or non-boolean → 500. Check 5xx → 502 |
| `de-authorise-psp-self` | PSP associated with `{srn}` | Same as above (same message) |
| `de-authorise-psp` | Body `initiatedIDNumber` == caller PsaID | Absent or not a string → 400 `text/plain`. Different → 403 `"initiatedIDNumber authentication condition failed"`. Malformed → 500 |
| `de-authorise-psp-self` | Body `ceaseNumber` **and** `initiatedIDNumber` == caller PspID | Same pattern (`ceaseNumber` is checked first) |
| Journey cache | Record keyed by the caller's `externalId` | — (no cross-user access possible) |
| Email callback | Encrypted `pspId` and `email` path segments decrypt to an 8-digit PSP ID and a valid email | 403 `text/plain` `"Malformed PSPID"`, `"Malformed Email Address"`, or both joined by `" & "`. An undecryptable email → 500 |

## Back-end services

| Key | Service | Used by |
|---|---|---|
| `des-hod` | DES registration (ETMP) | `/register-with-id/*`, `/register-with-no-id/*` |
| `if-hod` | Integration Framework, PODS pensions API (ETMP) | `subscribePsp`, `getPsp-self`, `deregisterPsp-self`, `authorise-psp`, `de-authorise-psp*`, `get-minimal-details-self` |
| `pensions-scheme` | MDTP pensions-scheme | Association guard (`is-psa-associated`), `can-deregister-self` (`list-of-schemes-self`) |

Each operation's upstream call is recorded in the spec as `x-downstream`. Header details are in [dependencies.md](dependencies.md).

## Forwarded request headers

| Header | Endpoints | Forwarded as |
|---|---|---|
| `nino` | `POST /register-with-id/individual` | DES URL path segment |
| `utr` | `POST /register-with-id/organisation` | DES URL path segment |
| `pstr` | `POST /authorise-psp/{srn}`, `/de-authorise-psp/{srn}`, `/de-authorise-psp-self/{srn}` | IF URL path segment |
| `Authorization` (session) | Association-guarded endpoints, `can-deregister-self` | Forwarded to `pensions-scheme` only. DES and IF get the service's own bearer token |

## Endpoints with non-standard behaviour

- **`POST /register-with-id/individual`**: the request body is ignored. The NINO comes from a header and isn't validated or encoded.
- **`POST /register-with-id/organisation`**: an invalid organisation body (a missing field, or an `organisationType` outside the 5-value enum) returns **500**, not 400. Characters outside `[a-zA-Z0-9- '&/]` are silently removed from `organisationName`.
- **`POST /register-with-no-id/*`**: the body is validated before authentication, so a malformed request without a session gets 400 or 415 rather than 401.
- **`POST /subscribePsp/{journeyType}`**:
  - `journeyType` is bound but unused.
  - `subscriptionType: "Variation"` in the body switches to the amendment mapping.
  - Transformation failures return 500.
  - An upstream `403` whose body contains `ACTIVE_PSPID` is treated as success internally (and audited as such), but the caller still receives 403 with the upstream body.
  - Only a session is required, so the `pspId` in a variation isn't tied to the caller.
- **`POST /deregisterPsp-self`**: the body is forwarded unchanged. The `ACTIVE_PSPID` special case also applies here.
- **`GET /can-deregister-self`**: the answer is computed locally: `true` when the scheme list is empty or no scheme has `schemeStatus == "Open"`. Non-200 statuses from `pensions-scheme` (including 404 and 5xx) are passed back unchanged.
- **`GET /get-minimal-details-self`**: served from a 1-hour Mongo cache. An unreadable cache entry is silently re-fetched.
- **`POST /authorise-psp/{srn}`**: the body is forwarded without any inspection. The IF call targets the **PSTR from the header**, which isn't checked against the authorised SRN.
- **`POST /de-authorise-psp/{srn}`** and **`/de-authorise-psp-self/{srn}`**: both call the same IF cessation endpoint. Same PSTR caveat as above.
- **`POST /email-status-response/...`**:
  - Unauthenticated.
  - `Opened` events are dropped.
  - Every other event creates an audit event whose type is derived from `journeyType` (for example `PensionSchemePractitionerAmendmentEmailEvent`).
  - A malformed `detected` timestamp, or an email segment that can't be decrypted, returns **500** (the exception escapes validation).
- **Pass-through Content-Type**: successful proxy responses (`subscribePsp`, `deregisterPsp-self`, the association endpoints) and pass-through errors are returned as `text/plain` even when the upstream sent JSON. If an upstream error body spans several lines, the `Response body '...'` regex doesn't match, and the caller gets the whole internal exception message, including the upstream URL, as `text/plain`.
- **Statuses that are reachable only in theory**: 500 for "no externalId" on the PSA and PSP guards needs the auth service to return an enrolment but no externalId. 500 for a malformed enrolment identifier needs the enrolment store to hold an invalid PSP or PSA ID. Both are documented as part of the 500 description.

## Endpoint catalogue


### Registration

| Method | Path | Purpose | Auth | Back end |
|---|---|---|---|---|
| POST | `/pension-practitioner/register-with-id/individual` | Register an individual by NINO | Signed in (any enrolment) | `des-hod` → `POST /registration/individual/nino/{nino}` |
| POST | `/pension-practitioner/register-with-id/organisation` | Register an organisation by UTR (with name match) | Signed in (any enrolment) | `des-hod` → `POST /registration/organisation/utr/{utr}` |
| POST | `/pension-practitioner/register-with-no-id/organisation` | Register an organisation without a UK identifier | Signed in (any enrolment) | `des-hod` → `POST /registration/02.00.00/organisation` |
| POST | `/pension-practitioner/register-with-no-id/individual` | Register an individual without a UK identifier | Signed in (any enrolment) | `des-hod` → `POST /registration/02.00.00/individual` |

### Journey cache

| Method | Path | Purpose | Auth | Back end |
|---|---|---|---|---|
| GET | `/pension-practitioner/journey-cache` | Get the caller's journey answers | Signed in (any enrolment); keyed by externalId | — (served locally) |
| POST | `/pension-practitioner/journey-cache` | Save (upsert) the caller's journey answers | Signed in (any enrolment); keyed by externalId | — (served locally) |
| DELETE | `/pension-practitioner/journey-cache` | Delete the caller's journey answers | Signed in (any enrolment); keyed by externalId | — (served locally) |

### Subscription

| Method | Path | Purpose | Auth | Back end |
|---|---|---|---|---|
| POST | `/pension-practitioner/subscribePsp/{journeyType}` | Create or amend a PSP subscription | Signed in (any enrolment) | `if-hod` → `POST /pension-online/subscriptions/psp` |
| GET | `/pension-practitioner/getPsp-self` | Get the signed-in PSP's subscription details as user answers | HMRC-PODSPP-ORG (PspID) | `if-hod` → `GET /pension-online/subscriptions/psp/{pspId}` |
| POST | `/pension-practitioner/deregisterPsp-self` | Deregister the signed-in PSP | HMRC-PODSPP-ORG (PspID) | `if-hod` → `POST /pension-online/de-registration/podp/pspid/{pspId}` |
| GET | `/pension-practitioner/can-deregister-self` | Can the signed-in PSP deregister (no Open schemes)? | HMRC-PODSPP-ORG (PspID) | `pensions-scheme` → `GET /pensions-scheme/list-of-schemes-self` |

### Scheme association

| Method | Path | Purpose | Auth | Back end |
|---|---|---|---|---|
| POST | `/pension-practitioner/authorise-psp/{srn}` | PSA authorises a PSP on a scheme | HMRC-PODS-ORG (PsaID) + PSA associated with srn | `if-hod` → `POST /pension-online/association/pods/{pstr}` |
| POST | `/pension-practitioner/de-authorise-psp/{srn}` | PSA removes a PSP from a scheme | HMRC-PODS-ORG (PsaID) + PSA associated with srn; initiatedIDNumber == PsaID | `if-hod` → `POST /pension-online/cease-scheme/pods/{pstr}` |
| POST | `/pension-practitioner/de-authorise-psp-self/{srn}` | PSP removes itself from a scheme | HMRC-PODSPP-ORG (PspID) + PSP associated with srn; ceaseNumber == initiatedIDNumber == PspID | `if-hod` → `POST /pension-online/cease-scheme/pods/{pstr}` |

### Minimal details

| Method | Path | Purpose | Auth | Back end |
|---|---|---|---|---|
| GET | `/pension-practitioner/get-minimal-details-self` | Minimal details of the signed-in PSP (cached 1h) | HMRC-PODSPP-ORG (PspID) | `if-hod` → `GET /pension-online/psa-min-details/podp/pspid/{pspId}` |

### Email callbacks

| Method | Path | Purpose | Auth | Back end |
|---|---|---|---|---|
| POST | `/pension-practitioner/email-status-response/{journeyType}/{requestId}/{email}/{pspId}` | Email delivery-status callback; audits each non-Opened event | None (unauthenticated callback); identity carried in encrypted path segments | — (served locally) |

### Platform

| Method | Path | Purpose | Auth | Back end |
|---|---|---|---|---|
| GET | `/ping/ping` | Health check (bootstrap health.Routes) | None | — (served locally) |
