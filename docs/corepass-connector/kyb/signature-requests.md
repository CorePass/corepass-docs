---
title: Signature requests
sidebar_label: Signature requests
sidebar_position: 5
description: Ask a business to sign a text message or EIP-712 typed data, and verify the resulting EIP-1271 signature against the business wallet contract.
---

A **signature request** asks a business to sign a message or an EIP-712 typed-data document that **you** write. Examples are "We confirm the terms of order #48291" or a new version of your terms. Signature requests are **free**. They require the `kyb:signature` [entitlement](./overview.md#entitlements), and the business's `signature_requests` [governance rule](./overview.md#governance) decides how many members must approve.

## Create a request

`POST /api/v1/kyb/signature-requests`

```bash title="Request"
curl -X POST https://api.corepass.net/api/v1/kyb/signature-requests \
  -H "Authorization: <YOUR_API_KEY>" \
  -H "Idempotency-Key: terms-v3-acme" \
  -H "Content-Type: application/json" \
  -d '{
    "businessWalletAddress": "cb7147879011ea207df5b35a24ca6f0859dcfb145999",
    "messageKind": "TEXT",
    "message": "I accept the Example Supplier Terms v3, effective 2026-09-17.",
    "purpose": "Confirming acceptance of updated supplier terms",
    "expiresInSeconds": 3600
  }'
```

| Field | Notes |
| --- | --- |
| `Idempotency-Key` header | **Required** on every signature-request create, both direct and offer. |
| `businessWalletAddress` | The business to ask. Offers don't take it. |
| `messageKind` | `TEXT` or `TYPED_DATA`. |
| `message` | For `TEXT`: plain UTF-8, up to 4096 bytes. It is hashed **byte-for-byte as given**, with no trimming. |
| `typedData` | For `TYPED_DATA`: an EIP-712-shaped JSON document, up to 64 KB. Set exactly one of `message` or `typedData`, matching `messageKind`. |
| `docs` | Optional. Up to 10 files that the signature covers. See [Attach documents](#attach-documents). |
| `purpose` | **Required.** Shown to the members when they vote, 8–280 characters. |
| `reference` | Your own reference string, up to 280 characters. |
| `expiresInSeconds` | Optional. If omitted or `0`, it defaults to 24 hours. Other values are **clamped** to 5 minutes – 24 hours, not rejected. |

```json title="Response"
{
  "success": true,
  "data": {
    "requestId": "01J8Z4M2RSTVWXYZABCDEFGHJK",
    "businessWalletAddress": "cb7147879011ea207df5b35a24ca6f0859dcfb145999",
    "messageKind": "TEXT",
    "message": "I accept the Example Supplier Terms v3, effective 2026-09-17.",
    "digest": "0x<64-hex>",
    "docs": [],
    "status": "pending_approval",
    "expiresAt": 1789539600
  }
}
```

A client domain can have up to 10 open signature requests per business. See [Limits](./overview.md#limits).

:::info The digest is computed by CorePass
CorePass always computes the digest on its side. Never send your own. The `kyb.signature_request.pending_approval` webhook includes the `digest`, so you can check it before the vote finishes.
:::

### Check the digest {#digest}

Compute the digest yourself and compare it before you rely on a signature. Core Blockchain uses **SHA3-256** (FIPS 202), not Keccak:

```text title="TEXT"
SHA3-256("\x19Core Signed Message:\n" + <length of the message in bytes, decimal> + <message bytes>)

"hello" → 0x1b73999586e902d53f5282d51f9aec46237f46a6ed4e9dbba2fb50cf9a87596d
```

`TYPED_DATA` follows EIP-712 with SHA3-256 in place of Keccak, 22-byte Core addresses, and `networkId` in place of `chainId` in the domain.

### Attach documents {#attach-documents}

`docs` lists files that the members can open before they vote. The signature then covers the files as well as the message:

```json
"docs": [
  { "url": "https://merchant.example/terms/v3.pdf", "type": "application/pdf", "name": "Supplier Terms v3" }
]
```

- `url` is a public `https://` address without redirects. CorePass downloads the file when you create the request, and each member's phone downloads it again. Keep it available and **byte-for-byte unchanged** until the request ends.
- `type` is PDF, PNG, CSV, DOCX, XLSX or PPTX, given as its MIME type. The content must match.
- `name` has 1–200 characters and is shown to the members.
- Each file is at most 10 MiB.
- A file that can't be downloaded, is too large or has the wrong type fails with `422 document_unreachable`.

The response lists each file with its `sha256` and `sizeBytes`. With documents, the digest is:

```text
SHA3-256("\x19Core Signed Documents:\n" + <count> + "\n" + <32-byte digest of the message>
         + for each file: SHA3-256(name) + SHA3-256(type) + SHA-256(file))
```

### QR-code offers and management

As with data requests, you can create a signature request as a QR-code offer: `POST /api/v1/kyb/signature-requests/offers`. Like every create, it requires a [registered webhook endpoint](./overview.md#register-a-webhook-endpoint). For an offer, `expiresInSeconds` is the lifetime of the QR code (at most 3600), not the voting time. You also get the same read, list and cancel endpoints:

| Call | Purpose |
| --- | --- |
| `GET /api/v1/kyb/signature-requests/{requestId}` | Fetch the current state. |
| `GET /api/v1/kyb/signature-requests/{requestId}/deliveries` | Webhook delivery attempts. |
| `GET /api/v1/kyb/signature-requests/{requestId}/events` | Full event stream. |
| `POST /api/v1/kyb/signature-requests/{requestId}/cancel` | Withdraw while `pending_approval`. |
| `GET /api/v1/kyb/signature-requests/{requestId}/signature` | Read the signature once it's signed. |

## Read the result

```bash title="Request"
curl https://api.corepass.net/api/v1/kyb/signature-requests/01J8Z4M2RSTVWXYZABCDEFGHJK/signature \
  -H "Authorization: <YOUR_API_KEY>"
```

```json title="Response"
{
  "success": true,
  "data": {
    "requestId": "01J8Z4M2RSTVWXYZABCDEFGHJK",
    "businessWalletAddress": "cb7147879011ea207df5b35a24ca6f0859dcfb145999",
    "signature": "0x…",
    "digest": "0x<64-hex>",
    "messageKind": "TEXT",
    "signedAt": 1789538000,
    "verification": { "method": "eip1271", "contract": "cb7147879011ea207df5b35a24ca6f0859dcfb145999", "selector": "0x95f9a59b" }
  }
}
```

`404 not_signed` means that there is no signature yet, or that the request ended without one. Read the request's status to tell the two apart.

## Verify the signature

:::danger This is not an ECDSA signature
You **cannot** `ecrecover` it. It's an **EIP-1271** blob, `abi.encode(bytes[] memberSignatures)`, because only the business wallet contract knows the roster, voting weights and threshold at the time of signing.
:::

Verify it by calling the business wallet contract:

```text
BusinessWallet(<businessWalletAddress>).isValidSignature(digest, signature) == MAGICVALUE
```

:::warning Don't hard-code the Ethereum magic value
The magic value is **not** Ethereum's familiar `0x1626ba7e`. Core Blockchain hashes with SHA3-256 instead of Keccak, so the magic value is the first four bytes of `SHA3-256("isValidSignature(bytes32,bytes)")`, which is `0x95f9a59b`. Use `verification.selector` (and `verification.contract` / `verification.method`) from the response instead of an EIP-1271 constant from Ethereum tooling.
:::

## Status values

```text
pending_approval ──▶ signed
                 ├─▶ refused    (the vote did not carry, or did not finish in time)
                 ├─▶ cancelled  (you withdrew it)
                 └─▶ expired    (no vote was proposed in time)
```

`expired` is different from `refused`: `expired` means nobody started a vote before the expiry, and `refused` means a vote took place and didn't pass.
