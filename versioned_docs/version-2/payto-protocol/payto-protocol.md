---
title: PayTo Protocol
sidebar_position: 1
slug: /payto-protocol/
description: Create PayTo links and QR codes that CorePass can turn into reviewed payment requests.
---

PayTo is a URI scheme for describing a payment recipient and optional payment details. CorePass uses the [RFC 8905 URI structure](https://www.rfc-editor.org/rfc/rfc8905.html) with extensions for cryptocurrency networks and assets. Opening a PayTo URI starts a payment flow in CorePass; the user must still review and approve the transaction. A PayTo URI is not proof that a payment was made.

## Quick start

```text
payto://xcb/<recipient-address>?amount=ctn:3.14
```

This requests 3.14 CTN on Core mainnet. Replace `<recipient-address>` with a valid Core address. The `xcb` authority identifies the network; `ctn` in `amount` identifies the requested asset.

To integrate PayTo:

1. Build a URI using a supported network and a recipient address valid for that network. Percent-encode query values such as names and item descriptions.
2. Put the URI in a link or encode the complete URI as a QR code. CorePass handles `payto:` links registered with the operating system and PayTo QR codes scanned in the app. Browser support for opening a custom URI scheme varies by platform.
3. Let the user check the network, recipient, asset, amount, and network fee in CorePass before approving. Handle payment completion through your normal transaction or settlement flow, not by assuming the link was opened.

You can also create a link with the [PayTo generator](https://payto.money/). Check its output against the CorePass-supported fields below before sharing it.

## URI format

```text
payto://<network>/<recipient>?amount=<amount>[&<option>=<value>...]
```

The `payto://` authority form is recommended. CorePass also accepts the legacy `payto:<network>/<recipient>` form. An empty recipient path, such as `payto://xcb/?amount=1.5`, opens the send flow so the user can enter a recipient. An address in the URI must pass CorePass validation for the selected asset.

### Supported network identifiers

| Identifier | Requested native asset | Notes |
| --- | --- | --- |
| `xcb` | XCB | Core Blockchain |
| `ctn` | CTN | Core Token |
| `xab`, `tctn` | XCB, CTN | For test builds of the app. See the warning below. |
| `eth` | ETH | Ethereum |
| `btc` | BTC | Bitcoin |
| `bnb` | BNB | BNB Chain |
| `pol` | POL | Polygon |
| `sol` | SOL | Solana |

:::warning `xab` and `tctn` don't make a link safe for testing
The installed app decides which Core network a payment uses, not the link. The production app treats `xab` as `xcb` and `tctn` as `ctn`, so `payto://xab/?amount=5` asks for 5 **real** XCB. For a test link, always include a testnet recipient address (it starts with `ab`). The production app refuses that address.
:::

For an imported token on Core, Ethereum, BNB Chain, Polygon, or Solana, use the chain's identifier and prefix the amount with the token's contract address or symbol. CorePass first looks for that token in the user's imported tokens. A contract address is less ambiguous than a symbol. If the token is unavailable, CorePass can prompt the user to import it. Bitcoin token requests are not supported.

### Parameters CorePass uses

| Parameter | Meaning | Example |
| --- | --- | --- |
| `amount` | Decimal amount of the network's native asset, or `<token-identifier>:<decimal-amount>` for a token | `amount=1.5`, `amount=ctn:3.14` |
| `fiat` | Fiat currency code for a Core-network request; the numeric `amount` is then a fiat amount that CorePass converts before payment | `amount=50&fiat=USD` |
| `dl` | Deadline. Values below `525600` mean minutes from when the URI is opened; larger values are Unix timestamps in seconds | `dl=30`, `dl=1893456000` |
| `org` | Organization name displayed with the request | `org=Example%20Store` |
| `item` | Item or purpose displayed with the request | `item=Order%20%23123` |

Parameter names are handled without regard to case. Encode spaces and reserved characters in values. A deadline that has passed is shown as expired and disables payment. CorePass currently converts fiat amounts only for Core assets; use `amount=50&fiat=USD`, not `fiat=USD:50`.

:::warning Use `fiat` only with `xcb` and `ctn`
On any other network, CorePass ignores `fiat` and reads the number as a crypto amount. `payto://eth/<address>?amount=50&fiat=USD` asks for **50 ETH**.
:::

Keep amounts to at most 15 significant digits. Longer ones can be rounded. Don't use the word `login` in `org` or `item` of a QR code, because the scanner would take the code for a login request.

For example, a request with merchant context and a 30-minute deadline is:

```text
payto://xcb/<recipient-address>?amount=ctn:3.14&org=Example%20Store&item=Order%20%23123&dl=30
```

The `rc` recurrence parameter and other generic RFC 8905 options, such as `message` and `receiver-name`, do not currently create recurring payments or populate the CorePass payment review. Do not rely on them for payment behavior. CorePass extends the RFC's amount convention with plain numeric amounts and cryptocurrency token identifiers; this is the CorePass payment profile rather than a claim that every such amount follows RFC 8905's currency rules.

## What the user sees

CorePass identifies the asset from the URI, validates a supplied recipient, and opens the send flow. If the user scans a PayTo QR code while viewing a different asset, CorePass asks whether to switch to the requested asset or continue with the current one. Continuing with the current asset keeps only the address; the requested amount is not carried across. The user can edit payment details before confirming.

The `org` and `item` fields are display text supplied by whoever created the URI. They do not authenticate a merchant. Users should verify the recipient, network, amount, and fee before sending. Transactions require the user's approval in CorePass.

## Supported actions in CorePass

- Open a `payto:` link on Android or iOS, or scan a PayTo QR code in the app.
- Generate PayTo receive QR codes for built-in assets. The receive screen shows an address QR code for imported tokens.
- Prefill the recipient, network, and requested crypto amount; allow an open request with no recipient.
- Resolve imported tokens on supported token chains and offer an import flow when a requested token is unavailable.
- Display organization, item, and deadline details, and prevent payment after expiry.
- Convert a fiat-denominated amount for Core assets when both `amount` and `fiat` are present.
- Let the user review and approve the transaction. CorePass does not schedule recurring payments from `rc`.
