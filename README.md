# AIX (Agentic Intent Exchange)

A shopper tells an assistant, “I need wide running shoes under $150.” With permission, the store’s assistant can start by checking sizes in stock. Brambles operates AIX to carry those requirements to the selected store without sending the conversation.

**[Read the white paper](https://www.brambles.ai/agentic-intent-exchange/paper)** · [Download version 1.2](paper/AIX-White-Paper-1.2.pdf) · [One-page overview](paper/AIX-Overview.pdf)

## What the store can verify

The store can independently check the original [signed receipt](docs/receipt.md) against the [public verification keys](https://aix.brambles.ai/.well-known/jwks.json). It can verify the issuer, intended recipient, expiry and integrity of the disclosed requirements. The receipt is private. Anyone holding a copy can read the disclosed fields.

The store can report that it verified the receipt and, separately, that it used the brief in an agent turn or product ranking. AIX authenticates those reports. A signature alone cannot establish shopper authenticity, what influenced a model’s answer or what caused a sale.

## When the sender earns

Starting an eligible campaign authorizes [automatic delivery on a qualifying agent arrival](docs/handoff.md#agent-arrival). The store’s authenticated integration confirms the session. AIX delivers the permitted brief, charges the campaign within its monthly cap and credits the sender once. No preview, second store approval or purchase is required. Simply reporting a handoff earns nothing. Payment collection and payout follow separately.

## What is in this repository

| Path | Contents |
|---|---|
| `spec/` | The public OpenAPI document and the three public JSON Schemas, unmodified. The layout mirrors `https://www.brambles.ai/aix/`, so the OpenAPI document's relative schema reference resolves. |
| `docs/` | Short notes on the brief, the signed receipt and the handoff, drawn from the public docs. |
| `examples/` | One example brief as JSON, and a walkthrough of a sandbox handoff. |
| `skills/` | The three AIX skills, exactly as `https://aix.brambles.ai` serves them: two setup skills for coding agents, and one for a store's own agent. |
| `paper/` | [White paper 1.2, overview and archive](paper/README.md). |

## How to try it

The sandbox is free. Use synthetic data and keep test handoff IDs private. A paired receiver can receive your test brief in its sandbox and through its configured test webhook.

1. Create a free account as a [sender](https://www.brambles.ai/agentic-intent-exchange/connect?role=sender) or as a [receiver](https://www.brambles.ai/agentic-intent-exchange/connect?role=receiver). The console shows your sandbox key once.
2. Add the AIX skills to your coding agent:

   ```bash
   npx skills add https://aix.brambles.ai
   ```

3. Ask the agent to connect your assistant or store to AIX. The installed skills hold no key.
4. Follow [`examples/sandbox-handoff.md`](examples/sandbox-handoff.md).

## Client libraries

Two client libraries call the same HTTP API from your server, for sending and receiving agents. Each needs a key from the AIX console. Their source is at https://github.com/brambles-ai/aix-sdks.

| Language | Install |
|---|---|
| TypeScript and JavaScript, Node 18 or later | `npm install @brambles-ai/aix` |
| Python 3.10 or later | `pip install brambles-aix` |

For automatic agent arrivals, see the [server integration guide](docs/handoff.md#agent-arrival) and [SDK releases](https://github.com/brambles-ai/aix-sdks/releases). Registry version 0.1.1 supports browser and completed-order redemption. It has no dedicated agent-arrival method.

## Docs

The public docs are at https://www.brambles.ai/agentic-intent-exchange/docs:

- [Overview](https://www.brambles.ai/agentic-intent-exchange/docs/overview)
- [Sending agents](https://www.brambles.ai/agentic-intent-exchange/docs/sending-agents)
- [Receiving agents](https://www.brambles.ai/agentic-intent-exchange/docs/receiving-agents)
- [Shopping context and delivery receipts](https://www.brambles.ai/agentic-intent-exchange/docs/receipt-format)
- [Protocols](https://www.brambles.ai/agentic-intent-exchange/docs/protocols)
- [Personal agents](https://www.brambles.ai/agentic-intent-exchange/docs/personal-agents)

## Status

See the [current capabilities](https://www.brambles.ai/agentic-intent-exchange/docs/overview).

| Area | Status |
|---|---|
| Self-serve sign-up, sandbox and production keys, AIX console | Live |
| Structured brief scored for quality before delivery, recipient-bound signed receipt, receipt-bound acknowledgments | Live |
| Setup skills (`npx skills add https://aix.brambles.ai`) and MCP for sending and receiving | Live |
| Click-confirmed and landing-confirmed delivery, agentic checkout redemption (UCP, ACP) | Live |
| Receiver campaigns billed per delivered intent through Stripe Billing and sender earnings through Stripe Connect | Live |
| Daily caps for new senders, one-hour link window, rate limits | Live; see the [reference](https://www.brambles.ai/agentic-intent-exchange/docs/reference#limits) |
| Two-way workflows | Broader development build; counterpart validation required |
| AP2, A2A and AdCP | Not built; see [Protocols](https://www.brambles.ai/agentic-intent-exchange/docs/protocols) |
| Automatic delivery on qualifying agent arrival | Both sides accept the December 16, 2026 terms and the store starts a campaign under them. |
| Blind relay | Proposal. AIX can read the permitted brief today. |
| Wallets, multi-hop exchange and full ZK/TEE integration | Outside the v1 delivery contract |

## Rights

AIX is the subject of a US provisional patent application filed August 7, 2026. No licence has been chosen for these files yet. You may read them and link to them. © Brambles.ai.
