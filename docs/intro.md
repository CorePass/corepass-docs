---
title: Introduction
sidebar_position: 1
description: CorePass developer documentation. Log users and businesses in with CorePass, request verified identity data, work with passkeys, and use the CorePass and PayTo URI protocols.
---

CorePass gives people and businesses full control over their digital identity. Users keep their verified data in the CorePass app and decide what to share, with whom and when.

To try anything in these docs you need the CorePass app:

- [Download for Android](https://play.google.com/store/apps/details?id=net.corepass.app)
- [Download for iOS](https://apps.apple.com/app/corepass-id/id1644928641)

## Integrate CorePass into your application

**CorePass Connector** is the hosted service that connects your application to CorePass. You don't need any infrastructure or blockchain wallet.

| I want to… | Read |
| --- | --- |
| Understand what the Connector does | [What is CorePass Connector?](./corepass-connector/what-is-connector.md) |
| Get a working integration fast | [Quickstart](./corepass-connector/quickstart.md) |
| Set up my application, OAuth client and API key | [Dashboard setup](./corepass-connector/dashboard-setup.md) |
| Add "Login with CorePass" | [Login (OAuth 2.0 / OIDC)](./corepass-connector/authentication.md) |
| Request verified personal data (KYC) | [KYC overview](./corepass-connector/kyc/overview.md) |
| Move from the KYC v2 API to v3 | [Migrating from KYC v2](./corepass-connector/kyc/migration-from-v2.md) |
| Verify businesses, request company data or signatures (KYB) | [KYB overview](./corepass-connector/kyb/overview.md) |
| Look up an endpoint | [API reference](./corepass-connector/api-reference.md) |
| Migrate from the self-hosted Connector | [Environments & migration](./corepass-connector/deployment-info.md#migrating-from-the-self-hosted-connector) |

## Work with CorePass passkeys

| I want to… | Read |
| --- | --- |
| Know when CorePass offers a passkey, and which one | [Passkeys in CorePass](./passkeys/overview.md) |
| Receive identity details with a new passkey | [Passkey enrichment](./passkeys/enrichment.md) |
| Restore access after a user loses a passkey | [Passkey recovery](./passkeys/recovery.md) |
| Derive a secret from a passkey | [PRF extension](./passkeys/prf.md) |

## Use CorePass from an MCP client

The [CorePass MCP server](./mcp-server/overview.md) gives MCP clients tools for login, KYC, KYB, the developer dashboard and CorePass links. It runs on your own computer, only reads by default, and asks a person before it changes anything.

## Protocols

- [CorePass Protocol](./corepass-protocol/corepass-protocol.md): the `corepass:` URI scheme for login, signing and transactions in the CorePass app.
- [Token import links](./corepass-protocol/token-import.md): open the CorePass token importer with a token filled in.
- [PayTo Protocol](./payto-protocol/payto-protocol.md): the `payto:` URI scheme for payment requests.
