---
title: Data requests
sidebar_label: Data requests
sidebar_position: 4
description: Ask a business to release verified company, director and UBO data — directly by wallet address or via a QR-code offer — and manage the request lifecycle.
---

A **data request** asks a business to release verified fields, such as its legal name, registration number, directors or beneficial owners. The business's members vote according to its `data_requests` [governance rule](./overview.md#governance). If the vote passes, you receive the values in a **signed attestation** on your [webhook](./webhooks.md).

**Requirements:** the `kyb:data-request` entitlement (plus `kyb:pii` for fields about people), a [registered webhook endpoint](./overview.md#register-a-webhook-endpoint) and enough [prepaid credit](./pricing-billing.md).

## Create a request by wallet address

Use this when you already know the business's wallet address, for example from [business login](./business-login.md) (`ext.business.id`) or a [lookup](./business-lookup.md).

`POST /api/v1/kyb/data-requests`

```bash title="Request"
curl -X POST https://api.corepass.net/api/v1/kyb/data-requests \
  -H "Authorization: <YOUR_API_KEY>" \
  -H "Idempotency-Key: order-48291-kyb" \
  -H "Content-Type: application/json" \
  -d '{
    "businessWalletAddress": "cb7147879011ea207df5b35a24ca6f0859dcfb145999",
    "fields": ["BUSINESS_LEGAL_NAME", "BUSINESS_REGISTRATION_NUMBER"],
    "optionalFields": ["BUSINESS_VAT_NUMBER"],
    "purpose": "Verifying supplier legal identity before onboarding",
    "reference": "order-48291"
  }'
```

| Field | Notes |
| --- | --- |
| `businessWalletAddress` | Required on this endpoint. Offers don't take it (see below). |
| `fields` / `optionalFields` | Names from the [field reference](./fields.md), or bare 64-character hex field hashes. **Up to 200 in total.** If you name a natural-person (director, UBO or other party) field without `kyb:pii`, the whole call is refused with `403 pii_not_entitled`, and the response names the fields at fault. |
| `purpose` | **Required.** Free text, 8–280 characters after normalization. It is shown to the business's members when they vote. |
| `reference` | Your own order or reference string, up to 280 characters. It is echoed back on webhooks. |
| `Idempotency-Key` header | Recommended. A retry with the same key and body returns the original request instead of creating a duplicate. The same key with other content fails with `409 idempotency_key_conflict`. |

```json title="Response: 201 Created (200 on an idempotent replay)"
{
  "success": true,
  "data": {
    "requestId": "01J8Z3K9QABCDEFGHJKMNPQRST",
    "businessWalletAddress": "cb7147879011ea207df5b35a24ca6f0859dcfb145999",
    "purpose": "Verifying supplier legal identity before onboarding",
    "fields": [
      { "name": "BUSINESS_LEGAL_NAME", "hash": "…", "naturalPersonPii": false, "optional": false, "subjectType": "BUSINESS", "answerable": true, "retired": false },
      { "name": "BUSINESS_REGISTRATION_NUMBER", "hash": "…", "naturalPersonPii": false, "optional": false, "subjectType": "BUSINESS", "answerable": true, "retired": false },
      { "name": "BUSINESS_VAT_NUMBER", "hash": "…", "naturalPersonPii": false, "optional": true, "subjectType": "BUSINESS", "answerable": true, "retired": false }
    ],
    "status": "pending_approval",
    "createdAt": 1758000000,
    "expiresAt": 1758086400,
    "reference": "order-48291",
    "attestationAudience": "<your client domain UUID>",
    "price": {
      "quotedCents": 300,
      "currency": "CHF",
      "lines": [
        { "field": "BUSINESS_LEGAL_NAME", "tier": "A", "cents": 50 },
        { "field": "BUSINESS_REGISTRATION_NUMBER", "tier": "A", "cents": 50 },
        { "field": "BUSINESS_VAT_NUMBER", "tier": "B", "cents": 200 }
      ]
    },
    "apiVersion": "2026-08-23"
  }
}
```

- `price` is the amount **reserved** now. You are charged only for the fields that are actually released.
- `answerable: false` marks a field that CorePass can't answer yet.
- The view never contains values. They exist only in the [release](./webhooks.md#pulling-instead-of-waiting).

:::info One open request per business
Each client domain can have only one open request per business at a time. A second create while one is pending returns `409 request_already_open`. See [Limits](./overview.md#limits) for the cooldown and the daily quota.
:::

## Create a request by QR code (offer)

Use an **offer** when you don't know the business's wallet address, for example at a counter or on a sign-up page. It works like the KYC QR flow.

`POST /api/v1/kyb/data-requests/offers`

```bash title="Request"
curl -X POST https://api.corepass.net/api/v1/kyb/data-requests/offers \
  -H "Authorization: <YOUR_API_KEY>" \
  -H "Idempotency-Key: till-3-2026-09-17-0001" \
  -H "Content-Type: application/json" \
  -d '{"fields": ["BUSINESS_LEGAL_NAME"], "purpose": "Trade account application", "reference": "till-3"}'
```

:::warning `Idempotency-Key` is required for offers
If you retry without a key, a second QR code is created, and a claim on it would be wasted.
:::

```json title="Response"
{
  "success": true,
  "data": {
    "offerId": "01K3QW8P4Z0M5R7T9V2X6B4Y8C",
    "status": "OPEN",
    "link": "corepass:bizdata/?app=…&exp=1758001800&offer=01K3…&tok=<64-hex>",
    "qrcode": "<base64 PNG>",
    "expiresAt": 1758001800
  }
}
```

The body takes the same fields as a direct request, without `businessWalletAddress`, plus an optional `expiresInSeconds` (at most 3600; `0` or absent means 1800; larger values are refused).

Show `qrcode` on screen as `data:image/png;base64,<qrcode>`, or `link` as a button on mobile. A member scans it and chooses **which of their businesses** it applies to. The data request is created at that moment, so you learn which business claimed it only afterwards, from the `kyb.data_request.pending_approval` [webhook](./webhooks.md#event-catalogue) (it carries `offer_id`) or by polling the offer:

```bash title="Poll an offer"
curl https://api.corepass.net/api/v1/kyb/data-requests/offers/<offerId> \
  -H "Authorization: <YOUR_API_KEY>"
```

:::danger Treat the offer link as a secret
Don't log `link` or its token. They are returned **only once**, in the create response, and CorePass stores only a hash. An offer is single-use and short-lived: 30 minutes by default, 1 hour at most.
:::

:::note Retrying an offer
A retry with the same `Idempotency-Key` returns the original offer **without** `link` and `qrcode`. If you lost the first response, cancel that offer and create a new one with a new key.
:::

Nothing is reserved when you create an offer. The price is reserved when a member claims it. If your credit is too low at that moment, the claim fails on the phone and you are not told, so keep enough credit for the offers you have handed out.

## Manage a request

| Call | Purpose |
| --- | --- |
| `GET /api/v1/kyb/data-requests/{requestId}` | Fetch the current state. |
| `GET /api/v1/kyb/data-requests?status=pending_approval&limit=25` | List and filter. `status` may repeat and is one of `pending_approval`, `released`, `refused`, `cancelled`, `failed`. `limit` is 25 by default and at most 100. |
| `POST /api/v1/kyb/data-requests/{requestId}/cancel` | Withdraw a request while it is `pending_approval`. This emits a `refused` event with `reason: cancelled_by_merchant`. On a resolved request it returns `409 request_not_open`. |
| `GET /api/v1/kyb/data-requests/{requestId}/deliveries` | Log of each webhook delivery attempt. Check it before you contact support. |
| `GET /api/v1/kyb/data-requests/{requestId}/events?after_seq=` | The request's full event stream, paginated by sequence number. A released event includes the attestation, and so the values. |
| `POST /api/v1/kyb/data-requests/{requestId}/redeliver` | Send **all** of this request's webhook events again, delivered ones included. Answers `202`. `event_id`s don't change. |
| `GET /api/v1/kyb/data-requests/{requestId}/release` | **Pull the result directly** if you missed the webhook or don't trust it. See [Pulling instead of waiting](./webhooks.md#pulling-instead-of-waiting). |

:::caution Released data cannot be recalled
Cancel only works while a request is `pending_approval`. After a release, the data has been disclosed, and cancelling returns `409 request_not_open`.
:::

## Fetch a document

`GET /api/v1/kyb/documents/{businessWalletAddress}/{fieldName}`

The five `BUSINESS_*_DOCUMENT_IMAGE_URL` [fields](./fields.md#company-documents) release a link to a file. Fetch it with your API key:

```bash title="Request"
curl -o extract.pdf \
  https://api.corepass.net/api/v1/kyb/documents/cb7147879011ea207df5b35a24ca6f0859dcfb145999/BUSINESS_REGISTRY_EXTRACT_DOCUMENT_IMAGE_URL \
  -H "Authorization: <YOUR_API_KEY>"
```

- The response is the raw file with its `Content-Type`. Treat it as an untrusted file: check the type and size, and never render it as a page.
- Only a client domain that the field was released to can fetch it. Otherwise: `404 not_authorised`.
- If the document is no longer approved when you fetch it: `409 document_not_available`.
- Download the file when you receive the release if you need to keep it.
- Send your API key only to `https://api.corepass.net`.

## Quote a price before you commit

`POST /api/v1/kyb/data-requests/quote`

```bash title="Request"
curl -X POST https://api.corepass.net/api/v1/kyb/data-requests/quote \
  -H "Authorization: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{"fields": ["BUSINESS_LEGAL_NAME", "BUSINESS_REGISTRATION_NUMBER"]}'
```

```json title="Response"
{
  "success": true,
  "data": {
    "lines": [
      { "field": "BUSINESS_LEGAL_NAME", "tier": "A", "cents": 50 },
      { "field": "BUSINESS_REGISTRATION_NUMBER", "tier": "A", "cents": 50 }
    ],
    "totalCents": 100,
    "currency": "CHF"
  }
}
```

The quote body has only `fields`. Put your required and optional fields in that one list, because a create prices both. Use field **names**, not hashes. A name without a price fails with `400 field_not_priced`.

A quote doesn't reserve anything. The actual create can still fail with `402 insufficient_credit` if your balance changes in the meantime. See [Pricing & billing](./pricing-billing.md).

## Lifecycle

```text
pending_approval ──▶ released
                 ├─▶ refused     (see the refusal reasons)
                 ├─▶ cancelled   (you withdrew it)
                 └─▶ failed      (CorePass could not complete it)
```

The request view names the cause in `reasonCode`, and the `refused` webhook names it in `data.reason`. See the [refusal reasons](./reference.md#data-request-refusal-reasons).

A data request stays open for a fixed **24 hours**. If no vote was started by then, it is refused with `expired`. If a vote was still running, it is refused with `threshold_not_met`.

A released request can still contain **no values**, for example when the business has none of the fields you asked for. Check `field_count` on the `released` event.
