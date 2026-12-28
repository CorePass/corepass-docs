---
title: Login with CorePass (OAuth 2.0 / OIDC)
sidebar_label: Login (OAuth 2.0 / OIDC)
sidebar_position: 4
description: Add "Login with CorePass" using the standard OAuth 2.0 authorization-code flow with PKCE, and extract the user's CoreID from the issued JWT.
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

CorePass Login is the **standard OAuth 2.0 authorization-code flow with PKCE**, on top of OpenID Connect. Any compliant OAuth 2.0 / OIDC client library works. Users don't need passwords, emails or phone numbers: they scan a QR code with the CorePass app, or tap a button on mobile.

CorePass Connector clients are **public clients**. There is no client secret, for browser apps, mobile apps and backends alike. PKCE with `S256` protects the code exchange instead.

:::info Before you start
You need an OAuth client (client ID, redirect URIs and audiences) from the [dashboard](./dashboard-setup.md#create-oauth-client).
:::

## Flow at a glance

1. Your app redirects the browser to `https://auth.corepass.net/oauth2/auth`.
2. The Connector shows its own CorePass QR login page. The user scans it with the CorePass app and approves. On mobile the page shows a button that opens the app.
3. The browser comes back to your `redirect_uri` with `?code=…&state=…`.
4. Your app exchanges the `code` for tokens at `/oauth2/token`, with its client ID and the PKCE verifier.
5. You verify the JWT, check that it was issued to your client, and read the user's **CoreID** from `sub`.

You don't build the QR page yourself. The Connector hosts it at `/oauth2/auth`.

## 1. Discovery

```http title="OIDC discovery"
GET https://auth.corepass.net/.well-known/openid-configuration
GET https://auth.corepass.net/.well-known/jwks.json
```

Fetch the JWKS and cache it. Fetch it again when a token names a `kid` you don't know, because signing keys rotate. You need it to verify token signatures ([step 4](#4-verify-the-jwt-and-get-the-coreid)).

## 2. Authorization request

Redirect the user's browser to:

```http title="Authorization request"
GET https://auth.corepass.net/oauth2/auth
    ?client_id=<YOUR_CLIENT_ID>
    &redirect_uri=<one of your redirect URIs, URL-encoded>
    &response_type=code
    &scope=openid
    &state=<random>
    &nonce=<random>
    &code_challenge=<S256 PKCE challenge>
    &code_challenge_method=S256
    &audience=<one of your audiences, URL-encoded>
```

| Parameter | Value |
| --- | --- |
| `client_id` | Your client ID. |
| `redirect_uri` | Must exactly match one of the client's redirect URIs. For a native app, a loopback redirect to `127.0.0.1` or `[::1]` may use any port. |
| `scope` | `openid`. Add `business` for [business login](./kyb/business-login.md). For `offline_access`, see [Refresh tokens](#refresh-tokens). |
| `state` | A random value of at least 8 characters that you check on the callback (CSRF protection). |
| `nonce` | A random value that you compare with the `nonce` claim of the ID token. |
| `code_challenge`, `code_challenge_method` | PKCE, method `S256`. Create a new verifier for every login. |
| `audience` | One of the client's audiences. Without it, the access token names no audience. |

After the user approves in CorePass, the browser returns to `redirect_uri?code=…&state=…`. The code works once and only for a few minutes, so exchange it right away.

:::note When the user doesn't finish
If the user closes the login page, or CorePass refuses the login, the browser stays on the login page and shows the reason. It is not sent back to your app. Always let the user start again from your own sign-in page.
:::

### Browser example

This example uses [AppAuth-JS](https://github.com/openid/AppAuth-JS) (`@openid/appauth`), which handles PKCE for you. Any OIDC client library works the same way.

```ts title="src/auth/corepass.ts"
import {
  AuthorizationNotifier,
  AuthorizationRequest,
  AuthorizationServiceConfiguration,
  BaseTokenRequestHandler,
  FetchRequestor,
  GRANT_TYPE_AUTHORIZATION_CODE,
  RedirectRequestHandler,
  TokenRequest,
} from "@openid/appauth";

const settings = {
  authority: "https://auth.corepass.net",
  audience: "https://api.example.com",
  client_id: "<YOUR_CLIENT_ID>",
  redirect_uri: `${window.location.origin}/login/callback`,
  scope: "openid",
};

const requestor = new FetchRequestor();
const handler = new RedirectRequestHandler();

// 1) Start login: redirects the browser to the CorePass QR page.
export async function login() {
  const config = await AuthorizationServiceConfiguration.fetchFromIssuer(
    settings.authority,
    requestor,
  );
  handler.performAuthorizationRequest(
    config,
    new AuthorizationRequest({
      client_id: settings.client_id,
      redirect_uri: settings.redirect_uri,
      response_type: AuthorizationRequest.RESPONSE_TYPE_CODE,
      scope: settings.scope,
      extras: { audience: settings.audience },
    }),
  );
}

// 2) On /login/callback: finish the flow and exchange the code.
export async function completeLogin(): Promise<string | undefined> {
  const config = await AuthorizationServiceConfiguration.fetchFromIssuer(
    settings.authority,
    requestor,
  );
  const notifier = new AuthorizationNotifier();
  handler.setAuthorizationNotifier(notifier);

  return new Promise((resolve, reject) => {
    notifier.setAuthorizationListener(async (request, response, error) => {
      if (error || !response) return reject(error);
      const tokens = await new BaseTokenRequestHandler(requestor).performTokenRequest(
        config,
        new TokenRequest({
          client_id: settings.client_id,
          redirect_uri: settings.redirect_uri,
          grant_type: GRANT_TYPE_AUTHORIZATION_CODE,
          code: response.code,
          extras: { code_verifier: request.internal?.code_verifier ?? "" },
        }),
      );
      resolve(tokens.accessToken);
    });
    handler.completeAuthorizationRequestIfPossible();
  });
}
```

## 3. Exchange the code for tokens

Send `client_id` in the request body. Do **not** send an `Authorization` header or a `client_secret`: the token endpoint answers `invalid_client` to both.

<Tabs groupId="lang">
<TabItem value="curl" label="cURL" default>

```bash title="Token exchange"
curl -X POST https://auth.corepass.net/oauth2/token \
  --data-urlencode "grant_type=authorization_code" \
  --data-urlencode "client_id=<YOUR_CLIENT_ID>" \
  --data-urlencode "code=<code from redirect>" \
  --data-urlencode "redirect_uri=<same redirect_uri as the authorize step>" \
  --data-urlencode "code_verifier=<PKCE verifier>"
```

</TabItem>
<TabItem value="node" label="Node.js">

```js title="exchangeCode.js"
// Node.js 18+ (built-in fetch), no extra dependencies.
export async function exchangeCode({ code, redirectUri, codeVerifier }) {
  const res = await fetch("https://auth.corepass.net/oauth2/token", {
    method: "POST",
    headers: { "Content-Type": "application/x-www-form-urlencoded" },
    body: new URLSearchParams({
      grant_type: "authorization_code",
      client_id: process.env.COREPASS_CLIENT_ID, // public client: no secret
      code,
      redirect_uri: redirectUri,
      code_verifier: codeVerifier,
    }),
  });
  if (!res.ok) throw new Error(`token exchange failed: ${res.status}`);
  return res.json(); // { access_token, id_token, expires_in, token_type }
}
```

</TabItem>
</Tabs>

The response is JSON with `access_token`, `id_token`, `expires_in` and `token_type: bearer`.

If your application has a backend, exchange the code there and keep the tokens on the server. Give the browser your own session cookie. This keeps tokens out of reach of scripts on the page.

:::tip Library settings
Tell your OIDC library that the client is public. The setting is usually called `token_endpoint_auth_method` or `client authentication`, and the value is `none`.
:::

### Refresh tokens {#refresh-tokens}

A client that you create in the dashboard uses the authorization-code grant only. Its token response has **no `refresh_token`**, even if you ask for the `offline_access` scope. When the access token expires, send the user through the login again.

In most applications the CorePass token has done its job once you have verified it: create your own session and let that session decide how long the user stays signed in.

Write your code so that it reads `refresh_token` only if the response contains one. A refresh is also a public-client call: `grant_type=refresh_token`, `client_id` and `refresh_token` in the body, without a secret. Each refresh can return a new refresh token. Always store the latest one.

## 4. Verify the JWT and get the CoreID

A valid signature is not enough. Every CorePass application gets tokens from the same issuer, so you must also check that the token was issued to **your** client. Otherwise a token that a user gave to a different application would sign them in to yours.

| Check | Access token | ID token |
| --- | --- | --- |
| Signature, with `RS256` as a fixed algorithm, against the JWKS | ✓ | ✓ |
| `iss` equals the `issuer` of the discovery document | ✓ | ✓ |
| `exp` is in the future | ✓ | ✓ |
| Issued to your client | `client_id` is your client ID | `aud` is your client ID |
| Meant for your API | `aud` contains your audience | |
| Belongs to this login | | `nonce` is the one you sent |

Then read the `sub` claim. It has the literal form `coreid:<address>`. Strip the prefix and you have the user's **CoreID**, a 44-character hex address.

<Tabs groupId="lang">
<TabItem value="node" label="Node.js" default>

```js title="coreid.js"
import { jwtVerify, createRemoteJWKSet } from "jose";

const JWKS = createRemoteJWKSet(
  new URL("https://auth.corepass.net/.well-known/jwks.json"),
);

export async function getCoreId(accessToken) {
  const { payload } = await jwtVerify(accessToken, JWKS, {
    algorithms: ["RS256"],
    issuer: process.env.COREPASS_ISSUER, // "issuer" from the discovery document
    audience: "https://api.example.com", // the audience you requested
  });
  if (payload.client_id !== process.env.COREPASS_CLIENT_ID) {
    throw new Error("token was issued to another client");
  }
  // payload.sub === "coreid:cb54a31c718d343b45e558099ec503087f734433785d"
  return payload.sub.replace(/^coreid:/, "");
}
```

</TabItem>
<TabItem value="curl" label="cURL (userinfo)">

```bash title="OIDC userinfo"
curl https://auth.corepass.net/userinfo \
  -H "Authorization: Bearer <access_token>"
```

`/userinfo` tells you whose token it is, not which application it was issued to. Use it only with a token that you received from the token endpoint yourself, never with one that a browser or app sent you.

</TabItem>
</Tabs>

Store the CoreID as the user's stable identifier. It is also the `coreId` value of a [KYC request by CoreID](/corepass-connector/kyc/api#create-a-request-by-coreid).

## Sign-up vs. login

With CorePass, sign-up and login are the same operation. The first successful login for a CoreID you haven't seen before is a sign-up. If you want a separate "Sign up" page with more information for new users, point its button at the same login flow.

Users who don't have CorePass yet need to install the app ([Android](https://play.google.com/store/apps/details?id=net.corepass.app) · [iOS](https://apps.apple.com/app/corepass-id/id1644928641)) and create an account first.

## Common errors

| Symptom | Cause |
| --- | --- |
| `invalid_client` at `/oauth2/token` | You sent a client secret or an `Authorization: Basic` header, or no `client_id` in the body. |
| `invalid_grant` at `/oauth2/token` | The code was used before or has expired, the `redirect_uri` differs from the authorization request, or the PKCE verifier doesn't match. |
| `invalid_request` about `redirect_uri` | The value isn't registered for the client. Compare it character by character, including the trailing slash. |
| An error about the audience | The `audience` isn't registered for the client. |
| `invalid_state` | `state` is shorter than 8 characters. |
| No `refresh_token` in the response | Expected for dashboard clients. See [Refresh tokens](#refresh-tokens). |

To invalidate a token before it expires, send it to `POST /oauth2/revoke` with your `client_id`.
