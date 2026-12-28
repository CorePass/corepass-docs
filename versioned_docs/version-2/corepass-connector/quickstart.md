---
title: Quickstart
sidebar_label: Quickstart
sidebar_position: 2
description: Go from zero to "Login with CorePass" and your first verified KYC field in a handful of steps.
---

This page walks through the shortest path to a working integration. Each step links to the detailed page.

## Prerequisites

1. **The CorePass mobile app** ([Android](https://play.google.com/store/apps/details?id=net.corepass.app) · [iOS](https://apps.apple.com/app/corepass-id/id1644928641)) with an account. The account's address is your **CoreID**. You sign in to the developer dashboard with it, and your end users sign in to your app with theirs.
2. **A KYC-verified CorePass account.** Required to use the developer dashboard. It's a one-time step inside the app. End users also need verified data in their own CorePass app before they can answer a KYC request from you.
3. **A public web server for your domain.** You prove that you own the domain by publishing a file on it, and CorePass delivers webhooks to an HTTPS endpoint that you run.

:::tip No infrastructure, no wallet
You do **not** run any CorePass services, fund any wallet or hold any Core Token (CTN).
:::

## 1. Set up your application in the dashboard

In the CorePass developer dashboard ([details](./dashboard-setup.md)):

1. Sign in by scanning the QR code with CorePass.
2. Complete personal KYC (**Profile**), if you haven't yet.
3. Select your **organization** and give it the name your users know.
4. Create an **application** with its web address (**Connector → Applications**), [publish the proof file](./dashboard-setup.md#prove-ownership) and run the check until the application is **Verified**. The next two steps need that.
5. Create an **OAuth client** (**Connector → OAuth Clients**) and note its client ID. There is no client secret.
6. Generate an **API key** (**Connector → API Keys**).
7. For KYC data requests: get the `kyc:data-request` entitlement from your CorePass contact and top up CHF credit (**Connector → Billing**).

## 2. Add "Login with CorePass"

Redirect the browser to the authorization endpoint. This is the standard OAuth 2.0 authorization-code flow with PKCE:

```http title="Authorization request"
GET https://auth.corepass.net/oauth2/auth
    ?client_id=<YOUR_CLIENT_ID>
    &redirect_uri=https%3A%2F%2Fapp.example.com%2Flogin%2Fcallback
    &response_type=code
    &scope=openid
    &state=<random>
    &nonce=<random>
    &code_challenge=<S256 PKCE challenge>
    &code_challenge_method=S256
    &audience=https%3A%2F%2Fapi.example.com
```

Exchange the returned `code`. Send your client ID in the body and no `Authorization` header:

```bash title="Token exchange"
curl -X POST https://auth.corepass.net/oauth2/token \
  --data-urlencode "grant_type=authorization_code" \
  --data-urlencode "client_id=<YOUR_CLIENT_ID>" \
  --data-urlencode "code=<code from redirect>" \
  --data-urlencode "redirect_uri=https://app.example.com/login/callback" \
  --data-urlencode "code_verifier=<PKCE verifier>"
```

Verify the JWT against `https://auth.corepass.net/.well-known/jwks.json`, check that it was issued to **your** client, and read `sub`. It looks like `coreid:<address>`. Strip the prefix and you have the user's CoreID. [Full guide →](./authentication.md)

## 3. Request verified KYC data

From your backend, with your API key:

```bash title="1. Register your KYC webhook endpoint (once) and store the secret"
curl -X PUT https://api.corepass.net/api/v3/kyc/webhook-endpoint \
  -H "Authorization: <YOUR_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://api.example.com/corepass/kyc-webhooks"}'
```

```bash title="2. Create a QR code offer"
curl -X POST https://api.corepass.net/api/v3/kyc/data-requests/offers \
  -H "Authorization: <YOUR_API_KEY>" \
  -H "Idempotency-Key: <unique per attempt>" \
  -H "Content-Type: application/json" \
  -d '{"fields": ["NAME_PARENT_FIELD", "EMAIL"], "purpose": "Create your account"}'
```

Show the returned `qrcode` to desktop users and `link` to mobile users. If you already know the user's CoreID from login, `POST /api/v3/kyc/data-requests` with `coreId` pushes the request to their phone instead. Once the user approves, your endpoint receives `kyc.data_request.released` with a signed attestation. [Verify it](/corepass-connector/kyc/verifying-attestations), store the values and answer with a `2xx`. [Full guide →](/corepass-connector/kyc/overview)

## 4. (Optional) Business identity: KYB

KYB reuses the same OAuth client and API key. You also need **entitlements** granted by CorePass and a registered KYB **webhook endpoint**. [Start here →](./kyb/overview.md)

:::warning Keep secrets on the server
The API key and the KYC and KYB webhook secrets must never reach a browser or a mobile app. The OAuth client ID is not a secret.
:::
