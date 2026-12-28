---
title: Business lookups
sidebar_label: Business lookups
sidebar_position: 3
description: Read a business's verification status, governance rules and member roster, or the state of your own organization's business. Free, and available to every organization.
---

These read-only lookups let you check a counterparty before you request anything, or show a business's governance rules and members in your own UI. They require only `kyb:read`, which [every organization has](./overview.md#entitlements), and they are free.

They aren't limited to businesses your organization already works with. They are meant for counterparty checks, for example before you extend credit to a supplier you've never dealt with.

## Status

`GET /api/v1/kyb/status/{walletAddress}`

```bash title="Request"
curl https://api.corepass.net/api/v1/kyb/status/cb7147879011ea207df5b35a24ca6f0859dcfb145999 \
  -H "Authorization: <YOUR_API_KEY>"
```

```json title="Response"
{
  "success": true,
  "data": {
    "walletAddress": "cb7147879011ea207df5b35a24ca6f0859dcfb145999",
    "verified": true,
    "status": "ACTIVE",
    "businessName": "Acme Robotics GmbH",
    "domainName": "acme.corepass",
    "registeredAt": 1735689600
  }
}
```

| `status` | Meaning |
| --- | --- |
| `ACTIVE` | The business is registered and verified. |
| `PENDING` | The verification hasn't finished. |
| `SUSPENDED` | The business is suspended. |
| `NOT_FOUND` | No business has this wallet address. The call still answers `200`, with `verified: false`. |

:::tip Decide on `verified`
Use the `verified` boolean for decisions and `status` for display. A `503` means that the answer is unknown right now. Never treat it as "not verified".
:::

## Verification details and governance rules

`GET /api/v1/kyb/verify/{walletAddress}`

Returns everything from `status`, plus `profilePictureUrl`, `teamMemberCount` and `governanceRules`:

```json title="Response (excerpt)"
{
  "success": true,
  "data": {
    "teamMemberCount": 3,
    "governanceRules": [
      { "category": "data_requests", "approvalMode": "MAJORITY" },
      { "category": "signature_requests", "approvalMode": "UNANIMOUS" }
    ]
  }
}
```

An unknown address answers `404 business_not_found`.

## Members

`GET /api/v1/kyb/members/{walletAddress}`

```json title="Response"
{
  "success": true,
  "data": {
    "walletAddress": "cb7147879011ea207df5b35a24ca6f0859dcfb145999",
    "businessName": "Acme Robotics GmbH",
    "totalMembers": 2,
    "members": [
      { "memberName": "Jana Novak", "walletAddress": "cb54a31c718d343b45e558099ec503087f734433785d", "cnsDomain": "jana.acme.corepass", "hasVotingRights": true, "votingWeight": 3, "isCreator": true, "isUbo": true },
      { "memberName": "Tomas Brik", "walletAddress": "cb…", "hasVotingRights": true, "votingWeight": 1, "isCreator": false, "isUbo": false }
    ]
  }
}
```

- Each member's own CoreID is `members[].walletAddress`.
- `cnsDomain` is missing when the member has none.
- `isUbo` is the business's **own declaration** that this member is a beneficial owner. It is not a registry finding.
- `members` can be `null` when there is nobody to list.
- An unknown address answers `404 business_not_found`.

:::caution This is personal data
The roster names natural persons. Fetch it only when you need it, and don't keep it longer than you need it.
:::

## Your own business {#my-business}

`GET /api/v1/kyb/my-business`

Returns the live verification state of the business that is linked to **your** organization. It takes no parameters, because CorePass finds the business from your API key.

```json title="Response"
{
  "success": true,
  "data": {
    "linked": true,
    "businessWalletAddress": "cb7147879011ea207df5b35a24ca6f0859dcfb145999",
    "status": "ACTIVE",
    "verified": true,
    "decidedAt": 1758000000,
    "expiresAt": 1789536000,
    "legalCompanyName": "Acme Robotics GmbH",
    "registrationNumber": "HRB 000000",
    "registrationCountry": "DE",
    "businessName": "Acme Robotics",
    "domainName": "acme.corepass"
  }
}
```

- `linked: false` means that no business is linked to your organization. It is a normal `200` answer and says nothing about any business.
- `decidedAt` and `expiresAt` are `0` when the time isn't known.
- `legalCompanyName`, `registrationNumber` and `registrationCountry` are what the business **submitted**. `verified` tells you whether they were accepted.
