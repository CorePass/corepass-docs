---
title: Recover access with a Core ID
sidebar_label: Recovery
sidebar_position: 3
description: Let a user who lost a passkey prove ownership of their Core ID and register a replacement credential.
---

A lost or damaged phone can leave a user without the passkey they used to sign in. An application can restore access to the existing account by asking CorePass to prove ownership of the Core ID already linked to that account, then registering a new passkey for the same relying party (RP). The Core ID identifies the account; knowing or typing it is not proof of ownership.

The user first needs CorePass on another phone with access to the same Core ID and its private key, restored through their CorePass recovery method. If they cannot recover that key, this cryptographic flow cannot establish ownership of the old Core ID. The RP must provide a separate, carefully verified account-recovery policy for that case. The [WebAuthn specification](https://www.w3.org/TR/webauthn/) also recommends backup authenticators or an account-recovery process for users who lose every credential.

## Recovery sequence

1. The unauthenticated browser asks your server to create a short-lived, single-use recovery challenge. The server returns a random `restoreId`, its expiry, and the signature path.
2. The browser shows a QR code or an “Open in CorePass” link containing the challenge and your HTTPS recovery endpoint. It keeps polling for completion from the same browser session.
3. On the replacement phone, the user opens or scans the request in CorePass and confirms the RP domain and Core ID. CorePass signs the challenge with the private key for that Core ID and sends it to your server.
4. Your server verifies the signature, proves that the signing public key belongs to the claimed Core ID, checks the challenge and timestamp, then finds the existing account by its previously verified Core ID. It creates a restricted recovery session for that account.
5. The browser completes recovery and immediately starts normal WebAuthn registration for a new passkey under the same RP ID. After that registration succeeds, retire the lost credential on your server and require the new passkey for future sign-ins.

Recovery restores an application account and creates a new WebAuthn credential. It does not reconstruct the old passkey. The stored CorePass profile can remain attached to the account; optional enrichment data must still be checked for expiry before use.

## What happens on the user's phone {#on-the-phone}

CorePass sends the proof only to an `https` URL with a plain host name and no user name or password in it. The host of that URL is the **site** the recovery belongs to, and it must be **exactly** your RP ID. A recovery endpoint on `api.example.com` doesn't recover a passkey for `example.com`.

When your endpoint answers with status `200`, CorePass treats the user's identity as verified for that site. It then:

- **deletes nothing.** If the phone still holds a passkey for this Core ID on your site, it stays there. Other sites and other Core IDs are not affected.
- **allows one replacement passkey** for this Core ID on your site, for **15 minutes**. Normally CorePass keeps [one passkey per Core ID and site](./overview.md#creating-a-passkey) and refuses a second one.
- asks the user to register the new passkey, and to remove the old one in CorePass under Passkey settings once the new one works.

Any other status than `200` counts as a failed recovery. If the phone can't prepare the replacement, it says so, and the user can start the recovery again.

:::note Older app versions
Earlier versions of CorePass removed the local passkeys as soon as the endpoint answered `200`. Always answer `200` only after every [server check](#server-checks-before-granting-access) has passed.
:::

## Endpoints and payloads

The [`better-auth-corepass-passkey` plugin](https://github.com/CorePass/better-auth-corepass-passkey) provides this endpoint shape when `finalize: 'after'` is enabled. Expose the routes at your RP origin over HTTPS, outside the Better Auth base path, just as you do for [`/webauthn/data`](./enrichment.md). The default challenge lifetime is five minutes.

| Request | Caller | Purpose |
| --- | --- | --- |
| `POST /webauthn/restore/init` | Browser | Create a challenge; returns `{ restoreId, expiresAt, signaturePath }`. `expiresAt` is Unix seconds. |
| `POST /webauthn/restore` | CorePass | Send the signed Core ID ownership proof. |
| `POST /webauthn/restore/complete` | Browser | Check for completion and exchange the verified challenge for a session limited to registering a new passkey. |

The browser can encode the returned values as a QR code or deep link:

```text
corepass://passkey-restore?restoreId=<url-encoded-restoreId>&url=<url-encoded-https://your-rp.example/webauthn/restore>&signaturePath=<url-encoded-signaturePath>
```

Use the exact `signaturePath` returned by `/init`; its default is `/webauthn/restore`. Build the URL with a URL encoder rather than concatenating unescaped values. The `url` parameter is the HTTPS endpoint that receives CorePass's POST. Its host must be your RP ID. Show the real RP domain in the recovery UI so the user can check it before confirming.

CorePass sends this JSON body to `POST /webauthn/restore`:

```json
{
	"coreId": "<Core ID of the restored CorePass profile>",
	"restoreId": "<challenge from /init>",
	"timestamp": 1790000000000000
}
```

`timestamp` is Unix time in microseconds. The request includes `X-Signature` (Ed448 signature) and `X-Public-Key` (57-byte Ed448 public key, encoded as hex). CorePass signs these UTF-8 bytes:

```text
POST\n/webauthn/restore\n<canonical JSON body>
```

Replace `/webauthn/restore` with your configured `signaturePath` if it differs. Canonical JSON recursively sorts object keys and removes insignificant whitespace. As with enrichment, forwarding the HTTP route internally under an auth base path must not change the path used in the signature input.

A pending `/complete` response is `{ "ok": false, "status": "pending" }`. Once the proof is verified, it returns `{ "ok": true, "status": "completed" }` and sets a session cookie. The browser then calls its normal passkey registration method, such as `authClient.passkey.addPasskey(...)`. If registration fails, let the user retry it within the restricted recovery session; starting another recovery can invalidate the in-progress attempt.

## Server checks before granting access

Recovery has the authority to replace an account's credentials. Your server must:

1. Generate an unpredictable, single-use challenge, enforce its expiry, and bind completion to the browser that started it. Treat the QR contents and `restoreId` as sensitive: possession of a verified challenge must not let another browser claim the session.
2. Accept only the expected HTTPS `POST`, verify the required body and headers, and reject a stale `timestamp`. The plugin's default timestamp window is ten minutes.
3. Verify Ed448 over the exact method, configured signature path, and canonical body. Then bind the verified public key to the claimed Core ID and validate its network. A signature checked against an arbitrary `X-Public-Key` proves only possession of that key. For a long-form Core ID, compare the key to the public key in its BBAN. For a short-form Core ID, derive the Core address from the key and compare it with the claimed ID. Follow the [key-to-Core-ID check described for enrichment](./enrichment.md#verify-the-post-before-using-it).
4. Look up the account using only a Core ID that was previously verified and stored for that account. Do not select an account from an unverified Core ID typed into a form or from optional email, age, or KYC fields.
5. Limit the recovered session to registering a replacement passkey. Revoke existing sessions after valid proof; remove the lost credential after the new credential has been persisted. Record recovery attempts and rate-limit challenge creation and verification.

:::caution Check that your library does all of this
If you use a library for recovery, confirm that the version you run performs every check above. Two of them are easy to miss: binding the public key to the claimed Core ID (step 3), and binding `/complete` to the browser that called `/init` (step 1). A valid signature from an unrelated key or a copied recovery QR code must never be enough to get a session.
:::

## Using the Better Auth plugin

Install `@better-auth/passkey` and `better-auth-corepass-passkey`, register the CorePass plugin after the passkey plugin, and use `finalize: 'after'` so a verified `corepass_profile` exists to find the account. Run the plugin's database migrations, including `restore_challenge`. `finalize: 'immediate'` does not expose the recovery endpoints.

Forward the public recovery routes to your auth handler alongside `/webauthn/data`:

```ts
import { handlePasskeyDataRoute } from 'better-auth-corepass-passkey/passkey-data-route';

const response = await handlePasskeyDataRoute(request, {
	handler: auth.handler,
	basePath: '/auth', // Use your actual Better Auth base path.
});
if (response) return response;
```

Configure the server's `restoreSignaturePath` if it is not `/webauthn/restore`. The browser must use the value returned by `/init`, and CorePass must POST to the public HTTPS path on the same RP origin. Keep the new-passkey registration flow on the same RP ID as the lost credential. An expired challenge needs a fresh `/init`; an unsuccessful new-passkey ceremony after successful proof needs a retry of registration, not a second account.

After the verifier checks above are in place, the browser can create the CorePass request from `/init` without knowing the user's Core ID:

```ts
const init = await fetch('/webauthn/restore/init', {
	method: 'POST',
	credentials: 'include',
	headers: { 'Content-Type': 'application/json' },
	body: '{}',
});
if (!init.ok) throw new Error('Could not start recovery');

const { restoreId, expiresAt, signaturePath } = await init.json();
const request = new URL('corepass://passkey-restore');
request.searchParams.set('restoreId', restoreId);
request.searchParams.set('url', `${location.origin}/webauthn/restore`);
request.searchParams.set('signaturePath', signaturePath);

// Render request.toString() as a QR code or an Open in CorePass link.
// Poll POST /webauthn/restore/complete with { restoreId } in this same
// browser until it reports completed or expiresAt (Unix seconds) passes.
// Then call your normal WebAuthn add-passkey method for the recovered user.
```

Keep the replacement registration within the verified challenge's lifetime. If it expires before a new passkey is saved, require fresh proof before revoking old credentials; never leave an apparently completed recovery with old credentials silently active.
