# Pension Practitioner – Business Identifiers

This document lists every identifier the service receives, derives, stores or sends, with its source, its uses and its validation. Validation rules come from three sources, which are compared throughout:

- **Local**: checks in this repository (route binders, regexes, `conditionalErrorResponse`, presence checks).
- **Library**: checks in dependencies. `uk.gov.hmrc.domain.PsaId` and `PspId` (domain-play-30 13.0.0) `require` a regex in their constructor (inspected with `javap`): `PsaId` `^[a-zA-Z]\d{7}$`, `PspId` `^\d{8}$`. A bad value throws `IllegalArgumentException`.
- **Contract**: patterns in the bundled schemas `conf/resources/schemas/pspCreateAmend.json`, `deregister1469.json` and `minimalDetails.json`. These files are used only for failure logging, and for subscription and deregistration that logging never runs (see [validation.md](validation.md)).

Terminology:
- **PSP** = Pension Scheme Practitioner. **PSA** = Pension Scheme Administrator.
- **SRN** means both *scheme reference number* and *submission reference number*. They are the same ETMP scheme reference (see the README).
- **PSTR** = Pension Scheme Tax Reference.
- In IF payloads the PSP ID is spelled `pspid` or `PSPID`. In audit events it's `pensionSchemePractitionerId`.

## Summary

| Identifier | Identifies | Format (contract) | Local validation | Enters via | Main uses |
|---|---|---|---|---|---|
| PSP ID | A practitioner | `^[0\|1\|2]{1}[0-9]{7}$` | Library `^\d{8}$` when wrapped in `PspId` | Enrolment `HMRC-PODSPP-ORG/PspID` (trusted). Body `ceaseNumber`/`initiatedIDNumber` (checked == enrolment). Encrypted callback path. Subscription body `pspId` / `existingPSP.existingPSPId` (**unchecked**) | IF URLs, association-check header, minimal-detail cache key, audit |
| PSA ID | An administrator | — (not in bundled schemas) | Library `^[a-zA-Z]\d{7}$` | Enrolment `HMRC-PODS-ORG/PsaID` (trusted). Body `initiatedIDNumber` (checked == enrolment) | Association-check header, authorisation check |
| SRN | A pension scheme | — | Route binder `^S[0-9]{10}$` | Path | `schemeReferenceNumber` header to pensions-scheme |
| PSTR | A scheme's tax reference | — | **None** (presence only) | `pstr` header | IF association/cessation URL |
| NINO | An individual | `^((?!(BG\|GB\|KN\|NK\|NT\|TN\|ZZ)\|(D\|F\|I\|Q\|U\|V)[A-Z]\|[A-Z](D\|F\|I\|O\|Q\|U\|V))[A-Z]{2})[0-9]{6}[A-D]$` | **None** | `nino` header. Subscription `registrationInfo.idNumber` | DES registration URL, subscription payload |
| UTR | An organisation | `^[0-9]{10}$` | **None** | `utr` header. Subscription `registrationInfo.idNumber` | DES registration URL, subscription payload |
| SAFE ID | A registered party (ETMP) | — | None | DES registration response | Returned to the frontend only |
| SAP number | ETMP business partner | `^[0-9]{1,42}$` | None | DES response → frontend → subscription body `registrationInfo.sapNumber` | IF subscription payload |
| externalId | Platform account | — | Auth retrieval | Auth | Journey-cache key, audit `externalId` |
| Email address | Practitioner's contact | `format: email`, 3–132 characters (subscription) | RFC 5322-style regex (callback only) | Subscription body. Encrypted callback path | IF payload, audit |
| Email `requestId` | One email send | — | None | Callback path | Audit `emailInitiationRequestID` |
| CorrelationId (IF) | One IF call | — | Generated | Generated: UUID, 36 characters | IF `CorrelationId` header |
| acknowledgementReference | One DES no-ID call | — | Generated | Generated: UUID with no dashes, 32 characters | DES no-ID body |
| Journey type | Email or subscription journey | — | Enum binder | Path | Audit type name (callback). Unused in `subscribePsp` |

## Practitioner and administrator IDs

**PSP ID**

- **Lifecycle**: ETMP issues it on a successful subscription; it comes back in the IF subscription response as `pspid`, and the service passes that response to the frontend unchanged. After enrolment it's carried in `HMRC-PODSPP-ORG` with identifier `PspID`. `getPsp-self` returns it to the frontend as `existingPSP.existingPSPId`.
- **Trusted sources**:
  - `PspAuthAction` wraps the enrolment value in `PspId`. A value that isn't 8 digits → 500.
  - It's used by `getPsp-self`, `deregisterPsp-self`, `get-minimal-details-self`, `can-deregister-self` (through the session) and the `PspSchemeAuthAction` association check.
- **Untrusted sources**:
  - `de-authorise-psp-self` body: `ceaseNumber` and `initiatedIDNumber` must both equal the enrolment PSP ID (otherwise 403, or 500 if the value isn't 8 digits).
  - Email callback path: decrypted, then `PspId` (`Malformed PSPID` → 403). It's used only in audit.
  - ⚠️ **Observation:** in the `subscribePsp` body, `pspId` (Variation) and `existingPSP.existingPSPId` (Creation) are copied into `subscriptionTypeAndPSPIDDetails.pspid` with **no check**. The endpoint is guarded only by `NoEnrolmentAuthAction`, so any signed-in user can submit a Variation naming any PSP ID. Whether IF or ETMP prevents this can't be seen from this code.
- **Uses**:
  - URL segment `/subscriptions/psp/{pspId}`, `/de-registration/podp/pspid/{pspId}`, `/psa-min-details/podp/pspid/{pspId}`.
  - `pspId` header to `pensions-scheme`.
  - `_id`-like `id` and AES-GCM associated data in `minimal-detail`.
  - Audit `idValue` (`GetMinDetails`) and `pensionSchemePractitionerId` (email events, subscription).
- **Rule mismatch**: the library accepts any 8 digits. The contract requires the first digit to be 0, 1 or 2, and the class `[0|1|2]` also literally allows `|`, which is a contract quirk. No local check uses the contract rule.

**PSA ID**

- **Lifecycle**: issued by ETMP to administrators (outside this service). Carried in `HMRC-PODS-ORG` with identifier `PsaID`.
- **Trusted source**: `PsaAuthAction` → `PsaId` (library regex).
- **Untrusted source**: the `de-authorise-psp` body `initiatedIDNumber` must equal the enrolment PSA ID (otherwise 403; a malformed value → 500).
  - ⚠️ **Observation:** the `authorise-psp` body isn't inspected at all, so whatever identifiers it contains (the PSP being authorised and the initiating PSA) are forwarded unchecked. Only the scheme association of the caller is verified.
- **Uses**: `psaId` header to `pensions-scheme` `is-psa-associated`, and the equality check above. Not sent to IF by this service (except inside forwarded bodies).

## Scheme identifiers

**SRN**

- **Lifecycle**: issued by ETMP when the scheme is registered.
- **Sources**: the path only, for the three association endpoints.
- **Validation**: route binder `^S[0-9]{10}$`. A failure → 400 before auth. `SchemeReferenceNumber.stringToSchemeReferenceNumber` (an implicit conversion) throws `InvalidSchemeReferenceNumberException` on a mismatch, but nothing calls it from the routes.
- **Uses**: the `schemeReferenceNumber` header in the association check. **It isn't sent to IF.**

**PSTR**

- **Sources**: the `pstr` request header, from the frontend.
- **Validation**: presence only.
- **Uses**: interpolated into `/pension-online/association/pods/{pstr}` and `/pension-online/cease-scheme/pods/{pstr}`.
- ⚠️ **Observation:** *authorised in one place, read from another.* The caller's association is checked against the **SRN** in the path, but the IF call targets the **PSTR** from a header. Nothing links the two. A PSA (or PSP) associated with scheme A could pass A's SRN with scheme B's PSTR, and the request would be sent for scheme B. Whether IF rejects a mismatch with the body content can't be seen here.

`ListOfSchemes` responses also contain `referenceNumber` and `pstr` per scheme, but only `schemeStatus` is used.

## Party / tax identifiers

| Identifier | Frontend key(s) | Upstream key (per flow) | Local rule | Contract rule |
|---|---|---|---|---|
| NINO | `nino` header (register with ID). `registrationInfo.idNumber` with `idType` NINO (subscription) | DES URL path `/registration/individual/nino/{nino}`. IF `legalEntityAndCustomerID.idNumber` | None | NINO regex above (`pspCreateAmend.json`, UK individual variants) |
| UTR | `utr` header (register with ID). `registrationInfo.idNumber` with `idType` UTR | DES URL path `/registration/organisation/utr/{utr}`. IF `legalEntityAndCustomerID.idNumber` | None | `^[0-9]{10}$` (UK company/partnership variants) |
| SAP number | `registrationInfo.sapNumber` | IF `sapNumber` (optional, copied if present) | None | `^[0-9]{1,42}$` |
| SAFE ID | — (returned as `safeId`) | — | None (required in the response `Reads`) | — |

- **Normalisation**: none. Identifiers are forwarded exactly as received. `registrationInfo.idType` and `idNumber` are copied only when present (`orElse doNothing`), which matches the NonUK contract variants that omit them.
- ⚠️ **Observation:** the NINO and UTR arrive in **headers** chosen by the frontend, not from an authenticated source. This is expected for pre-enrolment registration (the user has no enrolment yet), but it means any signed-in user can trigger a DES registration lookup for any NINO or UTR. Each lookup is audited with the user's `externalId`, but **without the NINO or UTR itself**.

## User and technical identifiers

| Identifier | Source | Uses | Notes |
|---|---|---|---|
| `externalId` | Auth retrieval (trusted) | `psp-journey` key and AES-GCM associated data. Audit (`PSPRegistration`, `PSPSubscription`) | Logged at WARN on journey-cache delete, and at DEBUG on get |
| IF `CorrelationId` | `HeaderUtils.getCorrelationIdIF`: `UUID.toString` (36 characters) | Header on every IF call | New per call. Not logged by the service |
| DES `acknowledgementReference` | `HeaderUtils.getCorrelationId`: UUID with dashes removed, cut to 32 characters | Body of the no-ID registration calls | DES with-ID calls carry **no** correlation ID |
| Email `requestId` | Callback path (untrusted) | Audit `emailInitiationRequestID` | Not validated |
| Mongo record `id` | `externalId` / PSP ID | Unique index `id`. Also the AES-GCM associated data, so a ciphertext can't be moved to another key | — |
| Journey type | Path enum | Audit type `PensionSchemePractitioner{Subscription,Amendment,Deregistration}EmailEvent` | Ignored by `subscribePsp` |

## URL interpolation

Every upstream URL is built as `url"${template.format(id)}"`: one leading interpolation of the complete string. The sttp `UriInterpolator` behind http-verbs' `url` parses such a value as a whole URI, so it **doesn't encode the identifier as a single path segment**. A `/`, `?`, `#` or `..` in a header-supplied `nino`, `utr` or `pstr` would change the path or query sent to DES or IF. PSP IDs come from the enrolment, which is safe in practice.

## Validation coverage matrix

| Identifier | Format checked locally? | Checked against the authenticated user? | Encoded when put in a URL? |
|---|---|---|---|
| PSP ID (enrolment) | ✅ library `^\d{8}$` (500 on failure) | ✅ is the identity | ⚠️ not segment-encoded (trusted value) |
| PSP ID (de-authorise-self body) | ✅ library (500 on failure) | ✅ must equal the enrolment | n/a |
| PSP ID (subscription body) | ❌ | ❌ | n/a (body) |
| PSP ID (email callback) | ✅ decrypt + library (403) | ❌ (no auth, encryption only) | n/a |
| PSA ID (enrolment) | ✅ library | ✅ is the identity | n/a (header) |
| PSA ID (de-authorise body) | ✅ library (500 on failure) | ✅ must equal the enrolment | n/a |
| PSA/PSP IDs in the authorise-psp body | ❌ | ❌ | n/a |
| SRN | ✅ `^S[0-9]{10}$` | ✅ association check | n/a (header) |
| PSTR | ❌ | ❌ not tied to the SRN | ❌ |
| NINO | ❌ | ❌ (pre-enrolment) | ❌ |
| UTR | ❌ | ❌ (pre-enrolment) | ❌ |
| SAP number / idNumber (subscription) | ❌ | ❌ | n/a |
| Email address (callback) | ✅ regex (500 if undecryptable) | ❌ | n/a |
| requestId | ❌ | ❌ | n/a |
| externalId | n/a (from auth) | ✅ | n/a |

## Recommendations

1. Bind `pstr` to the authorised scheme: look it up from the SRN, or have `pensions-scheme` confirm the SRN and PSTR pair, instead of trusting a header.
2. For `subscribePsp` in Variation mode, require the PSP enrolment and check that `pspId` equals it. For Creation with `existingPSPId`, at least validate the format.
3. Validate `nino` (NINO regex or `uk.gov.hmrc.domain.Nino.isValid`) and `utr` (`^[0-9]{10}$`) before calling DES. Build URLs with per-segment interpolation (`url"$base/registration/individual/nino/$nino"`) so values are encoded.
4. Use `PsaId.isValid` and `PspId.isValid` before constructing the objects from body values and enrolments, so a bad value returns 400 or 403 rather than 500. Align the PSP ID rule with the contract (`^[012][0-9]{7}$`).
5. Inspect the `authorise-psp` body: the initiating PSA ID should equal the caller, and the PSP ID should be well formed.
6. Include a masked or hashed NINO or UTR in the registration audit events, so lookups can be traced.
