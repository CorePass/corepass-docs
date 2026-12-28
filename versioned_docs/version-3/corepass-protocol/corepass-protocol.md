---
title: CorePass Protocol
sidebar_label: Overview and actions
sidebar_position: 1
description: The corepass URI scheme. Build links and QR codes for login, message signing, typed data and transactions, and recognize the links that CorePass services create.
---

The `corepass:` URI scheme opens an action in the CorePass app, from a link, a button or a QR code. The user always sees what is requested and approves or rejects it.

:::tip Do you need this page?
For login, KYC and KYB, use [CorePass Connector](../corepass-connector/what-is-connector.md). It creates the links and checks the signatures for you. Use this page when you want a signature or a transaction from the app directly.
:::

## Format {#definition}

```txt
        action  coreId      parameters
         ┌─┴─┐  ┌─┴─┐ ┌─────────┴─────────┐
corepass:sign/cb00…?data=0x…&dl=…&conn=…
└───┬──┘ └────┬────┘└──────────┬─────────┘
scheme       path             query
```

- **Scheme:** always `corepass:`, followed directly by the action. Don't add `//`.
- **Action:** one of the [actions](#actions) below. Keep the slash after it, even without a CoreID: `corepass:sign/?data=…`.
- **CoreID:** optional. The account that must answer, in lower case. Without it, CorePass uses the user's active account. In a scanned QR code without a CoreID it can be another account on the device, so name the CoreID if it matters, and always check the `coreID` in the answer.
- **Query:** parameters joined with `&`. Names are case-sensitive.

### Encoding

Encode each parameter **value** once with `encodeURIComponent`. Don't encode the scheme, the action, the slash or the `=` and `&` separators.

```js title="buildLink.js"
export function corepassLink(action, coreId, params) {
  const query = Object.entries(params)
    .map(([key, value]) => `${key}=${encodeURIComponent(value)}`)
    .join("&");
  return `corepass:${action}/${coreId ?? ""}?${query}`;
}
```

:::caution Words to avoid in QR codes
The scanner in the app recognizes some codes by a word anywhere in their text. Don't use `login`, `typedData`, `kycReq` or `product-nft` in the values of a QR code for another action, for example in a callback URL such as `https://example.com/login/callback`.
:::

## Actions {#actions}

| Action | Purpose | Who creates the link |
| --- | --- | --- |
| [`login`](#login-request) | Prove control of a CoreID by signing a session | You, or CorePass Connector |
| [`sign`](#request-signature) | Sign a message | You |
| [`td`](#typed-data) | Sign structured data (EIP-712 style) | You |
| [`tx`](#request-blockchain-transaction) | Send a transaction on Core Blockchain | You |
| *(none)* | [Share a CoreID](#data-transfer) | You, or the app |
| [`import-token`](./token-import.md) | Open the token importer | You |
| [`passkey-restore`](../passkeys/recovery.md) | Recover access to a site | Your site |
| [`bizauth`, `bizdata`, `bizsign`, `kycdata`](#connector-links) | Business login, KYB and KYC offers | CorePass Connector only |

`request` and `access` are [retired](#retired-actions).

## How you receive the answer {#transport}

`sign`, `login` and `tx` take a `type` parameter:

| `type` | What happens |
| --- | --- |
| `callback` (default) | CorePass sends the answer with an HTTP `POST` as JSON to the URL in `conn`. Answer with status **`200`**. CorePass shows any other status, including `201` and `204`, as a failure. |
| `app-link` | CorePass opens the URL in `conn` with the answer as query parameters. Use a `conn` URL without a query string or fragment. |
| `qr` | CorePass shows the answer as a QR code that contains JSON. Nothing is sent. |

`conn` is required for `callback` and `app-link`. Always use `https`.

:::warning Don't use `nfc` and `p2p`
The app doesn't deliver answers for these types. The user would approve, and you would receive nothing.
:::

## Login request {#login-request}

`corepass:login/[coreId]?sess=<session>&conn=<url>&type=<type>`

| Parameter | Required | Value |
| --- | :---: | --- |
| `sess` | yes | A random, single-use session value as **hex**, for example `0x` and 64 hex characters |
| `conn` | for `callback`, `app-link` | Where the answer goes |
| `type` | no | See [above](#transport). Used only when the operating system opens the link. A scanned login code always uses `callback` and the active account. |

```text
corepass:login/?sess=0x7a1d9d1e…&conn=https%3A%2F%2Fprovider.example%2Fcorepass
```

```json title="POST body, or the content of the QR code"
{ "signature": "0x…", "session": "0x7a1d9d1e…", "coreID": "cb…" }
```

```text title="app-link"
https://provider.example/corepass?signature=0x…&session=0x7a1d9d1e…&coreID=cb…
```

The signature is over the SHA3-256 hash of the session bytes. See [Check a signature](#check-a-signature).

For a normal web or app login, use [Login with CorePass](../corepass-connector/authentication.md) instead. It gives you a standard OAuth 2.0 flow and signed tokens.

## Request a signature {#request-signature}

`corepass:sign/[coreId]?data=<hex>&dl=<deadline>&conn=<url>&type=<type>`

| Parameter | Required | Value |
| --- | :---: | --- |
| `data` | yes | The bytes to sign, as hex with an even number of digits |
| `dl` | yes | Deadline, Unix time in **seconds**. A link without it does nothing. |
| `conn` | for `callback`, `app-link` | Where the answer goes. The parameter is `conn`, not `callback`. |
| `type` | no | See [above](#transport) |

```js title="Sign a text message"
const text = `Confirm order 48291 at shop.example\nCode: ${crypto.randomUUID()}`;
const data = "0x" + Buffer.from(text, "utf8").toString("hex");

const link = corepassLink("sign", null, {
  data,
  dl: Math.floor(Date.now() / 1000) + 15 * 60,
  conn: "https://shop.example/corepass/signed",
});
```

The answer contains `signature` and `coreID`:

```json
{ "signature": "0x…", "coreID": "cb…" }
```

:::caution The callback body is a JSON string
For `sign`, the app sends the JSON object **encoded a second time**, as a JSON string. Parse the body, and parse the result again if it is a string. The `qr` and `app-link` answers are not affected, and neither are the other actions.

```js
let answer = JSON.parse(rawBody);
if (typeof answer === "string") answer = JSON.parse(answer);
```
:::

The signature is over the raw bytes of `data`, without a prefix and without hashing. Put your domain, the purpose and a single-use code into the message, so that a signature can't be reused elsewhere.

## Typed data {#typed-data}

`corepass:td/[coreId]?td=<json>&data=<json>&dl=<deadline>&conn=<url>`

Signs structured data in the style of [EIP-712](https://eips.ethereum.org/EIPS/eip-712). The document is split over two parameters:

| Parameter | Required | Value |
| --- | :---: | --- |
| `td` | yes | JSON with `domain`, `types` and `primaryType` |
| `data` | yes | JSON with the message itself |
| `dl` | yes | Deadline, Unix time in **seconds** |
| `conn` | yes | Where the answer goes. `td` always uses `callback` and ignores `type`. |

```js title="Sign typed data"
const td = {
  domain: { name: "Example Shop", version: "1", networkId: 1 },
  primaryType: "Order",
  types: {
    EIP712Domain: [
      { name: "name", type: "string" },
      { name: "version", type: "string" },
      { name: "networkId", type: "uint256" },
    ],
    Order: [
      { name: "id", type: "string" },
      { name: "buyer", type: "address" },
      { name: "amount", type: "uint256" },
    ],
  },
};
const data = { id: "48291", buyer: "cb…", amount: "1000" };

const link = corepassLink("td", null, {
  td: JSON.stringify(td),
  data: JSON.stringify(data),
  dl: Math.floor(Date.now() / 1000) + 15 * 60,
  conn: "https://shop.example/corepass/signed",
});
```

```json title="POST body"
{ "signature": "0x…", "coreID": "cb…" }
```

The rules differ from Ethereum tooling in these points:

- Every hash is **SHA3-256**, not Keccak.
- The domain uses `networkId` instead of `chainId`.
- Declare `EIP712Domain` in `types` with every field of `domain`. Without the declaration, the domain is **not** covered by the signature.
- An `address` is a 44-character Core address in lower case.
- Send integers as decimal strings. Negative integers and values of 2^255 or more are not supported.
- Fixed-size `bytesN` types such as `bytes32` are not supported. Use `bytes` or `string`.
- Give every declared field a value. A missing or `null` value makes the request fail.

## Request a transaction {#request-blockchain-transaction}

`corepass:tx/[coreId]?to=<address>&val=<ore>&data=<hex>&conn=<url>&type=<type>`

| Parameter | Required | Value |
| --- | :---: | --- |
| CoreID in the path | no | The sender |
| `to` | yes | The receiver's Core address. Check it yourself before you build the link. |
| `val` | yes | The amount in **ore**, as a whole number. 1 XCB is 10^18 ore. Use `0` for a pure contract call. |
| `data` | no | Contract call data, as **hex** |
| `conn` | for `callback`, `app-link` | Where the transaction hash goes |
| `type` | no | See [above](#transport) |
| `ep`, `el`, `nc` | no | Energy price in ore, energy limit, nonce. Leave them out unless you need them. |

```text
corepass:tx/?to=cb…&val=1000000000000000000&conn=https%3A%2F%2Fshop.example%2Fcorepass%2Ftx
```

```json title="POST body"
{ "txHash": "0x…", "coreID": "cb…" }
```

- **The hash is not a proof of payment.** The app sends it right after it has broadcast the transaction, before it is confirmed. Look the transaction up on the blockchain, and check the receiver, the amount and the confirmations.
- **There is no deadline.** A `tx` link stays valid until the user acts. Don't publish one that must not be used later.
- **Always set `conn` or `type=qr`.** Without `conn`, the transaction is still sent and the user then sees an error, which can lead to a second payment.
- The approval screen shows the sender, receiver, amount and data. It does not show `ep`, `el` and `nc`. If you set a high energy price, tell the user in your own UI.

To request a payment, prefer the [PayTo protocol](../payto-protocol/payto-protocol.md). It supports tokens and more networks, and opens the normal send screen.

## Share a CoreID {#data-transfer}

`corepass:<coreId>`

Opens a screen for that CoreID. The app creates this code when a user shares their CoreID. Other parameters are ignored.

## Links created by CorePass Connector {#connector-links}

CorePass services create these links. Show them exactly as you receive them, and never build or change one yourself:

| Link | Created by |
| --- | --- |
| `corepass:kycdata/?app=…&exp=…&offer=…&tok=…` | [KYC offers](../corepass-connector/kyc/api.md#create-an-offer-qr-code) |
| `corepass:bizdata/?app=…&exp=…&offer=…&tok=…` | [KYB data request offers](../corepass-connector/kyb/data-requests.md#create-a-request-by-qr-code-offer) |
| `corepass:bizsign/?app=…&exp=…&offer=…&tok=…` | [KYB signature request offers](../corepass-connector/kyb/signature-requests.md#qr-code-offers-and-management) |
| `corepass:bizauth/?app=…&aud=…&conn=…&sess=…` | The [business login](../corepass-connector/kyb/business-login.md) page |

`tok` is a secret: whoever has the link can claim the offer. Don't log it, and don't send it to an external QR code service.

## Check a signature {#check-a-signature}

CorePass accounts sign with **Ed448**. A signature is `0x` and 342 hex characters: 114 bytes of signature, followed by the 57-byte public key.

1. Split the value into signature and public key.
2. Verify the signature over the message:
   - `login`: the SHA3-256 hash of the session bytes
   - `sign`: the bytes of `data`
   - `td`: the typed-data digest
3. **Bind the key to the CoreID.** Hash the public key with SHA3-256 and take the last 20 bytes. They must equal the last 40 hex characters of the `coreID`. Without this check, a valid signature proves nothing about the CoreID.
4. Check that the session or code is one you issued, that it hasn't expired, and that it wasn't used before.

```js title="verify.js"
import { createHash, createPublicKey, verify } from "node:crypto";

const hex = (value) => Buffer.from(value.replace(/^0x/, ""), "hex");
const sha3 = (bytes) => createHash("sha3-256").update(bytes).digest();
// ASN.1 header of an Ed448 public key (RFC 8410)
const ED448_SPKI = Buffer.from("3043300506032b6571033a00", "hex");

// message: a Buffer with the bytes named in step 2
export function isSignedBy(coreId, message, signatureHex) {
  const blob = hex(signatureHex);
  if (blob.length !== 171) return false;
  const signature = blob.subarray(0, 114);
  const publicKey = blob.subarray(114);

  const address = sha3(publicKey).subarray(12).toString("hex");
  if (coreId.length !== 44 || coreId.slice(4).toLowerCase() !== address) return false;

  const key = createPublicKey({
    key: Buffer.concat([ED448_SPKI, publicKey]),
    format: "der",
    type: "spki",
  });
  return verify(null, message, key, signature);
}
```

A **business** wallet is a contract and doesn't sign this way. See [Verify the signature](../corepass-connector/kyb/signature-requests.md#verify-the-signature) in the KYB section.

## Retired actions {#retired-actions}

| Link | Replacement |
| --- | --- |
| `corepass:request/…` (data request) | [KYC data requests](../corepass-connector/kyc/overview.md) |
| `corepass:access/…` (entry policy) | [KYC data requests](../corepass-connector/kyc/overview.md) |
| `attr`, `type` and `exp` on `corepass:<coreId>` | [KYC data requests](../corepass-connector/kyc/overview.md) |

The app no longer transfers personal data from the phone to a requester. It tells the user that a `request` or `access` link is no longer supported and does nothing else.
