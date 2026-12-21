---
name: pingpong-subscription-integration
description: Integrate PingPong Subscription into merchant applications using verified PingPong APIs. Use when a developer or Coding Agent needs to create, cancel, query, upgrade, recover, test, or synchronize PingPong subscriptions. Do not infer unsupported PingPong capabilities from Stripe or other providers.
---

Use this plugin's configured pingpong-cli MCP connection. If the endpoint is not a PingPong production or approved sandbox endpoint, ask the maintainer before querying. Do not silently change connectors or environments.



# PingPong Subscription Integration

Help developers integrate PingPong Subscription without requiring them to read the complete API documentation.

## Scope

This Skill supports:

- Create Subscription
- Initial payment or authorization
- Query Subscription and subscription payments
- Immediate cancellation
- End-of-period cancellation
- Cancellation with no refund, prorated refund, or custom refund
- Upgrade through creating a new subscription and cancelling the old subscription
- Subscription, payment, and refund Webhook handling
- State reconciliation and error recovery

Do not introduce Usage-based Billing, Meter, Customer Portal, tax, or complete Invoice management unless the requested workflow directly depends on them.

## Source of Truth

Use PingPong online API documentation as the primary source.

Never invent:

- Endpoints
- Request or response fields
- Status values
- Error codes
- Webhook events
- Idempotency behavior
- Refund capabilities

Do not use Stripe or another provider's behavior as evidence of PingPong functionality.

If the references and current official documentation do not confirm a capability, label it `UNKNOWN` or `TO_BE_CONFIRMED`.

Read the relevant reference before generating integration code:

- For supported capabilities and boundaries, read [references/capability-map.md](references/capability-map.md).
- For endpoints, fields and identifiers, read [references/api-catalog.md](references/api-catalog.md).
- For API relationships, read [references/api-dependency-map.md](references/api-dependency-map.md).
- For known documentation conflicts, read [references/unresolved-questions.md](references/unresolved-questions.md).
- For evidence URLs and document precedence, read [references/source-index.md](references/source-index.md).

## Workflow Selection

Determine which operation the developer needs:

1. Create Subscription
2. Cancel Subscription
3. Upgrade Subscription
4. Query or reconcile Subscription state
5. Handle Subscription, Payment, or Refund Webhooks

Do not execute a cancellation or upgrade design until the required business decisions are known.

## Required Business Decisions

For cancellation, establish:

- Immediate cancellation or end-of-period cancellation
- No refund, prorated refund, or custom refund
- Whether service entitlement ends immediately or at cancellation effective time

For upgrade, establish:

- New plan configuration
- Upgrade effective time
- Whether overlapping entitlement is allowed
- Refund treatment for the old subscription
- Behavior when the new subscription succeeds but old cancellation fails

If any of these decisions are missing, ask the developer before generating the final implementation.

## Integration Invariants

- Treat `partner_subscription_id` as the idempotency key for subscription creation.
- Reuse it only when retrying the same logical creation operation.
- Do not treat a successful create response as proof that the subscription is active.
- Activate merchant entitlement only after verified payment and subscription state.
- Treat cancellation and refund as independently observable results.
- Do not retry an unknown refund result blindly.
- Query the original operation before retrying after a timeout.
- Process Webhooks idempotently.
- Do not assume Webhooks arrive once or in order.
- Preserve unknown status and reason values rather than rejecting the event.
- Never cancel the old subscription before the new upgrade subscription is confirmed usable.

## Output Requirements

When generating an integration, include:

- Preconditions
- Required business inputs
- API sequence
- Real request and response fields
- Idempotency strategy
- Webhook processing
- Local state transitions
- Timeout and retry handling
- Compensation behavior
- Validation checklist
- Known unknowns

Clearly distinguish:

- PingPong API states
- Merchant-local operation states
- Merchant entitlement states
