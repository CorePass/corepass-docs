---
title: Local setup
sidebar_label: Local setup
sidebar_position: 2
description: Install the CorePass MCP server on your computer, connect it to your MCP client, and configure API keys, the dashboard and verification secrets.
---

## Requirements

- Node.js **22.13** or later.
- An MCP client that can start a local (stdio) server.
- For KYC and KYB: a Connector [API key](../corepass-connector/dashboard-setup.md#generate-api-key).

You can start without an API key. The documentation, link and verification tools work without one.

## Add the server to your MCP client

Most clients use this form:

```json title="MCP client configuration"
{
  "mcpServers": {
    "corepass": {
      "command": "npx",
      "args": ["-y", "@corepass/mcp@0.1.0"],
      "env": {
        "COREPASS_API_KEY": "<YOUR_API_KEY>"
      }
    }
  }
}
```

Name an exact version, as above, so that an update never changes the server without your knowledge.

:::warning Keep the configuration private
The file contains your API key. Don't commit it to a repository. If your MCP client can read values from a secret store, use that.
:::

## Check the setup

Ask your client to run `corepass_integration_check`. It tests the connection with free calls and tells you what is missing, for example an API key that isn't accepted or a webhook endpoint that isn't registered. Name the kind of integration you are building (login, KYC or KYB) to get the further steps for it.

## Connect the dashboard

The dashboard tools appear when both of these are set:

| Variable | Value |
| --- | --- |
| `COREPASS_DASHBOARD_API_URL` | The dashboard API address, from your CorePass contact |
| `COREPASS_CLIENT_ID` | The OAuth client ID for the MCP server, from your CorePass contact |

:::note Your own OAuth client doesn't work here
The dashboard accepts only sign-ins from clients that CorePass has approved for it. A client that you created under **Connector → OAuth Clients** is for your own application, and the dashboard refuses it.
:::

Also set `COREPASS_DASHBOARD_PROFILE=v3`, so that the server uses the dashboard's KYC v3 functions.

The first dashboard call opens the CorePass sign-in page in your browser. Scan the QR code with the CorePass app. The server keeps the token in memory only, so you sign in again after a restart, and when the token expires.

## Verify webhooks and tokens {#verification-secrets}

Secrets are never passed as tool arguments, because they would become part of the conversation. Name a source in the configuration instead, and refer to it in the call:

```json
"COREPASS_MCP_SECRET_SOURCES": "env:KYC_WEBHOOK_SECRET,file:/home/me/corepass/login-token"
```

- `env:NAME` reads an environment variable of the server process.
- `file:/absolute/path` reads a file. It must belong to you, have the mode `0600` and not be a symbolic link. File sources don't work on Windows.

Use a file for login tokens, because they expire too quickly for an environment variable. If you name no source, the tool returns a short script that you run yourself.

## Configuration reference

The server reads environment variables only. It doesn't load a `.env` file. If a value is wrong, the server doesn't start and names the variable.

| Variable | Meaning | Default |
| --- | --- | --- |
| `COREPASS_API_KEY` | Connector API key | none |
| `COREPASS_CLIENT_ID` | OAuth client for the dashboard sign-in, from your CorePass contact | none |
| `COREPASS_DASHBOARD_API_URL` | Dashboard API address. Without it there are no dashboard tools. | none |
| `COREPASS_DASHBOARD_PROFILE` | Set it to `v3` for KYC v3 in the dashboard tools | `production` |
| `COREPASS_NETWORK` | Core network. Addresses of other networks are refused. | `mainnet` |
| `COREPASS_AUTH_URL` | Login host | `https://auth.corepass.net` |
| `COREPASS_API_URL` | KYC and KYB host | `https://api.corepass.net` |
| `COREPASS_MCP_ENABLE_WRITES` | `1` offers the tools that change something | off |
| `COREPASS_MCP_MAX_SPEND_CENTS` | Highest cost of one action, in CHF cents | `0` |
| `COREPASS_MCP_DAILY_SPEND_CENTS` | Highest cost per day, in CHF cents | `0` |
| `COREPASS_MCP_REVEAL_PERSONAL_DATA` | `1` offers the tools that show personal data | off |
| `COREPASS_MCP_SECRET_SOURCES` | What the verification tools may read | none |
| `COREPASS_MCP_DOCUMENT_DIRECTORY` | Absolute path of the folder for saved documents. Without it there are no save tools. | none |
