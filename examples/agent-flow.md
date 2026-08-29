# Example Agent Flow — Support Request with Escalation

This walks through one concrete (fictional) request end to end.

## Scenario

A customer messages a support widget asking about their order status,
then asks for a refund.

## Step by Step

1. **Input** — "Where's my order #48213? Also, I'd like a refund."
2. **Normalization** — The API/webhook layer wraps this as a structured
   request: `{ channel: "web_chat", session_id: "...", text: "..." }`.
3. **Agent interpretation** — The AI agent identifies two intents:
   - `lookup_order_status` (read-only)
   - `request_refund` (requires approval)
4. **Business logic — order lookup** — `lookup_order_status` executes
   immediately (auto-execute tier), querying Postgres for order
   `#48213` scoped to this customer's session.
5. **Response, part one** — The agent replies with the order status
   directly.
6. **Business logic — refund request** — `request_refund` is
   classified as requiring approval. Business logic creates a pending
   approval record and notifies a human reviewer via Telegram.
7. **Response, part two** — The agent tells the customer their refund
   request has been submitted and is pending review — it does not
   claim the refund has been processed.
8. **Human review** — A reviewer opens the pending request, checks the
   order and refund policy, and approves or rejects it.
9. **Execution** — Only after approval does business logic call the
   payment provider's refund API and update the order record.
10. **Logging** — Every step above — the two intents identified, the
    auto-executed lookup, the approval request, the reviewer's
    decision, and the final refund call — is written to the
    structured log table.

## What This Demonstrates

The read-only part of the request resolves instantly with no human in
the loop, while the money-affecting part is never executed by the
agent alone — it's proposed, reviewed, and only then executed. The
customer gets an honest, immediate answer at every stage instead of a
response that overstates what's actually been done.
