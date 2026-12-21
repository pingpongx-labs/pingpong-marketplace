# Confirmed Decisions and Unresolved Questions

Coding Agent must follow confirmed product decisions first. Do not silently resolve remaining questions through competitor behavior or implementation assumptions.

## Confirmed Decisions

### Cancel reason enumeration

The official product rule is that `cancel_reason` values use uppercase enumeration values.

Known values include:

- `USER_REQUESTED`
- `MERCHANT_REQUESTED`
- `INITIAL_PAYMENT_FAILED`
- `INITIAL_PAYMENT_TIMEOUT`
- `RETRY_TIME_BEYOND_END_TIME`
- `MIT_RETRY_EXHAUSTED`
- `PLAN_ENDED`

Implementations must preserve the raw value and tolerate future values. An unknown value must not cause Webhook processing to fail.

The online Cancel API field description currently shows lowercase values, which conflicts with the confirmed product rule. The online documentation should be corrected.

### Cancellation and refund execution rules

Cancellation-linked refund behavior is determined by `cancel_at_period_end`. It is not determined by `billing_action`.

#### Immediate cancellation

When `cancel_at_period_end=false`, the Subscription is cancelled immediately.

Supported refund policies are:

- `proration_mode=NONE`: cancel immediately without a refund.
- `proration_mode=PRORATED`: cancel immediately and immediately create a prorated refund task.
- `proration_mode=CUSTOM`: cancel immediately and immediately create a custom-amount refund task.

The refund result is tracked independently. A successful cancellation does not prove that the refund succeeded.

#### End-of-period cancellation

When `cancel_at_period_end=true`, the Subscription remains effective through the current billing period and is cancelled at the period end.

End-of-period cancellation does not create a refund task. It must use `proration_mode=NONE` and must not include custom refund fields.

The following combinations are unsupported:

```json
{
  "cancel_at_period_end": true,
  "proration_mode": "PRORATED"
}
```

```json
{
  "cancel_at_period_end": true,
  "proration_mode": "CUSTOM"
}
```

Coding Agent must reject these combinations before calling PingPong. It must not rely on the API to correct an invalid combination.

#### Independent full or partial refund

If a merchant wants to issue a refund independently of the cancellation policy:

1. Query the Subscription plan.
2. Query Subscription payments.
3. Locate a successfully paid payment order.
4. Determine the remaining refundable amount for that order.
5. Ask the merchant to choose a full or partial refund.
6. Call the applicable refund API using the paid order identifier.
7. Track the refund result independently from Subscription cancellation.

Do not calculate the refundable amount solely from the Subscription price. Use the actual paid order and its remaining refundable amount.

Cancellation and independent refund are separate business operations. Refund success or failure does not reverse or modify the Subscription cancellation result.

### Cancellation request idempotency

Cancellation uses `partner_subscription_id` as its idempotency basis.

Handling rules:

1. Do not execute the same cancellation repeatedly for one `partner_subscription_id`.
2. After a cancellation timeout, query the Subscription before retrying.
3. Do not cancel again when the Subscription is already cancelled.
4. Do not schedule another cancellation when an end-of-period cancellation is already scheduled.
5. Do not bypass cancellation idempotency by generating a new `request_id`.
6. Do not issue another refund while the original refund result is unknown.

### Customer and Subscription relationship

Create Customer must be called before creating a Subscription.

- A Customer can be queried and reused through the merchant customer identifier.
- `partner_user_id` and `customer_id` have a one-to-one relationship.
- Updating Customer information does not modify an existing Subscription.
- Updated Customer information is used by newly created Subscriptions.
- Existing Subscriptions preserve their associated customer and business snapshot.

## Documentation Conflicts

### Unsupported period-end custom refund example

The online Cancel API example currently combines:

```json
{
  "cancel_at_period_end": true,
  "proration_mode": "CUSTOM",
  "custom_refund_amount": "10.00",
  "custom_currency": "USD"
}
```

This combination is not supported by the confirmed product rule. Coding Agent must not use this example to generate a request. The online API example should be corrected.

### Cancel reason casing conflict

The online Cancel API field description currently includes lowercase values:

- `merchant_requested`
- `initial_payment_failed`
- `initial_payment_timeout`
- `retry_time_beyond_end_time`
- `mit_retry_exhausted`
- `end_time_reached`

The confirmed product rule uses uppercase values. Coding Agent must preserve the raw response for compatibility while treating uppercase as the documented product contract.

## Unresolved Questions

### `PAYMENT_RETRY_EXHAUSTED` and `MIT_RETRY_EXHAUSTED`

Local product documentation has used `PAYMENT_RETRY_EXHAUSTED`, while the current confirmed enumeration set uses `MIT_RETRY_EXHAUSTED`. The final canonical value still needs confirmation from the API owner or a production response.

### Webhook unique identifier

`request_id` is the confirmed unique identifier for Webhook processing.

However, the current online Subscription Event documentation states that `request_id` can be `null` for purely system-triggered events. The following still need confirmation:

- Whether production Subscription Webhooks always contain a non-empty `request_id`.
- Whether Webhook retries preserve the same `request_id`.
- Whether Subscription, Payment, and Refund events can share one `request_id`.
- Whether multiple Subscription events generated by one operation can share one `request_id`.
- Which unique identifier is used for automatic billing, recovery, expiry, and other system-triggered events.

Until this is resolved:

- When `request_id` is non-empty, use `event + request_id` as the local deduplication key.
- When `request_id` is empty, use available event fields and a Payload Hash for local deduplication.
- Query the latest Subscription when event ordering or state is uncertain.
- Do not overwrite local state solely according to Webhook arrival order.

## Webhook delivery contract

The current Phase 1 capture confirms event names and payload fields but does not yet confirm:

- Signature verification algorithm
- Retry intervals
- Maximum delivery attempts
- Required acknowledgement response
- Ordering guarantee
- Event retention or replay support

These must be captured before the Skill generates production-ready Webhook middleware.

## Customer API contract

`customer_id` is required for creation, but the Customer create, query, reuse, and deduplication contracts are not yet included in this Skill.

## API Only creation

The official API navigation exposes Create a subscription separately from Create a subscription session. Phase 1 currently contains the Hosted Checkout Session contract only. Do not present the Session endpoint as the only PingPong integration mode.
