# Security Considerations

## Credential Isolation

- The OpenAI API key, database credentials, and any third-party API
  keys are held by the orchestration layer (n8n) and business logic —
  never exposed to the client-facing interface.
- Voice and web interfaces authenticate to the API/webhook layer using
  short-lived, scoped tokens rather than long-lived shared secrets.

## Prompt Injection Awareness

- User-provided text is never concatenated directly into a system
  prompt that carries privileged instructions. The system prompt
  (agent behavior, tool definitions) is fixed and separate from the
  conversation content.
- Because side-effecting actions are gated in business logic (see
  [`guardrails.md`](./guardrails.md)) rather than executed directly by
  the model, a successful prompt injection at most results in a
  proposed action — not an executed one — for anything in the
  "requires approval" category.

## Data Handling

- Conversation logs are stored in Supabase/PostgreSQL under the same
  row-level-security model as the rest of the system — a given
  customer's conversation history is not readable by another
  customer's session.
- No conversation content is sent to a destination outside the
  configured OpenAI and business-logic integrations.

## Webhook Security

- Inbound webhooks (e.g. from a voice provider or messaging platform)
  are verified against their provider's signature before being
  processed.

## What This Repository Does Not Cover

This is an architecture showcase, not a security audit report. Model
provider–specific safety settings, jailbreak-resistance testing, and
compliance requirements (e.g. HIPAA, SOC 2) are scoped per engagement
based on the actual data being handled.
