# Application Integration

**Status:** General AION integration pattern proposed; Keystone email API integration
implemented in source. Deployment and live connectivity are unverified.

## Application responsibilities

Applications such as AARAB, GeoAlterSense, and DIOS own their domain workflows,
user-facing interaction, product policy, and application-specific data. This document
does not assert that these systems currently integrate with AION.

## Integration pattern

An application authenticates its users, obtains an authorized engine context through
an approved platform or deployment boundary, requests a declared AION capability, and
handles bounded outcomes. It must not rely on model output as proof of authorization or
correctness. Application data access remains under the application's own policy.

## Contract requirements

Define caller identity, tenant scope, capability, input/output schemas, data
classification, deadlines, idempotency, status/result access, audit, and errors.
Applications should have explicit fallback behavior when AION is unavailable; they
must not imply success when execution was skipped.

## Keystone transactional email delivery

The PHP API in the parent repository accepts authenticated `POST /` requests at
`https://aether-signal-messaging.arybit.co.ke`. Keystone's `MailClient` sends a
Bearer service token in `Authorization`; the API compares it in constant time
with its server-side `SIGNAL_MESSAGING_API_TOKEN`. Configure the same random
token of at least 32 characters in both services. The API fails closed with
`503` if its token is missing or malformed and returns `401` for unauthorized
requests.

The JSON request carries a recipient, message content, and SMTP connection
settings. Use this API only server-to-server over verified HTTPS; do not expose
the service token or SMTP credentials to browser clients. This source currently
implements email delivery; it does not define an SMS endpoint.

