---
title: API reference
sidebar_label: API reference
sidebar_position: 7
description: Every CorePass Connector endpoint in one place — OAuth/OIDC, KYC and KYB — with authentication, conventions and links to the detailed pages.
---

Base URLs:

| Host | Serves |
| --- | --- |
| `https://auth.corepass.net` | Login: OAuth 2.0 / OIDC and the login keys. |
| `https://api.corepass.net` | KYC (`/api/v3/kyc/*`), KYB (`/api/v1/kyb/*`) and the attestation keys (`/.well-known/kyc-jwks.json`, `/.well-known/kyb-jwks.json`). |

## Authentication

| Surface | How to authenticate |
| --- | --- |
| OAuth 2.0 / OIDC endpoints | Public client with PKCE (`S256`). The token endpoint takes `client_id` in the body, with no secret and no `Authorization` header. `/userinfo` takes `Authorization: Bearer <access_token>`. |
| KYC and KYB endpoints | `Authorization: <YOUR_API_KEY>`: the raw API key from the dashboard, **without** a `Bearer ` prefix. Server-to-server only. |

## OAuth 2.0 / OpenID Connect

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/.well-known/openid-configuration` | OIDC discovery document. |
| `GET` | `/.well-known/jwks.json` | Keys for verifying login tokens. |
| `GET` | `/oauth2/auth` | Authorization endpoint. Serves the CorePass QR login page. Add scope `business` for [business login](./kyb/business-login.md). |
| `POST` | `/oauth2/token` | Exchange an authorization code for tokens. |
| `POST` | `/oauth2/revoke` | Invalidate a token. |
| `GET` | `/userinfo` | Claims of the authenticated user. |

Details: [Login (OAuth 2.0 / OIDC)](./authentication.md).

## KYC

All KYC paths are on `https://api.corepass.net`. They require the `kyc:data-request` entitlement, except the setup routes marked `kyb:read`, which every organization can use. Responses are wrapped in `{ "success": true, "data": … }`. Errors are `{ "success": false, "error": { "code": …, "reason": "…", "message": "…" } }`. See [KYC error codes](/corepass-connector/kyc/statuses#error-reasons).

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v3/kyc/verified?coreId=…&fields=…` | [Which fields a user holds verified.](/corepass-connector/kyc/api#check-which-fields-are-verified) |
| `POST` | `/api/v3/kyc/data-requests` | [Create a request by CoreID (pushed to the phone).](/corepass-connector/kyc/api#create-a-request-by-coreid) |
| `POST` | `/api/v3/kyc/data-requests/offers` | [Create a QR code / deep link offer.](/corepass-connector/kyc/api#create-an-offer-qr-code) |
| `GET` | `/api/v3/kyc/data-requests/offers/{offerId}` | [Poll an offer.](/corepass-connector/kyc/api#poll-or-cancel-an-offer) |
| `POST` | `/api/v3/kyc/data-requests/offers/{offerId}/cancel` | [Cancel an open offer.](/corepass-connector/kyc/api#poll-or-cancel-an-offer) |
| `GET` | `/api/v3/kyc/data-requests`, `/api/v3/kyc/data-requests/{requestId}` | [List or read requests.](/corepass-connector/kyc/api#read-requests) |
| `POST` | `/api/v3/kyc/data-requests/{requestId}/cancel` | [Cancel a pending request.](/corepass-connector/kyc/api#cancel-a-request) |
| `GET` | `/api/v3/kyc/data-requests/{requestId}/release` | [Pull the signed attestation.](/corepass-connector/kyc/api#pull-the-release) |
| `GET` | `/api/v3/kyc/documents/{requestId}/{fieldName}` | [Fetch a released document image.](/corepass-connector/kyc/api#fetch-a-document-image) |
| `GET` | `/api/v3/kyc/data-requests/{requestId}/deliveries`, `/events`; `POST …/redeliver` | [Delivery log, event stream, redelivery.](/corepass-connector/kyc/api#delivery-log-events-and-redelivery) |
| `POST` | `/api/v3/kyc/data-requests/quote` | [Price a field list.](/corepass-connector/kyc/api#quote-a-price) |
| `GET` | `/api/v3/kyc/pricing` | [Per-field CHF prices.](/corepass-connector/kyc/api#pricing) `kyb:read` |
| `PUT`, `GET` | `/api/v3/kyc/webhook-endpoint` | [Register or read the webhook endpoint.](/corepass-connector/kyc/api#webhook-endpoint) `kyb:read` |
| `POST` | `/api/v3/kyc/webhook-endpoint/rotate-secret`, `/reactivate` | [Rotate the secret, clear a quarantine.](/corepass-connector/kyc/api#webhook-endpoint) `kyb:read` |
| `GET` | `/api/v3/kyc/billing/charges` | [KYC charges.](/corepass-connector/kyc/api#charges) `kyb:read` |
| `GET` | `/.well-known/kyc-jwks.json` | [Public keys for KYC attestations.](/corepass-connector/kyc/api#jwks) No API key. |
| `GET` | `/api/v1/blockchain/verified?user=…&items=…` | Older pre-check, kept unchanged. |

The KYC v1 and v2 endpoints answer `410` with reason `kyc_api_retired`. See [Retired endpoints](/corepass-connector/kyc/migration-from-v2#retired-endpoints).

Webhooks: [KYC webhooks](/corepass-connector/kyc/webhooks) · Attestations: [Verifying attestations](/corepass-connector/kyc/verifying-attestations) · Fields: [KYC fields](/corepass-connector/kyc/fields) · Statuses: [KYC statuses & error codes](/corepass-connector/kyc/statuses) · Moving from v2: [Migration guide](/corepass-connector/kyc/migration-from-v2)

## KYB

All KYB paths are on `https://api.corepass.net`. Responses are wrapped in `{ "success": true, "data": … }`. Errors are `{ "success": false, "error": { "code": …, "reason": "…", "message": "…" } }`. See [KYB error codes](./kyb/reference.md#error-responses).

### Webhook endpoint (`kyb:read`)

| Method | Path | Description |
| --- | --- | --- |
| `PUT` | `/api/v1/kyb/webhook-endpoint` | [Register or replace your endpoint.](./kyb/overview.md#register-a-webhook-endpoint) Returns the secret once. |
| `GET` | `/api/v1/kyb/webhook-endpoint` | Read the registered endpoint. |
| `POST` | `/api/v1/kyb/webhook-endpoint/rotate-secret` | [Rotate the secret.](./kyb/webhooks.md#secret-rotation) New deliveries use the new secret at once. |
| `POST` | `/api/v1/kyb/webhook-endpoint/reactivate` | Lift a quarantine. The queued backlog is then delivered. |

### Lookups (`kyb:read`)

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/api/v1/kyb/status/{walletAddress}` | [Verification status of a business.](./kyb/business-lookup.md#status) |
| `GET` | `/api/v1/kyb/verify/{walletAddress}` | [Status plus governance rules and team size.](./kyb/business-lookup.md#verification-details-and-governance-rules) |
| `GET` | `/api/v1/kyb/members/{walletAddress}` | [Member roster.](./kyb/business-lookup.md#members) |
| `GET` | `/api/v1/kyb/my-business` | [Your own organization's business.](./kyb/business-lookup.md#my-business) |
| `GET` | `/api/v1/kyb/pricing` | [Field names and pricing tiers.](./kyb/pricing-billing.md#tiers) |
| `GET` | `/api/v1/kyb/billing/account` | [Credit balance.](./kyb/pricing-billing.md#balance-and-charges) |
| `GET` | `/api/v1/kyb/billing/charges` | [Charge history.](./kyb/pricing-billing.md#balance-and-charges) |

### Data requests (`kyb:data-request`, plus `kyb:pii` for person-level fields)

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/api/v1/kyb/data-requests` | [Create by wallet address.](./kyb/data-requests.md#create-a-request-by-wallet-address) |
| `POST` | `/api/v1/kyb/data-requests/offers` | [Create a QR-code offer.](./kyb/data-requests.md#create-a-request-by-qr-code-offer) `Idempotency-Key` required. |
| `GET` | `/api/v1/kyb/data-requests/offers/{offerId}` | Poll an offer. |
| `POST` | `/api/v1/kyb/data-requests/offers/{offerId}/cancel` | Cancel an open offer. |
| `POST` | `/api/v1/kyb/data-requests/quote` | [Price quote.](./kyb/data-requests.md#quote-a-price-before-you-commit) |
| `GET` | `/api/v1/kyb/data-requests` | List and filter by `status`, `limit`. |
| `GET` | `/api/v1/kyb/data-requests/{requestId}` | Current state. |
| `POST` | `/api/v1/kyb/data-requests/{requestId}/cancel` | Cancel while `pending_approval`. |
| `GET` | `/api/v1/kyb/data-requests/{requestId}/deliveries` | Webhook delivery attempts. |
| `GET` | `/api/v1/kyb/data-requests/{requestId}/events?after_seq=` | Event stream. |
| `POST` | `/api/v1/kyb/data-requests/{requestId}/redeliver` | Send webhook events again. |
| `GET` | `/api/v1/kyb/data-requests/{requestId}/release` | [Pull the signed attestation.](./kyb/webhooks.md#pulling-instead-of-waiting) |
| `GET` | `/api/v1/kyb/documents/{businessWalletAddress}/{fieldName}` | [Fetch a released document file.](./kyb/data-requests.md#fetch-a-document) |

### Signature requests (`kyb:signature`)

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/api/v1/kyb/signature-requests` | [Create by wallet address.](./kyb/signature-requests.md#create-a-request) `Idempotency-Key` required. |
| `POST` | `/api/v1/kyb/signature-requests/offers` | Create a QR-code offer. `Idempotency-Key` required. |
| `GET` | `/api/v1/kyb/signature-requests/offers/{offerId}` | Poll an offer. |
| `POST` | `/api/v1/kyb/signature-requests/offers/{offerId}/cancel` | Cancel an open offer. |
| `GET` | `/api/v1/kyb/signature-requests` | List signature requests. |
| `GET` | `/api/v1/kyb/signature-requests/{requestId}` | Current state. |
| `POST` | `/api/v1/kyb/signature-requests/{requestId}/cancel` | Cancel while `pending_approval`. |
| `GET` | `/api/v1/kyb/signature-requests/{requestId}/deliveries` | Webhook delivery attempts. |
| `GET` | `/api/v1/kyb/signature-requests/{requestId}/events` | Event stream. |
| `GET` | `/api/v1/kyb/signature-requests/{requestId}/signature` | [Read the EIP-1271 signature.](./kyb/signature-requests.md#read-the-result) |

### KYB signing keys

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/.well-known/kyb-jwks.json` | Keys for verifying [KYB attestations](./kyb/verifying-attestations.md). They are separate from the login JWKS. Besides `keys`, the document also carries the required `issuer` and `typ`. |

## Conventions

- **Timestamps.** The KYC API uses ISO 8601 strings. The KYB API, all webhook envelopes and all JWT claims use Unix seconds.
- **CoreIDs and business wallet addresses** are 44 hex characters without a `0x` prefix, e.g. `cb54a31c718d343b45e558099ec503087f734433785d`. Login tokens carry them as `coreid:<address>` in `sub`.
- **Request bodies** are JSON. An unknown member is refused with `400 malformed_request`, so a misspelled field never passes unnoticed.
- **Idempotency.** Creates accept an `Idempotency-Key` header of 1 to 128 printable ASCII characters without spaces. It is required for offers and KYB signature requests, and recommended everywhere else. A replay returns the original object. Compare `requestId` or `offerId` to detect one: the status is normally `200` instead of `201`, but a replay within a few seconds can also answer `201`.
- **Errors.** Branch on `error.reason`. A `401` from the KYC and KYB APIs carries no `reason`, so handle it by status.
- **Webhook responses.** Answer any `2xx` within 10 seconds to acknowledge a delivery.
- **Money** is in CHF. Members ending in `Cents` are whole cents.
