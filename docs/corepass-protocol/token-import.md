---
title: Token import links
sidebar_label: Token import links
sidebar_position: 2
description: Open the CorePass token importer from a link or button, with the network, contract address and optional token details filled in.
---

A token import link opens the token importer in CorePass with your token filled in. Use it for an "Add to CorePass" button on a token page, a wallet guide or a block explorer.

```text
corepass://import-token?network=<network>&address=<contract address>
```

The link never imports anything by itself. The user signs in to CorePass, reviews the token and confirms.

## Parameters

| Parameter | Required | Value |
| --- | :---: | --- |
| `network` | yes | `xcb` (Core), `eth` (Ethereum), `bnb` (BNB Chain), `pol` (Polygon) or `sol` (Solana) |
| `address` | yes | The token's contract address, or the mint address on Solana |
| `name` | no | Suggested name, at most 64 characters |
| `ticker` | no | Suggested symbol, at most 16 characters, no spaces |
| `decimals` | no | Suggested number of decimals, a whole number from 0 to 255 |

- Write parameter names in **lower case**, each one at most once. Percent-encode the values.
- Bitcoin is not supported, because the importer has no Bitcoin tokens.
- CorePass ignores parameters that it doesn't know.
- `corepass://corepass.net/import-token?…` works too and does the same.

### Addresses

| Network | Rule |
| --- | --- |
| `xcb` | A valid Core address for the network the app runs on. The production app accepts mainnet addresses, which start with `cb`. |
| `eth`, `bnb`, `pol` | `0x` and 40 hex characters. An address with mixed upper and lower case must have a valid checksum. |
| `sol` | A valid Solana address. It is case-sensitive. |

## Build a link

```js title="importTokenLink.js"
export function importTokenLink({ network, address, name, ticker, decimals }) {
  const params = new URLSearchParams({ network, address });
  if (name) params.set("name", name);
  if (ticker) params.set("ticker", ticker);
  if (decimals !== undefined) params.set("decimals", String(decimals));
  return `corepass://import-token?${params}`;
}
```

```html title="A button on a web page"
<a href="corepass://import-token?network=eth&amp;address=0x…&amp;name=Example%20Token&amp;ticker=EXT&amp;decimals=18">
  Add to CorePass
</a>
```

The link works when the operating system opens it: from a web page, another app, or a QR code read with the phone's **camera app**. The scanner inside CorePass doesn't read token import links.

The link needs a device with the app. On a desktop page, show the full link as text so that the user can copy it, or link to the app stores as a fallback.

## What the user sees

1. CorePass opens the importer for the user's personal wallet. The network is fixed to the one in the link.
2. The app reads the token's name, symbol and decimals from the contract. **Values from the contract always win** over the ones in your link.
3. If the contract doesn't provide a value, the app shows the one from your link, marked as coming from the link and not verified. The user must confirm decimals that come from a link.
4. The user confirms the import.

A token from a link has no logo and no sign of approval. Nothing in the link can mark a token as trusted, so tell your users to compare the contract address with an official source.

## When a link is refused

CorePass refuses the whole link and shows a message if:

- `network` or `address` is missing,
- a parameter appears twice or its name isn't in lower case,
- the network is not supported,
- the address is not valid for the network,
- `name`, `ticker` or `decimals` is empty, too long, out of range or contains control or invisible characters,
- the encoding is broken.

Test every link on a device before you publish it.
