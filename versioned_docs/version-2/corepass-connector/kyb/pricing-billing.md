---
title: KYB pricing & billing
sidebar_label: Pricing & billing
sidebar_position: 9
description: How KYB data requests are priced per disclosed field, how credit is reserved and charged, and how to read your balance.
---

**Only data requests cost money.** Business login, business lookups and signature requests are free.

## How it works

Data requests draw on a **prepaid CHF credit balance** per organization. Top it up in the dashboard under **Connector → Billing**. [KYC data requests](/corepass-connector/kyc/overview#billing) draw on the same balance. There's no payment step per request and no invoice per call.

1. **Quote (optional).** [`POST /api/v1/kyb/data-requests/quote`](./data-requests.md#quote-a-price-before-you-commit) shows the price without reserving anything.
2. **Reserve.** Creating a request **reserves** the full quoted amount right away, required and optional fields together. For a QR-code offer this happens when a member claims it. It appears as `price` on the request and on the `pending_approval` [event](./webhooks.md#pricing-fields).
3. **Charge.** When the data is released, you are **charged only for the fields that were actually released**. The charge appears as `charge` on the `released` event. A field the business doesn't have, a field your entitlement doesn't cover, or a field CorePass can't answer yet costs nothing. If the request is refused, cancelled, expires or fails, the whole reservation is returned.

If your balance can't cover a request, it is refused up front with `402 insufficient_credit`, before anyone is asked to vote.

## Pricing per field {#tiers}

Each [field](./fields.md) belongs to a pricing **tier**:

| Tier | Price (CHF) | What it covers |
| --- | ---: | --- |
| `FREE` | 0.00 | CorePass identifiers of the business |
| `A` | 0.50 | Basic identity and the parts of an address |
| `B` | 2.00 | Identifying numbers, contact details, full addresses, activity |
| `C` | 5.00 | CorePass's own verification state |
| `C2` | 12.00 | Documents |
| `D` | 5.00 | Everything about a director, beneficial owner or other party |
| `E_SANCTIONS`, `E_PEP` | 8.00 | Sanctions and PEP screening |
| `E_ADVERSE_MEDIA`, `E_MONITORING` | 10.00 | Adverse media screening, ongoing monitoring |
| `E_AML_VERDICT` | 5.00 | AML verdict |
| `E_AML_DETAIL` | 20.00 | AML detail |

You pay for a field once, however many people answer it. These are the launch prices. The API is **authoritative**, so read prices from it rather than hard-coding this table:

```bash title="Field names and tiers"
curl https://api.corepass.net/api/v1/kyb/pricing \
  -H "Authorization: <YOUR_API_KEY>"
```

```json title="Response (excerpt)"
{
  "success": true,
  "data": {
    "tiers": [{ "name": "A", "cents": 50 }],
    "fields": [{ "id": "BUSINESS_LEGAL_NAME", "tier": "A" }],
    "currency": "CHF",
    "payoutBps": 9000,
    "feeBps": 1000,
    "apiVersion": "2026-08-23"
  }
}
```

A field with tier `NONE` is not for sale, and naming it fails with `400 field_not_priced`.

## Balance and charges

```bash title="Balance"
curl https://api.corepass.net/api/v1/kyb/billing/account \
  -H "Authorization: <YOUR_API_KEY>"
```

```json title="Response"
{
  "success": true,
  "data": {
    "currency": "CHF",
    "totalChf": 500.00,
    "spentChf": 120.50,
    "frozenChf": 15.00,
    "availableChf": 364.50,
    "billingEnabled": true
  }
}
```

```bash title="Charge history"
curl https://api.corepass.net/api/v1/kyb/billing/charges \
  -H "Authorization: <YOUR_API_KEY>"
```

The charge history covers all client domains of your organization, newest first. Each entry has `requestId`, `merchantReference`, `businessWalletAddress`, `quotedCents`, `chargedCents`, `currency`, `ledgerState`, `createdAt` and `releasedAt`.

| `ledgerState` | Meaning |
| --- | --- |
| `RESERVED` | The request is open and the quoted amount is set aside. |
| `SPENT` | The data was released and charged. |
| `RELEASED` | The **reservation** was returned: refused, cancelled, expired or failed. It does not mean that data was released. |
| `FAILED` | The amount could not be settled. |
| `DISABLED` | Billing was off. |

`releasedAt` is the time the request ended, whatever the outcome.

:::warning Use `availableChf`
Base your decisions on **`availableChf`**, not `totalChf - spentChf`. That calculation ignores `frozenChf`, the amount reserved by requests that are still waiting for a vote.
:::

## Insufficient credit

A `402 insufficient_credit` response says by how much you are short. The amounts can be missing, and `402 no_credit_account` (your organization has never had credit) never has them:

```json
{ "success": false, "error": { "code": 402, "reason": "insufficient_credit", "message": "…", "requiredChf": 4.50, "availableChf": 1.10, "quotedCents": 450 } }
```
