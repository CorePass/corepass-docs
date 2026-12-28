---
title: PRF extension
sidebar_label: PRF extension
sidebar_position: 4
description: Derive a secret from a CorePass passkey with the WebAuthn PRF extension. Request and response formats, platform limits and how to handle a passkey without PRF.
---

The WebAuthn **PRF** extension (pseudo-random function) lets a site derive a 32-byte secret from a passkey. The same passkey with the same input always gives the same secret, and nobody without the passkey can compute it. A typical use is to encrypt data in the browser so that your server never sees the key.

:::warning Not available in production builds yet
PRF is **turned off in the production builds of CorePass for now**. A registration that asks for PRF still succeeds, but the result says `enabled: false`. Build your integration so that it works without PRF, and use PRF only when the result says that it is there.
:::

## Platform limits

| Platform | Passkeys | PRF |
| --- | --- | --- |
| Android | Android 14 or later | Android 14 or later |
| iOS | iOS 17 or later | iOS 18 or later |

- Your site needs a browser that supports the extension and passes it on to passkey providers.
- Only a passkey that was **created with PRF requested** can use it. You can't add PRF to an existing passkey. The user must register a new one.
- The PRF key **stays on the device** where the passkey was created. It is not part of a CorePass backup and doesn't move to another device.
- If the key is lost, for example after restoring CorePass on a new phone, PRF is unavailable for that passkey for good. CorePass never replaces it with a new key, because that would silently give a different secret. Signing in with the passkey keeps working if the passkey itself is available.

## Create a passkey with PRF

```js title="Registration"
const credential = await navigator.credentials.create({
  publicKey: {
    ...options, // your normal registration options
    extensions: { prf: {} },
  },
});

const { prf } = credential.getClientExtensionResults();
const hasPrf = prf?.enabled === true; // store this with the credential
```

You can pass `prf: { eval: { first, second } }` to get results at registration as well. Don't rely on it: treat results at registration as optional and evaluate at the next sign-in instead.

`evalByCredential` isn't allowed at registration and fails with a `NotSupportedError`.

A problem with PRF never makes the registration fail. You get a passkey without PRF.

## Derive a secret at sign-in

```js title="Sign-in"
const input = new TextEncoder().encode("example.com/notes-encryption/v1");

const assertion = await navigator.credentials.get({
  publicKey: {
    ...options, // your normal sign-in options
    extensions: { prf: { eval: { first: input } } },
  },
});

const secret = assertion.getClientExtensionResults().prf?.results?.first;
if (!secret) {
  // No PRF for this passkey: use your fallback.
}
```

| Request | Meaning |
| --- | --- |
| `eval: { first }` | One input, one 32-byte result. |
| `eval: { first, second }` | Two inputs, two results. Useful when you change to a new input. |
| `evalByCredential: { "<credential ID>": { first } }` | Different inputs per credential. It needs a non-empty `allowCredentials`, and every key must be a base64url credential ID from that list. An entry for the used credential takes priority over `eval`. |

If the passkey has no usable PRF key, the sign-in succeeds and the PRF output is missing. An assertion returns `results` only, never `enabled`.

CorePass computes each result as defined by WebAuthn, with an HMAC key that belongs to this one passkey:

```text
result = HMAC-SHA-256(key, SHA-256("WebAuthn PRF" || 0x00 || input))
```

## Use the secret safely

- Don't use the result as an encryption key directly. Derive one from it, for example with HKDF, and give each purpose its own context string.
- Never send the result to your server. If your server can see it, it protects nothing from the server.
- **Always keep a second way to decrypt.** A lost phone means a lost secret. Encrypt your data with a random data key, and wrap that key once with the PRF secret and once with something else, such as a recovery code.
- After a [recovery](./recovery.md) the user has a new passkey, and so a new secret. Unwrap the data key with the fallback and wrap it again for the new passkey.
- Don't use PRF as the sign-in check. The verified WebAuthn assertion is the sign-in.
