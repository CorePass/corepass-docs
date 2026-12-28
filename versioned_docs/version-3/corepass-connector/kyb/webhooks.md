---
title: KYB webhooks
sidebar_label: Webhooks & Corepass-KYB-Signature
sidebar_position: 6
description: The KYB webhook envelope, event catalogue, pricing fields, the Corepass-KYB-Signature header, deduplication, retries and pulling results.
---

Every KYB event, whether for a data request or a signature request, is delivered to the one endpoint you [registered](./overview.md#register-a-webhook-endpoint), always in the same envelope:

```http title="Webhook delivery"
POST <your registered endpoint>
Content-Type: application/json
Corepass-KYB-Signature: t=1790850000,v1=<hex hmac>,kv=1
Corepass-Event-Id: 01K3QW8P4Z0M5R7T9V2X6B4Y8C
Corepass-Delivery-Attempt: 1
Corepass-Kyb-Api-Version: 2026-09-25
User-Agent: corepass-kyb-webhooks/1

{
  "event":       "kyb.data_request.released",
  "event_id":    "01K3QW8P4Z0M5R7T9V2X6B4Y8C",
  "stream_id":   "01K3QW1A0000000000000000AB",
  "seq":         2,
  "timestamp":   1790850000,
  "api_version": "2026-09-25",
  "data":        { "…": "routing and version fields only, see below" },
  "attestation": "eyJhbGciOiJSUzI1NiIs…"
}
```

| Field | Meaning |
| --- | --- |
| `event` | Event type. See the [catalogue](#event-catalogue). |
| `event_id` | 26-character ULID. It is identical on every retry and redelivery. **Use it to deduplicate.** |
| `stream_id` | The request this event belongs to. There's no top-level `request_id`. Inside the signed claims the same value appears as both `stream_id` and `request_id`. |
| `seq` | Sequence number within the stream. |
| `api_version` | Version of the envelope format, the same as the `Corepass-Kyb-Api-Version` header. It is separate from the `apiVersion` that the REST API reports. |
| `attestation` | RS256-signed JWT. Present on attested events only. **This is what you trust.** |

## Event catalogue

| Event | Attested | Carries |
| --- | :---: | --- |
| `kyb.data_request.pending_approval` | no | `request_id`, `business_wallet_address`, `fields[{name, hash, natural_person_pii, optional, subject_type}]`, `created_at`, `expires_at`, `price` (the reserved cost), `merchant_reference`, `action_id` once a vote has started, and `offer_id` when claimed from a QR offer. |
| `kyb.data_request.released` | **yes** | `request_id`, `business_wallet_address`, `released_at`, `field_count`, `refused_field_count`, `refused_fields[{field, hash, outcome}]`, `pii_included`, `attestation_ver`, `attestation_kid`, `attestation_expires_at`, `charge`. **The values are only inside the attestation.** |
| `kyb.data_request.refused` | no | `request_id`, `business_wallet_address`, `reason` ([list](./reference.md#data-request-refusal-reasons)), `refused_at`. Also sent when you cancel a request or when it fails. |
| `kyb.signature_request.pending_approval` | no | `request_id`, `business_wallet_address`, `digest`, `message_kind`, `created_at`, `expires_at`, `merchant_reference`, `action_id`, `offer_id`. You can check the digest before the vote finishes. |
| `kyb.signature_request.signed` | no\* | `signature`, `digest`, `message_kind`, `signed_at`, `verification{…}`. |
| `kyb.signature_request.refused` | no | `reason`, `digest`, `refused_at`. |
| `kyb.business.wallet_address_changed` | **yes** | A business you hold data about changed its wallet address. `business_wallet_address` is the new address, `previous_wallet_address` the old one, and `changed_at` the time. This event is not about a request: its `stream_id` starts with `biz_` and is not a request ID. |

:::note `pending_approval` can arrive twice
It can be sent when a request is created or claimed, and again when a vote starts, with a new `event_id`. A data request that you create by wallet address sends it only when a vote starts. So don't assume that `released` always has `seq` 2.
:::

`refused_fields[].outcome` says why a field released nothing: `NO_VALUE` (the business has none), `NOT_AVAILABLE` (CorePass can't answer it), `PII_NOT_APPROVED`, `UNKNOWN_FIELD` or `RETIRED_FIELD`.

\* A signed signature request isn't JWT-attested because the signature itself can be verified on-chain ([how](./signature-requests.md#verify-the-signature)). Wrapping it in another signature would add nothing.

:::danger Wallet address changes take effect immediately
After `kyb.business.wallet_address_changed`, the `previous_wallet_address` stops resolving **immediately**. There's no grace period and no forwarding. Don't keep the old address as an alias. You receive this event only for a business that released data to you.
:::

:::warning Verify every attestation, including unknown event types
New attested event types may be added. If your integration only verifies the event types it knows, it will accept a future event without verifying it. Verification costs one signature check. Skipping it for an unknown attested event throws away the whole guarantee.
:::

### Pricing fields

```jsonc title="Pricing on the wire"
// on pending_approval: the reserved amount
"price":  {"quoted_cents": 250, "currency": "CHF", "lines": [{"field": "BUSINESS_LEGAL_NAME", "tier": "A", "cents": 50}, {"field": "BUSINESS_VAT_NUMBER", "tier": "B", "cents": 200}]}
// on released: the actual charge (only released fields are billed)
"charge": {"charged_cents": 50, "currency": "CHF", "lines": [{"field": "BUSINESS_LEGAL_NAME", "tier": "A", "cents": 50}]}
```

Treat both as optional, because requests created before pricing was introduced don't have them. A request you can't afford is refused up front with `402 insufficient_credit`, before anyone is asked to vote. See [Pricing & billing](./pricing-billing.md).

## Signature verification

:::info The attestation JWT is your security boundary
**The attestation JWT is the proof of released data.** Verify it on every event that carries one.

`pending_approval`, `refused` and the signature-request events carry no attestation. For these, the [`Corepass-KYB-Signature` header](#signature-header) is the only proof that CorePass sent them. Before you act on one, check the header or read the request from the API.
:::

### The five checks that matter

Run them in this order. Reference code is in [Verifying attestations](./verifying-attestations.md).

1. The JWT `typ` is `kyb-attestation+jwt`. Check it **before** the signature, so a token of the wrong kind (such as a login token) is rejected right away.
2. `alg` is `RS256`. Hard-code it and never read the algorithm from the header.
3. The signature verifies against the key named by `kid`, from `https://api.corepass.net/.well-known/kyb-jwks.json`.
4. `iss` is `https://corepass.net/kyb`, `aud` is **your client domain UUID**, and `exp` / `iat` are valid, with a small clock-skew leeway. See [Issuer and audience](./verifying-attestations.md#issuer-and-audience).
5. The envelope's `event_id`, `stream_id` and `seq` equal the **signed** copies inside the claims. If they don't, something between CorePass and you relabelled the delivery.

### Deduplicate on `event_id`

No library does this for you. **Deduplicate on `event_id`.** It is byte-identical on every retry and every manual redelivery, and it's the *only* correct deduplication key. Don't use the timestamp or a hash of the body. Delivery is **at-least-once**, so you will sometimes see the same `event_id` twice. A unique index on `event_id` is enough. Record it in the **same transaction** as the data: if you record it first and saving fails, the retry looks like a duplicate and the data is lost.

### Checking the `Corepass-KYB-Signature` header {#signature-header}

The header is `t=<unix>,v1=<hex hmac>,kv=<secret version>`:

- The MAC is `HMAC-SHA256(secret, "<t>.<raw body bytes>")`, keyed with your endpoint `secret`, and hex-encoded in `v1`. The key is the 64-character secret string itself, not the bytes it encodes.
- Compare `t` against **your own clock** and allow **5 minutes** of skew. Never use a timestamp from the body.
- MAC the **exact bytes you received**, not a re-serialization of the parsed JSON.
- Compare the MACs in **constant time**.
- `kv` names the secret version. Keep your secrets by version, and see [Secret rotation](#secret-rotation).

The scheme is the same as for KYC, so the [KYC reference code](../kyc/webhooks.md#signature-header) works after you change the header name and the secrets.

## Secret rotation {#secret-rotation}

| Call | New deliveries | Previous secret |
| --- | --- | --- |
| `POST /api/v1/kyb/webhook-endpoint/rotate-secret` | Signed with the new secret at once, retries of older events included | Accept it until `previousSecretValidUntil`, 24 hours later, for deliveries that were already on their way |
| `PUT /api/v1/kyb/webhook-endpoint` | Signed with the new secret at once | Ends at once. There is no overlap. |

To rotate, use `rotate-secret` rather than a `PUT`. Make your receiver look up the secret by the `kv` member, and answer an unknown version with an error, so that the delivery is [retried](#retries-ordering-and-recovery) once you have stored the new secret. If you lose the response to a rotation, rotate again.

## Retries, ordering and recovery

- Return any **2xx** within **10 seconds** to accept a delivery. Anything else, including a timeout or a redirect, counts as a failure.
- Failed deliveries are retried with exponential backoff: the first retry after about **15 seconds**, doubling each time, with at most **2 hours** between attempts. After **10 attempts**, which is about **1 to 2 hours** after the first, the event is dead-lettered. You can still queue it again with `redeliver` while the release is retained.
- Events on one stream (`stream_id`) are delivered **in order**: `seq` 2 is never sent before `seq` 1 has succeeded or run out of retries.
- After **25 consecutive failures** your endpoint is **quarantined**. New requests then fail with `409 no_webhook_endpoint`, and events of existing requests keep queuing. Don't wait too long: a released payload is purged after 168 hours, and its event can then no longer be delivered. Clear the quarantine with `POST /api/v1/kyb/webhook-endpoint/reactivate`, and the backlog is then delivered automatically.
- If you think you missed something, `GET …/{requestId}/deliveries` shows each attempt and what your host returned, and `GET …/{requestId}/events?after_seq=` returns the full event stream. Both are available at any time. `POST …/{requestId}/redeliver` queues the events again.
- Redirects are never followed. The endpoint must resolve to a public address; loopback and metadata addresses are rejected.

## Pulling instead of waiting

If you missed a webhook and don't want to wait for redelivery, pull the release directly:

```bash title="Pull a release"
curl https://api.corepass.net/api/v1/kyb/data-requests/<requestId>/release \
  -H "Authorization: <YOUR_API_KEY>"
```

It returns the same attestation the webhook would have carried. **Verify it exactly as you would verify a webhook delivery.**

| Result | Meaning |
| --- | --- |
| `200` | The release, if it is still within retention. |
| `404 not_released` | Not released yet, or ended without a release. Read the request's status, and stop polling when it is final. |
| `410 payload_expired` | Released, but the values were purged after 168 hours. They **can't be signed again**. Create a new request if you need the data. |

## Multiple people answering one field

A company with two directors answers a director-level field **twice**. The entries differ only in `subject` (and value):

```jsonc title="Two answers to one field"
{"name": "BUSINESS_DIRECTOR_DOB", "subject_type": "DIRECTOR", "subject": "jana novak", "provenance": "VERIFIED_BY_REGISTRY", "value": "1980-04-12"},
{"name": "BUSINESS_DIRECTOR_DOB", "subject_type": "DIRECTOR", "subject": "tomas brik", "provenance": "VERIFIED_BY_REGISTRY", "value": "1975-11-03"}
```

:::warning Key on `name`, `subject_type` and `subject`
If you key on `name` alone, you'll silently lose one of the two answers.
:::

For directors and beneficial owners, `subject` is the person's normalized name, so it is personal data itself. For other parties it is an identifier. You pay for a field once, however many people answer it.

## What you're never told

Who voted, how each member voted, the tally, the threshold, or which member declined. A release's `approval` block contains only `{approved_at, action_id, threshold_met}`: a boolean and an audit handle. It is present only on a successful release.
