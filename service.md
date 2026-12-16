# Pension Practitioner – Summary

## Purpose

Pension Practitioner is the backend for the **Pension Scheme Practitioner (PSP)** part of Manage Pension Schemes (PODS). A pension scheme practitioner is a person or organisation that a Pension Scheme Administrator (PSA) authorises to look after a registered pension scheme on the administrator's behalf. The service lets a would-be practitioner register with HMRC's tax platform and subscribe as a practitioner. It also lets an existing practitioner view and amend their details, leave individual schemes, or deregister completely. Administrators use it to authorise practitioners on their schemes and to remove them.

The service has no UI. Its caller is `pension-practitioner-frontend`, which runs the user journeys. The HMRC email service also calls it back with delivery-status events for emails the frontend sends. The service mostly validates the caller's identity, reshapes data and relays it to HMRC's back-office systems (the registration API and the pensions API behind the Integration Framework). It also checks scheme membership with the `pensions-scheme` service. It keeps two short-lived stores of its own: one for frontend journey answers and one for cached practitioner profile details.

## Main Capabilities

### 1. Registration with the tax platform (pre-subscription)

- **UK individual**: registers by National Insurance number. No name match is requested. The response returns the platform identifiers (SAFE ID and SAP number), name and address.
- **UK organisation**: registers by Unique Taxpayer Reference, with a **name match** against the organisation name and type (company, LLP, partnership, unincorporated body, not specified). Characters outside a small safe set are removed from the name before it is sent.
- **Non-UK individual or organisation**: registers by name and address with no UK identifier. A fresh acknowledgement reference is generated for each request.
- Every attempt is audited with the outcome status, whether a match was found, whether the address is in the UK, and the request and response.

### 2. Journey answers cache

- Keeps each signed-in user's in-progress answers as one opaque JSON document, keyed by their platform account. The service doesn't inspect the content.
- Supports save (overwrite), read and delete. Entries expire about a week after the last save (at the start of the UTC day).
- Encrypts the content at rest when an encryption key is configured.

### 3. Practitioner subscription and amendment

- Turns the frontend's answers into the back-office subscription format. It supports two modes:
  - **Creation**: an individual or an organisation, UK or non-UK. A practitioner who already holds a PSP ID can state it.
  - **Variation**: an amendment of an existing practitioner. Name changes and address changes are flagged.
- Always adds the regime code and a declaration flag set to true.
- Treats a "practitioner already active" rejection from the back office as a non-error, but passes it to the caller as is.
- Audits each submission, with the request and response, and with the PSP-ID acronyms written out in full in the audit detail.

### 4. Viewing own details

- Returns the signed-in practitioner's subscription details, reshaped back into the frontend's answer format. The frontend uses this to show and amend the details.
- Returns **minimal details** for the signed-in practitioner: email, organisation or individual name, and the suspended, RLS and deceased flags. These come from a 1-hour cache, which is refreshed from the back office on a miss. Every back-office fetch is audited.

### 5. Deregistration

- **Eligibility check**: a practitioner can deregister only when no scheme they are linked to has status "Open". The service asks `pensions-scheme` for the caller's scheme list and works out the answer itself.
- **Deregister**: forwards the deregistration request (date and reason) for the signed-in practitioner's own PSP ID.

### 6. Scheme association (authorisation of practitioners)

- **Administrator authorises a practitioner** on a scheme. The caller must hold the administrator enrolment and be associated with the scheme (checked with `pensions-scheme`). The request is forwarded to the back office as received.
- **Administrator removes a practitioner** from a scheme. The same checks apply, and the request must also say it was initiated by the calling administrator.
- **Practitioner removes themself** from a scheme. The caller must be a practitioner who is associated with the scheme, and both the "ceasing" and "initiated by" identifiers in the request must be their own PSP ID.

### 7. Email delivery notifications

- Receives delivery-status callbacks for practitioner emails: subscription, amendment and deregistration. The practitioner ID and the email address travel encrypted in the callback URL.
- Decrypts both values and validates them. It then writes an audit event for each event of type sent, delivered, permanent bounce or complained. "Opened" events are ignored.

## Cross-cutting Concerns

- **Authentication and authorisation**: every endpoint except the email callback and the health check needs a signed-in platform session.
  - Registration, journey cache and subscription accept any signed-in user and identify them by their account's external ID.
  - Practitioner self-service needs the PSP enrolment, and the PSP ID is taken from it.
  - Authorising or removing a practitioner needs the PSA enrolment.
  - Scheme-level operations also check that the caller is associated with the scheme.
- **Auditing**: there are explicit audit events for registration, subscription, minimal-details retrieval and email delivery events. The platform's standard request auditing also applies.
- **Validation and transformation**: validation is mostly structural (required fields and types). Formats are left to the back office. Two-way JSON transformations map between the frontend's answer model and the back-office subscription model. Organisation names are sanitised before name matching.
- **Data protection**: both caches are encrypted at rest when a key is configured, with the record key as associated data. Email-callback identifiers are encrypted in the URL. Values from schema-validation logs are depersonalised.
- **Feature toggles**: none.

## Dependencies (generic)

| Kind | Role |
|---|---|
| Platform authentication service | Verifies the session, enrolments (PSA and PSP) and the user's external ID |
| Tax-platform registration API (legacy back-office gateway) | Registers individuals and organisations, with or without a UK identifier |
| Pensions back-office API (via the Integration Framework) | Subscription, amendment, details, deregistration, scheme association and cessation, and minimal details |
| Pensions scheme service | Checks scheme association and lists the caller's schemes |
| Document database | Journey-answer cache and minimal-details cache, both with TTL |
| Audit platform | Business audit events |
| HMRC email service (inbound) | Delivery-status callbacks |

## In One Sentence

Pension Practitioner is the backend that lets people and organisations register and subscribe as pension scheme practitioners, manage and close their practitioner account, and be authorised on, or removed from, pension schemes, by relaying checked requests to HMRC's pensions back office.
