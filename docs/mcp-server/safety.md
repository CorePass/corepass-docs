---
title: Approvals, spending and privacy
sidebar_label: Approvals, spending & privacy
sidebar_position: 4
description: How the CorePass MCP server asks a person before it changes anything, how spending caps count, how personal data and secrets are protected, and what the limits are.
---

An MCP client acts on instructions that can come from many places, including text written by other people. The CorePass MCP server is built so that such an instruction alone can't change anything, spend money or expose personal data.

## Approvals {#approvals}

Guarded tools are off until you set `COREPASS_MCP_ENABLE_WRITES=1`. After that, calling one only creates a **request for approval**:

1. The server checks the input and, if the action costs money, gets a price.
2. It opens an approval page in your browser. The page shows the exact action, the organization, the target and the highest cost.
3. You approve or reject it. Only an approval runs the action, once, exactly as shown.
4. The client asks for the outcome with `corepass_approval_status`.

- A request expires after **10 minutes** and works only once. At most five can be open.
- A confirmation in the MCP client does **not** count as an approval.
- The client never sees the address of the page. If no browser can be opened, the action fails.
- Waiting requests are kept in memory. A restart of the server drops them.

:::warning When the outcome is `unknown`
After a timeout or a lost connection, the server can't tell whether CorePass carried out the action. It reports `unknown` and doesn't try again. Check the CorePass dashboard before you ask for the same action again.
:::

Read the page before you approve. It is the only place that shows what will really happen.

## Spending caps {#spending-caps}

KYC and KYB data requests and top-ups cost money. Spending stays off until **both** caps are above zero:

| Variable | Limits |
| --- | --- |
| `COREPASS_MCP_MAX_SPEND_CENTS` | The cost of one action |
| `COREPASS_MCP_DAILY_SPEND_CENTS` | The total per day |

Both are in CHF cents, so `500` means CHF 5.00.

- An action counts with its **full quoted value** for 25 hours, even if the final charge is lower or you cancel the request.
- Asking for a new payment link for the same order counts again.
- The price is checked again just before the action runs. If it has risen above the amount you approved, nothing happens.
- The daily total is kept in memory. A **restart sets it to zero**, and two servers running at the same time count separately. The caps protect you against mistakes. They don't replace a look at the [charges](../corepass-connector/kyb/pricing-billing.md#balance-and-charges).

## Privacy {#privacy}

**Personal data is hidden by default.** Results show that a field exists, not its value. With `COREPASS_MCP_REVEAL_PERSONAL_DATA=1` the server offers extra tools that return values, and only for the fields that the call names.

:::caution Revealed values become part of the conversation
Your MCP client, and any service it sends the conversation to, can then read and store them. The same is true for webhook bodies and attestations that you pass to a verification tool. Before you reveal the data of real people, check that you are allowed to process it that way.
:::

**Secrets stay out of the conversation.** New API keys, webhook secrets, offer links, QR codes and payment links appear once, on the approval page, for at most 10 minutes. Store them right away. The server scans every result for secrets and withholds it if it finds one.

**Text from other people is marked.** Business names, purposes and similar text are returned as labelled, shortened data, so that your client can treat them as content and not as instructions.

**The audit log** goes to the standard error output as JSON lines, with the tool, the outcome and the duration. People and arguments appear only as digests.

## Remaining risks

- A program that runs under your user account could control your browser and approve a request. Run the server only on a computer you trust.
- When you sign in to the dashboard, scan only a QR code that you opened yourself. Never scan a CorePass sign-in code that somebody sent you.

## Limits

- API keys, applications and OAuth clients can't be deleted. CorePass has no such function.
- `corepass:tx` links are explained but never built.
- The server doesn't check business signatures on the blockchain, or the user's consent signature inside a KYC attestation. The results say so.
- There is no setting to leave out a group of tools. Most MCP clients can switch off single tools.
- A local server can't receive webhooks. Read the state of a request instead.
