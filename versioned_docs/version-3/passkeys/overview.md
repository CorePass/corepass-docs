---
title: Passkeys in CorePass
sidebar_label: Overview
sidebar_position: 1
description: How CorePass works as a passkey provider on Android and iOS, when it offers a passkey for a sign-in, and why it allows one passkey per account and site.
---

CorePass can store passkeys and offer them in the passkey prompt of Android and iOS. Your site needs no CorePass-specific code for that: it uses the standard [WebAuthn](https://www.w3.org/TR/webauthn/) API, and the user picks CorePass in the prompt of the operating system.

CorePass adds three optional features on top:

| Feature | What it gives you | Read |
| --- | --- | --- |
| **Enrichment** | Signed identity details, sent right after a passkey is created | [Enrichment](./enrichment.md) |
| **Recovery** | A user who lost a passkey proves that they own their Core ID and registers a new one | [Recovery](./recovery.md) |
| **PRF** | A secret that only this passkey can derive, for example to encrypt data | [PRF extension](./prf.md) |

## Supported platforms

| Platform | Minimum version |
| --- | --- |
| Android | Android 14 |
| iOS | iOS 17 |

The user turns on CorePass as a passkey provider in the settings of the operating system.

## Creating a passkey

CorePass keeps **one passkey per Core ID and site** (RP ID). If the user already has a passkey for the same Core ID on your site, CorePass refuses to create a second one. The [recovery flow](./recovery.md) is the exception: after a verified recovery, the user can register one replacement.

CorePass makes this decision itself, from the RP ID and the Core ID. Show a clear message in your own UI when a registration fails, and point a user who lost access to the recovery flow.

## When CorePass offers a passkey {#selection-rules}

For a sign-in, CorePass offers only passkeys that your request allows:

| Your request | CorePass offers |
| --- | --- |
| No `allowCredentials`, or an empty list | Every passkey stored for your RP ID |
| `allowCredentials` with credential IDs | Only passkeys for your RP ID whose ID is in the list, byte for byte |
| `allowCredentials` with only unknown credential types | Nothing |
| A malformed request, challenge or credential ID | Nothing |

- The RP ID must match **exactly**. A passkey for `example.com` is not offered for a request with the RP ID `login.example.com`.
- If no passkey qualifies on Android, CorePass doesn't appear in the prompt at all.
- An account that the user prefers in CorePass can narrow the choice. It never adds a passkey that your request excludes.
- CorePass checks the chosen passkey again right before it signs. If it is gone, or if the choice is ambiguous, the sign-in fails and nothing is signed.

:::tip If CorePass is missing from the prompt
Compare the `rpId` of the sign-in with the one you used at registration. Then check that `allowCredentials` holds the credential IDs exactly as your server received them, encoded as base64url in JSON and as bytes in the browser API. A list that contains only outdated IDs hides a passkey that would work.
:::

For a sign-in without a user name, leave out `allowCredentials`. When you already know the account, list all of its credential IDs.

## Next

- [Enrichment](./enrichment.md): receive and verify the identity details.
- [Recovery](./recovery.md): restore access without weakening your sign-in.
- [PRF extension](./prf.md): derive secrets, with the platform limits.
