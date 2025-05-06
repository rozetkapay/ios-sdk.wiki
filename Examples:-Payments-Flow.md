RozetkaPay SDK simplifies the process of integrating payment flows into your application. The primary class used to manage payments is `PaymentSheet`. To initiate a payment, you must provide authentication information and specific payment parameters.

> UI representation of payment flow can be found here
> [Payment flow](https://github.com/rozetkapay/ios-sdk/wiki/Payments-Flow)


### Client Authentication

To authenticate the client, you need to pass an instance of the `ClientAuthParameters` class. This class contains the authentication token, which is a Base64-encoded string composed of the login and password, separated by a colon (`:`). For more detailed information on authorization, refer to the [Link](https://cdn.rozetkapay.com/public-docs/index.html#section/Authorization)

> **Important**  
> The login and password required for generating the authentication token should be provided by our support team.

### Payment Parameters

When starting a payment, you need to provide the necessary payment details via the `PaymentParameters` class. 

**Key Parameters:**

- **`amountParameters`:** Specifies the payment amount in the smallest currency units (e.g., cents for USD, coins for UAH) and the currency code (ISO-4217 format).
- **`orderId`:** A unique identifier for the order in your system.
- **`callbackUrl`:** (Optional) A URL to be called once the payment is complete.
- **`allowTokenization`:** (Optional) Determines whether the card should be tokenized during the payment process. Defaults to `true`.
- **`applePayConfig`:** (Optional) Configuration for Google Pay. If `null`, Google Pay will be disabled.

    > More about ApplePay configuration and how to use it is available here [ApplePay Integration](https://github.com/rozetkapay/ios-sdk/wiki/Examples:-ApplePay-Integration)
    

## `PaymentResult` ##

The `PaymentResult` enum represents the outcome of a payment operation.

### Cases ###

#### `.cancelled(orderId: String?, paymentId: String?)` ####

- **Description:** The user canceled the payment before completion.
- **Parameters:**
  - `orderId` — The unique ID of the order, if created.
  - `paymentId` — The unique ID of the payment, if created.

---

#### `.failed(error: PaymentError)` ####

- **Description:** The payment failed due to an error (e.g., insufficient funds, network failure, etc.).
- **Parameters:**
  - `error` — A `PaymentError` object containing details about the failure.

---

#### `.complete(orderId: String, paymentId: String)` ####

- **Description:** The payment completed successfully.
- **Parameters:**
  - `orderId` — The unique ID of the order.
  - `paymentId` — The unique ID of the payment.

---

#### `.pending(orderId: String, paymentId: String?, message: String?, error: PaymentError?)` ####

- **Description:** The payment is in a pending state (e.g., the bank did not respond within the timeout period). The user should check the order status later.
- **Parameters:**
  - `orderId` — The unique ID of the order.
  - `paymentId` — The payment ID, if available.
  - `message` — Optional message from the payment system.
  - `error` — Optional `PaymentError` with additional context.

---

## `PaymentError` ##

The `PaymentError` struct represents an error that occurred during the payment process. It conforms to both `Error` and `Decodable`.

### Properties ###

| Name               | Type                   | Description |
|--------------------|------------------------|-------------|
| `code`             | `ErrorResponseCode`    | Machine-readable error code. |
| `message`          | `String?`              | Human-readable error message (optional). |
| `errorDescription` | `String?`              | Technical details of the error (optional). |
| `param`            | `String?`              | The parameter that caused the error (if applicable). |
| `paymentId`        | `String?`              | The ID of the associated payment (if available). |
| `type`             | `ErrorResponseType`    | The category/type of the error (e.g. validation, system). |
| `errorId`          | `String?`              | A unique identifier for this error instance. |
| `orderId`          | `String?`              | The ID of the related order (if available). |

### Example ###

```swift
{
  "code": "card_declined",
  "message": "The card was declined.",
  "errorDescription": "The issuing bank declined the transaction.",
  "param": "card[number]",
  "paymentId": "pay_123456789",
  "type": "validation_error",
  "errorId": "err_abc123",
  "orderId": "ord_987654321"
}
```