---
title: Tools
sidebar_label: Tools by group
sidebar_position: 3
description: Every tool of the CorePass MCP server, by group. General tools, KYC, KYB and the developer dashboard, with what each needs.
---

Tool names start with the prefix of their group, for example `corepass_kyc_quote`.

| Kind | Offered when | Effect |
| --- | --- | --- |
| **Read** | Always | Changes nothing and costs nothing |
| **Guarded** | `COREPASS_MCP_ENABLE_WRITES=1` | Runs only after a person [approves](./safety.md#approvals) the call |
| **Personal data** | `COREPASS_MCP_REVEAL_PERSONAL_DATA=1` | Returns only the fields that the call names. See [Privacy](./safety.md#privacy). |

## General: `corepass_`

Work without an API key, except where noted.

| Tool | Purpose |
| --- | --- |
| `docs_search`, `docs_read` | Search and read the CorePass documentation |
| `code_template` | Get code to start from |
| `coreid_check` | Validate a CoreID and its checksum |
| `uri_parse`, `uri_build` | Explain or build a [`corepass:` link](../corepass-protocol/corepass-protocol.md) |
| `payto_build` | Build a [PayTo link](../payto-protocol/payto-protocol.md) |
| `webhook_verify` | Check a webhook signature header |
| `attestation_verify` | Check a KYC or KYB attestation |
| `login_token_verify` | Check a login token |
| `integration_check` | Test your setup and list what is missing. Uses your API key if there is one. |
| `approval_status` | See what became of a request for approval. Offered together with the guarded tools. |

## KYC: `corepass_kyc_`

Need an API key and, for most calls, the [`kyc:data-request` entitlement](../corepass-connector/kyc/overview.md#entitlements). They use the KYC v3 API only.

| Kind | Tools |
| --- | --- |
| Read | `list_fields`, `quote`, `check_verified`, `list_requests`, `get_request`, `get_offer`, `get_history`, `get_release`, `list_charges`, `get_webhook_endpoint` |
| Guarded | `create_request`, `create_offer`, `cancel`, `redeliver_webhooks`, `configure_webhook` |
| Personal data | `reveal_release`, `save_document` |

## KYB: `corepass_kyb_`

Need an API key and, for requests, the [KYB entitlements](../corepass-connector/kyb/overview.md#entitlements).

| Kind | Tools |
| --- | --- |
| Read | `lookup_business`, `get_own_business`, `list_fields`, `quote`, `list_requests`, `get_request`, `get_offer`, `get_history`, `get_release`, `get_signature`, `get_credit`, `list_charges`, `get_webhook_endpoint` |
| Guarded | `create_data_request`, `create_data_offer`, `create_signature_request`, `create_signature_offer`, `cancel`, `redeliver_webhooks`, `configure_webhook` |
| Personal data | `reveal_release`, `reveal_members`, `save_document` |

`get_release` tells you that a release exists and which fields it has. The values themselves come from `reveal_release`.

## Dashboard: `corepass_dashboard_`

Need the [dashboard connection](./setup.md#connect-the-dashboard).

| Kind | Tools |
| --- | --- |
| Read | `list_organizations`, `get_onboarding`, `list_members`, `list_roles`, `list_entitlements`, `list_domains`, `list_frameworks`, `list_oauth_clients`, `list_api_keys`, `get_credit`, `list_charges`, `list_orders`, `get_payment_status`, `list_payment_providers` |
| Guarded | `rename_organization`, `add_member`, `remove_member`, `create_domain`, `verify_domain`, `create_oauth_client`, `update_oauth_client`, `create_api_key`, `create_top_up`, `retry_payment` |
| Personal data | `reveal_members` |

`list_api_keys` never returns the keys themselves.

The two `save_document` tools also need `COREPASS_MCP_DOCUMENT_DIRECTORY`. They write the file to that folder and don't put its content into the conversation.

## Resources and prompts

The documentation is also available as resources under `corepass://docs/`. Prompts guide you through login, business login, KYC, KYB, webhook debugging and the [move from KYC v2 to v3](../corepass-connector/kyc/migration-from-v2.md).

The bundled documentation is a snapshot. Each page names its source and version, and this website is always the current one.
