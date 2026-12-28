---
title: Dashboard setup
sidebar_label: Dashboard setup
sidebar_position: 3
description: One-time onboarding in the CorePass developer dashboard. Sign in, KYC, organization, application and domain ownership, OAuth client, API key, credit and webhook history.
---

You configure your integration once, in the **CorePass developer dashboard**. After that your application talks only to the public hosts: `https://auth.corepass.net` for login and `https://api.corepass.net` for KYC and KYB.

:::info Dashboard address
Your CorePass contact provides the developer dashboard URL together with your onboarding.
:::

## 1. Sign in

There is **no email/password sign-up**. The dashboard's login page shows a QR code. Scan it with the CorePass app to sign in. On a mobile browser, tap **Login with CorePass** instead.

## 2. Complete personal KYC

On your first sign-in the dashboard asks **who the account is for**: you as an individual, or a business.

Then open **Profile**. If your CoreID is not KYC-verified yet, the page asks you to complete KYC. Follow it with the CorePass app, then return to the dashboard. You only do this once per CoreID.

## 3. Select your organization {#organization}

Every dashboard action belongs to one **organization**. Select it in the switcher in the header. Your first organization is created after your KYC with a placeholder name, so give it the name that your users know. To get another organization, ask your CorePass contact.

Add colleagues under **Connector → Roles**. They sign in with their own CoreID. Only an **owner** can add or remove members and change their roles.

The organization UUID is what you give CorePass when you request [KYC](/corepass-connector/kyc/overview#entitlements) or [KYB entitlements](./kyb/overview.md#entitlements).

## 4. Create an application and prove that you own its domain {#register-domain}

Open **Connector → Applications** and create an application with its platform, its name, its framework and the address that hosts it. Enter the address with its scheme, for example `https://app.example.com`. The name you choose here is what users see when they sign in or receive a request from you.

Each application is one **client domain**. Its UUID, shown as **Application UUID** in the application's details, scopes everything that follows: OAuth clients, API keys, webhook endpoints, data requests, and the `aud` of every attestation you receive.

### Prove ownership {#prove-ownership}

A new application is **Unverified** until you prove that you control its domain. Open the application's details. The dashboard shows a file name and its content:

| | |
| --- | --- |
| **File name** | `<verification code>.html` |
| **Address** | `https://<your domain>/<verification code>.html` |
| **Content** | `corepass-verification: <verification code>` and nothing else |

1. Copy the values from the dashboard and publish the file at exactly that address.
2. Open the address in a browser. It must load over HTTPS without signing in and show only that line.
3. Select **Run the check** in the details, or **Verify** in the list. The status changes to **Verified** and stays that way.

You need a **Verified** application to create an OAuth client or an API key.

What the check expects:

- The address answers `200` within 10 seconds, over HTTPS with a valid certificate.
- The host is a public domain name that resolves to public addresses. An IP address or an internal host can't be verified.
- If the address you registered names a port, the file is read from that port. A path in the address is ignored: the file is always at the root.
- The only redirect that is followed is between `example.com` and `www.example.com`, over HTTPS. Any other redirect fails.

If the check fails, look for a redirect, an access rule, or a page template that wraps the text in other content. A domain that is already verified can't be registered again, by you or by another organization.

:::note Mobile applications
An application on a mobile platform is registered with its bundle or package ID, in lower case, instead of a web address. It needs the **same file**, on the domain that the ID is made from: for `com.example.app`, publish it at `https://example.com/<verification code>.html`. An ID that isn't made from a domain you control can't be verified.
:::

:::tip One application per environment
Register `dev.example.com`, `staging.example.com` and `app.example.com` as separate applications, each with its own OAuth client and API key. Credentials and data then never cross environments.
:::

## 5. Create an OAuth client {#create-oauth-client}

Open **Connector → OAuth Clients** and create a client:

| Field | Description |
| --- | --- |
| Application | One of your applications with a verified domain. |
| Audiences | At least one. The audience URIs that issued tokens are valid for, usually your API origin, e.g. `https://api.example.com`. |
| Redirect URIs | At least one. The callback URLs in your app. At runtime `redirect_uri` must match one of them **exactly**. |

You get a **client ID**. That is all your application needs.

:::info No client secret
CorePass Connector clients are **public clients** (`token_endpoint_auth_method: none`). They have no secret, and PKCE with `S256` protects the code exchange, for browser apps, mobile apps and backends alike. If an older integration still sends a secret, remove it. See [Login](./authentication.md#3-exchange-the-code-for-tokens).
:::

You can change the audiences and redirect URIs later. An update **replaces** both lists, so include the values you want to keep.

## 6. Generate an API key {#generate-api-key}

Open **Connector → API Keys** and create a key for a verified application. It authenticates every server-to-server KYC and KYB call:

```http
Authorization: <YOUR_API_KEY>
```

The full key is shown when you create it. After that, the dashboard shows keys **masked**. Only an **owner** or a **developer** of the organization can reveal or copy the full key, and each time is recorded with the person who did it. Don't reveal a key while sharing your screen.

One key per application is enough. If you create another one, the earlier key keeps working.

:::warning
The API key is sent **as-is**, with **no** `Bearer ` prefix. It is not the user's OAuth access token. Treat it like a password: keep it in a secret store on your server. The dashboard has no action to delete or replace a key, so if one is exposed, contact CorePass right away.
:::

## 7. Prepare KYC and KYB {#kyc-and-kyb}

Before your first request:

1. Ask your CorePass contact for the [KYC entitlement](/corepass-connector/kyc/overview#entitlements) or the [KYB entitlements](./kyb/overview.md#entitlements) you need.
2. Register a webhook endpoint, with the API or in the dashboard (**KYC → Webhook Endpoint**, **KYB → Webhook Endpoint**). KYC and KYB have separate endpoints and separate secrets. Each secret is shown **once**.
3. Top up prepaid CHF credit in **Connector → Billing**. KYC and KYB data requests draw on the same balance.

## 8. Inspect requests and webhook deliveries {#webhook-history}

**KYC → Data Requests** and **KYB → Data Requests** show each request with its webhook delivery attempts, status codes and timestamps. Check them first when you debug your receiver. The same log is available from the API:

- [`GET /api/v3/kyc/data-requests/{requestId}/deliveries`](/corepass-connector/kyc/api#delivery-log-events-and-redelivery)
- [`GET /api/v1/kyb/data-requests/{requestId}/deliveries`](./kyb/data-requests.md#manage-a-request)
