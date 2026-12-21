# PingPong Subscription API Dependency Map

## Main integration dependency

```mermaid
flowchart LR
    Agent[Coding Agent]
    Merchant[Merchant Backend]
    Customer[Customer API]
    Create[Create Subscription Session]
    Checkout[Hosted Checkout]
    Payment[Initial Payment or Authorization]
    SubscriptionWebhook[Subscription Webhook]
    PaymentWebhook[Payment Webhook]
    Cancel[Cancel Subscription]
    Refund[Cancellation-triggered Refund]
    RefundWebhook[Refund Webhook]
    Query[Subscription and Payment Query]
    LocalState[Merchant Local State]

    Agent --> Merchant
    Merchant --> Customer
    Customer --> Create
    Create --> Checkout
    Checkout --> Payment
    Payment --> SubscriptionWebhook
    Payment --> PaymentWebhook
    Merchant --> Cancel
    Cancel --> Refund
    Refund --> RefundWebhook
    SubscriptionWebhook --> LocalState
    PaymentWebhook --> LocalState
    RefundWebhook --> LocalState
    Merchant --> Query
    Query --> LocalState
```

## Identifier relationships

| Identifier | Owner | Purpose |
|---|---|---|
| `request_id` | Merchant | Correlates a specific API request, response, and some resulting events. |
| `partner_subscription_id` | Merchant | Identifies the merchant Subscription and acts as the creation idempotency key. |
| `subscription_id` | PingPong | Identifies the PingPong Subscription. |
| `partner_user_id` | Merchant | Stable identifier of the customer in the merchant system. |
| `customer_id` | PingPong | Identifies the PingPong Customer used by the Subscription. |
| `partner_transaction_id` | Partner or Subscription system, depending on the flow | Correlates merchant payment records with PingPong payment processing. Preserve the returned value exactly. |
| `transaction_id` | PingPong | Identifies a PingPong payment transaction. |

## Required boundaries

- Subscription creation is not Subscription activation.
- Subscription state is not merchant entitlement state.
- Cancellation result is not refund result.
- An HTTP timeout is not proof of failure.
- A successful synchronous response does not replace Webhook and query reconciliation.
