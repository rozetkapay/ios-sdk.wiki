RozetkaPay SDK supports **batch payments**, which allow customers to pay for multiple orders to different merchants in a single transaction. Each order in a batch will be processed separately, but the payment will be initiated once for all orders. This is useful for marketplaces, aggregators, or any case where a customer pays multiple vendors at once.

---

## Batch Payment Flow

The flow for batch payment is similar to regular payments, but instead of a single merchant order, you pass multiple `Order` items in a `BatchPaymentParameters` object.

The payment flow will guide the user through selecting a card or using a token, and will return one of the possible `BatchPaymentResult` values.

---
