---
title: Passkey enrichment
sidebar_label: Enrichment
sidebar_position: 1
description: Receive, verify, and read the identity details CorePass shares alongside a passkey.
---

Passkey enrichment is an optional exchange after a user creates a passkey with CorePass. The CorePass app sends your site a signed Core ID and the fields the user chose to share. Your site stores the result against the newly registered passkey and reads it through the user's authenticated session. It is separate from [CorePass Connector KYC requests](../corepass-connector/kyc/overview.md).

The Core ID is always included. Optional fields are email, over-18 and over-21 flags, KYC status, document type, and CorePass backup status. Users can turn each field off in CorePass. A missing field is not a negative verification result. Users can also set an expiry for shared data; the default is no expiry.

## The exchange

1. Your site starts a normal WebAuthn passkey registration for its relying party ID (RP ID). The user chooses CorePass in the operating system's passkey prompt.
2. CorePass calls `HEAD https://{rpId}/webauthn/data`. Return `2xx` only when your site accepts enrichment. A non-`2xx` response tells CorePass to keep the passkey without sending profile data. This is a capability check, not a way to retrieve data.
3. After the credential is created, CorePass sends `POST https://{rpId}/webauthn/data` with JSON and `X-Signature` and `X-Public-Key` headers. The RP ID is a domain, so this endpoint must be reachable over HTTPS on that domain.
4. Your server verifies the POST, associates its `credentialId` with the passkey registered for the current user, stores the permitted fields, and returns `200` only after a successful write.
5. Your application reads the stored profile through its authenticated session. There is no `GET /webauthn/data` endpoint; the POST is sent by CorePass, not by your browser code.

| Request | Purpose |
| --- | --- |
| `HEAD https://{rpId}/webauthn/data` | Tell CorePass whether enrichment is available. |
| `POST https://{rpId}/webauthn/data` | Receive a signed enrichment payload from CorePass. |
| `GET https://{rpId}/{authBasePath}/get-session` | Read the current user's stored profile when using the Better Auth plugin. The default Better Auth base path is `/api/auth`; use your configured path. |

If you use [`better-auth-corepass-passkey`](https://github.com/CorePass/better-auth-corepass-passkey), register it after `@better-auth/passkey` and expose its root path handler. For example, with an auth base path of `/auth`, forward the public `/webauthn/data` request to the Better Auth handler:

```ts
import { handlePasskeyDataRoute } from 'better-auth-corepass-passkey/passkey-data-route';

const response = await handlePasskeyDataRoute(request, {
	handler: auth.handler,
	basePath: '/auth',
});
if (response) return response;
// Continue with your application's normal request handler.
```

The plugin's `finalize: 'after'` mode (the default) makes `HEAD /webauthn/data` return `200` and waits for enrichment before activating the user. `finalize: 'immediate'` returns `404` to that HEAD request and does not provide an enriched profile. Route forwarding alone does not replace WebAuthn registration or your normal session configuration.

## Payload and field meanings

CorePass sends a JSON body with this shape. Values below illustrate the format; they are not credentials or test vectors.

```json
{
	"coreId": "<user Core ID>",
	"credentialId": "<base64url WebAuthn credential ID>",
	"timestamp": 1790000000000000,
	"userData": {
		"email": "person@example.com",
		"o18y": true,
		"o21y": false,
		"kyc": true,
		"kycDoc": "<document type>",
		"backedUp": true,
		"dataExp": 1792600000000
	}
}
```

`timestamp` is Unix time in microseconds. `userData.dataExp`, when present, is an absolute Unix time in milliseconds. The Better Auth plugin stores it as `providedTill` in seconds. When the user chooses "Never," CorePass omits `dataExp`; the stored profile has no expiry. `backedUp` refers to a CorePass account backup, not whether the WebAuthn credential is synced to another device.

CorePass only includes optional fields that are enabled and available in the user's profile. Email comes from a verified, valid contact entry in the app. Age and KYC fields come from a valid KYC document when available. Do not treat a field omitted by the user as `false`; in the plugin's session profile, absent boolean fields are currently normalized to `false`.

## Verify the POST before using it

The app signs the UTF-8 bytes of the following string with Ed448:

```text
POST\n/webauthn/data\n<canonical JSON body>
```

Canonical JSON means recursively sorted object keys and compact JSON serialization. `X-Signature` is the 114-byte Ed448 signature encoded as hex. `X-Public-Key` is the 57-byte public key encoded as hex. The plugin also accepts base64 for these headers. Keep the signature path exactly `/webauthn/data` even if your auth framework forwards the HTTP request internally to a path such as `/auth/webauthn/data`.

Your verifier must check all of the following before granting identity-based access:

1. Accept only HTTPS, `POST`, JSON of the expected shape, and a recent `timestamp`. The Better Auth plugin uses a 10-minute clock window by default.
2. Verify the Ed448 signature over the canonical body and exact method/path string. Do not use the WebAuthn credential's key to verify this separate Core ID signature.
3. Prove that the verification key belongs to the claimed `coreId`, and validate the Core ID and its permitted network. A signature made with an arbitrary supplied `X-Public-Key` proves only possession of that key; an ICAN address checksum alone does not bind it to the claimed Core ID. For a long-form Core ID, the public key can be read from its 114-hex-character BBAN. For a short-form Core ID, derive its Core address from the supplied key and compare it with `coreId`. [Core's address derivation](https://github.com/CorePass/core_web3dart/blob/master/lib/src/crypto/ed448.dart) takes the last 20 bytes of the key's SHA3-256 hash and adds the network prefix and ICAN checksum. Use the same network as the claimed Core ID.
4. Look up `credentialId` in the passkeys that your WebAuthn registration actually created, and attach the profile only to that credential's user. Reject an unknown or mismatched credential.
5. Enforce any required fields, store only fields the user supplied, and check `dataExp` before using them. A `true` age or KYC flag is useful only after the signature and key-to-Core-ID checks succeed. For independently current KYC or email verification, use a [Connector KYC request](../corepass-connector/kyc/overview.md).

:::caution Bind the public key to the Core ID
The `better-auth-corepass-passkey` 0.1.35 enrichment handler verifies Ed448 with a supplied `X-Public-Key` and validates the Core ID as an ICAN address, but does not independently bind that key to the claimed Core ID. This also applies to a long-form Core ID when the header is supplied. Add the key-to-Core-ID check, or use a version you have verified implements it, before using enrichment for identity or eligibility decisions.
:::

## Read the data in your application

With the Better Auth plugin, call `getSession()` after the signed POST succeeds. The `user.profile` object is present only while the stored profile is unexpired. It contains `coreId`, `o18y`, `o21y`, `kyc`, `kycDoc`, `backedUp`, and `providedTill`. Email is on `user.email`, not `user.profile`; it can also come from a registration form, so do not assume every session email was supplied by CorePass.

```ts
const { data: session } = await authClient.getSession();
const profile = session?.user?.profile;

if (!profile) {
	// Enrichment is still pending, was disabled, or has expired.
	return;
}

const isAdult = profile.o18y === true;
const expiresAt = profile.providedTill; // Unix seconds, or undefined for no expiry
```

On the server, use `auth.api.getSession({ headers: request.headers })` and apply the same checks before authorizing a request. If you expose a profile route of your own, require the user's session; never expose these fields through an unauthenticated lookup by Core ID.

For `finalize: 'after'`, keep the registration screen in a pending state until `user.profile` appears. `GET /webauthn/data` is not a read API. If the POST fails, check the server response, signature path, timestamp units, and whether the passkey has been persisted before the POST arrives.

If the user later loses every passkey for this RP, see [Recover access with a Core ID](./recovery.md). Recovery uses a new signed challenge and registers a replacement credential for the existing account.
