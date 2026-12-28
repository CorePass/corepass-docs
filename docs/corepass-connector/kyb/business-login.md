---
title: Business login
sidebar_label: Business login
sidebar_position: 2
description: Let a business sign in to your app with CorePass — the same OAuth flow as personal login, plus the business scope and extra token claims.
---

Business login uses **exactly the same OAuth 2.0 / OIDC flow** as [personal login](../authentication.md): discovery, `/oauth2/auth`, PKCE, `/oauth2/token`, JWKS verification. The only change is **one extra scope value**, `business`:

```http title="Authorization request with the business scope"
GET https://auth.corepass.net/oauth2/auth
    ?client_id=<YOUR_CLIENT_ID>
    &redirect_uri=<one of your redirect URIs, URL-encoded>
    &response_type=code
    &scope=openid%20business
    &state=<random>
    &nonce=<random>
    &code_challenge=<S256 PKCE challenge>
    &code_challenge_method=S256
    &audience=<one of your audiences, URL-encoded>
```

Nothing else changes on your side. You still don't render the QR page, and you exchange the code as a public client and verify the JWT the same way.

## What happens in CorePass

The phone shows a **business-login** deep link instead of a personal one. A member scans it and approves. Depending on the business's `signature_requests` [governance rule](./overview.md#governance), other members may have to approve too before the login completes. The minimum is `MAJORITY`, and a business can require `UNANIMOUS`.

If CorePass refuses the login, for example because the business is not verified, the login page shows the reason. If the members never finish the approval, the login times out like any QR code that nobody scans. In both cases the browser is not sent back to your app, so always offer a way to start again.

## What's in the token

`sub` is **unchanged**: it is still `coreid:<address>`, and the address belongs to the **member who acted**, not to the business. The business identity and the acting member's details arrive as extra claims. In the **access token** they are under `ext`:

```json title="Access token claims (excerpt)"
{
  "sub": "coreid:cb54a31c718d343b45e558099ec503087f734433785d",
  "client_id": "<YOUR_CLIENT_ID>",
  "scp": ["openid", "business"],
  "ext": {
    "login_type": "business",
    "business": {
      "id": "cb7147879011ea207df5b35a24ca6f0859dcfb145999",
      "name": "Acme Robotics GmbH",
      "domain": "acme.corepass",
      "verified": true,
      "status": "ACTIVE"
    },
    "acting_member": {
      "id": "cb54a31c718d343b45e558099ec503087f734433785d",
      "name": "Jana Novak",
      "authority": "CREATOR",
      "voting_rights": true,
      "voting_weight": 3,
      "is_creator": true
    },
    "approved_at": 1789536000
  }
}
```

| You need | Read |
| --- | --- |
| The business's own CoreID / wallet address | `ext.business.id` |
| The acting member's CoreID | `ext.acting_member.id` (equals `sub` without the `coreid:` prefix) |
| When the login was approved | `ext.approved_at` |

- In the **ID token** and in the `/userinfo` response the same claims are at the **top level**: `business.id`, `acting_member.id`, `approved_at`.
- Verify the token exactly as for [personal login](../authentication.md#4-verify-the-jwt-and-get-the-coreid), including the check that it was issued to your client. Only the claims differ.
- Check `business.verified` and `business.status` before you grant access on behalf of the business.

:::warning No business claims means no business login
If you requested the `business` scope but the business claims are missing, treat it as **no business context approved**. Don't assume a partial or downgraded grant. There's no partial-success state.
:::
