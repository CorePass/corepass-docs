---
title: KYB statuses & error codes
sidebar_label: Statuses & error codes
sidebar_position: 10
description: Status values, refusal reasons and HTTP error reasons of the KYB API.
---

## Status values

| Object | Lifecycle |
| --- | --- |
| Data request | `pending_approval` → `released` \| `refused` \| `cancelled` \| `failed` |
| Signature request | `pending_approval` → `signed` \| `refused` \| `cancelled` \| `expired` |
| Offer (QR code) | `OPEN` → `CLAIMED` \| `CANCELLED` \| `EXPIRED`. Single-use. It expires after 30 minutes by default (1 hour at most). |

### Data-request refusal reasons

Webhooks carry the value as `reason`, the request view as `reasonCode`. Signature requests use the same values, except `business_wallet_rotated`.

| Value | Meaning |
| --- | --- |
| `declined` | The business declined the request. |
| `threshold_not_met` | The vote didn't reach the business's approval threshold, or was still running when the window ended. |
| `expired` | The window ended before anyone started a vote. |
| `business_not_verified` | The business isn't (or is no longer) verified. |
| `business_wallet_rotated` | The business changed its wallet address while the request was open. |
| `cancelled_by_merchant` | You cancelled the request. |
| `unavailable` | The request couldn't be fulfilled. |

## Error responses

Non-2xx responses carry a machine-readable reason in `error.reason`, the HTTP status in `error.code`, and usually a human-readable `error.message`:

```json
{ "success": false, "error": { "code": 403, "reason": "pii_not_entitled", "message": "…" } }
```

| Reason | Status | What to do |
| --- | :---: | --- |
| `malformed_request` | 400 | Fix the request body or parameters. |
| `field_not_priced` | 400 | The field has no price yet. Check `/api/v1/kyb/pricing`. |
| *(none)* | 401 | The API key is missing or unknown. The error has only `code` and `message`, no `reason`. Send the key in `Authorization`, without a `Bearer` prefix. |
| `insufficient_credit`, `no_credit_account` | 402 | [Top up credit](./pricing-billing.md). For `insufficient_credit` the body can include `requiredChf`, `availableChf` and `quotedCents`. |
| `kyb_not_entitled` | 403 | Ask your CorePass contact for the entitlement the route needs (`kyb:read` or `kyb:data-request`). |
| `kyb_signature_not_entitled` | 403 | Ask for `kyb:signature`. |
| `pii_not_entitled` | 403 | Ask for `kyb:pii`, or remove the fields about directors, UBOs and other parties. The message names the fields at fault. |
| `business_not_found` | 404 | No business with that wallet address. |
| `request_not_found` | 404 | Unknown data-request or signature-request ID. |
| `offer_not_found` | 404 | Unknown offer ID. |
| `not_released` | 404 | Not released yet, or ended without a release. Read the request's status. |
| `not_signed` | 404 | Not signed yet, or ended without a signature. Read the request's status. |
| `not_authorised` | 404 | The document was never released to you. |
| `idempotency_key_conflict` | 409 | The `Idempotency-Key` was already used with a different request body. |
| `request_already_open` | 409 | There's already an open data request for this business and client domain, or 10 open signature requests. |
| `no_webhook_endpoint` | 409 / 404 | `409` on a create: [register a webhook endpoint](./overview.md#register-a-webhook-endpoint), or reactivate a quarantined one. `404` when you read, rotate or reactivate an endpoint that doesn't exist. |
| `request_not_open` | 409 | The request is already resolved (released, refused, cancelled or expired). |
| `offer_not_open` | 409 | The offer has already been claimed, cancelled or has expired. Create a new offer. |
| `endpoint_not_quarantined` | 409 | Reactivate was called on an endpoint that isn't quarantined. |
| `document_not_available` | 409 | The document is not approved at the moment. |
| `payload_expired` | 410 | The release was purged after its retention period. Create a new request. |
| `unknown_field` | 422 | A field name isn't in the vocabulary. See [KYB fields](./fields.md). |
| `retired_field` | 422 | The field name was retired. See [Retired names](./fields.md#retired-names). |
| `business_not_verified` | 422 | The business isn't KYB-verified. |
| `document_unreachable` | 422 | A file in `docs` can't be downloaded, is too large or has the wrong type. |
| `rate_limited` | 429 | A [cooldown or the daily quota](./overview.md#limits). `Retry-After` is a fixed 60 seconds, not the real waiting time. Don't retry in a loop. |
| `internal_error` | 500 | Unexpected error. Retry later, a create only with the same `Idempotency-Key`. |
| `not_implemented` | 501 | The operation isn't available yet. |
| `entitlement_unavailable` | 503 | The entitlement check is temporarily unavailable. **Retry.** Don't treat it as an authorization failure. |
| `verification_unavailable` | 503 / 504 | A backing service is temporarily unavailable or didn't answer in time. Retry later. |

Branch on `error.reason` rather than on the HTTP status code alone: several reasons share a status.

## Entitlements

See [Entitlements](./overview.md#entitlements) for what each one unlocks and how to get it.
