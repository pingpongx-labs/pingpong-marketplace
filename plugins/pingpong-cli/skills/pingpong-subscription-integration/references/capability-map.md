# PingPong Subscription V1 Capability Map

## Evidence levels

| Level | Meaning |
|---|---|
| `CONFIRMED` | Explicitly supported by the current official online API documentation. |
| `PARTIALLY_CONFIRMED` | The capability is documented, but part of its contract or behavior still needs confirmation. |
| `UNSUPPORTED` | The current official API evidence does not provide the requested capability. |
| `UNKNOWN` | Available sources do not establish whether the capability exists. |
| `TO_BE_CONFIRMED` | A concrete documentation conflict or missing business rule requires confirmation. |

## V1 capability matrix

| Module | Capability | Status | Verified rule |
|---|---|---|---|
| Product and Price | Independent Product or Price preparation | `UNSUPPORTED` | Current creation API configures `goods`, `flat_price`, `period`, `trial`, and `discount` directly. Do not introduce Stripe-style Product or Price objects without new evidence. |
| Customer | Use an existing PingPong Customer | `CONFIRMED` | `customer_id` is required by Create a subscription session. |
| Customer | Create, query, and deduplicate Customer | `PARTIALLY_CONFIRMED` | Product documentation requires Customer preparation, but the Customer API contract has not yet been added to this Skill. |
| Subscription | Create through Hosted Checkout Session | `CONFIRMED` | Use `POST /api/acq/v4/subscriptions/sessions/create`. |
| Subscription | Create through API Only | `PARTIALLY_CONFIRMED` | The official navigation exposes Create a subscription, but its complete contract has not yet been captured in this Skill. |
| Subscription | Query Subscription | `PARTIALLY_CONFIRMED` | The official navigation exposes Query a subscription. Contract capture is pending. |
| Subscription | Query subscription payments | `PARTIALLY_CONFIRMED` | The official navigation exposes Query subscription payments. Contract capture is pending. |
| Subscription | Immediate cancellation | `CONFIRMED` | Call Cancel a subscription with `cancel_at_period_end=false` or omit it when the default behavior is confirmed for the integration. |
| Subscription | End-of-period cancellation | `CONFIRMED` | Call Cancel a subscription with `cancel_at_period_end=true`. |
| Subscription | Arbitrary future-time cancellation | `UNSUPPORTED` | No request field accepts an arbitrary cancellation timestamp. Returned `cancel_at` is an outcome field. |
| Refund | No refund on cancellation | `CONFIRMED` | Use `proration_mode=NONE`. |
| Refund | Prorated refund on cancellation | `CONFIRMED` | Use `proration_mode=PRORATED`; PingPong calculates residual value. |
| Refund | Custom refund on cancellation | `CONFIRMED` | Use `proration_mode=CUSTOM` with `custom_refund_amount` and `custom_currency`. |
| Refund | Refund result notification | `CONFIRMED` | Provide `refund_notify_url` for the asynchronous refund outcome. |
| Refund | Cancellation and refund share one final state | `UNSUPPORTED` | Cancellation and refund must be tracked independently. A refund failure must not be interpreted as cancellation rollback. |
| Webhook | Subscription lifecycle events | `CONFIRMED` | Use the `checkout.subscription.*` event family. |
| Webhook | Subscription event unique ID | `UNKNOWN` | The captured Subscription Event schema does not document an `event_id`. Do not invent one. |
| Payment | Initial payment or authorization | `CONFIRMED` | Creation returns Hosted Checkout action data; activation depends on the payment or authorization outcome. |
| Payment | Recurring payment recovery | `PARTIALLY_CONFIRMED` | Subscription documentation confirms recovery states, but the complete payment-query and retry contracts are pending. |
| Invoice | Subscription billing documents | `PARTIALLY_CONFIRMED` | Invoice is included only where creation, payment, refund, support, or reconciliation depends on it. |

## Subscription states

The verified lifecycle values are:

- `PENDING`
- `IN_TRIAL`
- `ACTIVE`
- `PAST_DUE`
- `CANCELLED`

Do not translate these into merchant entitlement state without an explicit local rule.

## V1 exclusions

- Meter and Usage Event
- Usage-based Billing
- Tiered Pricing
- Customer Portal
- Complete Invoice management
- Tax
- Revenue recovery beyond the documented Subscription payment recovery flow
