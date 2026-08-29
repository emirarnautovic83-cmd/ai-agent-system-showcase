# Guardrails

## Scoped Tool Access

The AI agent is only ever exposed to a fixed, named set of tools/
actions — it cannot invoke arbitrary code or arbitrary API endpoints.
Each tool definition includes:

- What data it reads
- What it's allowed to write (if anything)
- Whether it requires human approval before executing

## Approval Gates

Actions are classified at design time, not decided by the model at
runtime, into:

- **Auto-execute** — read-only or clearly reversible actions (e.g.
  answering from known data, drafting a message).
- **Requires approval** — anything external-facing or hard to reverse
  (e.g. sending a message, changing billing state).

This classification lives in business logic, so it can't be
overridden by a cleverly-worded user prompt to the model.

## Input Handling

- User input is treated as untrusted text, not as instructions to the
  underlying system. The agent's system prompt and the business-logic
  layer are kept separate from anything a user can type.
- Structured outputs from the model are validated against an expected
  schema before business logic acts on them; malformed or
  unparseable output is routed to a human rather than executed
  speculatively.

## Rate and Scope Limits

- Each conversation/session is scoped to the records it's authorized
  to touch (e.g. a support session tied to one customer's order
  history) — the agent can't wander into unrelated records.
- Orchestration-level rate limits (via n8n) prevent a single session
  from triggering an unbounded number of external calls.

## What This Means in Practice

The agent can be genuinely useful — drafting, summarizing, answering,
routing — while the things that are hard to undo (sending something
externally, changing money-related state) always pass through a human
checkpoint first.
