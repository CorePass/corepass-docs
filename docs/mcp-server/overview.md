---
title: CorePass MCP server
sidebar_label: Overview
sidebar_position: 1
description: The CorePass MCP server gives MCP clients tools for CorePass login, KYC, KYB, the developer dashboard and CorePass links. It runs locally and is read-only by default.
---

The **CorePass MCP server** connects an [MCP](https://modelcontextprotocol.io) client to CorePass and CorePass Connector. It gives the client tools for login, KYC, KYB, the developer dashboard and CorePass links, together with this documentation and code templates.

Use it to build and debug an integration in your editor, or to look up and manage requests without writing code. Your application itself should call the [Connector API](../corepass-connector/api-reference.md) directly.

## What you can do with it

| Task | Example |
| --- | --- |
| **Build an integration** | Search the documentation, get code templates for login, webhooks and attestation checks, and find out what is missing in your setup. |
| **Check data** | Validate a CoreID, explain a `corepass:` or `payto:` link, verify a webhook signature, an attestation or a login token. |
| **Follow requests** | Read KYC and KYB requests, offers, webhook deliveries and charges. |
| **Send requests** | Create KYC and KYB requests, after a person has approved each one. |
| **Set up the dashboard** | List and create applications, OAuth clients and API keys, and top up credit. Every change needs an approval. |

## Safe by default

A new installation **only reads**, **hides personal data** and **can't spend anything**. You switch each of these on separately:

| To allow | Set | Read |
| --- | --- | --- |
| Changes | `COREPASS_MCP_ENABLE_WRITES=1` | [Approvals](./safety.md#approvals) |
| Spending | Two spending caps, both `0` by default | [Spending caps](./safety.md#spending-caps) |
| Personal data | `COREPASS_MCP_REVEAL_PERSONAL_DATA=1` | [Privacy](./safety.md#privacy) |

Even then, a person confirms every change on a separate page. A confirmation in the MCP client is not enough.

## Local and hosted

The server runs **locally**, as a process on your own computer, for one person and with your own API key.

A **hosted** server, which you would add by address and sign in to with CorePass, is **not offered yet**.

## Next

1. [Set up the server](./setup.md) on your computer.
2. See the [tools by group](./tools.md).
3. Read [approvals, spending and privacy](./safety.md) before you allow changes.
