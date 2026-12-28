# n8n-nodes-raposa

An [n8n](https://n8n.io) community node for **Raposa Aval** — a human approval layer for AI agents. Use **Raposa Approval — n8n integration** to request a human decision before a workflow step. Route only the approved output to the protected step. Raposa Aval records the decision in an exportable, verifiable audit log.

## Before your first run — you need an approver

**Ask and Wait** reaches **Approved / Success** only after approval. Rejection, expiry and timeout are not approval. That human is an *approver* on your Raposa account (a console login, or a linked Slack/Telegram). **If your account has no approver, the request has no one to go to and can only run to timeout** — that is the single most common reason a first run never succeeds.

- **Self-service sandbox key** ([raposa.group/start?plan=sandbox](https://raposa.group/start/?plan=sandbox)): your own email is set as the **default approver** automatically. You will receive an approve/reject link by email on your first request — no extra setup.
- **Removed it, or want more people?** Add approvers (or connect Slack/Telegram) in your account: [dcescrypt.com/api/portal](https://dcescrypt.com/api/portal). See [Who approves](https://raposa.group/docs/#who-approves).

From **0.1.6**, *Ask and Wait* checks for an approver first and fails immediately with a clear message instead of hanging for the full timeout.

## Try it in two minutes

Import [`docs/example-workflow.json`](docs/example-workflow.json) (**Workflows → ⋯ → Import from File**), pick your Raposa credential on the middle node, and run it.

![Example workflow: Manual Trigger → Raposa Ask and Wait → the guarded step](docs/example-workflow.svg)

## Operations

This node covers only the approvals API (Ask and Wait / Create / Get). The
Agent Core execution, recovery and reconciliation endpoints of the Raposa API
are **not** exposed through this node. It cannot call Stripe or execute a payment.

In the backend architecture, **DRIDAM** binds authorization to the reviewed action, **Agent Core** controls protected execution, **Interlayer Sync** carries execution receipts, and **Trust Fabric** verifies required trust evidence. **Financial Execution Safety / Stripe Adapter** is separate from this node; the tested backend payment path was verified in Stripe Sandbox. Published node version **0.2.0** is separate from the deployed backend and does not provide end-to-end n8n-to-Stripe support.

| Operation | What happens |
|---|---|
| **Ask and Wait** | Creates the approval and polls for a human decision. Only `approved` reaches the first (*Approved / Success*) output. Timeout, expiry, malformed responses, and unknown statuses always fail closed. Rejection fails unless you explicitly turn *Fail on Reject* off; then it is isolated on the second (*Not Approved*) output and can never reach the guarded connection. |
| **Create** | Creates the approval and returns its `id` immediately on the neutral *API Result* output. Give a *Webhook URL* to receive the HMAC-signed decision instead of polling. |
| **Get** | Reads an approval by `id` on *API Result*. A fetched status is data, not permission to run a protected action. |

## Credentials

*Raposa API*: base URL (default `https://dcescrypt.com/api`) and your client API key. The credential test calls `GET /v1/me`.

Get a free sandbox key at https://raposa.group/start/?plan=sandbox — you receive a one-time reveal link by email in seconds (100 approvals/month, no card), and your email is set as the default approver so your first *Ask and Wait* can be approved right away.

> Note on domains: the product is **Raposa**, run on **DC ESCRYPT** infrastructure. You request the key at `raposa.group`, and the API base URL in the credential is `dcescrypt.com/api` — that is expected, not a mistake.

## Install

Self-hosted n8n: **Settings → Community Nodes → Install** → `n8n-nodes-raposa`.
On n8n Cloud, use the verified community node in the node picker when community nodes are available for your workspace. Manual npm installation is for self-hosted instances.

*Ask and Wait* has two outputs; *Create* and *Get* have one neutral output. For
a mandatory effect gate, connect the protected action only to *Approved /
Success*. n8n's own *Continue On Fail* and arbitrary workflow wiring are not a
security boundary; a protected action must also be enforced at the execution boundary. For a supported Raposa-managed action, keep the target credential and enforcement in the backend.

Upgrade note for `0.2.0`: existing *Ask and Wait* workflows with *Fail on
Reject* enabled keep the approved path on output 0. A workflow that deliberately
sets *Fail on Reject* off must connect its rejection handler to the new *Not
Approved* output; a rejection no longer shares the success connection.

## Develop

```bash
npm install
npm test        # builds, then runs the behaviour tests against a fake API
npm run scan:community
```

Maintainers must also complete the repository's
[controlled release checklist](https://github.com/agentlabbusiness/n8n-nodes-raposa/blob/main/RELEASE.md).
A local green build does not authorize a tag, npm publication, or production
deployment.

## Links

- Docs: https://raposa.group/docs/
- Legal (DPA, sub-processors): https://dcescrypt.com/legal/

MIT © DC ESCRYPT SL

## Where Raposa Approval — n8n integration fits

This client uses the Raposa Aval Approval API. In the protected backend, Agent Core enforces approved actions, Trust Fabric checks required trust evidence, and Interlayer Sync delivers signed receipts. DRIDAM governs structured review, verification, integrity and acceptance; its standalone evidence is separate from Raposa’s production sandbox validation. Financial Execution Safety / Stripe Adapter is a separate backend path with Stripe Sandbox evidence only.

See the [public architecture](https://raposa.group/docs/#workflow-architecture), [client quick start](https://raposa.group/docs/#quick-start) and [verified evidence](https://raposa.group/docs/#verified-results).

## Verification scope

Local regression checks on December 28, 2026 passed for the tested Agent Core adapters, including stale revision rejection and independently verifiable receipts. The n8n node passed 14 local tests. These client integrations expose the Approval API. Protected execution requires a supported backend path, and these checks do not establish guarantees for arbitrary CRM operations. See the [architecture and evidence](https://raposa.group/docs/#verified-results).

For examples of stale approvals and lost responses, see [public scenarios](https://raposa.group/docs/#public-scenarios) and the [approval versus execution comparison](https://raposa.group/docs/#approval-vs-execution).
