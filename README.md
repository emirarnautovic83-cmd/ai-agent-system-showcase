# AI Agent System Showcase

![Project Showcase](./assets/cover.png)

![OpenAI](https://img.shields.io/badge/OpenAI-black?style=flat-square&logo=openai&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-black?style=flat-square&logo=supabase&logoColor=3ECF8E)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-black?style=flat-square&logo=postgresql&logoColor=4169E1)
![n8n](https://img.shields.io/badge/n8n-black?style=flat-square&logo=n8n&logoColor=EA4B71)

A reference architecture for AI agent systems that are actually wired
into business workflows — built by **Emir Arnautovic** at
**EA SaaS Studio**.

---

## What This System Demonstrates

How to connect an LLM to real business logic, real data, and real
consequences — without pretending the AI can be trusted to act
unsupervised everywhere. This repository is a **showcase of
architecture and implementation approach**, not a client deliverable —
see the [disclaimer](#disclaimer) below.

## Business Problem

A chatbot that answers questions in isolation is a demo. A useful AI
agent system needs to:

- Read and write real business data (orders, tickets, leads, records)
- Call external APIs on the business's behalf
- Know when a decision is safe to make alone and when it isn't
- Leave an audit trail someone can actually review later

Most "AI agent" builds skip the last two points, which is where trust
breaks down in production.

## AI System Architecture

```mermaid
flowchart LR
    U["User"] --> I["Web / Voice Interface"]
    I --> W["API / Webhook Layer"]
    W --> AG["AI Agent\n(OpenAI)"]
    AG --> BL["Business Logic"]
    BL --> DB[("Supabase / PostgreSQL")]
    BL --> API["External APIs"]
    BL --> LOG["Logging & Observability"]
    BL --> H{"Human Approval\nNeeded?"}
    H -->|"Yes"| HA["Human Reviewer"]
    HA --> R["Response"]
    H -->|"No"| R
    R --> U
```

## Agent Workflow

1. A request arrives via a web chat widget or a voice interface.
2. It's normalized into a single request format at the API/webhook
   layer, regardless of the channel it came from.
3. The AI agent interprets intent and decides which business-logic
   action(s) it needs to invoke.
4. Business logic checks whether the requested action is one that
   requires human sign-off (see [Human-in-the-Loop](#human-in-the-loop)).
5. The action executes against Supabase/PostgreSQL and any external
   API needed, and the interaction is logged.
6. A response is returned to the user through the same channel they
   used.

## Data Flow

- Supabase/PostgreSQL is the durable store for conversation state,
  business records, and the audit log.
- The AI agent itself is stateless between requests — all state it
  needs is fetched from Postgres at the start of a turn and written
  back at the end.
- External API calls (e.g. CRM lookups, calendar checks) happen inside
  business logic, not inside the model's own tool-calling loop
  unsupervised — so every external call is logged in one place.

## Human-in-the-Loop

Not every action is safe to automate fully. This architecture
distinguishes:

| Action type | Handling |
|---|---|
| Answering questions from known data | Fully automated |
| Drafting an outreach message | Fully automated (draft only) |
| Sending a message externally | Requires human approval |
| Modifying billing or account state | Requires human approval |
| Escalating to a human | Fully automated (routing, not the decision itself) |

This repository does not claim a fully autonomous AI where human
approval is the more realistic and safer design choice.

## Guardrails

See [`docs/guardrails.md`](./docs/guardrails.md) for how the system
constrains what the agent is allowed to do, including scoped tool
access and approval gates.

## Example Use Cases

- A support agent that answers order-status questions directly, but
  routes refund requests to a human for approval.
- A lead-qualification assistant that drafts an outreach message but
  never sends it without a human clicking "approve."
- A voice intake agent that logs structured data from a call and
  flags anything outside its known-answer scope.

## Tech Stack

**AI** — OpenAI
**Data** — Supabase, PostgreSQL
**Orchestration** — n8n
**Voice** — Vapi/Retell-style voice architecture (interface-level; the
architecture is voice-provider agnostic)
**Interfaces** — REST APIs, Webhooks
**Notifications** — Telegram, email

## Observability / Logging

Every agent turn — inputs, the action it decided to take, and the
outcome — is written to a structured log table in Postgres. This is
what makes "why did the agent do that?" an answerable question instead
of a guess.

## Failure Handling

- If the AI agent's response can't be parsed into a valid action, the
  system falls back to routing the request to a human rather than
  guessing.
- External API failures are retried with backoff at the business-logic
  layer, not inside the model's reasoning loop.
- See [`docs/architecture.md`](./docs/architecture.md) for the full
  request lifecycle including failure paths.

## Security

See [`docs/security.md`](./docs/security.md) for how credentials,
prompt inputs, and action scopes are handled.

## Example Architecture

Full breakdown: [`docs/architecture.md`](./docs/architecture.md).
Agent flow walkthrough: [`examples/agent-flow.md`](./examples/agent-flow.md).

## Disclaimer

This repository is a public showcase of architecture and
implementation approach. It does not contain client code, client data,
or proprietary business logic. This repository focuses on the
architecture and implementation approach rather than publishing
confidential client metrics.

## Contact

Have a SaaS product, AI system, or workflow that needs to be built or
improved?

**EA SaaS Studio**
[https://easaas.studio](https://easaas.studio)
